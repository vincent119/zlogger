# zlogger 設計方法說明

## 敏感欄位遮罩

`NewRedactingCore(encoder, sink, level, cfg)` 建構自有 core，而非包裝任意既有 core。
啟用時先在 With／Write 安全化 Field，再交給私有 ioCore，避免 Error／Stringer 在
With 中先求值。呼叫端可在外層加 RegisterHooks，再使用 ConfigureCore；不改既有
custom core 的 Check 契約。停用時直接回傳一般 zapcore.NewCore，不保存 Keys。

政策在建構時複製且不可變；key 採 ASCII 大小寫不敏感的 leaf name 精確匹配。
Object／Array／Inline 先有界記錄成安全欄位再重播；opaque 整欄遮罩而不反射求值。
深度 32、欄位與元素總預算 1024，超限、marshaler 錯誤或 panic 皆回傳固定
ErrRedactionFailed，該筆不送至 sink。With 的錯誤保存至後續 Write。
本層不新增 worker、不接管 sink 關閉，不保護 message 或建構前綁入 encoder 的欄位。

## 輸出故障觀察

FailureObserver 以容量 1 至 1024 的 channel 與 atomic Dropped 提供非阻塞旁路事件，
不新增 worker。NewObservedWriteSyncer 只委派 sink Write／Sync，保留原 n／error，
不攔截 custom core Check／hooks 或編碼錯誤；tee 各 sink 分別通知。SplitOutput 在鎖外
原生回報 write／sync／rotate／close，Close 事件位於 closeOnce 內，只對實際操作發送。
原 stderr 與回傳錯誤保留。WithOutputObserver 只適用 split options，標準建構明確拒絕。

## split Instance 與 custom core global 擴充

`GetSplitCoreWithCleanup` 保留 SplitOutput.Close 錯誤；舊 GetSplitCore 透過 adapter 保持
`func()`。`NewSplit` 使用獨立 atomic level、既有 Instance 與私有 owned resource wrapper，
只在 split 資源關閉時自動先 Sync，再 Close，不改一般 Instance 的 Close-only 契約。
`Instance.SetLevel` 嚴格驗證，與 Close 同步且不修改 global level。

`ConfigureCore` 與 `ConfigureSplit` 共用 configureMu、configured guard 與 global 發布 helper。
前者 Sync 後只執行 WithCoreCleanup 登記的 callback；後者重用 split builder 並委派
Instance.Close，避免重複 Sync。新 cleanup 合併錯誤並恢復原 globals，不重設成功資格。
level gate 在 Enabled／Check 均篩選，With 共用 atomic level；不覆蓋原 core 的篩選條件。

## 整體架構設計

### 1. 單一 Package 設計

**設計理念：** 將所有功能整合在單一 `zlogger` package 中，避免使用者需要 import 多個子 package。

```bash
zlogger/
├── config.go      # 配置結構
├── core.go        # 核心初始化與日誌函數
├── context.go     # Context 支援
├── fields.go      # Field 輔助函數
├── encoder.go     # 自定義編碼器
├── split_output.go # 分離輸出功能
└── zlogger.go     # 對外接口與類型別名
```

**優點：**

- 簡化 import：只需 `import "github.com/vincent119/zlogger"`
- 統一命名空間：所有函數都在 `zlogger` 下
- 降低學習成本：不需要記住多個 package 名稱

---

## 2. 配置系統設計

### 2.1 完整設定與部分設定

```go
type Config struct {
    Level         string   `json:"level" yaml:"level" toml:"level"`
    Format        string   `json:"format" yaml:"format" toml:"format"`
    // ...
}

type ConfigPatch struct {
    Level         *string   `json:"level,omitempty" yaml:"level,omitempty" toml:"level,omitempty"`
    Format        *string   `json:"format,omitempty" yaml:"format,omitempty" toml:"format,omitempty"`
    Outputs       *[]string `json:"outputs,omitempty" yaml:"outputs,omitempty" toml:"outputs,omitempty"`
    ColorEnabled  *bool     `json:"color_enabled,omitempty" yaml:"color_enabled,omitempty" toml:"color_enabled,omitempty"`
    // ...
}
```

