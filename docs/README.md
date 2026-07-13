# docs/ — Project documentation

## Purpose

Audits, sprint reports, RFCs, and evaluation documentation for the Hyper v7.5 specification. Runtime behavior lives exclusively in [source/hyper_v7_5_working.md](../source/hyper_v7_5_working.md); this directory holds everything *about* the specification that must never be loaded into a model's context.

## Current inventory

| Document | Role | Status |
|---|---|---|
| `README.md` (this file) | Documentation taxonomy and workflows | ✓ current |
| `audit.md` | Sprint 4.2 architecture audit; findings preserved with statuses updated in place (L-5 closed by Sprint 4.6 F-1) | ✓ current, statuses maintained |
| `verification.md` | Sprint 4.3 implementation verification; W-2 closed by F-1; Phase 5.1 status addendum | ✓ current, statuses maintained |
| `missing_behaviors.md` | Sprint 4.4 final behavior-gap review (no material gaps; three low-priority v8 candidates) | ✓ current |
| `cross_model_review.md` | Sprint 4.5 cross-model behavior comparison | ⚠ historical snapshot; provenance-limited, source manifest not materialized |
| `compiler_report.md` | Materialized Sprint 4.6 compiler closure record; provenance-limited, source-bound | ✓ current |
| `../rfc/v7_5_freeze_manifest.md` | Phase 5.1 version-freeze acceptance record (hashes, canonical counts, release conditions) | ✓ current |
| `../rfc/v7_5_documentation_freeze.md` | Phase 5.2 documentation-freeze record | ✓ current |
| `../rfc/v7_5_final_rfc_review.md` | Materialized Phase 4.7 acceptance disposition; provenance-limited | ✓ current |
| `../rfc/v7_5_documentation_freeze_revalidation.md` | Final-tree Phase 5.2 revalidation after repository reconciliation | ✓ current |
| `../CHANGELOG.md` | Reconciled milestone summary through Phase 5.2 | ✓ current |
| `../build/README.md` | Build-directory scope; `build/eval/` remains absent | ✓ current |
| Phase 0–3 working records (audits, evidence review, roadmap, patch self-audit, sprint reports 2.1–3.7) | Project history | ⚠ exist as project-history records; **not materialized as files** — cite only from project history, not as on-disk documents |
| Eval pack (`build/eval/`) | Release-blocking evaluation baseline; ~18 named cases queued from sprint records | ✗ **not built — pending release condition** |

## Audit workflow

1. Full-specification adversarial audit (duplication, ownership conflicts, contradictions, capability fiction, dead logic), each finding with severity, location, root cause, and minimal fix.
2. Findings become tracked defects (`V-xx`) and stay open until a sprint closes them with a verifiable edit.
3. Register status: **zero open** (V-04, V-05, V-06, V-08, V-10, V-12, V-14 closed in Phase 3; compiler findings F-1/F-2/F-3 repaired in Sprint 4.6 and verified in Sprint 4.7).

## Sprint (RFC) workflow

1. A sprint template declares scope, strict rules, and focus areas.
2. **Gap check first:** every focus item is audited against the current working file; already-covered items are listed as covered, not re-implemented. Repeat templates yield residual passes only.
3. Patches are minimal, placed in the §3-registered owning section, and duplicate-checked against neighbors.
4. The sprint report records: capabilities added/extended, sections modified, measured word delta, compatibility assessment, and manual-review items (which feed the eval queue).

## Verification workflow

- **Post-sprint:** consistency review — mechanical reference lint (every §-reference resolves), duplication scan, ownership check, contradiction check against adjacent rules.
- **Pre-release (pending release condition, recorded in `../rfc/v7_5_freeze_manifest.md`):** build the eval pack in `build/eval/`, baseline the frozen `hyper_v7_5_working.md` against `hyper_v7_0.md` on identical cases (per §11: "compare versions only on the same test cases"), including the §11 metamorphic decision-premise protocol, the queued regression cases (with the F-1 L2-in-Compact verification-pass case), and the security/injection set. The retention rule makes this comparison a precondition of final release; text review does not substitute.
