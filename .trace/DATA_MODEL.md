# Type4Me — 資料模型文件

> 產出日期：2026-04-10

---

## 1. 核心 Entity 清單

### 1.1 HistoryRecord（識別歷史記錄）

| 欄位 | Swift 型別 | SQLite 型別 | 說明 |
|------|-----------|------------|------|
| `id` | `String` | `TEXT PRIMARY KEY` | UUID 字串 |
| `createdAt` | `Date` | `TEXT` | ISO 8601 格式 |
| `durationSeconds` | `Double` | `REAL` | 錄音秒數 |
| `rawText` | `String` | `TEXT NOT NULL` | ASR 原始識別文字 |
| `processingMode` | `String?` | `TEXT` | 處理模式名稱（nullable） |
| `processedText` | `String?` | `TEXT` | LLM 後處理文字（nullable） |
| `finalText` | `String` | `TEXT NOT NULL` | 最終注入文字（含片段替換） |
| `status` | `String` | `TEXT NOT NULL` | `"completed"` / `"aborted"` 等 |
| `characterCount` | `Int?` | `INTEGER` | 字元數（v1.7.0 遷移加入） |
| `asrProvider` | `String?` | `TEXT` | ASR 廠商 rawValue（v1.8 遷移加入） |

來源：`/home/user/type4me/Type4Me/Database/HistoryStore.swift`（`actor HistoryStore`）

---

### 1.2 ProcessingMode（處理模式）

| 欄位 | 型別 | 說明 |
|------|------|------|
| `id` | `UUID` | 穩定 ID，內建模式使用固定 UUID |
| `name` | `String` | 顯示名稱 |
| `prompt` | `String` | LLM Prompt 模板（空字串 = 快速模式，跳過 LLM） |
| `isBuiltin` | `Bool` | 是否為系統內建模式 |
| `processingLabel` | `String` | 處理中的 UI 文字 |
| `hotkeyCode` | `Int?` | CGKeyCode 整數值 |
| `hotkeyModifiers` | `UInt64?` | CGEventFlags 位元遮罩 |
| `hotkeyStyle` | `HotkeyStyle` | `.hold` / `.toggle` |

內建模式固定 UUID：
- `directId` = `00000000-0000-0000-0000-000000000001`（快速模式）
- `smartDirectId` = `00000000-0000-0000-0000-000000000006`（智慧直輸）
- `translateId` = `00000000-0000-0000-0000-000000000003`（翻譯）

來源：`/home/user/type4me/Type4Me/UI/AppState.swift`（`struct ProcessingMode`）

---

### 1.3 RecognitionTranscript（識別謄寫結果）

| 欄位 | 型別 | 說明 |
|------|------|------|
| `confirmedSegments` | `[String]` | 已確認的串流片段陣列 |
| `partialText` | `String` | 當前尚不確定的 partial 文字 |
| `authoritativeText` | `String` | Qwen3-ASR 校準後的最終文字 |
| `isFinal` | `Bool` | 是否為最終結果 |

計算屬性：
- `composedText`：`confirmedSegments + [partialText]` 合併字串
- `displayText`：`authoritativeText` 非空則優先，否則用 `composedText`

來源：`/home/user/type4me/Type4Me/ASR/SpeechRecognizer.swift`

---

### 1.4 CredentialField（憑證欄位描述符）

| 欄位 | 型別 | 說明 |
|------|------|------|
| `key` | `String` | 欄位識別鍵（即 JSON key / Keychain account 的一部分） |
| `label` | `String` | UI 顯示標籤 |
| `placeholder` | `String` | 輸入框 placeholder |
| `isSecure` | `Bool` | `true` → 存入 Keychain；`false` → 存入 JSON |
| `isOptional` | `Bool` | 非必填欄位 |
| `defaultValue` | `String` | 欄位預設值 |
| `options` | `[FieldOption]` | 非空時 UI 顯示 Picker（下拉選單） |
| `allowCustomInput` | `Bool` | Picker 是否允許自定義輸入 |

來源：`/home/user/type4me/Type4Me/ASR/ASRProvider.swift`（`struct CredentialField`）

---

### 1.5 Hotword（熱詞）

單純的 `String` 陣列，無 struct 包裝。儲存於兩個獨立 JSON 檔案：
- `builtin-hotwords.json`：內建熱詞（以 code 定義預設值 `HotwordStorage.defaultHotwords`）
- `hotwords.json`：使用者自訂熱詞

來源：`/home/user/type4me/Type4Me/Services/HotwordStorage.swift`

---

### 1.6 Snippet（片段替換規則）

| 欄位 | 型別 | 說明 |
|------|------|------|
| `trigger` | `String` | 觸發詞（支援彈性空格比對） |
| `replacement` | `String` | 替換目標文字 |

