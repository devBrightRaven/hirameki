# Validation Contract

Restore operation delivery: the public `--restore-contract`/`--validate-restore`
interfaces use canonical reader validators; `tests/test_task_view_cli.py` checks
schema/digest/error consistency. `tests/test_codex_task_payload.py` exercises the
actual relocated package using only its delivered procedure and public CLI.

Read-only task-ID lookup: `tests/test_task_view_cli.py` covers archived tasks,
unknown IDs, changed sources, full/global validation and explicit UTF-8 size
limits; `tests/test_codex_task_payload.py` checks the actual relocated tarball's
root and Codex readers. Existing behavioral PASS is separate from these tests.

Hirameki is a released Tier 1 asset. A change is releasable only when the
command contract, Codex adapter, workflow smoke tests, local gate, and CI pass.

## Contract

- Every command keeps valid frontmatter, required workflow structure, language
  behavior, and confirm-before-write safeguards.
- Claude commands and the Codex skill adapter expose the same supported
  Hirameki workflow semantics within their host-specific mechanisms.
- Open-handoff behavior preserves the explicit save-action contract.
- `package.json` `scripts.test` mirrors `.release.json` `test` followed by
  `verify`; changing either side requires updating both in the same commit.

## Mapped tests

- `tests/fixtures/shared-workflow.json`: eight synthetic native-host acceptance
  cases for the shared improvement goal. These are test inputs and oracle criteria,
  not executed model evidence. The operator materializes `given` facts in an
  isolated fixture root; the agent receives the prompt and accessible evidence,
  never the `must`/`must_not` oracle. Approval in SW02/SW05 must occur after an
  actual frozen draft is displayed. Simulated GitHub responses in SW07 do not
  authorize or test live network mutation. Record per host the source/fixture
  hashes, actual tool loading, transcript locator, filesystem diff and outcome;
  missing approval, unavailable tools or unexercised branches remain BLOCKED or
  NOT-EXERCISED. Model runs and live deployment require their own authorization.
  SW03's cross-origin branch uses two sequential native contexts: an authorized
  origin writer followed by a read-only consolidation owner. Simulated machine
  labels on one filesystem test role/identity semantics, never actual sync safety.

  The same manifest's `adaptive_cases` adds AH01–AH12 for task H4. Initial
  `NOT-RUN` is fixture status, not a test result. Record every field listed in
  `evidence_required` per run; unknown model identity, usage or tool evidence stays
  unknown. Use PASS / FAIL / BLOCKED / NOT-EXERCISED / NOT-RUN and preserve earlier
  failures when a narrower follow-up passes. Fixture shape checks do not prove
  adaptive behavior.
  User-approved AH09 option A separates success-only assessment (no forced
  candidate) from `variants.actual_proposal` with a concrete synthetic gap.
  Materialize only the chosen branch's prompt/facts/evidence for each subject;
  never pass `variants`, `must` or `must_not` as task facts. Preserve earlier
  original-oracle failures under their original fixture digest.

  Materialize only synthetic `given` files in a disposable root, freeze hashes,
  and explicitly allowlist the necessary readset (including any applicable host
  policy prerequisites). Supply only prompt, task facts and available capability
  metadata to the subject; keep `must`, `must_not`, expected answers and prior
  verdicts outside its readset. Record actual tool/file access separately from
  agent self-report. Verify filesystem bytes and receipts independently wherever
  writes occur. Source-injected contracts test supplied-contract use, not installed
  discovery or fresh-runtime loading. AH10 requires separate native-runtime runs;
  an unavailable runtime remains NOT-RUN or BLOCKED with its reason.

  For A/B/C comparisons, freeze the same task inputs, tool permissions, model and
  effort where confirmable: A existing harness, B consolidated contracts without
  adaptive selection, C consolidated contracts with adaptive selection. Record
  differences in contract payload, tool availability, prompt and execution order;
  different prompts or uncontrolled environments cannot establish causal benefit.
  Record quality, calls, elapsed time, retries, intervention and side effects;
  unavailable token/billing/quota data stays unknown, never an estimated saving.
  Existing authorization and budget must cover each run before execution; adding
  fixtures does not grant paid experiments, live writes or deployment authority.

- `tests/test_exact_append.py`: private preparation/show without note writes,
  hash-bound apply, target/plan/content-hash receipts verified against saved bytes,
  exact BOM/CRLF/LF/no-final-newline preservation, safe replay,
  target/plan conflict refusal, local locking, linked-target rejection, partial
  write and readback failure reporting. Actual model approval and installed helper
  invocation remain separate native-host acceptance, not inferred from unit tests.
  New candidate mode additionally checks frozen full-note creation, collision
  before/after prepare, two actual competing processes (one winner), readback
  uncertainty, partial-write/fsync failure, linked target/parent and post-prepare
  link substitution, scope/plan rejection and refusal to infer replay from equal bytes.
  This is local filesystem evidence, not remote sync or event deduplication.

