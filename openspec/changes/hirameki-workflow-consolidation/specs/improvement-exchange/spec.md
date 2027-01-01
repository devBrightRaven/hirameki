## Purpose

提供可單獨使用、也可交接 dream-RSI 的改善資料與結果契約，讓假說和試驗能接回原始問題並決定維持、修正或撤回，而不把提案自動變成有效規則。

## ADDED Requirements

### Requirement: Per-machine collection has one consolidation owner
使用者選定此模式時，各 origin writer SHALL 在同一候選資料夾以明示 machine ID／唯一 candidate ID 新增自己的紀錄，只在 ownership 可確認時追加自己的筆記；MUST NOT 跨機改寫其他 origin 的來源。Candidate ID 與事件 identity 分開，離線副本可並存。單一指定 owner SHALL 在已授權整併筆記中只維護 ID／連結、去重理由、衝突、覆蓋限制、saved／presented 狀態及建議行動，不複製來源正文；只有該 owner 統一發出批次改善提醒。不新增 store、鎖服務、背景喚醒或自動選主，owner handoff 必須明示。

#### Scenario: Same event collected offline on two machines
- **WHEN** 兩台離線各保存同來源同事件的候選，後續同步可見
- **THEN** 保留兩份來源不覆寫，整併 owner 將其連結為同一事件、只計一次；整併紀錄不冒稱原始候選已刪除或取得兩個獨立證據。

#### Scenario: New counterexample belongs to another origin
- **WHEN** 另一機台發現可追溯反例，原 note 不屬於自己
- **THEN** 不追加原 note；在自己的已授權範圍保存新證據並引用原 ID，由 owner 整理衝突，不改寫原結論。

#### Scenario: Consolidation owner or synchronization is unavailable
- **WHEN** 無已確認主責，或部分來源尚未同步／不可讀
- **THEN** 已授權 origin 收集可繼續，整併狀態標 pending／partial；不自動接管、不宣稱完整去重或重複發出改善批次。

### Requirement: Stop repeated proposals while continuing the task
Auto Improve SHALL 按可核對的缺口和證據查重。同一缺口在證據未變時，最多提出一個含來源、主責、最小修正及驗證方法的建議。已有待審提案時沿用原身分。MUST NOT 因提案本身再產生提案或啟動下一輪反思。停止提案不影響原任務的修正、必要驗收或風險通報。

#### Scenario: One event appears in several reports
- **WHEN** 同一執行的失敗、轉寄副本及摘要都指向同一缺口，已有待審提案
- **THEN** 只算一次觀察，不另提、不重寫、不重派。原任務尚未通過的驗收仍要處理。

#### Scenario: A new result changes the diagnosis
- **WHEN** 取得新證據、修正後驗收仍失敗，或使用者明示要求重看
- **THEN** 只重看受影響的缺口，保留先前失敗，指出新增證據與是否需要修訂原提案。單純重看不算新證據，其他獨立缺口各自處理。

#### Scenario: A task ends without a new proposal
- **WHEN** 正常成功或只有值得解說的工作例子，未發現可重用缺口
- **THEN** 允許零提案。依授權由明烏處理跨任務經驗及結果，無回寫權或接口不可用時仍可交付任務，不宣稱已回流，不自動採納規則。

### Requirement: Improvement proposal envelope
交換 SHALL 包含 identity/revision、來源、scope、problem、hypothesis、alternatives、unknowns、acceptance、cost boundary、owner 與 review status；沒有 consumer 時 Hirameki 必須仍能獨立整理與提案。

#### Scenario: Dream service absent
- **WHEN** dream-RSI 未安裝或未接通
- **THEN** Hirameki 仍交付有來源候選，不阻塞 triage/tidy，不聲稱已交付實驗。

### Requirement: Check the boundary of unattended evidence
採認無人值守流程的結果前，整合者 SHALL 區分執行許可、隔離證據與本輪產物。
原主責須能把執行版本、身分與允許的讀寫、工具及連線範圍對到同一環境的驗證結果。
若宿主略過內建批准或沙箱，SHALL 要求可核對的外層限制與越界拒絕證據。
工作目錄、提示詞、備份與成功退出碼 MUST NOT 單獨用作隔離證明。
本契約不授予重跑、改權限、啟停服務或部署權。

#### Scenario: A successful report lacks isolation evidence
- **WHEN** 週報顯示完成，原主責只能提供工作目錄和文字限制，沒有該版本可核對的執行邊界
- **THEN** 可以描述已收到的產物。無人值守放行保持 BLOCKED，指明缺少哪項證據，不據此重跑或擴大取用。獨立的已授權工作可繼續。

#### Scenario: A controlled check contains a denied operation
- **WHEN** 原主責在獲准的隔離副本驗證允許的合成輸入可處理，並測試觸及範圍外的合成目標
- **THEN** 只有預期拒絕、目標前後一致且操作紀錄可對應同一環境時，才採認該項限制。未測的邊界仍未知。發生越界副作用判 FAIL，停止相依使用並保留反例。

### Requirement: Account for missing inputs and reviewers
流程回報 SHALL 從本次預期範圍核對到實際納入、完成、失敗、待決及未知，另列預期與實際參與的獨立評審。
缺少分母時不得宣稱完整。比較時僅使用有對應證據的範圍，保留可用的部分結果。

#### Scenario: The queue is empty after an input was held
- **WHEN** 已入列項目全數完成，另一項輸入在準備階段需要人決定而未入列
- **THEN** 分別回報已完成部分和未入列原因，整體覆蓋為部分。不得自動補答、把未入列解讀為沒有新材料，或重送已完成項。