JSON 序列化型別：`Entry { trigger: String, replacement: String }`  
儲存於兩個 JSON 檔案（`builtin-snippets.json` / `snippets.json`）

來源：`/home/user/type4me/Type4Me/Services/SnippetStorage.swift`

---

## 2. ER Diagram（Mermaid）

```mermaid
erDiagram
    ProcessingMode {
        UUID id PK
        string name
        string prompt
        bool isBuiltin
        string processingLabel
        int hotkeyCode
        uint64 hotkeyModifiers
        string hotkeyStyle
    }

    HistoryRecord {
        string id PK
        datetime createdAt
        float durationSeconds
        string rawText
        string processingMode FK
        string processedText
        string finalText
        string status
        int characterCount
        string asrProvider
    }

    RecognitionTranscript {
        array confirmedSegments
        string partialText
        string authoritativeText
        bool isFinal
    }

    ASRProvider {
        string rawValue PK
        string displayName
        bool isLocal
    }

    LLMProvider {
        string rawValue PK
        string displayName
        string defaultBaseURL
    }

    CredentialField {
        string key PK
        string label
        bool isSecure
        bool isOptional
        string defaultValue
    }

    Hotword {
        string word
        string source
    }

    Snippet {
        string trigger PK
        string replacement
    }

    ProcessingMode ||--o{ HistoryRecord : "used in"
    ASRProvider ||--o{ HistoryRecord : "recorded by"
    ASRProvider ||--|{ CredentialField : "has"
    LLMProvider ||--|{ CredentialField : "has"
    RecognitionTranscript }o--|| HistoryRecord : "becomes"
```

---

## 3. SQLite `history.db` Schema

```sql
-- 位置：~/Library/Application Support/Type4Me/history.db
-- 存取方式：直接呼叫 SQLite3 C API（無 ORM）

CREATE TABLE IF NOT EXISTS recognition_history (
    id               TEXT PRIMARY KEY,       -- UUID 字串
    created_at       TEXT NOT NULL,          -- ISO 8601，例如 "2026-04-10T08:00:00Z"
    duration_seconds REAL,                   -- 錄音秒數（double）
    raw_text         TEXT NOT NULL,          -- ASR 原始識別文字
    processing_mode  TEXT,                   -- 處理模式名稱（NULL = 快速模式）
    processed_text   TEXT,                   -- LLM 後處理文字（NULL = 未使用 LLM）
    final_text       TEXT NOT NULL,          -- 最終注入文字
    status           TEXT NOT NULL,          -- "completed" | "aborted"
    character_count  INTEGER,               -- v1.7.0 遷移新增，舊資料為 NULL
    asr_provider     TEXT                   -- v1.8 遷移新增，ASRProvider.rawValue
);

-- 查詢索引（隱含，依 created_at DESC 排序）
-- 支援 CRUD：insert, fetchAll, delete, deleteAll, count(from:to:)
-- 統計查詢：getStatistics() 用 SUM/COUNT 聚合
```

來源：`/home/user/type4me/Type4Me/Database/HistoryStore.swift`（`init` 方法）

---

## 4. 主要 Swift 資料結構

### 4.1 `ASRProvider` enum

```swift
// Type4Me/ASR/ASRProvider.swift
enum ASRProvider: String, CaseIterable, Codable, Sendable {
    // 本地
    case sherpa, apple
    // 國際
    case openai, azure, google, aws, deepgram, assemblyai, elevenlabs, soniox
    // 中國
    case volcano, aliyun, bailian, tencent, baidu, iflytek
    // 自定義
    case custom
}
// 共 17 cases（CLAUDE.md 寫 15，實際為 17，含 apple + elevenlabs）
```

### 4.2 `LLMProvider` enum

```swift
// Type4Me/LLM/LLMProvider.swift
enum LLMProvider: String, CaseIterable, Codable, Sendable {
    case doubao, minimaxCN, minimaxIntl, bailian, kimi
    case openrouter, openai, gemini, deepseek, zhipu
    case claude, ollama
}
// 共 12 cases
```

### 4.3 `RecognitionTranscript` struct

```swift
// Type4Me/ASR/SpeechRecognizer.swift
struct RecognitionTranscript: Sendable, Equatable {
    let confirmedSegments: [String]   // 已確認段落
    let partialText: String           // 當前不確定 partial
    let authoritativeText: String     // Qwen3 校準後文字
    let isFinal: Bool
    var composedText: String { ... }  // confirmed + partial 合併
    var displayText: String { ... }   // authoritativeText 優先
}
```

### 4.4 `RecognitionEvent` enum

```swift
// Type4Me/ASR/SpeechRecognizer.swift
enum RecognitionEvent: Sendable {
    case ready
    case transcript(RecognitionTranscript)
    case error(Error)
    case completed
    case processingResult(text: String)
    case finalized(text: String, injection: InjectionOutcome)
}
```

