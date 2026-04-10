# Data Flow — Type4Me

## 代表性 Use Case：語音潤色（Voice Polish）模式

### 完整流程圖

```
使用者按下 Option+2 熱鍵
        │
        ▼
HotkeyManager (CGEventTap)
   onStart callback
        │
        ├── AppState.startRecording()       ← UI: barPhase = .preparing
        └── session.startRecording(mode: .formalWriting)
                    │
                    ▼
        [RecognitionSession Actor - state: idle → starting]
                    │
                    ├── 1. 載入 ASR 憑證 (KeychainService.loadASRConfig)
                    ├── 2. 建立 ASR client (ASRProviderRegistry.createClient)
                    ├── 3. 載入熱詞 (HotwordStorage.loadEffective)
                    ├── 4. 擷取 promptContext (selected text + clipboard, async AX)
                    ├── 5. 建立 AudioChunkBuffer (暫存連線期間的音訊)
                    ├── 6. AudioCaptureEngine.start() ← 立即開始錄音！
                    └── 7. state = .recording, onASREvent(.ready)
                                    │
                                    ▼ [平行進行]
                    ┌───────────────────────────────────┐
                    │ UI 更新 (Main Actor)               │
                    │ .ready → markRecordingReady()      │
                    │ barPhase = .recording              │
                    │ 播放開始提示音 (200ms 延遲)         │
                    │ 降低系統音量                        │
                    └───────────────────────────────────┘
                                    │
                                    ▼
                    8. ASRClient.connect(config, options) ← 非同步連線
                       (音訊已在 AudioChunkBuffer 暫存)
                                    │
                                    ▼
                    9. WebSocket 連線成功 → flush buffered chunks → 切換到 live pipeline
                    
                    ─────────────── 錄音持續中 ────────────────
                    
                    AudioCaptureEngine 每 200ms 產生一個 PCM chunk (6400 bytes, 16kHz mono PCM16-LE)
                                │
                                ▼
                    audioChunkSenderTask (AsyncStream)
                                │
                                ▼
                    ASRClient.sendAudio(chunk)
                    (WebSocket binary frame)
                                │
                                ▼
                    雲端 ASR 伺服器 (e.g. 火山引擎 / Deepgram / ...)
                                │
                                ▼ (串流結果)
                    RecognitionEvent.transcript(RecognitionTranscript)
                                │
                                ▼
                    handleASREvent() → currentTranscript 更新
                                │
                                ▼
                    onASREvent(.transcript) → AppState.setLiveTranscript()
                                │
                                ▼ [UI 更新]
                    FloatingBarView 顯示即時字幕
                    (confirmedSegments + partialText)
                    
                    ─────────────── 使用者再按熱鍵停止 ──────────────
                    
使用者再按 Option+2
        │
        ▼
HotkeyManager.onStop
        ├── AppState.stopRecording()       ← barPhase = .processing
        └── session.stopRecording()
                    │
                    ▼
        [state: recording → finishing]
                    │
                    ├── 1. SystemVolumeManager.restore() ← 恢復音量
                    ├── 2. SoundFeedback.playStop()
                    ├── 3. AudioCaptureEngine.stop()
                    ├── 4. finishAudioChunkPipeline() ← 確保尾部音訊送完
                    ├── 5. ASRClient.endAudio() ← 告知 ASR 結束 (timeout: 3s)
                    ├── 6. drain eventConsumptionTask ← 等最後 ASR 結果 (timeout: 5s)
                    ├── 7. ASRClient.disconnect()
                    │
                    └── 8. 決定 LLM 策略：
                         ├── 推測性 LLM (speculativeLLMTask) 輸入 == 最終 ASR 文字？
                         │   └── 是 → 重用推測結果（可能已完成！）
                         └── 否 → 啟動新的 LLM 請求
                                        │
                                        ▼
                    9. LLMClient.process(text, prompt, config)
                       (DoubaoChatClient / ClaudeChatClient)
                       Prompt 展開: {text} = ASR 文字, {selected} = 選取文字, {clipboard} = 剪貼板
                                        │
                                        ▼
                    10. 片段替換 (SnippetStorage.applyEffective)
                    11. 短文本豁免判斷 (tf_shortTextExemption)
                                        │
                                        ▼
                    12. onASREvent(.finalized(text, injection: .inserted))
                                        │
                                        ▼ [UI + 注入]
                    AppState.finalize() → barPhase = .done
                                        │
                                        ▼
                    13. TextInjectionEngine.inject(text)
                        ├── ClipboardSnapshot.capture() ← 保存剪貼板
                        ├── NSPasteboard.setString(text)
                        ├── CGEvent: Cmd+V keydown/keyup ← 模擬貼上
                        └── restore clipboard (after 150ms)
                                        │
                                        ▼
                    14. HistoryStore.insert(HistoryRecord) ← SQLite 儲存
                    15. barPhase = .hidden (0.5s 後自動隱藏)
```

---

## 各層轉換說明

| 層 | 輸入 | 輸出 | 關鍵檔案 |
|----|------|------|---------|
| 音訊擷取 | 麥克風 PCM | 200ms 16kHz PCM16-LE chunks | `AudioCaptureEngine.swift` |
| 緩衝 | 即時 chunks | AsyncStream<Data> | `AudioChunkBuffer.swift` |
| ASR 傳輸 | PCM binary | WebSocket frames | `VolcASRClient.swift` 等 |
| ASR 結果 | WebSocket JSON | `RecognitionTranscript` | `VolcProtocol.swift` 等 |
| 事件路由 | `RecognitionEvent` | AppState 更新 | `RecognitionSession.swift` |
| LLM 後處理 | ASR 文字 + Prompt | 潤色後文字 | `DoubaoChatClient.swift` |
| 文字注入 | 最終文字 | Cmd+V 貼上 | `TextInjectionEngine.swift` |
| 歷史儲存 | HistoryRecord | SQLite INSERT | `HistoryStore.swift` |

---

## 推測性 LLM（Speculative LLM）

`RecognitionSession.swift:113-116` 定義了推測性 LLM 任務。

在錄音停止之前，當串流 ASR 有一段時間沒有更新（debounce），系統會：
1. 預先把當前 ASR 文字送給 LLM 處理
2. 如果錄音停止後，最終 ASR 文字 == 推測時的輸入 → 直接重用已完成的 LLM 結果
3. 否則 → 取消推測結果，用最終文字重新請求

這減少了「停止錄音到文字出現」的感知延遲。

---

## 快速模式（Quick Mode）的特殊路徑

當 `currentMode.prompt.isEmpty`（即快速模式），跳過 LLM：

```
ASR 結果 → SnippetStorage.applyEffective() → TextInjectionEngine.inject()
```

串流結果在 `.completed` 事件後立即注入，幾乎零延遲。

---

## 批次回退（Batch Fallback）

當串流 ASR 失敗（upload failed 或 drain timeout 且無確認段落），系統：
1. 使用 `audioEngine.getRecordedAudio()` 取得完整音訊
2. 嘗試批次 API（OpenAI Whisper 或同廠商的批次端點）
3. 用批次結果覆蓋串流結果

---

## 音訊格式

- 取樣率：16,000 Hz
- 聲道：1 (mono)
- 格式：PCM 16-bit Little-Endian (Int16)
- 分塊：每塊 200ms = 3,200 samples = 6,400 bytes
- 第一次錄音跳過前 6,400 samples（避免開始音出血）