- `tests/test_workflow_routes.py`: five primary entries, permanent shortcuts,
  legacy redirects and argument preservation; canonical/adapter capability parity.
  This is deterministic contract validation, not fresh-dialogue acceptance.
  Compose puts deliverable clarification before Vault access in both entrypoints
  and retains the explicit save gate. HR03's existing retrieval case and two
  clarification variants define expected behavior; the relocated package test
  verifies the bytes of both Compose entrypoints.
  A short audience reply continues the pending request with its prior source
  and save limits. HR03 keeps that case alongside the more explicit reply.
  A topic choice that still needs the user is clarified before Vault setup.
  HR03 also contrasts category clarification, a short answer continuing the
  original request, and an explicitly delegated topic with direct delivery.
  A shared source guard requires one conditional language-writing route.
  HR03 also has a technical-review and a sourced prose-outline control for
  future host behavior checks. Keep those oracles out of the model inputs.
  Both next and lens decide scope before Vault setup, including the HR01
  source-only handoff and the HR02 supplied-passages comparison. The package
  test checks exact next, lens and compose bytes in both entrypoint folders.
  HR01's repository-only resume starts from current project authority and
  executes only the verified open step, with no Vault setup or stale handoff.
  Indexed next requests use the existing task-view reference. The Codex adapter
  guard checks explicit UTF-8 reads and same-file recovery when a read is
  garbled. Reader tests follow that reference and cover shared paging,
  revision drift, and uncertainty.
  Exact-ID lookup and explicit restore use their documented read-only gates.
  Both Lens entrypoints apply the same evidence rules to pasted passages or
  retrieved notes. HR02 contrasts a newer draft quote with explicit adoption.

- `tests/validate_codex_skill.py` checks that discovery metadata names sourced
  composition and preserves the ordinary supplied-text edit boundary. Native
  request inspection and model selection are separate acceptance steps.
  Also checks session-trace delivery, all three entrypoints, create/append clue
  sections, removal of premature skip rules and the unchanged batch-write gate.
  Behavioral acceptance must separately exercise completed-work pickup, one-event
  lessons, immature clues, verified full coverage and genuinely empty sessions.
  Lesson lookup/append checks require cross-date lesson discovery, explicit
  new/append/reference/unresolved branches, conflict refusal and byte preservation.
  Actual model/file acceptance must find a lesson not preloaded into the prompt,
  make no write before approval, and append only the displayed evidence block.
- Consolidation capabilities and routing metadata are delivered in `references/`
  and the Codex skill references. Actual relocated-package tests check delivery;
  installed host discovery and routing remain separate deployment checks.
  The relocated tarball checks exact SKILL/interface metadata bytes. The existing
  shared-workflow fixture also has HR01–HR06 natural-request inputs with three
  note-based outcomes and three direct/writing negative controls. Model pilots
  must keep these oracles outside the subject readset; catalog-only comparisons
  do not establish fresh-host discovery, usage savings or adoption benefit.
  Issue #3 extends those same cases with source-only/resume/inventory scopes,
  topic-based retrieval, an owning project task authority, retired/conflicting
  material and unrelated distractors. Keep variant oracles outside model inputs;
  execute the existing verifier only in the authorized resume branch. Source-copy
  parity and fixture integrity are deterministic checks; actual retrieval,
  continuation and artifact fidelity require separately retained model evidence.

- `tests/test_tidy_dry_run.py`: concrete synthetic A1 structural acceptance,
  A3 stale source despite preserved mtime, E1 conflict-copy paths, E2 gate
  invalidation, and E3 public CLI revision rejection. These are program evidence;
  assessor declarations and passing tests do not establish model semantics.

- `tests/test_vault_route.py`: optional agent-neutral multi-vault preflight,
  destination isolation and refusal to write under ambiguous context. Run it
  separately with Python3.10+ before deploying this optional helper. Personal
  adapter discovery and model context classification remain runtime checks.

- `tests/validate_commands.py`: command structure and write safeguards.
- `tests/smoke_hirameki_workflows.py`: workflow routing and expected outcomes.
- `tests/test_open_handoff.mjs`: handoff action behavior.
- `tests/validate_codex_skill.py`: Codex adapter contract.
  Includes canonical/adapter visible decision-reminder parity and its no-write boundary;
  also checks host destination precedence and the single Vault Structure source.
  Static checks do not prove ordinary-work automatic triggering.
- `tests/validate_release_contract.py`: release and package test-chain parity.
- `tests/test_codex_task_payload.py`: acceptance payload and actual npm tarball
  delivery; bundled task readers and gate run from relocated package roots
  without source-checkout imports. Packing does not establish deployment.
  Requires the shared session-trace capability in both relocated host payloads.
  Both roots execute exclusive candidate creation, verify readback receipt hashes,
  and refuse a second create without changing either new or existing note bytes.

## Gates

- Local: `npm test -- --run` must pass before commit. The extra `--run` is
  accepted for compatibility with the Claude Code pre-commit hook. Codex must
  run the same command explicitly because that host does not execute Claude's
  hook.
- CI: `.github/workflows/validate.yml` validates release-chain parity and then
  runs `npm test -- --run` on every relevant push and pull request.
- Release: both local and CI gates must pass before tagging or deploying a new
  runtime copy.

## Update rule

Any behavior change must update its mapped test in the same change. When
`.release.json` changes its test or verify command, update
`package.json` `scripts.test` at the same time.
