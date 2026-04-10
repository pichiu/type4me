# 外部整合 — Type4Me

## ASR 雲端服務整合

### 1. 火山引擎 / 豆包語音（Volcano）

**協議**：WebSocket（自定義二進制協議）  
**檔案**：`Type4Me/ASR/VolcASRClient.swift`, `Type4Me/Protocol/VolcProtocol.swift`, `VolcHeader.swift`  
**端點**：`wss://openspeech.bytedance.com/api/v1/asr`  
**憑證**：appKey, accessKey, resourceId（Keychain）

熱詞特殊支援：有雲端 Boosting Table 時跳過 inline hotwords，改用 `boostingTableID`

失敗處理：
- 串流超時 → `endAudio` timeout 3s
- 無串流結果 → batch fallback

### 2. Deepgram

**協議**：WebSocket  
**檔案**：`DeepgramASRClient.swift`, `DeepgramProtocol.swift`, `DeepgramConnectionGate.swift`  
**端點**：`wss://api.deepgram.com/v1/listen`  
**憑證**：apiKey（Keychain）  
**特殊**：Numerals toggle（數字轉換），`ConnectionGate` 確保並發連線安全

### 3. AssemblyAI

**協議**：WebSocket  
**檔案**：`AssemblyAIASRClient.swift`, `AssemblyAIProtocol.swift`, `AssemblyAIConnectionGate.swift`  
**端點**：`wss://api.assemblyai.com/v2/realtime/ws`  
**憑證**：apiKey（Keychain）

### 4. ElevenLabs Scribe v2

**協議**：WebSocket  
**檔案**：`ElevenLabsASRClient.swift`, `ElevenLabsProtocol.swift`  
**特殊**：音訊以 base64 JSON 發送（API 要求），支援 1000 個熱詞（URL keyterm 參數）  
**憑證**：apiKey（Keychain）

### 5. Soniox

**協議**：WebSocket  
**檔案**：`SonioxASRClient.swift`, `SonioxProtocol.swift`  
**特殊**：endpoint detection delay 10s（適應長停頓），`SonioxAsyncClient` 做批次回退  
**憑證**：apiKey（Keychain）

### 6. 百炼（Bailian / Alibaba Cloud）

**協議**：WebSocket  
**檔案**：`BailianASRClient.swift`, `BailianProtocol.swift`  
**端點**：可配置（支援國際版）  
**憑證**：apiKey, appKey（Keychain）

### 7. 百度（Baidu）

**協議**：WebSocket  
**檔案**：`BaiduASRClient.swift`, `BaiduProtocol.swift`  
**憑證**：appId, apiKey, secretKey（Keychain）

### 8. OpenAI（批次）

**協議**：REST HTTP  
**檔案**：`OpenAIASRClient.swift`  
**端點**：`https://api.openai.com/v1/audio/transcriptions`  
**模型**：whisper-1（可選）  
**憑證**：apiKey（Keychain）  
**特殊**：完整音訊上傳，無串流，timeout 60s

### 9. Apple Speech

**協議**：本地 AVSpeechRecognizer  
**檔案**：`AppleASRClient.swift`, `AppleASRConfig.swift`  
**特殊**：使用 `AVAudioPCMBuffer` 而非 PCM Data，requires .pcmBuffer audioInput kind

---

## LLM 整合

### OpenAI-Compatible 廠商（共用 DoubaoChatClient）

`Type4Me/LLM/DoubaoChatClient.swift`

10 個廠商共用一個 client 實作：
| 廠商 | 端點 |
|------|------|
| doubao | `https://ark.cn-beijing.volces.com/api/v3` |
| minimaxCN | `https://api.minimaxi.com/v1` |
| minimaxIntl | `https://api.minimax.io/v1` |
| bailian | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| kimi | `https://api.moonshot.ai/v1` |
| openrouter | `https://openrouter.ai/api/v1` |
| openai | `https://api.openai.com/v1` |
| gemini | `https://generativelanguage.googleapis.com/v1beta/openai` |
| deepseek | `https://api.deepseek.com` |
| zhipu | `https://open.bigmodel.cn/api/paas/v4` |
| ollama | `http://localhost:11434/v1` |