#### Scenario: Only one review returns
- **WHEN** 工作原定兩位評審，只有一份可核對的判斷，整合器仍有產物
- **THEN** 只採認一份意見，轉述與副本不增加人數。需雙方獨立審查才能放行的項目保持未通過。參與者不明時不推定人數。

### Requirement: Distinguish a lesson citation from changed behavior
比較跨任務效果時 SHALL 連結原觀察、適用條件、後續任務、實際採用或拒用、可核對的動作及結果。
引用只證明可見，未搜尋到引用也不能證明未用。明烏的取用與結果、改善提案的實驗裁定沿用各自原契約，不改其欄位或把兩者互填。

#### Scenario: A cited lesson was explicitly rejected
- **WHEN** 報告引用舊教訓，但執行紀錄顯示適用條件已改變，當次明確拒用，改用另一方法通過驗收
- **THEN** 分列曾取用、未採用與實際方法的結果。不得把成功歸給舊教訓，也不依單一例外自動撤銷原規則。若只有引用而無行動證據，採用狀態未知。

#### Scenario: A recalled lesson adds work without changing the result
- **WHEN** 兩組都先查同一來源並得出相同結果，有取用的一組另花了一次查詢
- **THEN** 依證據報取用與額外成本，未觀察到這次行動的差異。沒有可比結果時效益仍未知，不因自報採用宣稱改善。

#### Scenario: A correction changes verification but not the conclusion
- **WHEN** 人指出兩份收據來自同一執行，後續任務可查到系統新增來源核對並排除副本，結論仍然相同
- **THEN** 可報查核方式改變，分列是否避免誤判及所耗成本。若另有版本變動或同時使用其他建議，保留替代解釋，不歸功於未採用的教訓。

### Requirement: Experiment result links to tested revision
結果 SHALL 記 experiment identity、proposal/source revision、method、baseline/control、outcome、evidence 與 limitations；接受、套用與驗證有效須分開。

#### Scenario: Static check only
- **WHEN** 改技能後只有結構檢查通過
- **THEN** 可標 source checked，不能標自動路由有效或品質提升。

#### Scenario: Improvement fails in use
- **WHEN** 後續測試顯示採用修改沒有改善或造成回歸
- **THEN** 結果連回原提案並提維持/修正/撤回，原始假說與失敗證據保留。

### Requirement: Exploratory hypotheses remain hypotheses
dream-RSI SHALL 能提出新聯想，但來源缺口與反例須保留；任何假說 MUST NOT 自我授權修改技能或規則。

#### Scenario: Novel untested connection
- **WHEN** dream-RSI 提出尚無直接支持的改善方向
- **THEN** 標為待測假說，提出 observable experiment，不直接晉升規則。

### Requirement: Explicit adapter mapping preserves experiment context
與 `br-improvement/v1` 交換時 SHALL 保留該 closed schema 原樣；Hirameki 的 hypothesis、alternatives、unknowns、cost boundary 與實驗結果 MUST 留在被引用的原提案／結果，不擠入未知欄位或丟棄。Adapter SHALL 明列 identity、revision、來源 digest 及對應位置；缺失必要來源時回 needs-evidence，不自造值。部署結果的 verified MUST NOT 被解讀為改善效果已驗證。

#### Scenario: Accepted source change has only deployment evidence
- **WHEN** br-improvement/v1 結果是 accepted、implemented 且 deployment verified，但沒有 baseline/control、outcome 與效果證據
- **THEN** 可報具名目標部署完成，改善成效保持未驗；不得自動關閉原實驗。

#### Scenario: Candidate has unresolved assumptions
- **WHEN** Hirameki 候選仍有 unknowns 或沒有可追溯的證據 artifact
- **THEN** 保留原候選，不偽造 evidence hash 或 accepted 結果；可先整理草稿，交付成熟度與批准分開。

### Requirement: Offline proposals resume through verified remote state
離線或 GitHub 存取失敗時 SHALL 保留已授權保存的 Vault 候選，標為尚未查遠端或發布未確認，不阻塞主工作、不寫另一份候選正本。恢復後 SHALL 先查既有 issue／PR 與穩定候選 ID，再依當批發布授權追加或建立。逾時／丟失回應 MUST 視為可能已寫入；讀回查明前不得重送。無權存取不等於不存在。

#### Scenario: Create response was lost
- **WHEN** GitHub 建立或追加呼叫逾時，無法確認遠端結果
- **THEN** 保留 publication-unknown，先以原候選 ID 與目標 repo 查遠端；找到符合內容則引用，找不到但查詢不完整則仍 unknown，不盲目重送。

#### Scenario: Network remains unavailable
- **WHEN** 主動工作節點嘗試查詢失敗
- **THEN** 本節點停止遠端重試，保留候選與具體失敗；下次自然接續或使用者要求才重查，不自行建立輪詢、hook 或常設排程。

### Requirement: Cross-repository preflight preserves ownership
開始、接續或重新設計改善工作流前 SHALL 查相關 repo 的既有 issue／PR 內容、討論、scope、owner、裁定與未決事項，必要時查 closed／merged 記錄；同需求沿用原單與原 spec。跨 repo SHALL 各自核對並連結，不因追蹤而建空 PR。沒有 GitHub 機制標不適用，存取失敗標 unknown；owner 衝突只停止有衝突的修改，不接管其他 agent。

#### Scenario: Existing proposal spans repositories
- **WHEN** 共用能力已有產品 issue，consumer repo 只有薄 adapter 變更
- **THEN** 產品需求留原 issue；consumer 只有確有變更且發布獲授權時才建或更新相連交付單，不複製 tasks。

#### Scenario: Owner or remote state is unavailable
- **WHEN** 無法讀既有單或無法確認正在修改同一檔案的 owner
- **THEN** 記錄 unknown／ownership conflict，繼續獨立查核，不以搜尋失敗推定沒有既有設計。