**設計要點：**

1. **多格式標籤支援**

   - 同時支援 JSON、YAML、TOML 標籤
   - 允許從任何格式的設定檔直接綁定
   - 無需額外轉換層

2. **三態部分設定**

   - `ConfigPatch` 以 pointer 區分未提供與明確零值
   - `Resolve()` 以 `DefaultConfig()` 為基底，正規化並嚴格驗證
   - Outputs 在輸入與輸出邊界複製，避免共享可變 slice
   - 既有 `Config.Merge()` 只保留來源碼相容，新程式不應使用

3. **預設配置**
   - `DefaultConfig()` 提供合理的預設值
   - 即使傳入 `nil` 也能正常運作

**使用範例：**

```go
// 方式 1：使用預設設定
cleanup, err := zlogger.Configure(nil)

// 方式 2：部分自定義
level := "debug"
cleanup, err := zlogger.Configure(&zlogger.ConfigPatch{Level: &level})

// 方式 3：從 YAML 綁定
type AppConfig struct {
    Log zlogger.ConfigPatch `yaml:"log"`
}
cleanup, err := zlogger.Configure(&appConfig.Log)
```

---

## 3. 初始化設計

### 3.1 全域設定狀態

```go
var (
    globalLogger *zap.Logger
    zapGlobalLevel = zap.NewAtomicLevel()
    configureMu sync.Mutex
    configured bool
)
```

**設計要點：**

1. **成功後只設定一次**

   - mutex 保護設定與發布狀態
   - 建構失敗後回到未設定狀態，可修正後重試
   - 成功後再次設定回傳 `ErrAlreadyConfigured`

2. **全局 Logger 實例**

   - 提供全局函數（`Info()`, `Error()` 等）
   - 無需傳遞 logger 實例

3. **動態級別調整**
   - 使用 `zap.NewAtomicLevel()` 支援運行時調整
   - `SetLevel()` 可動態修改日誌級別

### 3.2 初始化流程

```bash
Configure(patch)
  ├─> ConfigPatch.Resolve()         # 套用預設、正規化、驗證
  ├─> New(cfg)                      # 建立 Instance，不修改全域狀態
  │   ├─> buildConsoleCore()        # 建立控制台輸出
  │   ├─> buildFileCore()           # 建立檔案輸出與 owned resources
  │   └─> zapcore.NewTee()          # 合併多個輸出
  ├─> publish                       # 完整成功後才發布全域 logger
  └─> cleanup                       # 回復 zap globals 並關閉 owned resources
```

**設計特點：**

- 支援多輸出（console + file）
- 使用 `zapcore.NewTee()` 同時輸出到多個目標
- 自動建立日誌目錄
- 檔案名稱支援日期格式
- 設定與 I/O 錯誤直接回傳，不在安全入口 panic
- `Instance.Close()` 可重複及並行呼叫
- 呼叫端應先執行 `Sync()`，再執行 cleanup

---

## 4. Context 支援設計

### 4.1 Context 字段存儲

```go
type contextKey string
const loggerContextKey = contextKey("zlogger_fields")
```

**設計要點：**

1. **類型安全的 Context Key**

   - 使用自定義類型避免 key 衝突
   - 不導出 key，防止外部直接存取

2. **字段累積機制**

   ```go
   ctx := zlogger.WithRequestID(ctx, "req-123")
   ctx = zlogger.WithUserID(ctx, 12345)
   // 所有字段都會累積在 context 中
   ```

3. **自動合併**
   - `*Context()` 函數自動合併 context 中的字段
   - 無需手動提取和合併

4. **欄位 ownership 隔離**

   - `WithContext` 在寫入前防禦性複製 `[]Field`，呼叫端後續修改輸入 slice 不會污染 context
   - `FromContext` 回傳 `[]Field` 的淺層副本，修改回傳 slice 不會改變 context 內部欄位
   - package 內部透過唯讀 accessor 合併欄位，避免公開 clone 後再次複製
   - 淺層複製不會複製 `Field.Interface` 內的 map、slice、pointer 或其他參照物件；其並行安全仍由呼叫端負責