共同處理：`<think>...</think>` 標籤去除，`no_think` 請求參數

### Anthropic API（ClaudeChatClient）

`Type4Me/LLM/ClaudeChatClient.swift`  
端點：`https://api.anthropic.com/v1`  
Auth header：`x-api-key` + `anthropic-version`

---

## 本地 Python 服務（Qwen3-ASR）

**管理**：`SenseVoiceServerManager` actor  
**通訊**：WebSocket `ws://127.0.0.1:{動態端口}/ws`  
**協議**：同 SenseVoice WebSocket 協議（共用 `SenseVoiceWSClient`）

```
Swift 主進程 ←→ ws://127.0.0.1:{port}/ws ←→ Python FastAPI (qwen3-asr-server/server.py)
                                                    ↓
                                            mlx-qwen3-asr (Metal GPU)
```

**生命週期**：
- 啟動：`applicationDidFinishLaunching` → `SenseVoiceServerManager.shared.start()`
- 終止：`applicationWillTerminate` → `killAllServerProcesses()` 同步殺死（讀 PID 文件）
- 熱詞更新：`syncHotwordsFile()` → 重啟伺服器

**失敗處理**：Python 進程崩潰 → Swift 側 WebSocket 斷線 → RecognitionEvent.error

---

## macOS 系統整合

### Accessibility API（AX）

用途：
1. `HotkeyManager`：CGEventTap 全域熱鍵攔截
2. `TextInjectionEngine`：取得焦點元素資訊（type, bundle）
3. `PromptContext.capture()`：讀取選取文字（detached task + timeout 防死鎖）

### AVFoundation

`AudioCaptureEngine` 使用 `AVCaptureSession`（非 `AVAudioEngine`）。  
原因：`AVCaptureSession` 更穩定，且與 Metal GPU 的資源競爭更少。

### Keychain Services

`KeychainService`：
- `kSecClassGenericPassword`
- Services: `com.type4me.grouped`（ASR 憑證）, `com.type4me.scalar`（LLM 憑證）
- Partition list 更新：deploy.sh 中的 CDHash 綁定

### NSPasteboard

`TextInjectionEngine`：
- 安全類型白名單：`.string`, `.URL`, `.html`, `public.utf8-plain-text` 等
- 跳過二進制類型（圖片/RTF/file promises）防止卡頓

---

## 外部 API 失敗處理策略

| 場景 | 策略 |
|------|------|
| WebSocket 連線失敗 | `connect()` throws → `RecognitionEvent.error` → 顯示錯誤訊息 |
| endAudio 超時（串流）| 3s timeout → 嘗試 drain 現有結果 |
| endAudio 超時（批次）| 60s timeout → error |
| 串流無確認結果 | batch fallback：上傳完整音訊到 OpenAI |
| LLM 請求失敗 | `pendingLLMError` 存儲 → 顯示錯誤，注入原始 ASR 文字 |
| 上傳中斷（-1005）| `uploadFailureFlag.failed = true` → 觸發 batch fallback |
| Python 伺服器未啟動 | WebSocket 連線失敗 → error event |

注意：目前沒有 retry / circuit breaker，每次失敗都直接報錯給使用者。

---

## 版本更新

`UpdateChecker.swift`：
- 讀取 `updates.json`（GitHub 上的版本文件）
- 比較版本號，顯示更新提示
- `AppUpdater.swift`：處理下載和安裝（⚠️ 未深入 trace）

---

## 火山引擎熱詞雲端同步

`VolcHotwordSyncManager.swift` + `VolcBoostingTableManager.swift`：
- 在 app 啟動時檢查本地熱詞版本 vs 雲端版本
- 有差異時自動同步到火山的 Boosting Table API
- `syncIfNeeded()` 是非阻塞的非同步操作
