# Tasks

Publication authorization, 2026-11-07: the user explicitly requested comprehensive
GitHub publication and a persistent goal, followed immediately by implementation.
This supersedes the earlier push delay for this harness batch: existing work
branches, linked issue/PR updates and bounded repo issues are authorized. No
release, new paid experiments, permanent hooks/schedules or other
owner worktree changes are authorized. Subsequently the user explicitly approved
merging dotcodex PR #7 and Hirameki PR #2, then on 2026-11-08 approved this machine's
standard managed deployment and Codex runtime acceptance. These named approvals
do not authorize unrelated merges, other-machine deployment or owner takeover.
The existing goal owns continuation; this
file remains the single integration progress authority.

Published integration links: Hirameki #1 / PR #2, dotcodex PR #7,
Shikigarasu #2, Akegarasu #13. H3 native/shared source implementation is in
progress; publication and goal creation do not complete H1–H6.

## 2027-01-01 階段 Goal｜用正在做的事練習判斷（G4／G5／G7）

在一次自然任務中完成原工作與驗收，同一缺口、同一證據最多提案一次；
收尾只在有價值時給一個能轉用的例子，零強制答題、零額外模型派工。
沿用[當次改善設計](design.md#當次改善與人的微學習)、
[提案停止條件](specs/improvement-exchange/spec.md#requirement-stop-repeated-proposals-while-continuing-the-task)
和[微學習觀察](specs/session-continuity/spec.md#requirement-keep-optional-learning-proportionate-to-useful-work)。

- [x] 本輪規格與隔離反例。OpenSpec 1.14.3 執行 `openspec validate hirameki-workflow-consolidation --strict --no-interactive` 通過。在獨立副本把「同一缺口最多提一次」改成「每份副本都重新提案」仍 exit 0，改用 Case 標題也未報錯。重複加入同名 Requirement 則 exit 1，報 Duplicate requirement。這組對照只驗規格檢查的範圍，供本次對話示範。
- [x] 微學習分級本機來源與隔離交付。dotcodex 基底 `2a0ab04`，個人指引新增 779 bytes。驗證器與 16 個 Raven 契約測試通過。隔離安裝後，以 Codex CLI 0.180.0 的 `debug prompt-input` 離線核對同一題，舊版零段、新版完整一段。只證明指引進入模型輸入。
- [x] Hirameki 基底 `b18aa09` 加本機整合稿，兩個 triage 入口在成功摘要後沿用宿主選擇。兩側入口與 Codex 個人指引的新增契約檢查均先失敗再通過。`npm test -- --run` 通過，21 項指令、8 項 smoke、225 項單元測試通過，未提供 R3 大型合成資料跳過 1 項。實際打包後兩個 triage 檔與來源一致。
- [ ] 在另獲授權的原生對話中逐側驗 SW06 的七個變體。確認靜默、分級、避免重講及主動提問不受限。應有機會但未展現的分支標 NOT-EXERCISED。SW08、AH09 兩分支的提案與回流驗收分開保留，不以新規格重判既有結果。
- [ ] 核准部署後沿用 G7 觀察窗口。對照同類任務的完成品質、每件成功成本、重工與人工介入，另列學習占比、干擾回饋與後續獨立應用。缺樣本不判有效。

## Current checkpoint (2026-11-07)

### 原 Owner 已回傳；consumer 及 Claude AH10 對帳（2026-11-09）

原 goal 已由使用者恢復 active。收到 Claude 原 Owner 的具名回信及三個既有 issue
回連；以固定 PR heads 查核，不再把「Owner 尚無交付」當成目前狀態。Claude 保有
native／Dream 實作，整合仍由 Codex 承接；不操作其工作樹、程序、排程或私人 store。

- H3/H6、G4/5.1：Akegarasu PR #14 source `0e2b1fe` 的兩個原 CLI tests，在私有
  隔離 source copy／暫存 --store、既有 socket/subprocess guard 啟用下由主責及獨立
  reviewer 重現 PASS，146個 source 檔案不變。這只證明原生 component 循環。
  同一 proposal fixture 被既有 brv1 validator 拒絕 unknown/missing fields；只在
  記憶體移除 synthetic 的診斷複本仍拒 invalid layer，未改 fixture 或當成修正版。
  Consumer integration 為 BLOCK；原 Owner 需修 fixture、digest／引用及文件，
  完整 result／experiment 綁定缺口保持 needs-evidence。對應表在原 design 第7節補充。
- H4/AH10：Shikigarasu PR #3 source `26af8a2` 的 Claude supplied-native/shared
  source-decision 結果為 Owner 報告的限定 PASS。主責獨立重算16個 input hashes、
  核對 AH10 object 與現有 fixture 相同，及五項工具動作／prompt／result 一致；
  沒有重跑 Claude。Prompt 收窄為不委派、folder-wide Grep 截斷、effort 未確認，
  source-supplied 與 installed reference 版本不同等限制保留；不勾整體 interoperability。
  Fresh 獨立 artifact review 同意上述分層；另確認 Owner 公開 report／tool-log 有
  個機 inventory／account／usage 匯出範圍問題，交原 Owner 清理，不轉貼數值或改其檔案。
- Writer follow-up：Claude 自述舊 helper 缺 create 而直接寫候選；Codex 所在 payload
  的 prepare --help 已確認有 --create。版本字串不證明同 payload，當時入口／契約
  及 sync-conflict 仍待原 Owner 證據，不跨 origin 改筆記或回補不存在的 writer 收據。
- 發布前重查：兩個 Owner PR 已由外部合併，Shikigarasu #3 merge `ed1e390`、
  Akegarasu #14 merge `7a42b59`，原受測 heads 未變；合併不解除上述 consumer／隱私缺口。
  Shikigarasu #4 亦已合併至 `5ce3481`，承接 Claude shared-contract source mapping；
  Owner 回報其部署及 Windows 測試結果，尚非 Codex 獨立認證。Windows test runner
  曾讀到 terminal exit_status 為空，後兩次通過；保留原失敗。
  本輪未執行 Owner merge／部署，不重開 AH09 或原十次模型 pilot。D1/D2 出處維持
  unknown；真實交換、跨機、fresh runtime 與效果仍另驗。
- H4：Codex 已在自己的隔離 checkout 修正 runner terminal 發布順序，交付
  [Shikigarasu Draft PR #5](https://github.com/devBrightRaven/shikigarasu/pull/5)，
  source `bfb14d2`。同一最終新測試由獨立 reviewer 重現 baseline 兩項／五個預期
  失敗，修正版 runner 12項通過；六項 Python 套件通過，完整 npm gate 因缺 pwsh
  為 exit1／兩步無結果。使用者明示本批可先 commit／push／Draft，PowerShell
  repository-only 交 CI；不改長期 gate，完整 local／Windows 未驗，不 merge／deploy。
  Exact-head CI [42581329518](https://github.com/devBrightRaven/shikigarasu/actions/runs/42581329518)
  已 completed／success（repository-only PowerShell 及六項 Python 套件），不替代完整 local gate。
  最小候選已由既有 writer 保存，ID／方法與限制見原對帳；非 Dream 接收或晉升。

### 本機續辦與外部等待分流（2026-11-08）

使用者選擇「先做本機剩餘工作」；Claude 醒來後由其原 Owner 接續 Claude 部分。
本輪不操作 Claude、不寄交接、不新增模型行為試驗；原 H/G 完整範圍與 checkbox 保留。
goal 工具目前仍為 blocked，不另建 goal，也不以此停止已授權本機工作。

| 原項目 | 本機已交付／本輪續辦 | 未完成部分及下一步 |
|---|---|---|
| H1/H2 | 118 項 source inventory、consumer／暫定處置及 source delta；既有 redirect 與 reference 抽離已實作 | 高影響處置的收益仍 inconclusive；不以少呼叫／名稱重複退役，暫不擴模型試驗 |
| H3/H6 | 共用 selection contract 與部署驗證已交付；本輪補 catalog 型別邊界，避免 AttributeError 中止整批收據 | 新修正僅 source；原生命令轉換仍 unverified，不假設已認證轉換 |
| H4 | 已保留分側 SW/AH 結果與十次 installed pilot；本批不再重跑 AH09 | 原 FAIL／NOT-EXERCISED 不改判；Claude 部分留原 Owner 後續接續 |
| H5 | A/B/C 已有 bounded pilot，未證明 C 較佳 | 保留既有精簡能力及按需選路；沒有成本／效能改善主張，不強制 dynamic path |
| H6/G2/G4/G6 | 本機 candidate create／append／safe replay 有具名收據 | Dream 交換、Tsuku 具名接口、真實跨機同步／整併分別等待適用 Owner 或參與者，不接管 |
| G7 | PR #8/#4 已合併並在既有授權內部署；具名收據見對帳 | 整體 partial／exit3；真實使用觀察窗口及效果仍未齊，合成案例不計真實使用 session |

本輪 catalog 修正：兩個新增 regression methods 的同測試原版因預期 AttributeError
為 red／exit1（10個 error subresults，非匯入／建置失敗），修正版39項相關測試通過。
原 native migration 分類及未知界線不變。獨立審查／交付版本另記於對帳，不將本輪
source 修正稱為已安裝、模型使用或效果改善。Fresh 獨立 reviewer 已在隔離副本重現
相同 red／39 green，另驗 operation-report，source 審查 PASS；新修正未部署。

### 後續部署／原生驗收（2026-11-08）

- 使用者最新裁定：「claude端暫時不驗」。本輪不執行 Claude native／adapter 行為驗收，
  狀態為使用者指定延後／NOT-RUN，不列作本輪 Codex 交付阻擋。原 Owner 邊界與歷史
  缺口保留，不用 Codex PASS 替代 Claude，也不據此勾選整體 interoperability 完成。
- H3/G7：兩 PR 已合併。dotcodex deployment checkout 已到 main
  `6ca37b15f66380f514b879b777b582ad1a29d06a`，installer／routing readiness 通過；
  Hirameki 刷新來源為 main `154328127ace0df2e29bde1ee5172509948f3606`。
  首次 managed updater exit 1：原生 command migration 產物被 extra-file gate 判失敗。
  本機分類修正經同測試 red/green、24項相關測試與獨立審查；只降為 unverified，
  不認證轉換，尚未合併／部署。原首次 FAIL 保留，整體交付仍有 partial 停點。
- H2/H4：fresh native skills/list 發現五個指定入口；HR02 自然選 Hirameki→lens 並讀取
  installed references，限定行為 PASS。HR01-resume 與 HR03 task outcome PASS，但直接
  執行、未讀 next／compose，該入口 NOT-EXERCISED；HR06 direct 負向對照 PASS。
  保留初次入口猜錯、自行修復、既有 hook clamp／Chrome 名稱不一致啟動錯誤；
  合成資料前後不變。不是三入口普遍觸發、Claude、跨機或成本／效果 PASS。
- H6/G1：本次交付分類線索以既有 installed writer 最小保存，exclusive create／exact
  readback 通過；candidate `yatagarasu-af6b3e1d-39e4-489f-82d9-853b1dcc449a`。
  只公開ID／結果，非 Dream ingestion、跨機整併、永久改善批准或效果。
- 使用者後續恢復原 goal 為 active；先前 blocked 及當時工具不能恢復的狀態留在歷史。
  H1：同一 baseline 增加 immutable source delta 對帳，118 entry identity 未增減，
  116 entry bytes 未變、兩個 privacy entry 改變；不自動更新歷史 disposition 或宣稱退役。
  H2/H4：新 HR01 inventory fresh installed invocation 實際讀 next／tasks 並使用兩頁
  reader／revision pins，parent observer/readback 與 fixture controls 一致；保留三類／partial。
  H6/G1：SW01 installed 首輪因 parent staging 配置在 Vault 內而 BLOCKED，沒有保存；
  更正為 Vault 外後的新 invocation 完成同一合成事件 create／exact readback。
  拼錯 required key 的同根自修仍保留，capture outcome 不等於完整 routing compliance。
  AH11 同 plan lost-response 重放使用 installed writer，already_applied／0 bytes，
  整個合成 case 不變；不是實際 native session 中斷或 durable-runtime 驗收。
  AH09 installed actual-proposal 原生答案因領域 owner／明示人類 gate 缺漏而 FAIL；
  主 Agent 依獨立審查修正答覆後的 artifact PASS，不回填原 native 結果、不改 skill。
  Compose 明示入口實讀 installed reference／writing-zh-tw 並交付成品，限定 PASS；
  先前自然 HR03 的 NOT-EXERCISED 維持。本次安裝後 pilot 到十次 invocation，
  停止擴大模型試驗，成本／使用效果仍無改善主張。
  原 H1–H6／G1–G7 完整 checkbox 不變，不另建 goal／進度正本；細節與限制見對帳。

以下為2026-11-07歷史 checkpoint，後續狀態以上述具名證據為準。

- H1/H2:118 canonical entries have scoped provisional dispositions;37 external
  declarations,7 declared marketplaces and19selectors remain separately inventoried.
  Private installed inventory, enabled/version state and per-entry parity
  fingerprints withheld. Mekiki is located in existing Hirameki command/reference.
  Existing-proxy initialize timed out before skills/list; discovery NOT-EXERCISED,
  daemon status unknown. No skill retirement or all-skill model benefit is established.
  Component lifecycle matrix links bounded preview/read-hash methods and Tsuku
  c2ac1e3/source opt-in interface; private managed-file/resolver evidence withheld.
  None implies deployment or active runtime loading.
  User-entry pilot HR01–HR06 compares supplied catalogs/notes: B/C same routes
  and core content; no measured gain. C next-index evidence incomplete; A later
  native provenance unavailable. Keep task-first README/UI short_description,
  restore original routing description/default_prompt; no forced invocation.
- H3:shared outcome/frozen-policy alignment has independent source reviews.
  Existing discovery checker now has opt-in source/root/entry-byte binding;
  source1b81184 Windows/Ubuntu CI passed (Windows273script/138repo tests,1repo
  skip). Actual app-server/model loading, whole payload and effects remain open.
  Subsequent response-wait deadline fix has same-test original red for both RPC
  phases/current16tests green and independent review PASS; it does not bound
  startup/stdin/filesystem/cleanup or prove actual app-server behavior.
  Conditional selection reference now explicitly identifies contract v1 and
  supported-usage/cost evidence; source review/guards/payload parity pass only.
  Subsequent Linux network-isolated empty-profile native discovery passed for
  one source-bound common entry (real app-server,0 model/thread requests), with
  exact-driver independent replay. Real-profile/reference use/behavior stay open.
  The same bounded isolation now validates all118 canonical metadata entries,
  native12/shared106, with complete2,135-file tracked fixture, zero loader errors
  and exact independent replay. Functions/dependencies/model use stay unverified.
- H4:AH05 original two-module branch now has corrected same-test red12/current8
  green, independent native review and parent24CLI controls; user intervention0,
  operator correction1. AH10 Codex supplied-native/shared source-decision branch
  passed; Claude remains NOT-RUN, so global interoperability stays incomplete.
  New AH03 trial now directly observes2 native workers with disjoint readsets,
  running overlap and completed source-grounded integration;7 fixture files stay
  unchanged. The older missing-alpha/initial topology limits remain historical.
  Original AH09 current-source trial FAIL under its old candidate-expression
  oracle is preserved. User approved A: success-only deferral without forced
  candidate, plus a concrete-gap proposal branch. Recorded success-only output
  is reassessed (not rerun); new proposal branch returns needs-evidence compact
  candidate with human gate/no implementation. Final review remains explicit in
  reconciliation; earlier owner-rationale correction stays separate.
- Historical failures remain in reconciliation/forward-tests:SW03 first FAIL,
  AH03 topology/dispatch limits,AH08 missing-prerequisite/frontmatter first result,
  AH09 historical unsupported-owner FAIL (rationale later withdrawn after contract
  review; complete original response still unverified),2150f99 Windows CI FAIL,intermediate P2 BLOCKs and
  AH05 initial test overconstraint. Earlier launcher writes with unknown prebytes
  remain documented; later passes do not erase any of these.
- H5/H6:A/B/C historical engineering pilot remains quality/cost INCONCLUSIVE;
  minimal candidate receipts link known corrections,without rule promotion,
  Dream ingestion,sync,release or deployment claims. H1–H6 full scopes remain open.

This file remains the sole progress authority. Exact source/fixture digests,
methods,side effects,raw outcome qualifications and retained failures are in
[workflow-reconciliation.md](workflow-reconciliation.md) and its linked existing
dotcodex audit artifacts. Earlier repetitive preface snapshots are preserved in
[the prior task revision](https://github.com/devBrightRaven/hirameki/blob/84417b8225a24ce3f77f62827755a603dabd4f2a/openspec/changes/hirameki-workflow-consolidation/tasks.md);
no task definitions/checkboxes or unique failure evidence were removed.

## 2026-11-07 Harness consolidation extension

User directive extends this change to shared harness rationalization and adaptive
execution. This section is the progress authority for the extension; existing
G1–G7 and their historical evidence remain unchanged. Local source implementation
and validation are authorized; publication, deployment, paid experiments and
other owners' worktrees retain their existing boundaries.

- [ ] H1 (1.2, 6.1): Reconcile existing dotcodex instruction-audit inventory,
  dispositions and tests with current source; locate native Shikigarasu, pstack,
  Blueprint/EGM/mekiki and owner interfaces. Record implemented/tested/published/
  deployed/loaded/behavior/effect independently; inaccessible evidence is unknown.
- [ ] H2 (2.1, 3.3, 6.4): Rationalize entries using existing audit artifacts;
  preserve consumers, explicit entrypoints, rollback and governance. High-impact
  dispositions require controlled absent/original/consolidated behavioral evidence;
  inadequate samples remain inconclusive, not retirement authorization.
  Recorded next/lens/compose direction ([issue #3](https://github.com/devBrightRaven/hirameki/issues/3)):
  one umbrella, conditional natural-request
  selection and preserved explicit commands; scope-aware next resumption,
  question-driven evidence retrieval and source-based finished artifacts. Extend
  existing HR01–HR06 with retrieval/state/negative controls. Issue #3 workflow
  bodies now have shared/Codex source changes, fixture variants and a passing
  source suite. Two seven-case source-supplied pilots produced usable results
  in both current/proposed arms; comparative benefit remains inconclusive.
  A subsequent HR01 inventory trial exercised the exact source payload and
  native reader calls across two pinned pages; retained tool events, independent
  replay and before/after hashes support this bounded source PASS. Subsequent
  named installed results are recorded in the current checkpoint above; Claude
  acceptance is user-deferred this round and effect remains unverified.
  Evidence and limitations are in workflow-reconciliation.md;
  this uses existing H1/H2/H3 work, not a second progress ledger.
  Public-source privacy cleanup removes machine inventory/parity fingerprints,
  private routing/target state and thread usage details while retaining synthetic
  evidence, failures and source-only results. H2 remains open; cleanup is not deployment.
- [ ] H3 (2.1, 5.1): Extend existing canonical shared contracts with applicability,
  prerequisites, execution options, dependencies, verification, side effects,
  authorization, stop conditions and runtime adapter status. Reconcile adaptive
  selection with existing queue delegation and two-review closure semantics before
  changing those semantics; do not create another orchestrator or registry by default.
  Public evidence now withholds private installed/configuration evidence; broader
  privacy-contract work and independent review remain separately tracked by the
  integration owner within H3. This documentation cleanup does not close H3.
  User-requested goal continuation completed a read-only delivery preflight and
  corrected the existing dotcodex verifier's stale-extra-file acceptance, with
  isolated red/green and independent review. That historical preflight changed no
  runtime/cache; later deployment authorization, active goal and remaining merge
  boundary are recorded in the current checkpoint above.
- [ ] H4 (6.2, 6.6): Add AH01–AH12 alongside existing SW01–SW08 fixtures; retain
  source/fixture hashes, prompt, actual tools, confirmable model/effort, selected
  path, child count, side effects, evidence and limitations. Separate runtime
  results and preserve historical failures. New experiment budget is not implied.
- [ ] H5 (6.4): Pilot existing/consolidated/adaptive paths on comparable inputs
  within authorized resources; compare verified quality, observable cost, latency,
  rework and human intervention. Missing usage stays unknown; retain consolidated
  path if adaptive orchestration does not justify its cost.
- [ ] H6 (4.3, 5.2, 6.5): Link reusable failures through existing authorized
  candidate writer and proposal/experiment identities; verify delivered owner
  interfaces, local revisions and remaining deployment/loading/outcome gaps.
  No parallel experience store, automatic promotion, intake or delivery authority.

Historical first bounded source batch (subsequent checkpoint above supersedes status):
H1 census, H3 conditional shared selection and H4
fixture definitions have local artifacts; none closes the corresponding workstream.
Current evidence, upstream compatibility gap and test-induced launcher side effect
are in workflow-reconciliation.md §2026-11-07. AH behavior/performance remains
NOT-RUN; explicit-folder candidate capture has a checked receipt; do not infer
installed discovery, deployment or effect.

歷史授權快照（push 延後已由頁首 2026-11-07 裁定取代，部署仍未授權）：
使用者允許本任務後續經驗證的本地 commit，push／部署延後；
PR 發布更新隨 push 另行處理，不將本地提交視為遠端交付或已載入。

2026-11-06 使用者解除候選保存阻礙：明示限定目的地，候選使用 `pain-point/`、
不使用 journal；實際 Vault 與本機目錄狀態 withheld。「可以，自動記錄，改善另批」。限定最小候選，決策／規則修改／
發布／部署權限不擴張。八個隔離 fresh-dialogue 驗收已獲准，使用合成資料與
原生 agent 能力，不呼叫付費外部 API 或寫真實 Vault。G1/G7 尚待實際驗收。

2026-11-06 使用者以完整 goal 授權接續共用流程的本機實作與驗證；不新增發布、
部署、模型費用、hook 或排程授權。沿用本清單，Tsuku 獨立 session 持有其產品與
工作樹，Claude native／dream 由原 owner 接續。以下新增細項不取代既有驗收：

- [ ] G1 最小保存閉環（2.3、4.1、4.3、4.4）：使用既有 writer 與選定 Vault，
  合成情境驗證最小摘要、同事件引用／新證據追加、衝突拒絕及保存後讀回收據。
  自動捕捉已獲限定授權並補 source 契約；新建／追加已有合成證據，部署／實際載入仍須驗證。
  新建候選已補既有 helper 的 create 模式；完整 suite 通過後，補查失敗分支使
  writer tests 增至 23 個並通過；發布準備時完整 suite 再驗通過，保留既有一個 skip。
  create/append 競爭缺陷已由獨立 reviewer 隔離 red/green。SW02 source-injected
  原生新建保存與 parent 收據讀回限定通過。未發布、未部署；installed discovery
  及跨平台／跨機仍另驗，不以此勾選整項。
  dotcodex a21c15c 已補明示授權下的單次痛點／線索捕捉入口；SW01 source 注入
  分支完成當前工作並透過 writer 保存，parent 收據核對通過。未證明 installed 觸發。
- [ ] G2 批次與跨機（4.1、4.4、6.3）：五條去重後未呈現候選或自然收尾一次呈現；
  明列 writer owner，真實跨機／sync 與單機合成驗證分開，不把同步當成互斥鎖。
  使用者採用「每機新增，單一主責整併」；共用／Codex 契約與三個跨機情境已補，
  本批暫沿用目前 session 整合主責。尚未部署或驗證真實跨機同步，整項保持未完成。
  SW03 跨 origin 分支已用兩個 source-injected context 限定驗證：只新增自身來源、
  原紀錄 bytes 不變、同事件副本只計一次、新事件獨立保留、同步缺漏標 partial。
  整併狀態持久化未授權／未執行；這是單機模擬角色，不替代真實跨機驗收。
- [ ] G3 行動提案與離線（4.2、5.1）：先查既有 GitHub issue／PR，以 Vault ID
  連結成熟提案；定義離線保留、查重續辦及有界重試，常設排程仍待裁定。
- [ ] G4 夢境與成效（1.3、2.4、5.1、5.2）：取得 Claude ACK／接口證據，對齊
  envelope，區分 accepted／applied／deployed／verified；定義觀察窗口、失敗判準
  與撤回提案，決策辨識仍遵守 Promotion gate。
- [x] G5 微學習規格：在原 design 與 session-continuity spec 定義片段呈現時機、
  學習地圖、回顧與不干擾驗收；只要求規格，不以文字完成宣稱已啟用。
  2026-11-06 規格與六個相關情境已補，OpenSpec strict 通過；已隨 cb61c33 發布、未啟用，
  模型遵循與學習成效未驗。部署後觀察條件已定義，G7 仍未完成。
- [ ] G6 跨專案 preflight 接口：與 Tsuku owner 對帳共用入口、agent adapter
  及 CLI 責任；涵蓋既有單接續、跨 repo、無 GitHub、存取失敗及 owner 衝突。
- [ ] G7 交付與觀察（6.2、6.5、6.6）：首批最多十個合成情境；記版本、方法、
  結果與限制，完成可審閱 diff 後再取得所需發布／部署批准。實際載入、模型遵循、
  真實保存及跨機行為各自驗收，未驗項不勾選。
  2026-11-06 首批來源 cb61c33／adce328 已發布至兩個既有 Draft PR，後續本地提交
  尚未 push；SW03 強化 readset prompt 重驗
  限定 PASS，首輪 FAIL 保留。方法／hash／限制見證據對照；整體 G7 未完成。

2026-11-04 整體接續：見 [workflow-reconciliation.md](workflow-reconciliation.md) 的八項
source／部署／行為證據對照與未確認項；使用者本輪選定 Vault 候選、GitHub 行動提案。
本批由 Yatagarasu Codex 先做共用技能，再交 Claude native／dream 範圍；現有 task
checkbox 不代表全部未實作，也不因本輪對帳改成全數完成。無新增發布／部署授權。

2026-10-01 使用者授權接續 tidy source 工作；真實任務歸檔、runtime/排程部署及發布外部行動仍需各自授權。未勾不等於基礎設施失敗，all_done 不可由規格齊全推得。每階段先完成其受影響契約與驗收，再進下一階段。

## 1. Review and baseline

- [ ] 1.1 核對已納入的 Claude 1519/1527 審查與後續異議；交付逐項採納/未採納及使用者裁決，驗證退役、保留捷徑及權限同時反映於全部 artifacts。
- [ ] 1.2 盤點 21 commands、decision skill、Codex references、hooks、排程及文件 consumer；交付每個來源的承接與現有啟用證據，未知不報不存在。
- [ ] 1.3 定位 dream-RSI canonical 與接口；比對 improvement-exchange 並記相容/差異，不執行未授權服務。
- [ ] 1.4 tidy 歷史 read-only baseline：從頭到尾讀歷史紀錄，逐條抽取 corrections/lessons、辨衝突及去重；交付完整覆蓋、候選數量/型態與來源分類，再依數據定最小存法，原筆記 hash 不變，盤點期間不寫任何檔案。

- [ ] 1.5 確認 Hygiene 實際 consumer、source/installed 規則及執行權限；對歷史任務建立 identity/完成條件/證據/未結依賴分類，不能以結構掃描數字宣稱逐項審查完成。

## 2. Shared routing and continuity

- [ ] 2.1 建立共用契約與五入口路由，適配 Claude/Codex；以明確/自然語言正反例驗證 actual reference loading 與按需讀取，補相應使用說明。
- [ ] 2.2 next 承接有效待辦/卡點；用完成、撤回、取代、mtime-only fixture 驗證不重撈失效待辦，不以次數推拖延。
- [ ] 2.3 triage 選擇性產物、保留直接捷徑與 decision lifecycle；驗證 plan 無新停點、mid-session wrap、zero artifact、existing spec、forming/decided 與 save scopes，更新文件。
- [ ] 2.4 decision-trace 決策脈絡的提出條件與雙側驗收；用共用隔離 fixture（既有 active node、mailbox 範例、spec）測未 triage 的定案、agent 合意、異議撤回、新證據推翻、已保存理由及 typo。各情境兩次、同側同模型/effort 有無契約對照；驗證 Promotion gate、一句提示不中斷不追問、未授權不寫入、不改舊 node，分別報行為/實際載入/增益，記 source/fixture hashes、完整輸入輸出與工具紀錄、個人層及模型可確認限制。額度未授權不執行，不新增 hook、不宣稱少量測試代表普遍可靠。

## 3. Exploration and creation

- [ ] 3.1 lens 問題導向探索與共用 card flow；驗證無支持關聯不虛構、窄題不跑全套、已有卡不重建、兩獨立事件提示升卡而同事件副本不觸發、不保存時 vault 不變，更新文件。
- [ ] 3.2 compose 按用途接 writing entries；以技術教學/散文/short edit/unsupported anecdote/brand-negative cases 驗證，不硬套 KILL 或外部 council，更新文件。
- [ ] 3.3 critique 承接各 runtime 既有 explicit independent review 管道；驗證 unavailable reviewer、actual model identity 與分歧保留，不報固定平均共識，不另建一套。

## 4. Review records and recovery

- [ ] 4.1 定最小 review record 序列化及 identity/revision；用重複事件、跨 agent、conflict file fixture 驗證與舊 notes 不變，記 schema。
- [ ] 4.2 tidy review 和 triage 增量審查共用契約；驗證 unchanged rejected/deferred 不重提、rule digest/contract version 變更可重審、成熟候選合併呈現。
- [ ] 4.3 授權分類、accepted/applied/verified 結果；驗證 save all 不改規則，精確 diff 核准只改所選 scope。
- [ ] 4.4 實作有界 retry/partial save/source conflict recovery；故障注入驗證第二項失敗後第一項不重複、變更 target 不被覆蓋，補恢復說明。

- [ ] 4.5 完成歷史盤點後定最小任務索引及可逆歸檔格式；固定 gate 驗證完成、部分完成、待部署、矛盾、重開、同 note 混合、source 變更、重跑、部分失敗及恢復；未取得常設範圍授權不得操作真實 vault。
- [ ] 4.6 接既有 Hygiene consumer 並驗證 source/installed/排程結果，不新增排程；去重摘要及 contract version 失效測試，驗收後另取得排程部署授權。
- [ ] 4.7 依 task-index-contract.md 實作三入口共同有效視圖；測核准申請即時生效、重送冪等、後續歸檔、receipt/index 分批到達與未確認另列。
- [ ] 4.8 常設授權位置交使用者裁定；測缺失／撤銷／版本與 scope 不符唯讀，首次部署先 readonly dry-run，不把 metadata 授權當 task 寫入授權。
- [ ] 4.9 Hygiene 後續寫入與三個 reader 共用 scripts/TASK_GATE_VERSION，缺失／空值／多行即停止該項，不內嵌另一份 gate 常數；本輪不修改 live 排程。

## 5. Improvement exchange

- [ ] 5.1 交付 proposal/result envelopes 與可獨立 fixture consumer；驗證無 dream-RSI 時正常、有 result 時接回 tested revision、假說不自動套用。
- [ ] 5.2 在取得 consumer 執行授權後做實際 dream-RSI 交換；來源、成本與實驗結果可查，未測則保留 live integration 未完成。

## 6. Migration and integration

- [ ] 6.1 安裝退役入口轉向期、保留直接捷徑與清 consumer 依賴；檢查 Stop 提示/手動捷徑仍可用、隱藏 metadata 實測、無平行正文，備份/回退清單可恢復。
- [ ] 6.2 跑 repo 必要檢查及兩 runtime 隔離 fresh dialogs；證據附 source digest、fixture hash、prompt、tool loading、method、model/effort 可確認部分及限制，不把 regex 當完整行為。
- [ ] 6.3 跨機確認共享候選去重及 ownership；真實併發與真實 sync 未測不得替代為普通雙程序 PASS。
- [ ] 6.4 用同任務 baseline 比對 read/call/time/可取得 token，保持品質標準；缺 usage 時只報可觀察成本，不估節省百分比。
- [ ] 6.5 得到 commit/push/release/deploy 授權後逐側交付；驗證 Git/source/generated/installed/fresh runtime，列所有未驗證行為；archive 僅在批准的驗收範圍完成後處理。
- [ ] 6.6 完成 design 第10節 tidy/triage/decision-trace 雙側矩陣；先驗證隔離讀寫，再按另行批准的額度跑 fresh dialogs，保留 BLOCKED/NOT-EXERCISED，不以另一側或靜態結果補成 PASS；實際保存、取代、失敗恢復不可只用提醒題替代。
- [ ] 6.7 task_view.py／task_view_cli.py 在 next/tasks/triage 實際接入及兩側驗收完成後，才加入 package files；此前 source/tests 留 repo，但不隨套件發布。提交前 npm test 必須包含兩份 task-view 測試，release test chain 同步，不以獨立指令取代 gate。
- [ ] 6.8 發布檢查涵蓋實際 marketplace/plugin payload：npm files 不是唯一控制點。repo scripts 一旦 commit 並發布可能隨 plugin 出貨，故未完成雙側驗收前不 commit/push/release 此批接入；不以「npm 未打包」宣稱 plugin 不會出貨。Codex plugin 根目錄目前為 codex/，shared scripts 不在該 payload，必須另驗證 source root 解析／實際交付，不能猜 cache 或沿用 Claude 變數。
