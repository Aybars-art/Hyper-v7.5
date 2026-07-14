# Hyper v7.5 — Release Candidate Record

- **Date:** 2026-07-13
- **Phase:** 5.3 — Release-candidate preparation
- **Authority:** explicit Phase 5.3 release-process authorization
- **Repository baseline:** `main@14f7bf5ccfad9fa00d24ed45d2386af3c4134269`

## Decision

**RELEASE CANDIDATE PREPARED — EVALUATION PENDING — NOT RELEASED**

The candidate is a mechanically generated, byte-identical copy of the frozen Hyper v7.5 source. It packages the accepted source identity without changing architecture, creating a second source of truth, or claiming behavioral validation.

## Candidate binding

| Field | Value |
|---|---|
| Candidate label | Hyper v7.5 release candidate (repository artifact; no Git tag or numbered RC assigned) |
| Canonical source | `source/hyper_v7_5_working.md` — remains the single source of truth |
| Generated artifact | `build/hyper_v7_5_release_candidate.md` — non-authoritative; do not edit manually |
| Generation method | Exact filesystem copy from the frozen source; no banner, metadata, normalization, or content transformation |
| Word count | 8,752 (`wc -w`) for both source and candidate |
| Byte size | 61,486 bytes for both source and candidate |
| SHA-256 | `FBF814DCE5379BD1EA2B68801A052AD33F1E0C63DF6C16B0AEFE2E66FCA1CD1E` for both source and candidate |
| Git blob SHA | `9b920dceec74de1ade0424c40d614c28942203ea` for both source and candidate |
| Byte-identity check | **PASS** — byte size, SHA-256, and Git blob SHA all match |
| Immutable reference | `source/hyper_v7_0.md` — 9,309 words, 66,504 bytes, SHA-256 `56308213BFF25C22BCB1462E97AA86098C0756CC302A2F7ADFA410B7915B4DC0`, unchanged |

## Phase 5.3 scope

Created:

- `build/hyper_v7_5_release_candidate.md`
- `rfc/v7_5_release_candidate.md`

Updated for current status and discoverability:

- `README.md`
- `docs/README.md`
- `docs/missing_behaviors.md` (dated current-status addendum only)
- `CHANGELOG.md`

Explicitly unchanged:

- `source/hyper_v7_5_working.md`
- `source/hyper_v7_0.md`
- Phase 5.1/5.2 freeze and revalidation records
- `build/README.md`

`build/eval/` was not created. No evaluation case, execution output, score, comparison result, Git tag, GitHub release, deployment artifact, or final ship/no-ship decision was produced in this phase.

## Verification

- Frozen source identity matches `rfc/v7_5_freeze_manifest.md` exactly.
- Candidate/source byte comparison: **PASS**.
- Immutable v7.0 reference identity: **UNCHANGED**.
- Generated candidate contains no added release metadata; metadata is isolated in this record.
- The candidate remains subordinate to the canonical source under `source/README.md`.
- Relative documentation links resolve and the Markdown LF policy remains in force.

## Remaining release gates

Evaluation is **PENDING — DIRECTORY ABSENT** and remains release-blocking. Before any final release decision, the repository must contain inspected evidence for:

1. identical case sets run against the frozen v7.5 candidate/source and `source/hyper_v7_0.md`;
2. actual execution outputs and recorded results;
3. the §11 metamorphic decision-premise protocol;
4. the F-1 L2-in-Compact pre-release verification regression case;
5. the security/injection set; and
6. an explicit ship/no-ship decision grounded in those results.

This Phase 5.3 record does not authorize final release or any later numbered phase.
