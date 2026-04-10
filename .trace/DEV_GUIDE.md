# Type4Me 開發者上手指南

> 最後更新：2026-04-10 | 適用版本：v1.8.1+

---

## 目錄

1. [Prerequisites 與環境建置](#1-prerequisites-與環境建置)
2. [本地開發 Workflow](#2-本地開發-workflow)
3. [兩種 Build 版本](#3-兩種-build-版本)
4. [測試策略與執行方式](#4-測試策略與執行方式)
5. [常見踩坑與 Debugging 技巧](#5-常見踩坑與-debugging-技巧)
6. [Contribution Workflow](#6-contribution-workflow)
7. [新增 ASR Provider 快速步驟](#7-新增-asr-provider-快速步驟)
8. [設定向導流程圖](#8-設定向導流程圖)

---

## 1. Prerequisites 與環境建置

### 系統需求

| 項目 | 最低版本 | 說明 |
|------|---------|------|
| macOS | 14.0 (Sonoma) | MenuBarExtra API 需要 |
| Xcode Command Line Tools | 最新穩定版 | `swift build` 使用 |
| Swift | 5.9+ (tools 6.2) | SPM 建置 |
| Python | 3.12 | Qwen3-ASR server（選用，Apple Silicon only）|
| cmake | 任意現代版 | 編譯 sherpa-onnx.xcframework（選用）|

### Step-by-Step 環境安裝

**Step 1：安裝 Xcode Command Line Tools**

```bash
xcode-select --install
```

**Step 2：Clone 專案**

```bash
git clone https://github.com/joewongjc/type4me.git
cd type4me
```

**Step 3（選用）：設定 Qwen3-ASR Python 環境**

僅 Apple Silicon (M1/M2/M3) 機器需要，Intel Mac 可跳過。

```bash
cd qwen3-asr-server
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cd ..
```

**Step 4（選用）：編譯 sherpa-onnx.xcframework**

用於 CT-Transformer 標點恢復功能，需要 cmake，約需 5 分鐘。

```bash
bash scripts/build-sherpa.sh
```

完成後 `Frameworks/sherpa-onnx.xcframework/Info.plist` 應存在。`Package.swift` 會自動偵測並啟用 `HAS_SHERPA_ONNX` 編譯旗標。

---

## 2. 本地開發 Workflow

### 基本開發循環

```bash
# 確認專案可以正常建置
swift build

# Release 版本（效能測試用）
swift build -c release

# 執行測試
swift test

# 打包並安裝到 /Applications（開發最常用）
bash scripts/deploy.sh
```

`deploy.sh` 會依序：
1. 停止現有的 Type4Me 進程
2. 呼叫 `package-app.sh` 封裝 .app bundle
3. 更新 Keychain partition list（重新簽名後讓 app 存取憑證）
4. 透過 `launchctl asuser ... open` 以 GUI session 啟動 app

> **注意**：請務必用 `launchctl` / `open` 啟動 app，而非直接在 Terminal 執行 binary。GUI session 才能取得麥克風權限，且 `~/.zshrc` 的 export 在 GUI session 下不可見。

### 查看 Debug 日誌

```bash
tail -f ~/Library/Application\ Support/Type4Me/debug.log
```

日誌由 `Type4Me/Services/DebugFileLogger.swift` 寫入，超過 256 KB 自動輪換。v1.7.0+ 起，識別文字原文已脫敏，只記錄字元數。

### 查看模型與憑證位置

| 資源 | 路徑 |
|------|------|
| 模型檔案 | `~/Library/Application Support/Type4Me/models/` |
| 非安全憑證 | `~/Library/Application Support/Type4Me/credentials.json` |
| Debug 日誌 | `~/Library/Application Support/Type4Me/debug.log` |
| Keychain 服務 | `com.type4me.grouped` / `com.type4me.scalar` |

---

## 3. 兩種 Build 版本

```mermaid
flowchart TD
    Start([開始選擇 Build 類型]) --> Q1{需要本地 ASR\n無網路離線使用？}
    Q1 -->|否| Cloud[Cloud-Only Build]
    Q1 -->|是| Q2{Apple Silicon Mac？}
    Q2 -->|否 Intel Mac| SherpaOnly[Local Build\nSherpa-only]
    Q2 -->|是 M1/M2/M3| Q3{需要 Qwen3\n高精度校準？}
    Q3 -->|否| SherpaOnly
    Q3 -->|是| Full[Full Local Build\nSherpa + Qwen3-ASR]

    Cloud --> |swift build -c release| CloudBin[~4MB binary\n雲端 ASR only]
    SherpaOnly --> |bash scripts/build-sherpa.sh\nswift build -c release| SherpaBin[~725MB bundle\n含 SenseVoice 模型]
    Full --> |Qwen3 venv + sherpa build\nswift build -c release| FullBin[~725MB+ bundle\nSenseVoice 串流\n+ Qwen3 校準]
```

### Cloud-Only Build（雲端版）

**特點**：無需任何本地 ASR 框架，binary 約 4MB。

```bash
# 確認沒有 sherpa-onnx.xcframework
ls Frameworks/  # 應為空或不存在

swift build -c release
```

支援的 ASR Provider：volcano、deepgram、assemblyai、elevenlabs、soniox、bailian、baidu、openai  
不支援：sherpa（本地 SenseVoice）、Qwen3-ASR 校準

### Local Build（本地版，含 Sherpa）

**特點**：需先執行 `scripts/build-sherpa.sh`，支援離線本地 ASR。

```bash
bash scripts/build-sherpa.sh        # 一次性，約 5 分鐘
swift build -c release
```

`Package.swift` 透過以下方式自動偵測：

```swift
// Package.swift
let hasSherpaFramework = FileManager.default.fileExists(
    atPath: packageDir + "/Frameworks/sherpa-onnx.xcframework/Info.plist"
)
// 存在時：定義 HAS_SHERPA_ONNX、連結 SherpaOnnxLib
```

所有 sherpa API 呼叫都在 `#if HAS_SHERPA_ONNX` 條件編譯塊中（`Type4Me/Bridge/SherpaOnnxBridge.swift`）。

### Qwen3-ASR 雙引擎（Full Local，Apple Silicon only）

在 Local Build 基礎上，額外啟動 Python WebSocket server：

```bash
# 啟動 Qwen3-ASR server（開發時手動，生產由 SenseVoiceServerManager 管理）
cd qwen3-asr-server
source .venv/bin/activate
python server.py
```

`SenseVoiceServerManager`（`Type4Me/Services/SenseVoiceServerManager.swift`）負責管理 Python server 的生命週期，自動分配動態 port，並在 app 結束時 graceful shutdown。

> ⚠️ **未驗證**：Intel Mac 上 Qwen3-ASR 的 fallback 行為需實機測試。

---

## 4. 測試策略與執行方式

### 執行測試

```bash
# 執行全部測試
swift test

# 執行單一測試檔案（範例）
swift test --filter ASRProviderRegistryTests

# 執行單一測試函數
swift test --filter RecognitionSessionTests/testInitialStateIsIdle
```

### Type4MeTests/ 測試清單

| 測試檔案 | 測試範疇 |
|---------|---------|
| `ASRProviderRegistryTests.swift` | Provider capabilities、mode support 過濾 |
| `RecognitionSessionTests.swift` | 核心 Actor 狀態機（idle/recording 轉換）|
| `AppStateTests.swift` | UI 狀態 @Observable 行為 |
| `KeychainServiceTests.swift` | 憑證讀寫、Keychain 遷移 |
| `HistoryStoreTests.swift` | SQLite 歷史記錄 CRUD |
| `ModeStorageTests.swift` | ProcessingMode 持久化 |
| `PromptContextTests.swift` | `{selected}`/`{clipboard}` 擷取 |
| `DoubaoChatClientTests.swift` | LLM client 請求格式 |
| `AudioCaptureEngineTests.swift` | 音訊擷取基本功能 |
| `DeepgramProtocolTests.swift` | Deepgram WebSocket 協議解析 |
| `AssemblyAIProtocolTests.swift` | AssemblyAI 協議解析 |
| `AssemblyAITranscriptAccumulatorTests.swift` | 字幕段落累積邏輯 |
| `BaiduProtocolTests.swift` | 百度協議解析 |
| `BailianProtocolTests.swift` | 百炼協議解析 |
| `SonioxProtocolTests.swift` | Soniox 協議解析 |
| `SonioxTranscriptAccumulatorTests.swift` | Soniox 字幕累積 |
| `VolcProtocolTests.swift` | 火山引擎協議解析 |
| `DeepgramConnectionGateTests.swift` | Deepgram 連線閘控邏輯 |
| `DeepgramWebSocketDelegateTests.swift` | Deepgram WebSocket delegate |
| `*ASRConfigTests.swift`（各廠商）| Config credential 解析（共 5 個）|
| `ASRCustomizationStorageTests.swift` | 熱詞與自訂設定儲存 |

### 測試撰寫慣例

- 使用 `XCTest` + `@testable import Type4Me`
- `RecognitionSession` 為 `actor`，測試函數需標注 `async`
- Keychain 相關測試在 `tearDown()` 還原 `selectedASRProvider`（見 `RecognitionSessionTests.swift`）
- 不需要 mock framework，Protocol 測試直接驗證 binary parsing

---

## 5. 常見踩坑與 Debugging 技巧

### 麥克風權限

**症狀**：錄音後無音訊輸入，或 `AVCaptureSession` 啟動失敗。

**原因**：app 必須以 GUI session 啟動，Terminal 直接執行 binary 無法取得麥克風授權。

**解法**：
```bash
# 正確方式（透過 GUI session）
launchctl asuser "$(id -u)" /usr/bin/open /Applications/Type4Me.app

# 或使用 deploy.sh
bash scripts/deploy.sh
```

若已授權但仍失敗，檢查：`系統設定 > 隱私與安全性 > 麥克風`

### Accessibility（輔助功能）權限

**症狀**：全域熱鍵無反應，`CGEventTap` 建立失敗。

**原因**：`HotkeyManager` 使用 `CGEventTap`，需要輔助功能權限。App 啟動後會每 2 秒自動重試，最多 5 次。

**解法**：
```
系統設定 > 隱私與安全性 > 輔助使用 > 勾選 Type4Me
```

重新啟動 app 後立即生效，無需重啟系統。

### Keychain 憑證問題

**症狀**：設定頁面顯示 API Key 但實際請求失敗，或重新部署後憑證失效。

**原因**：`codesign` 重新簽名後 CDHash 改變，Keychain partition list 不包含新的 CDHash。

**解法**：`deploy.sh` 已自動處理此問題（呼叫 `security set-generic-password-partition-list`）。若手動部署，執行：

```bash
NEW_CDHASH=$(codesign -dvvv /Applications/Type4Me.app 2>&1 | grep "^CDHash=" | cut -d= -f2)
security set-generic-password-partition-list \
    -s "com.type4me.grouped" -a "tf_asr_volcano" \
    -S "apple-tool:,apple:,cdhash:$NEW_CDHASH" \
    -k "YOUR_KEYCHAIN_PASSWORD" \
    ~/Library/Keychains/login.keychain-db
```

**Keychain 遷移**：v1.7.0 起首次啟動會自動執行 `KeychainService.migrateIfNeeded()`，將 `credentials.json` 中的安全欄位遷移到 Keychain。若遷移卡住，可手動刪除 `credentials.json` 讓 app 重新初始化。

> ⚠️ **注意**：絕對不要透過環境變數傳遞 API Key，GUI app 讀取不到 `~/.zshrc` 的 `export`。

### 本地 ASR 模型下載失敗

**症狀**：下載中斷，進度卡住。

**解法**：`ModelManager` 支援斷點續傳，關閉後重新點擊下載按鈕即可繼續（`NSURLSessionDownloadTaskResumeData`）。

### Qwen3-ASR Python Server 啟動失敗

**症狀**：本地 ASR 切換到 Qwen3 後無回應。

```bash
# 手動啟動 server 查看錯誤輸出
cd qwen3-asr-server && source .venv/bin/activate && python server.py
tail -50 ~/Library/Application\ Support/Type4Me/debug.log
```

> ⚠️ Qwen3-ASR 僅支援 Apple Silicon，Intel Mac 會自動 fallback 到 SenseVoice 或雲端 ASR。

### Build 時 Sherpa 相關編譯錯誤

**症狀**：`error: cannot find type 'OnnxModel'` 等。

**原因**：`sherpa-onnx.xcframework` 不存在但程式碼仍嘗試使用。

**解法**：確認 `Frameworks/sherpa-onnx.xcframework/Info.plist` 存在，或直接移除 Frameworks 目錄使用 cloud-only build：
```bash
rm -rf Frameworks/
swift build
```

---

## 6. Contribution Workflow

### Branch 與 PR 慣例

根據 `CODE_REVIEW_2026-03-30.md` 與 `docs/2026-04-03-community-pr-merge.md` 觀察到的模式：

- **主要開發**在 `main` branch，小修改可直接 push
- **Feature/Bug Fix** 建議開 branch，提 PR 供 review
- PR 描述要說明：「改了什麼」、「為什麼改」、「如何測試」

### Fork 與 Upstream Merge

```bash
# 設定 upstream
git remote add upstream https://github.com/upstream/type4me.git

# 合入 upstream 變更
git fetch upstream
git rebase upstream/main

# 解衝突後 force push（僅限個人 fork main）
git push origin main --force --tags
```

> **注意**：`sherpa-onnx.xcframework`（156MB）不能推到 GitHub 公開 fork（無 LFS），已列入 `.gitignore`。

### Code Review 風格（來自 CODE_REVIEW_2026-03-30.md）

| 面向 | 期望 |
|------|------|
| Swift Concurrency | 使用 `actor`、`@MainActor`、`Sendable`，避免 `nonisolated(unsafe)` |
| 錯誤處理 | 不要 `try? ...` 靜默吞掉錯誤，至少要 `logger.error(...)` |
| 狀態管理 | 單一 source of truth，避免多個 view 各自維護相同狀態 |
| 效能 | 避免 hot path 中重複編譯 `NSRegularExpression` |
| Python | `except Exception: pass` 是反模式，至少 log 例外 |

### Issue 回報慣例

- 附上 `debug.log` 相關片段（已脫敏，可放心分享）
- 說明 macOS 版本、Build 類型（cloud/local）、ASR Provider

---

## 7. 新增 ASR Provider 快速步驟

新增一個 ASR Provider 需要 **3 個檔案**：

### 步驟一：新增 Provider enum case

**`Type4Me/ASR/ASRProvider.swift`**

```swift
enum ASRProvider: String, CaseIterable {
    // 現有...
    case myProvider = "myprovider"   // ← 新增
}
```

### 步驟二：建立 Config 檔案

新增 `Type4Me/ASR/Providers/MyProviderASRConfig.swift`：

```swift
import Foundation

struct MyProviderASRConfig: ASRProviderConfig, Sendable {
    static let provider = ASRProvider.myProvider
    static let displayName = "My Provider"
    static let defaultModel = "default"

    static var credentialFields: [CredentialField] {[
        CredentialField(
            key: "apiKey",
            label: "API Key",
            placeholder: L("粘贴 API Key", "Paste your API Key"),
            isSecure: true,    // API Key 存入 Keychain
            isOptional: false,
            defaultValue: ""
        ),
        CredentialField(
            key: "model",
            label: "Model",
            placeholder: defaultModel,
            isSecure: false,   // 非安全欄位存入 credentials.json
            isOptional: false,
            defaultValue: defaultModel,
            options: ["default", "advanced"].map { FieldOption(value: $0, label: $0) }
        ),
    ]}

    let apiKey: String
    let model: String

    init?(credentials: [String: String]) {
        guard let apiKey = credentials["apiKey"]?.trimmingCharacters(in: .whitespacesAndNewlines),
              !apiKey.isEmpty else { return nil }
        self.apiKey = apiKey
        self.model = credentials["model"] ?? Self.defaultModel
    }

    func toCredentials() -> [String: String] {
        ["apiKey": apiKey, "model": model]
    }
}
```

參考 `Type4Me/ASR/Providers/DeepgramASRConfig.swift`。

### 步驟三：實作 Client 並在 Registry 註冊

新增 `Type4Me/ASR/MyProviderASRClient.swift`，實作 `SpeechRecognizer` protocol。

然後在 **`Type4Me/ASR/ASRProviderRegistry.swift`** 的 `all` 字典中加入：

```swift
// 在 ASRProviderRegistry.all 中
.myProvider: RegistryEntry(
    configType: MyProviderASRConfig.self,
    createClient: { credentials in
        guard let config = MyProviderASRConfig(credentials: credentials) else { return nil }
        return MyProviderASRClient(config: config)
    }
),
```

同時在 `capabilities` 中聲明能力：

```swift
// 在 capabilities 字典中
.myProvider: Capabilities(isAvailable: true, supportsStreaming: true),
```

### 驗證

```bash
swift build
swift test --filter ASRProviderRegistryTests
```

---

## 8. 設定向導流程圖

首次啟動（`tf_hasCompletedSetup == false`）會觸發設定精靈（`Type4Me/UI/Setup/`）。

```mermaid
flowchart TD
    Launch([App 啟動]) --> CheckSetup{tf_hasCompletedSetup\n已完成？}
    CheckSetup -->|是| Main[主選單列介面]
    CheckSetup -->|否| Setup[設定精靈視窗]

    Setup --> Step1[Step 1\n選擇 ASR 類型]
    Step1 --> ASRCloud{雲端 ASR}
    Step1 --> ASRLocal{本地 ASR}

    ASRCloud --> InputCreds[輸入 API Key\nKeychain 儲存]
    ASRLocal --> CheckModel{SenseVoice\n模型已下載？}
    CheckModel -->|否| DownloadModel[下載模型\n~228MB]
    CheckModel -->|是| Step2
    DownloadModel --> Step2

    InputCreds --> Step2[Step 2\n麥克風權限]
    Step2 --> MicGranted{已授權？}
    MicGranted -->|否| OpenPrivacy[開啟系統偏好設定]
    MicGranted -->|是| Step3
    OpenPrivacy --> Step3

    Step3[Step 3\nAccessibility 權限] --> A11yGranted{已授權？}
    A11yGranted -->|否| OpenA11y[開啟輔助使用設定]
    A11yGranted -->|是| Step4
    OpenA11y --> Step4

    Step4[Step 4\n設定全域熱鍵\n預設 Option+Space] --> Step5
    Step5[Step 5\n選擇 LLM 處理模式\n可跳過] --> Complete

    Complete([設定完成\ntf_hasCompletedSetup = true]) --> Main
```

### 關鍵 UserDefaults 旗標

| 旗標 | 說明 |
|------|------|
| `tf_hasCompletedSetup` | 是否完成過設定精靈，控制首次啟動行為 |
| `tf_selectedASRProvider` | 當前 ASR Provider |
| `tf_defaultHotkeyStyle` | `toggle`（再按一次停止）或 `hold`（按住錄音）|

重置設定精靈（開發測試用）：
```bash
defaults delete com.type4me.Type4Me tf_hasCompletedSetup
```

---

## 附錄：已知技術債（勿踩）

- `sensevoice-server/` 目錄（舊版 Python server）⚠️ 已棄用，請勿修改
- `SenseVoiceServerManager.swift:29` 的 `nonisolated(unsafe)` port 存取（data race，見 CODE_REVIEW）
- `SnippetStorage.apply()` 中的 `NSRegularExpression` 每次重新編譯（效能問題）
- `AECTest/` 是獨立的回聲消除實驗，尚未整合到主應用
