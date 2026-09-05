# 原生委派設計

操作規則集中於 [SKILL.md](../skills/subagent-delegation-agy/SKILL.md)。`GEMINI.md` 負責觸發載入。

主代理依任務是否可獨立完成，以及平行執行或上下文隔離的收益決定委派。預設使用 Flash，依具體需求或能力失敗選擇 Pro。原生 tier 由平台解析；每次呼叫以當前工具 schema 為準。

每個任務提供目標、必要上下文、檔案範圍與完成條件。自訂 worker 關閉再委派工具。主代理接收完成通知，檢查變更並整合結果；命令或環境問題先修正原因。

工作區依任務需要選擇，確認實際路徑與儲存行為。共享寫入採互斥檔案所有權，Git worktree 需要可用的 Git 基底。

## 驗證依據

2026-09-05 原生委派測試中，唯讀調查的 6 個檔案雜湊符合基準；normalize_label 的 8 個驗收測試與修復流程的 2 個測試均經本地重跑通過。代理執行記錄顯示使用 Flash tier，錯誤命令經 send_message 修正後完成。Git worktree 路徑需要在具備有效 HEAD 的專案驗證。

依 [行為情境](../tests/test_scenarios.md) 檢查安裝後的委派決策與工具操作。
