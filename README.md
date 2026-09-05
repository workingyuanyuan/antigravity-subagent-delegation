# antigravity-subagent-delegation

讓 Antigravity 主代理透過 `define_subagent` 與 `invoke_subagent` 委派工作。主代理負責拆解與整合，子代理執行有界任務並回報結果。

## 使用方式

[3.8 Skill](versions/agy-subagents-gemini3.8flash/skills/subagent-delegation-agy/SKILL.md) 包含原生委派所需的工具、tier、任務範圍與工作區指引。

| 工作 | 處理方式 |
| --- | --- |
| 簡單或上下文緊密耦合 | 主代理直接執行 |
| 可獨立調查、實作或驗證 | 原生子代理，預設 Flash |
| 具體要求或能力失敗支持升級 | 選擇 Pro |

子代理完成後，主代理接收通知、審查變更並執行適當驗收。

## 安裝

1. 將 [GEMINI.md](versions/agy-subagents-gemini3.8flash/GEMINI.md) 的內容設為 `~/.gemini/GEMINI.md` 中的委派區塊。
2. 將 [SKILL.md](versions/agy-subagents-gemini3.8flash/skills/subagent-delegation-agy/SKILL.md) 安裝至 `~/.gemini/config/skills/subagent-delegation-agy/SKILL.md`。
3. 開啟目標專案的新對話。

## 設計與驗證

- [路由說明](versions/agy-subagents-gemini3.8flash/docs/routing-policy.md)
- [行為情境](versions/agy-subagents-gemini3.8flash/tests/test_scenarios.md)

## 授權

[MIT License](LICENSE)。
