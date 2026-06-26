# teacher-kit — 班級工具專案

## 對話開始時請先讀
進度與最近更動都在 Obsidian：`J:\我的雲端硬碟\secondbrain\teacher-kit\工作筆記.md`

## 工作模式
- **加新工具**：對 Claude 說「我想做一個 XXX 工具」→ 建子資料夾
- **結束工作**：對 Claude 說「**收工**」→ 自動 commit + push + 更新 Obsidian 工作筆記
- **接續工作**：對 Claude 說「**開工**」→ 讀工作筆記、報告上次進度

## 工具清單
（之後加新工具時會自動更新）
- （尚無）

## 🔒 安全規則（不可違反）
1. .env 或任何含 API Key 的檔案**絕對不能 commit**
2. 學生資料去識別化（只用座號 + 班級代號）
3. Firebase Config（apiKey 等）可公開，但 Admin 憑證不能
4. 如果不小心 commit 了機密 → 立即告知 Claude 處理
5. 收工前說「收工」讓 Claude 同步三方
