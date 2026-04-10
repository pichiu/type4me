# Extension Points — Type4Me

## 新增 ASR Provider（最主要的擴充點）

### 步驟（3 個檔案）

**Step 1：新增 enum case**

`Type4Me/ASR/ASRProvider.swift`

```swift
enum ASRProvider: String, CaseIterable, Codable, Sendable {
    // ... 現有 cases ...
    case myProvider  // 新增
}
// 同時要加 displayName 和 isLocal（通常是 false）
```

**Step 2：建立 Config 檔案**

`Type4Me/ASR/Providers/MyProviderASRConfig.swift`

```swift
struct MyProviderASRConfig: ASRProviderConfig {
    static var provider: ASRProvider { .myProvider }
    static var displayName: String { "My Provider" }

    static var credentialFields: [CredentialField] {
        [
            CredentialField(key: "apiKey", label: "API Key", placeholder: "sk-...", isSecure: true, isOptional: false, defaultValue: ""),
            CredentialField(key: "language", label: "Language", placeholder: "en-US", isSecure: false, isOptional: true, defaultValue: "zh-CN",
                options: [FieldOption(value: "zh-CN", label: "中文"), FieldOption(value: "en-US", label: "English")])
        ]
    }

    let apiKey: String
    let language: String

    init?(credentials: [String: String]) {
        guard let apiKey = credentials["apiKey"], !apiKey.isEmpty else { return nil }
        self.apiKey = apiKey
        self.language = credentials["language"] ?? "zh-CN"
    }

    func toCredentials() -> [String: String] { ["language": language] }
    var isValid: Bool { !apiKey.isEmpty }
}
```

**Step 3：實作 Client 並註冊**

`Type4Me/ASR/MyProviderASRClient.swift`

```swift
actor MyProviderASRClient: SpeechRecognizer {
    // ... WebSocket 連線 / REST 請求實作 ...
}
```

`Type4Me/ASR/ASRProviderRegistry.swift`（在 `all` dict 加一行）：

```swift
.myProvider: ProviderEntry(
    configType: MyProviderASRConfig.self,
    createClient: { MyProviderASRClient() },
    capabilities: .streaming()  // 或 .batch()
)
```

**完成**：設定 UI 自動渲染 `credentialFields`，選單列下拉自動出現新廠商。

---

## 新增 LLM Provider

類似 ASR，但更簡單——大多數 LLM 廠商使用 OpenAI-compatible API：

**Step 1：新增 enum case + metadata**

`Type4Me/LLM/LLMProvider.swift`

```swift
case myLLM
// 加 displayName, defaultBaseURL, modelOptions
```

**Step 2：在 Registry 中映射**

`Type4Me/LLM/LLMProviderRegistry.swift`

```swift
// 如果是 OpenAI-compatible：
case .myLLM: return DoubaoChatClient(provider: .myLLM)
// 如果需要特殊 Auth（如 Anthropic 的 x-api-key）：
case .myLLM: return MySpecialLLMClient()
```

---

## 新增處理模式（ProcessingMode）

使用者可在設定 UI 中自由新增自定義模式。開發者如要新增內建模式：

`Type4Me/UI/AppState.swift`

```swift
static var myMode: ProcessingMode {
    ProcessingMode(
        id: UUID(uuidString: "FIXED-UUID-HERE")!,  // 穩定 UUID，不能 random
        name: L("我的模式", "My Mode"),
        prompt: "你是... {text}",
        isBuiltin: false,
        processingLabel: L("處理中", "Processing"),
        hotkeyCode: 21,       // Option+4
        hotkeyModifiers: 524288,
        hotkeyStyle: .toggle
    )
}

// 加入 defaults 陣列
static var defaults: [ProcessingMode] { [.direct, .formalWriting, .promptOptimize, .translate, .commandMode, .myMode] }
```

---

## Hook 點：Notification / Callback

| Hook | 觸發時機 | 監聽方式 |
|------|---------|---------|
| `modesDidChange` | 模式清單修改後 | `NotificationCenter.default` |
| `asrProviderDidChange` | ASR 廠商切換後 | `NotificationCenter.default` |
| `hotkeyRecordingDidStart/End` | 熱鍵錄製 UI 開啟/關閉 | `NotificationCenter.default` |
| `navigateToMode` | 從選單列點擊模式 → 設定頁 | `NotificationCenter.default` |
| `historyStoreDidChange` | SQLite 新增/刪除記錄 | `NotificationCenter.default` |
| `type4me://reload-vocabulary` | URL scheme 外部呼叫 | `application(_:open:)` |
| `onASREvent` | 每個 ASR 事件 | `RecognitionSession.setOnASREvent` |
| `onAudioLevel` | 每個音訊 chunk 的音量 | `RecognitionSession.setOnAudioLevel` |

---

## 介面可替換點

### SpeechRecognizer Protocol（完全可替換）

任何 `actor` 或 `final class` 實作 `SpeechRecognizer` 協議即可接入。核心只關心 `events: AsyncStream<RecognitionEvent>`。

### LLMClient Protocol（完全可替換）

```swift
protocol LLMClient: Sendable {
    func process(text: String, prompt: String, config: LLMConfig) async throws -> String
    func warmUp(baseURL: String) async
}
```

### TextInjectionEngine（可替換注入方式）

目前只有剪貼板 Cmd+V 方式。理論上可以換成 AX API 直接寫入，但 AX API 只在部分 app 中有效。

---

## ProcessingMode Prompt 變數系統

```swift
// PromptContext.swift
struct PromptContext {
    let selectedText: String   // {selected}
    let clipboardText: String  // {clipboard}
}

func expandContextVariables(_ prompt: String) -> String {
    // 替換 {text}, {selected}, {clipboard}
}
```

Prompt 中三個變數：
- `{text}` — ASR 識別的文字（必有）
- `{selected}` — 錄音開始時游標選取的文字（AX API 讀取）
- `{clipboard}` — 錄音開始時剪貼板內容

這讓使用者可以自定義「語音命令」模式，例如：
```
你是代碼審查工具。代碼如下：{selected}。問題：{text}
```

---

## 詞彙擴充（Vocabulary）

### 熱詞（Hotwords）
- 儲存：`~/Library/Application Support/Type4Me/hotwords.json`（UserDefaults）
- 作用：傳給 ASR 廠商的 hotwords 參數，提升特定詞彙識別率
- 火山特殊：透過 Boosting Table API 同步到雲端

### 片段替換（Snippets）
- 儲存：`~/Library/Application Support/Type4Me/snippets.json`
- 作用：ASR 後處理替換（例如 "我的郵箱" → 實際郵箱）
- 執行時機：LLM 之前，在 `SnippetStorage.applyEffective()`

### URL Scheme 熱詞同步
`type4me://reload-vocabulary` → 重新載入熱詞 + 重啟 Qwen3 伺服器
主要供 Claude Code Skill 呼叫。
