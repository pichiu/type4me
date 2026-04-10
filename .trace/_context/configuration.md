# 設定與環境 — Type4Me

## 設定來源與優先順序

```
1. macOS Keychain (最高優先，安全欄位)
   └── API Keys, accessKey, secretKey 等 isSecure = true 的欄位
   
2. ~/Library/Application Support/Type4Me/credentials.json (檔案權限 0600)
   └── 非安全欄位：model 名稱、language、resourceId 等
   
3. 環境變數 (僅開發用，限定 volcano provider)
   └── VOLC_APP_KEY, VOLC_ACCESS_KEY, VOLC_RESOURCE_ID
   └── ⚠️ 警告：GUI 啟動的 app 無法讀取 ~/.zshrc 的 export
   
4. UserDefaults (偏好設定)
   └── ASR provider 選擇、快捷鍵、音效樣式等 tf_* 前綴設定
   
5. 程式碼預設值 (最低優先)
   └── ProcessingMode.defaults, HotwordStorage.defaultHotwords 等
```

---

## Keychain 儲存架構

`Type4Me/Services/KeychainService.swift`

```swift
// ASR 憑證（分廠商群組）
service: "com.type4me.grouped"
account: "tf_asr_{provider}" (e.g. "tf_asr_volcano")
// 每個廠商的所有 isSecure=true 欄位序列化成 JSON 存入一筆記錄

// LLM 憑證（標量鍵值）
service: "com.type4me.scalar"
account: 欄位 key (e.g. "tf_llmApiKey", "tf_llmModel")
```

**初次遷移（v1.7.0+）**：`KeychainService.migrateIfNeeded()`  
舊版資料存在 credentials.json 中（含 apiKey），首次啟動自動遷移 isSecure 欄位到 Keychain，保留非安全欄位在 JSON。

---

## credentials.json 結構（非安全欄位）

```json
{
    "tf_asr_volcano": {
        "appKey": "...",
        "resourceId": "xxx"
    },
    "tf_asr_deepgram": {},
    "tf_llmModel": "doubao-seed-2-0-lite-260215",
    "tf_llmBaseURL": ""
}
```

位置：`~/Library/Application Support/Type4Me/credentials.json`  
權限：`chmod 0600`（`KeychainService.saveAll()` 自動設定）

---

## UserDefaults 設定鍵（tf_* 前綴）

| 鍵 | 類型 | 預設值 | 說明 |
|----|------|--------|------|
| `tf_selectedASRProvider` | String | `"volcano"` | 當前 ASR 廠商 |
| `tf_lastBYOKProvider` | String | `"volcano"` | 上次使用的 BYOK 廠商 |
| `tf_defaultHotkeyStyle` | String | `"toggle"` | 全域預設熱鍵模式 |
| `tf_showDockIcon` | Bool | `true` | 是否顯示 Dock 圖示 |
| `tf_language` | String | system | `zh` / `en` |
| `tf_startSound` | String | `"waterDrop1"` | 開始錄音音效樣式 |
| `tf_stopSound` | String | `"waterDrop1"` | 停止錄音音效樣式 |
| `tf_volumeReduction` | Int | `-1` | 錄音時降低音量百分比（-1 = 關閉）|
| `tf_qwen3FinalEnabled` | Bool | `true` | 是否啟用 Qwen3-ASR 校準 |
| `tf_bypassProxy` | String | `"off"` | 代理繞過模式（off/all/asr/llm）|
| `tf_hasCompletedSetup` | Bool | `false` | 是否完成初次設定 |
| `tf_shortTextExemption` | String | `"0"` | 語音潤色短文本豁免閾值 |
| `tf_stripTrailingPunctuation` | String | `"none"` | 去除句末標點（none/period/all）|

---

## 模型管理

`Type4Me/Services/ModelManager.swift`

**模型儲存位置**：`~/Library/Application Support/Type4Me/models/`

下載機制：
- `URLSession.downloadTask(with:)` + `DownloadProgressDelegate`（非 async download，才能回報進度）
- `NSURLSessionDownloadTaskResumeData`：錯誤時保存 resume data，支援斷點續傳
- 自動重試（指數退避），最多 N 次
- 取消：`session.invalidateAndCancel()`

模型 tar.bz2 下載來源：GitHub Releases

**必要模型**（快速版不需要）：
- SenseVoice Small (~228MB)：`senseVoiceSmall`，支援 zh/en/yue/ja/ko
- 可選：Offline Paraformer (~700MB)、Punctuation CT-Transformer (~72MB)

---

## SherpaOnnx 條件編譯

`Package.swift`（執行期偵測）：

```swift
let hasSherpaFramework = FileManager.default.fileExists(
    atPath: packageDir + "/Frameworks/sherpa-onnx.xcframework/Info.plist"
)
// 若存在：加入 binary target + linker settings + 定義 HAS_SHERPA_ONNX
// 若不存在：不加入任何 sherpa 相關依賴
```

這讓 cloud 版（無 sherpa）和 local 版（有 sherpa）共用同一份 Package.swift。  
`SherpaOnnxBridge.swift` 中所有 sherpa API 都在 `#if HAS_SHERPA_ONNX` 中。

---

## 語言設定

`Type4Me/UI/Localization.swift`

```swift
func L(_ zh: String, _ en: String) -> String {
    // 根據 tf_language UserDefaults 返回中文或英文字串
    // 預設：跟隨系統語言
}
```

完全自訂的 l10n，不使用 `NSLocalizedString` 或 `.strings` 文件。

---

## 音效設定

`Type4Me/Session/SoundFeedback.swift`

```swift
enum StartSoundStyle: String {
    case off
    case chime           // afplay 合成音調
    case waterDrop1      // 內建 WAV 文件
    case waterDrop2      // 內建 WAV 文件
    case keyboard        // 內建 WAV 文件
}
```

WAV 文件位置：`Type4Me/Resources/Sounds/`  
持久化：`UserDefaults("tf_startSound")` / `"tf_stopSound"`

---

## Debug 日誌

`Type4Me/Services/DebugFileLogger.swift`

位置：`~/Library/Logs/Type4Me/debug-{date}.log`  
功能：每次 session 的詳細時間戳日誌，便於診斷錄音 pipeline 問題

**日誌脫敏**（v1.7.0+）：不再記錄識別文字原文，只記錄字元數。

---

## 代理設定

`ProxyBypassMode` enum（`Type4Me/ASR/SpeechRecognizer.swift`）

```swift
enum ProxyBypassMode: String {
    case off   // 所有流量走系統代理
    case all   // 所有 Type4Me 流量繞過代理
    case asr   // 只有 ASR 流量繞過代理
    case llm   // 只有 LLM 流量繞過代理
}
```

透過 `URLSessionConfiguration.connectionProxyDictionary = [:]` 實現繞過。
