## Purpose

使入口退役與共用契約遷移有完整相容證據，兩個 runtime 各自能驗證來源、安裝與行為，並避免靜態成功、規格完成或單一題目被誤報為整體完成。

## ADDED Requirements

### Requirement: Explicit retirement and consumer migration
遷移 SHALL 列出全部 21 個現有 command、decision skill、Codex references、hooks、排程與文件 consumer 的承接/移除結果，退役入口一個發布版本轉向後才移除；wrap/journal/handoff 是保留的直接捷徑，不列入到期移除；現有 decisions/notes 不搬移或刪除。

#### Scenario: Old journal review call
- **WHEN** 使用者呼叫保留捷徑的 journal review
- **THEN** 路由到 tidy review 的同一能力契約，不執行平行舊正文，捷徑不因轉向期結束而失效。

#### Scenario: Stop reminder after migration
- **WHEN** Stop hook 或其他已知 consumer 顯示收尾提示
- **THEN** 提示指向可使用且契約一致的入口；證據附實際啟用狀態及提示，不只比對文字。

### Requirement: Evidence levels are separate
完成報告 SHALL 分 source/static、isolated behavior、fresh runtime routing、installed parity、cross-machine、real-use acceptance；任何缺口逐列呈現。

#### Scenario: Both runtimes not tested
- **WHEN** Claude 行為通過但 Codex 只有靜態檢查
- **THEN** 只宣稱 Claude 指定情境通過，不稱兩側完成。

### Requirement: Acceptance covers useful omission and failure
驗收 SHALL 覆蓋零產物、已有 spec、正反例路由、重跑去重、拒絕/延後、新證據重開、partial write、cross-agent ownership、用途差異與未驗證 evidence。

#### Scenario: Correct answer without routing
- **WHEN** 模型答對但測試要求的 specialized context 未讀取
- **THEN** 答案品質可另評，routing 不得標 PASS。

### Requirement: Release and cost claims require evidence
實作完成 SHALL 附相關測試與 diff，release/install/archive 依獨立授權；成本結論須同任務 baseline 與實際 usage，不因較少入口自稱 token 節省。

#### Scenario: Specification completed
- **WHEN** proposal/design/specs/tasks 已齊且 strict 通過
- **THEN** 只報規格結構完成，未執行的 tasks 仍未勾，不啟動 apply/archive。

### Requirement: Compare outcomes without shifting the burden
評估協作收益 SHALL 沿用原驗收與 G7 窗口，按可比任務、版本及執行環境分組。原任務品質、失敗與重工、耗時、可取得的成本和維護負擔分列。
人工介入 SHALL 分開看催收、代轉、重複解釋與善後，以及本人選方向、創作、試用、審查及否決。混合或無法辨識的介入保持未知。
保留不同意見及負面結果，MUST NOT 以總分抵銷錯誤放行、越界或無法退出。

#### Scenario: A faster process needs more supervision
- **WHEN** 同類工作較快完成，但使用者需要多次催收、補脈絡或修正錯誤投遞
- **THEN** 分列節省的時間與增加的負擔。失敗與重試納入同口徑總成本，分母只計通過原驗收的獨立任務。無成功樣本或缺用量時不報每件節省。

#### Scenario: More participation protects the intended result
- **WHEN** 人主動試玩並否決原方向，下一版保留自主選擇，交付時間因此增加
- **THEN** 說明時間差、判斷改變和實際試用結果。不得把這次參與自動算成浪費，也不能因省去必要批准而報效率改善。

### Requirement: Require evidence in both directions for joint growth
共同成長的個案主張 SHALL 能從同一條可追溯的工作脈絡回答三件事。人的反例或經驗如何改變系統後續做法，協作後人如何在另一個判斷機會運用或修正判準，以及雙方一起多辦到什麼、付出什麼代價。
各項可各自成立或未知。MUST NOT 拼接無關事件、把合成角色當真人，或從單一個案宣稱長期因果。
只使用原授權範圍內的最小證據，無保存權時只在當次回覆說明。不得新增個人能力檔案、逐輪打分、跨專案追蹤或背景觀測。

#### Scenario: A paired result supports a bounded claim
- **WHEN** 人提出可重現的反例，下一版因此改變做法，後來人自行辨認新情境的例外，實際驗收也顯示原先失敗的工作現在可完成
- **THEN** 可描述這件工作中的雙向改變、仍可拒絕的選項與代價。說明先後、證據限制和其他可能原因，維持或擴大採用另由人決定。

#### Scenario: An impressive comparison cannot distinguish the options
- **WHEN** 既有方法與新增工具在同一組指定題都滿分，只知道讀檔次數不同，缺乏新問題、實際改判或減少總負擔的證據
- **THEN** 報本組表現相同、額外價值未定。不把答對視為主動發現或人的成長，不擴大試驗或要求使用者補評。