### 4.2 使用場景

**HTTP 請求追蹤：**

```go
// Middleware 中
ctx := zlogger.WithRequestID(c.Request.Context(), requestID)

// Handler 中
zlogger.InfoContext(ctx, "處理請求")  // 自動帶入 request_id
```

**服務層追蹤：**

```go
ctx = zlogger.WithUserID(ctx, userID)
ctx = zlogger.WithOperation(ctx, "login")
zlogger.InfoContext(ctx, "登入成功")  // 自動帶入所有追蹤資訊
```

---

## 5. Field 輔助函數設計

### 5.1 設計理念

**問題：** zap 的 Field 函數在 `zap.String()`、`zap.Int()` 等，使用時需要 import zap。

**解決方案：** 提供包裝函數，統一在 `zlogger` 命名空間下。

```go
// 使用者不需要 import zap
zlogger.String("key", "value")
zlogger.Int("count", 42)
zlogger.Err(err)
zlogger.Redacted("authorization") // 固定輸出 [REDACTED]
```

`Redacted(key)` 不接收秘密值，也不依欄位名稱自動猜測或遮罩敏感資料。

### 5.2 類型別名

```go
type Field = zap.Field
```

**優點：**

- 與 zap.Field 完全相容
- 使用者可以混用 `zap.String()` 和 `zlogger.String()`
- 不增加額外開銷（編譯時展開）

---

## 6. Encoder 相容性與字串資料保真

### 6.1 JSON escaping ownership

- JSON escaping 由建立 core 時選擇的 encoder 負責，zlogger 不在 logger 建立後更換 encoder。
- zap v1.28.0 的 JSON encoder 會處理 quote、backslash、控制字元與無效 UTF-8，但不進行 HTML browser／JSONP protection escaping。
- `NewNoEscapeJSONEncoder` 與 `DisableHTMLEscaping` 僅為 v1 source compatibility 保留，均已標記 `Deprecated:`。
- 新程式應直接使用 `zapcore.NewJSONEncoder`，或在建立 core 時選擇符合需求的 encoder。

### 6.2 Message 與 field 資料保真

- zlogger 不根據 field key 或 message 內容執行隱含字串改寫。
- 名為 `sql` 的 field 與一般 string field 套用相同規則，不會自動移除反斜線或引號。
- SQL formatting 與參數化查詢屬呼叫端或資料庫層責任；欄位遮罩須明確啟用 Config.Redaction 或 NewRedactingCore，不是預設隱含行為。
- `DisableHTMLEscaping` 無法修改既有 logger 的 encoder；compatibility 實作只原樣回傳輸入 logger。

---

## 7. 分離輸出設計

### 7.1 SplitOutput 結構

**設計目的：** 將不同級別的日誌寫入不同檔案（按級別分離，非 log rotation）

```bash
logs/
├── app-info-2024-01-01.log
├── app-warn-2024-01-01.log
└── app-error-2024-01-01.log
```

**設計要點：**

1. **級別過濾**

   ```go
   infoLevel := zap.LevelEnablerFunc(func(lvl zapcore.Level) bool {
       return lvl == zapcore.DebugLevel || lvl == zapcore.InfoLevel
   })
   ```

   - DEBUG、INFO 寫入 info 檔
   - WARN 寫入 warn 檔
   - ERROR、DPANIC、PANIC、FATAL 寫入 error 檔

2. **每日自動換檔**

   - 每天零點自動切換到新檔案
   - 使用可停止的 timer 與 goroutine 等待下一個換檔時間
   - `Close` 會停止 timer、等待 goroutine 結束，再關閉檔案
   - 新檔案未完整開啟時保留既有檔案，避免換檔失敗中斷寫入
   - `NewSplitOutputWithOptions` 保存解析後的 permission settings，初始三檔與後續換檔使用相同 file mode
   - 注意：這是按日期換檔，不是按大小的 rotation

