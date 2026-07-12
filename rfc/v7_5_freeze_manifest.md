# Hyper v7.5 — Version Freeze Manifest

| Field | Value |
|---|---|
| Frozen version | HYPER RESEARCH SYNTHESIZER v7.5 |
| Frozen source path | `source/hyper_v7_5_working.md` (filename retained; no repository convention requires renaming at freeze) |
| Immutable reference path | `source/hyper_v7_0.md` (HYPER RESEARCH SYNTHESIZER v7.0) |
| Freeze date | 2026-07-11 |
| Canonical word-count method | `wc -w <file>` (GNU coreutils via Git Bash), run on the reconciled, freeze-labeled file |
| Canonical word count | **8,752** (frozen source) · 9,309 (immutable reference, same method) |
| SHA-256 (frozen source) | `FBF814DCE5379BD1EA2B68801A052AD33F1E0C63DF6C16B0AEFE2E66FCA1CD1E` |
| SHA-256 (immutable reference) | `56308213BFF25C22BCB1462E97AA86098C0756CC302A2F7ADFA410B7915B4DC0` |
| Sprint 4.6 compiler disposition | PASS WITH MINOR REPAIRS |
| Accepted repairs | F-1 (§5.1 released-answer re-open guard vs. §12 pre-release pass), F-2 (§5.6 composition counting of the downstream-consequence line), F-3 (§5.2 heading → REASONING LOOP) — all verified present at the Phase 5.1 entry gate |
| Sprint 4.7 RFC disposition | APPROVED FOR PHASE 5 WITH RELEASE CONDITIONS |
| Outstanding source defects | 0 |
| Evaluation status | **PENDING — DIRECTORY ABSENT** (`build/eval/` does not exist; `build/` is empty; no cases, execution evidence, results, or release-decision evidence exist) |
| Remaining release conditions | (1) Evaluation execution and evidence: controlled baseline of the frozen source against `source/hyper_v7_0.md` on identical cases, including the §11 metamorphic decision-premise protocol, the queued regression cases from sprint records, and the F-1 closure case (verification pass runs on an L2-in-Compact answer), with a recorded ship/no-ship conclusion. (2) Phase 5.2 documentation freeze (includes the known-stale `docs/README.md` inventory, out of Phase 5.1 scope). |
| Files changed during Phase 5.1 | `source/hyper_v7_5_working.md` (title label only), `README.md`, `docs/audit.md`, `docs/verification.md`, `docs/missing_behaviors.md`, `rfc/v7_5_freeze_manifest.md` (created) |
| Files explicitly not changed | `source/hyper_v7_0.md` (immutable — verified unchanged, 66,504 bytes, hash above), `docs/cross_model_review.md` (no stale field), `docs/README.md` (stale inventory predates the accepted repairs; deferred to Phase 5.2), `source/README.md` (no stale field) |
| Repository reconciliation status | MATCHES ACCEPTED RFC SOURCE — all three accepted repairs verified present at the entry gate before any edit; no unreviewed divergence found |
| Commit hash | Not available — the repository is not under version control (verified: no git repository); no commit, push, branch, or merge occurred in this task |

**Freeze approval is not final-release approval.** Final release requires satisfaction of the recorded release conditions, foremost the pending evaluation. From this freeze forward, any architecture edit to the frozen source requires an explicit freeze exception and renewed review.

## Repository-reconciliation note — 2026-07-12

The evaluation row above records the Phase 5.1 local-workspace state. After reconciliation with GitHub `main@90153c163ca37f430c1774b6d55b1f78ce8f4411`, `build/` contains the preserved `build/README.md`; `build/eval/` remains absent. The evaluation classification is therefore unchanged: **PENDING — DIRECTORY ABSENT**. The final assembled documentation tree is covered by `v7_5_documentation_freeze_revalidation.md`; neither source hash changed.
