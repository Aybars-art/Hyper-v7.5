# Hyper v7.5 — Documentation Freeze Record

| Field | Value |
|---|---|
| Documentation-freeze date | 2026-07-11 |
| Frozen architecture source | `source/hyper_v7_5_working.md` ("HYPER RESEARCH SYNTHESIZER v7.5") |
| Immutable reference | `source/hyper_v7_0.md` ("HYPER RESEARCH SYNTHESIZER v7.0") |
| Source-freeze verification | **SOURCE FREEZE INTACT** — both SHA-256 hashes recomputed this task and matched `rfc/v7_5_freeze_manifest.md` exactly; frozen title present, no "(working)" label, F-1/F-2/F-3 present, §5.2 heading "REASONING LOOP", no stale "SINGLE-PASS" text |
| Canonical word-count method | `wc -w` (unchanged from Phase 5.1) |
| Canonical word counts | 8,752 (frozen source) · 9,309 (reference) — carried from Phase 5.1; validity re-established by hash match (identical bytes ⇒ identical count) |
| SHA-256 (frozen source, recalculated this task) | `FBF814DCE5379BD1EA2B68801A052AD33F1E0C63DF6C16B0AEFE2E66FCA1CD1E` — matches manifest |
| SHA-256 (immutable reference, recalculated this task) | `56308213BFF25C22BCB1462E97AA86098C0756CC302A2F7ADFA410B7915B4DC0` — matches manifest |
| Documents inspected | All 10 Markdown files in the repository: `README.md`, `source/README.md`, `source/hyper_v7_5_working.md`, `source/hyper_v7_0.md`, `docs/README.md`, `docs/audit.md`, `docs/verification.md`, `docs/missing_behaviors.md`, `docs/cross_model_review.md`, `rfc/v7_5_freeze_manifest.md` |
| Documents changed | `README.md` (Phase-5 row: 5.2 complete, 5.3 next; repository tree: documentation-freeze record added), `source/README.md` (editable status → Frozen with freeze-exception rule; workflow marked historical with freeze note), `docs/README.md` (inventory completed to list every on-disk document with roles — the item deferred from Phase 5.1; defect-register line extended with F-1/F-2/F-3; evaluation workflow re-labeled from stale sprint naming to the recorded release condition) |
| Documents created | `rfc/v7_5_documentation_freeze.md` (this record) |
| Documents left unchanged after review | `docs/audit.md` and `docs/verification.md` (synchronized in Phase 5.1; historical bodies correctly distinguished from current status by dated addenda and in-place closure markers — no further stale claim found), `docs/missing_behaviors.md` (count synchronized in 5.1; findings accurate), `docs/cross_model_review.md` (no stale field: no count, no version label, no evaluation-completion claim), `rfc/v7_5_freeze_manifest.md` (Phase 5.1 acceptance record — preserved as written) |
| Historical documents preserved | Historical analysis bodies of `docs/audit.md` (Sprint 4.2) and `docs/verification.md` (Sprint 4.3) preserved verbatim with statuses updated in place, per the preserve-history rule; `rfc/v7_5_freeze_manifest.md` preserved as the Phase 5.1 state record; Phase 0–3 records remain project-history (not on disk) and are cited as such in `docs/README.md` |
| Broken references repaired | None required — scripted local-link check over all 10 files (regex extraction of relative Markdown targets + existence test, run this task) found **zero broken local references** |
| Unresolved documentation issues | None known. One recorded limitation: Phase 0–3 working records exist only in project history, not as repository files; `docs/README.md` states this explicitly so no document falsely claims their presence |
| Evaluation status | **PENDING — DIRECTORY ABSENT** (`build/eval/` does not exist; `build/` contains 0 items; no cases, no execution evidence, no results, no release-decision evidence) |
| Remaining release conditions | (1) Evaluation execution and evidence: baseline the frozen source against `source/hyper_v7_0.md` on identical cases — §11 metamorphic decision-premise protocol, queued regression cases including the F-1 L2-in-Compact verification-pass case, and the security/injection set — with a recorded ship/no-ship conclusion. (2) Phase 5.3 release-candidate preparation per project process |
| Git status | The repository is not under version control; no commit hash exists and no Git operation occurred in this task |

**Documentation freeze is not final-release approval.** Final release remains gated on the recorded release conditions, foremost the pending evaluation.

**Freeze rule:** from this record forward, edits to project documentation require an explicit freeze exception or release-process authorization (Phase 5.3+); edits to the architecture source additionally require renewed review per `rfc/v7_5_freeze_manifest.md`.

## Repository-reconciliation note — 2026-07-12

This historical record covered the 10 Markdown files present in the local Phase 5.2 lineage. The assembled repository later restored GitHub-baseline documentation and materialized provenance-limited Sprint 4.6/4.7 records. The complete final tree, corrected current-state statements, link check, and unchanged source identities are recorded in `v7_5_documentation_freeze_revalidation.md`, which is the controlling current-tree revalidation record.