3. **並行安全與同步**
   - 使用 `sync.Mutex` 保護檔案操作
   - `Close` 可重複及並行呼叫，底層資源只關閉一次
   - `Sync` 會將三個目前開啟的檔案同步至儲存裝置
   - 關閉後的 Write 與 Sync 會回傳包裝 `os.ErrClosed` 的錯誤

### 7.2 通用分級 Sink

`NewSplitCore` 將 level routing 與實際輸出資源分離。呼叫端提供 `SplitSinks.Info`、
`SplitSinks.Warn`、`SplitSinks.Error` 三個 `zapcore.WriteSyncer`，zlogger 為每路 clone
encoder 並建立 `zapcore.NewTee`：

```text
DEBUG、INFO               → Info sink
WARN                      → Warn sink
ERROR、DPANIC、PANIC、FATAL → Error sink
```

新 API 只負責靜態 routing，不建立檔案、不啟動 goroutine、不執行 rotation，也不取得
外部 sink 的 Close ownership。呼叫端必須提供三個有效且獨立的 sink，停止 logger 後
先執行 `Sync`，再依自身生命週期關閉底層資源。nil interface 會在建構時以
`ErrInvalidSplitCore` 拒絕；typed nil 不在保證範圍。

現有 `GetSplitCoreWithOptions` 仍建立並擁有 `SplitOutput`，但與 `NewSplitCore` 共用同一份
core routing helper，避免 DEBUG 或其他 level 規則在兩條路徑漂移。現有 cleanup、每日
換檔、權限與 `os.Root` 安全契約不變。

不公開 `WriteSyncerFactory`。rotation sink 建構後即可自行管理容量或時間換檔，Factory
會額外引入動態替換及 Close ownership；若未來出現真實 runtime replacement 需求，應
另立規格處理。

### 7.3 與 timberjack 的差異

| 功能 | split_output.go | timberjack |
|------|-----------------|------------|
| 按級別分離 | 是，info/warn/error 分開檔案 | 否，單一檔案 |
| 每日換檔 | 是，每天零點切換 | 是，RotateAt 支援 |
| 大小限制 | 無 | MaxSize |
| 時間間隔 | 無 | RotationInterval |
| 備份數量 | 無 | MaxBackups |
| 保存天數 | 無 | MaxAge |
| 壓縮備份 | 無 | gzip/zstd |

**使用建議：**

- 需要按級別分離 → 使用 `GetSplitCore()`
- 需要大小限制/壓縮/時間輪轉 → 使用 timberjack
- 需要分級及大小限制／壓縮 → 建立三個 timberjack sink，透過 `NewSplitCore()` 組合

---

## 8. Log Rotation 設計

### 8.1 設計決策

**zlogger 不內建完整 log rotation**，`SplitOutput` 只負責每日換檔，`NewSplitCore`
只負責外部 sink 的 level routing。大小限制、備份與壓縮交由外部元件，理由如下：

1. **保持 lib 輕量** - 只依賴 zap
2. **避免強制依賴** - 不是所有專案都需要
3. **使用者自由選擇** - 可選 timberjack、系統 logrotate 等

### 8.2 建議方案