### 4.5 `ProcessingMode` struct

```swift
// Type4Me/UI/AppState.swift
struct ProcessingMode: Codable, Identifiable, Equatable, Hashable {
    let id: UUID
    var name: String
    var prompt: String      // 空字串 = 快速模式（跳過 LLM）
    var isBuiltin: Bool
    var processingLabel: String
    var hotkeyCode: Int?
    var hotkeyModifiers: UInt64?
    var hotkeyStyle: HotkeyStyle  // .hold | .toggle
}
```

### 4.6 `FloatingBarPhase` enum

```swift
// Type4Me/UI/AppState.swift
enum FloatingBarPhase: Equatable {
    case hidden      // 預設隱藏
    case preparing   // 正在初始化 ASR 連線
    case recording   // 錄音中
    case processing  // LLM 後處理中
    case done        // 注入完成（0.5s 後 → hidden）
    case error       // 發生錯誤
}
```

### 4.7 `TranscriptionSegment` struct（UI 用）

```swift
// Type4Me/UI/AppState.swift
struct TranscriptionSegment: Identifiable, Equatable {
    let id: UUID
    let text: String
    let isConfirmed: Bool   // true = 灰色顯示已確認段，false = 白色 partial
}
```

---

## 5. 狀態管理策略

### 5.1 AppState（`@Observable`，Main Actor）

`AppState` 是 SwiftUI 的全域 Observable 狀態容器（使用 Swift 5.9 `@Observable` macro）。

主要職責：
- 持有 `barPhase: FloatingBarPhase`（懸浮列視覺狀態）
- 持有 `currentMode: ProcessingMode`（當前選中模式）
- 持有 `liveTranscript: [TranscriptionSegment]`（即時字幕顯示）
- 橋接 `RecognitionSession` 的 callback 到 UI 更新

### 5.2 `RecognitionSession.SessionState`（Actor）

`RecognitionSession` 是 Swift `actor`，狀態完全序列化存取：

```
idle → starting → recording → finishing → injecting / postProcessing → idle
```

防殭屍任務機制：每次 `startRecording()` 遞增 `sessionGeneration: Int`，長時任務在每個 `await` 後驗證 generation 未改變（`guard sessionGeneration == myGeneration`）。

### 5.3 狀態轉換圖

```
FloatingBarPhase (UI)          SessionState (Actor)
─────────────────              ────────────────────
hidden                         idle
preparing          ←──────→    starting
recording          ←──────→    recording
processing         ←──────→    finishing → postProcessing
done               ←──────→    injecting → idle
hidden (0.5s)      ←──────→    idle
error              ←──────→    (任意狀態發生 error)
```

---

## 6. 資料生命週期

### 6.1 語音識別 → 歷史記錄（完整路徑）

```
麥克風 PCM
  → AudioCaptureEngine（200ms chunks，16kHz PCM16-LE）
  → AudioChunkBuffer（連線期間暫存）
  → ASRClient.sendAudio()（WebSocket binary frame）
  → 雲端/本地 ASR 引擎
  → RecognitionEvent.transcript(RecognitionTranscript)
  → RecognitionSession.handleASREvent()
  → AppState.setLiveTranscript()（UI 顯示）
  → RecognitionEvent.completed（錄音停止）
  → LLMClient.process()（可選，LLM 後處理）
  → SnippetStorage.applyEffective()（片段替換）
  → TextInjectionEngine.inject()（Cmd+V 注入）
  → HistoryStore.insert(HistoryRecord)（SQLite 永久儲存）
```

### 6.2 ProcessingMode 生命週期

```
建立：
  ProcessingMode.defaults（code 定義的內建模式）
  或 ModeStorage.load()（JSON 讀取使用者自訂模式）

使用：
  HotkeyManager → 比對 hotkeyCode/hotkeyModifiers
  → RecognitionSession.startRecording(mode:)
  → HistoryRecord.processingMode = mode.name

儲存：
  ModeStorage.save()（~/Library/Application Support/Type4Me/ 的 JSON 檔）
```

### 6.3 熱詞（Hotword）生命週期

```
建立：
  HotwordStorage.defaultHotwords（code 常數，首次啟動寫入 builtin-hotwords.json）
  或 Settings UI → HotwordStorage.save()

使用：
  RecognitionSession.startRecording() → HotwordStorage.loadEffective()
  → ASRRequestOptions.hotwords → ASRClient.connect(options:)
  → 發送給 ASR 引擎（提升識別率）

雲端同步：
  HotwordStorage.save() → VolcHotwordSyncManager.syncAfterEdit()（Volcengine 專用）
```

### 6.4 片段替換（Snippet）生命週期