使用 [timberjack](https://github.com/DeRuina/timberjack)：

```go
import "github.com/DeRuina/timberjack"

tjLogger := &timberjack.Logger{
    Filename:   "./logs/app.log",
    MaxSize:    100,   // MB
    MaxBackups: 10,
    MaxAge:     30,    // days
    Compression: "gzip",
}
```

需要分級 rotation 時建立 info、warn、error 三個獨立 timberjack logger，再以
`NewSplitCore` 組合。此路徑不使用 `SplitOutput`，因此只有 timberjack 管理 rotation；
三個 logger 的 `Close` 仍由呼叫端負責。

詳細範例請參考 README.md。

---

## 9. 錯誤處理設計

### 9.1 初始化錯誤

```go
instance, err := zlogger.New(cfg)
if err != nil {
    return fmt.Errorf("建立 logger: %w", err)
}
defer instance.Close()
```

**設計決策：** 安全入口回傳可分類錯誤，完整成功後才發布 logger

**理由：**

- 安全入口回傳設定與 I/O 錯誤，由應用程式啟動邊界決定是否終止
- 建構失敗不發布半初始化 logger，並回收已建立資源
- 既有 `Init()` 只作 deprecated 相容層，其他錯誤維持 legacy panic 行為

### 9.2 運行時錯誤

```go
func Info(msg string, fields ...Field) {
    if globalLogger != nil {
        globalLogger.Info(msg, fields...)
    }
}
```

**設計決策：** 空檢查，靜默失敗

**理由：**

- 避免 nil pointer panic
- 允許在未初始化時調用（雖然不會輸出）
- 提高容錯性

### 9.3 檔案輸出安全邊界

- `LogPath`／`directory` 是呼叫端信任的 base directory。
- `FileName`／`filePrefix` 是不可信任 leaf，不得包含 `.`、`..`、`/`、`\`、NUL、絕對路徑或 Windows drive prefix。
- 路徑錯誤以 `ErrUnsafeLogPath` 分類；Config 同時保留 `ErrInvalidConfig`。
- 新目錄 mode 為 `0700`，新檔 mode 為 `0600`；umask 可進一步收緊。
- `FileOutputOption` 由 `WithDirPerm`／`WithFilePerm` 建立；同類 option 以最後一個為準。
- 自訂目錄 mode 必須包含 owner `0700`，自訂檔案 mode 必須包含 owner `0600`；兩者拒絕非 permission bits 與 other-write。
- `NewWithOptions`／`ConfigureWithOptions` 套用於一般輸出；`NewSplitOutputWithOptions`／`GetSplitCoreWithOptions` 套用於分級輸出與後續換檔。
- options 在任何目錄或檔案 I/O 前完成驗證，錯誤以 `ErrInvalidFilePermission` 分類。
- 不對既有目錄或檔案執行 chmod，避免改變共享資源權限。
- Windows 接受相同 options，但不承諾 POSIX mode 的可觀察效果；呼叫端須評估放寬群組讀寫對敏感日誌的影響。
- 每批檔案先以 `os.OpenRoot` 開啟可信任 base，再以 root-relative leaf 執行 `Root.Lstat` 與 `Root.OpenFile`；SplitOutput 同批三檔共用單一 root。
- 最終目標穩定存在為 symlink 時拒絕開啟，不跟隨或覆寫；若在檢查後並行替換，`Root.OpenFile` 保證解析結果不逸出 root。
- `os.Root` 不等同 filesystem sandbox：`OpenRoot` 會跟隨 base path symlink，且不防 mount boundary、bind mount、特殊裝置或惡意 filesystem。競態中的 root 內 symlink 可能被跟隨，不承諾原子拒絕所有 symlink。
- Go `js`、`plan9`、`wasip1` 另有標準庫限制；目前跨平台 CI 契約為 Linux、macOS 與 Windows。
- 敏感欄位採白名單；token、密碼、Authorization、cookie 與完整個資不得進入日誌。
- `Redacted` 需由呼叫端主動使用；自動欄位遮罩須明確啟用高階 Config.Redaction 或低階 NewRedactingCore。

---

## 10. 擴展性設計

### 10.1 類型別名導出

```go
type (
    Logger = zap.Logger
    Level  = zapcore.Level
    // ...
)
```

**設計目的：**

- 允許進階使用者直接使用 zap 的功能
- 提供 `GetLogger()` 返回原始 zap.Logger
- 不限制使用者的使用方式

### 10.2 選項模式支援

```go
func WithOptions(opts ...zap.Option) *Logger
```

**設計目的：**

- 允許使用者添加自定義 zap.Option
- 保持與 zap 生態系統的相容性

檔案建立權限使用獨立的 `FileOutputOption`，避免和 `zap.Option` 混用：

```go
instance, err := NewWithOptions(
	cfg,
	WithDirPerm(0o750),
	WithFilePerm(0o640),
)
```

既有 `New`、`Configure`、`NewSplitOutput`、`GetSplitCore` 的精確函式簽章
維持不變，並以空 options 委派新入口。`Config`／`ConfigPatch` schema 不加入
`os.FileMode`，避免設定檔序列化語意與非具名 struct literal 相容性問題。

---

## 11. 性能考量

### 11.1 配置成本設計

- Field 函數直接轉發到 zap，無額外分配
- Context 字段合併使用 `make()` 一次配置精確容量，避免 slice 重複擴容
- Context 欄位 ownership 隔離需要複製 slice；這是安全契約，不宣稱零配置
- 避免不必要的字串操作

### 11.2 受控初始化

- 使用 mutex 狀態確保只成功初始化一次，且失敗後可重試
- 全局 logger 使用指針，避免複製開銷

### 11.3 Context 與 SplitOutput 效能基線

以下數據用於辨識相對成本，不是跨硬體 SLA。量測環境為 Apple M1、darwin/arm64，
同一提交以 Go 1.25.11 與 Go 1.26.5 各執行 10 次，再以固定版本 benchstat 比較。

Context 基線：

- `BenchmarkLoggerInfoContext` 比較直接 fields、只有 Context fields，以及 Context 加本次 fields。
- Go 1.26.5 中位數分別為 446.6 ns／36 B／2 allocs、532.8 ns／356 B／3 allocs、
  768.9 ns／744 B／4 allocs。
- `BenchmarkLoggerWithContext` 比較 1、5、20 個欄位的 batch 與 incremental 建構。
- 20 個欄位的 batch 為 201.8 ns／1.445 KiB／3 allocs；incremental 為
  3.351 µs／15.59 KiB／60 allocs。這證明批次加入欄位能避免重複複製，但不構成修改
  defensive copy 契約的理由。

SplitOutput 基線：

- `BenchmarkLoggerSplitOutputWrite` 使用無狀態記憶體 sink，量測 serial、同 level 並行與
  混合 level 並行；不包含磁碟、Sync、rotation worker 或額外 sink 鎖。
- `BenchmarkLoggerSplitOutputFileWrite` 另以暫存目錄的一般檔案量測相同三種模式，
  包含實際 Write，但不在每筆呼叫 Sync；不能據此推定落盤耐久性或 production 吞吐。
- Go 1.26.5 中位數分別為 14.30 ns、90.59 ns、94.45 ns，三者皆為 0 B/op、
  0 allocs/op。這些數值只代表隔離後的 routing 與 mutex 成本，不代表檔案吞吐。
- 2 秒並行 mutex profile 中，`(*SplitOutput).Write` 累積涵蓋 96.59% mutex delay，
  `sync.(*Mutex).Unlock` 為 86.37% flat delay，確認單鎖是此合成案例的主要競爭位置。
- 兩版 Go 的 B/op 與 allocs/op 完全一致；具統計顯著的時間變化均低於 10%，沒有工具鏈
  退化超過 10% 的證據。

現階段保留單鎖以維持 writer 與 rotation 的 ownership 正確性。只有實際服務 profile
也顯示此鎖占比顯著時，才另立 Refactor spec 設計 writer 替換與關閉協議。

---

## 12. 設計原則總結

### 12.1 簡潔性

- **單一 Package**：所有功能在 `zlogger` 下
- **統一命名**：函數名稱清晰一致
- **零配置可用**：`Configure(nil)` 即可使用，並回傳 error 與 cleanup

### 12.2 靈活性

- **多格式配置**：支援 JSON/YAML/TOML
- **多輸出支援**：console + file
- **動態調整**：運行時修改級別

### 12.3 易用性

- **Context 自動合併**：無需手動處理
- **Field 輔助函數**：簡化常用操作
- **類型別名**：與 zap 完全相容

### 12.4 可擴展性

- **GetLogger()**：提供原始 zap.Logger
- **WithOptions()**：支援自定義選項
- **SplitOutput**：支援進階輸出需求

---

## 13. 與原生 zap 的差異

| 特性     | zap          | zlogger                     |
| -------- | ------------ | --------------------------- |
| 初始化   | 需要手動配置 | `Configure(patch)` 安全初始化 |
| 配置     | 程式碼配置   | 支援設定檔綁定              |
| Context  | 需手動處理   | 自動合併 context 字段       |
| 全局函數 | 無           | 提供 `Info()`, `Error()` 等 |
| 分離輸出 | 需自行實現   | 提供 `GetSplitCore()`       |

**設計目標：** 在保持 zap 性能的同時，提供更簡潔的 API 和更豐富的功能。

---

## 14. 工具鏈與 CI 品質基線

### 14.1 Go 支援政策

- `go.mod` 最低版本為 Go 1.25.0，不加入 `toolchain` directive。
- CI 相容性最低版本固定為 Go 1.25.12，安全掃描與現行版本固定為 Go 1.26.12。
- 新的 security patch 由獨立 PR 更新精確版本，不使用 `stable` 或浮動版本。
- 提高最低 minor 版本屬 build-time 相容性變更，必須在 README 與 PR 說明。

### 14.2 CI 分工

| Job | Runner | 驗證 |
|-----|--------|------|
| Race | Ubuntu 24.04 | Go 1.25.12、1.26.12 執行 `-race` |
| Vulnerability | Ubuntu 24.04 | Go 1.26.12 執行 govulncheck v1.9.0；Go 1.25 僅保留相容性驗證 |
| Portability | macOS 15、Windows 2025 | Go 1.26.12 一般測試 |
| Lint | Ubuntu 24.04 | golangci-lint v2.12.2、go vet、格式 |
| Coverage | Ubuntu 24.04 | atomic coverage 不低於 90% |
| Benchmark | Ubuntu 24.04 | logger benchmark smoke test |

所有外部 GitHub Actions 使用官方 tag 對應的完整 40 字元 commit SHA，workflow
token 只有 `contents: read`。品質判定不依賴 Codecov 或 repository secret。
所有 checkout 明確設定 `persist-credentials: false`；Codecov 僅在 `main` 的 push 上傳，
PR 仍執行相同的 90% 覆蓋率閘門。

### 14.3 本機驗證與 benchmark

`make verify` 是本機與 CI 共用的非產品修改型驗證入口，包含格式、vet、lint、
race、coverage 與 benchmark。lint 工具缺少或版本不符時必須失敗，不得靜默跳過。

關鍵路徑 benchmark 使用 `io.Discard`，不碰網路、stdout 或檔案系統：

- `BenchmarkLoggerInfoDisabled`：量測未啟用 level 的呼叫成本。
- `BenchmarkLoggerInfoFields`：量測 JSON 結構化欄位寫入成本。
- `BenchmarkLoggerInfoContext`：量測 Context 欄位合併與本次欄位成本。
- `BenchmarkLoggerWithContext`：量測 1／5／20 個欄位的 batch 與 incremental 建構。
- `BenchmarkLoggerSplitOutputWrite`：以無狀態記憶體 sink 隔離串行與並行 mutex 成本。

CI 只確認 benchmark 可執行；工具鏈或程式碼升級的效能比較需在同一硬體各執行
至少 10 次，再以固定版本 benchstat 比較，避免共享 runner 雜訊形成錯誤閘門。

### 14.4 漏洞與依賴更新政策

`make vuln` 與獨立 CI matrix 固定使用 govulncheck v1.9.0，並明確查詢
`https://vuln.go.dev`。Scanner 版本固定以避免工具行為漂移；漏洞資料維持即時，讓新揭露
問題能阻擋既有提交。可達漏洞、scanner 版本錯誤、網路或資料庫錯誤皆採 fail closed；
基礎設施暫時失敗時由維護者人工 rerun，不加入 bypass。`make verify` 不包含漏洞掃描，
避免本機完整品質檢查依賴外部服務。

Dependabot 以 `.github/dependabot.yml` 分別設定 `gomod` 與 `github-actions`，每週一
Asia/Taipei 09:00／09:30 錯峰執行，每個 ecosystem 的 version update PR 上限為 2。
minor／patch 使用 ecosystem 各自的 group；major 與 security update 不分組，必須獨立
通過完整 CI 與人工審查。設定不包含 auto-merge、reviewer、assignee 或 private registry。