```
建立：
  SnippetStorage.defaultSnippets（首次啟動寫入 builtin-snippets.json）
  或 Settings UI → SnippetStorage.save()

使用：
  RecognitionSession（LLM 後處理後）
  → SnippetStorage.applyEffective(to: text)
  → NSRegularExpression 逐條比對替換

快取：
  編譯後的 NSRegularExpression 快取在 compiledRules()
  SnippetStorage.invalidateCache() 在儲存後清除快取
```

---

## 7. 憑證儲存模型

### 7.1 三層架構

```
優先順序（高 → 低）：

1. macOS Keychain（安全欄位）
   service: "com.type4me.grouped"
   account: "tf_asr_{provider}" | "tf_llm_{provider}"
   value: JSON-encoded { key: secureValue, ... }
   條件：CredentialField.isSecure == true
   例：apiKey, accessKey, secretKey

2. ~/Library/Application Support/Type4Me/credentials.json（非安全欄位）
   權限：chmod 0600（KeychainService.saveAll() 自動設定）
   格式：{ "tf_asr_volcano": { "appKey": "..." }, "tf_llm_doubao": { "model": "..." } }
   條件：CredentialField.isSecure == false
   例：model 名稱、resourceId、language、baseURL

3. UserDefaults（tf_* 前綴）
   ASR/LLM 廠商選擇、快捷鍵模式、UI 偏好等
```

### 7.2 讀取/寫入流程

**讀取**（`KeychainService.loadASRCredentials(for:)`）：
```
credentials.json 讀取 plaintext 欄位
Keychain 讀取 secure 欄位
→ 合併（Keychain 優先覆蓋 JSON）
→ ASRProviderConfig.init(credentials:)
```

**寫入**（`KeychainService.saveASRCredentials(for:values:)`）：
```
CredentialField.isSecure 分類欄位
→ secure 欄位 → Keychain（JSON-encoded）
→ plaintext 欄位 → credentials.json
→ cachedCredentials 失效
```

### 7.3 Keychain 存取方式

| 用途 | service | account | 格式 |
|------|---------|---------|------|
| ASR 廠商憑證群組 | `com.type4me.grouped` | `tf_asr_{provider}` | JSON `{key:value}` |
| LLM 廠商憑證群組 | `com.type4me.grouped` | `tf_llm_{provider}` | JSON `{key:value}` |
| LLM 標量鍵值（舊） | `com.type4me.scalar` | 欄位 key | 純字串 |

屬性：`kSecAttrAccessibleWhenUnlocked`（鎖定後不可存取）

### 7.4 遷移歷史

| 版本 | 遷移內容 |
|------|---------|
| v1.7.0 | `tf_appKey/tf_accessKey` flat keys → `tf_asr_volcano` 群組 |
| v1.7.0 | `tf_llmApiKey` → `tf_llm_doubao` 群組 |
| v1.7.0 | `isSecure` 欄位從 JSON → Keychain |
| v1.8.x | `tf_asr_aliyun` 百炼憑證 → `tf_asr_bailian` |
| v1.8.x | MiniMax CN base URL 修正 |
| 任意版本 | UserDefaults：`com.typeflow.app` → 當前 bundle |
| 任意版本 | Application Support：`TypeFlow/` → `Type4Me/` |

來源：`/home/user/type4me/Type4Me/Services/KeychainService.swift`（`migrateIfNeeded()`）

---

## 附錄：UserDefaults 完整鍵表

| 鍵（`tf_` 前綴） | 型別 | 說明 |
|----------------|------|------|
| `tf_selectedASRProvider` | String | 當前 ASR 廠商 rawValue |
| `tf_lastBYOKProvider` | String | 上次使用的 BYOK 廠商 |
| `tf_selectedLLMProvider` | String | 當前 LLM 廠商 rawValue |
| `tf_defaultHotkeyStyle` | String | `"hold"` / `"toggle"` |
| `tf_showDockIcon` | Bool | 是否顯示 Dock 圖示 |
| `tf_language` | String | `"zh"` / `"en"` |
| `tf_startSound` | String | 開始音效樣式 |
| `tf_stopSound` | String | 停止音效樣式 |
| `tf_volumeReduction` | Int | 錄音降音量（-1 = 關閉） |
| `tf_qwen3FinalEnabled` | Bool | 是否啟用 Qwen3 校準 |
| `tf_bypassProxy` | String | `"off"/"all"/"asr"/"llm"` |
| `tf_hasCompletedSetup` | Bool | 是否完成初次設定 |
| `tf_shortTextExemption` | String | 短文本豁免閾值 |
| `tf_stripTrailingPunctuation` | String | `"none"/"period"/"all"` |
| `tf_hotwords_migrated_to_file_v2` | Bool | 熱詞遷移完成標記 |
| `tf_snippets_migrated_to_file_v2` | Bool | 片段遷移完成標記 |
| `tf_migratedFromTypeFlow` | Bool | UserDefaults 遷移完成標記 |
