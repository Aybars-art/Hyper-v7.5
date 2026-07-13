# source/ — Specification source of truth

## Files

| File | Role | Editable |
|---|---|---|
| `hyper_v7_5_working.md` | **The specification.** Single source of truth for Hyper v7.5 behavior. | **Frozen** (Phase 5.1, 2026-07-11) — edits require an explicit freeze exception and renewed review |
| `hyper_v7_0.md` | Frozen v7.0 reference baseline. Reconstructed verbatim from the audited v7.0 revision after the original file was lost; canonical `wc -w` count: 9,309. Used for regression comparison and restoration of removed text. | **Never** |

## Source-of-truth policy

- Every runtime decision listed in the working file's **§3 ownership table** has exactly **one final owner**. Behavioral rules are authoritative only in the active v7.5 source; §11's evaluation and storage boundary is intentionally outside the runtime-decision table. Sections marked **(canonical)** (§1.1, §4.2, §4.3, §6.1, §6.4) define concepts once; everything else references them.
- **§6.1 is the sole research-activation authority** — no rule elsewhere creates a research trigger.
- **§13 carries no rules** — it states explicitly that all behavior is defined in §1–§12, eliminating the historical drift channel between the spec and its summary.
- There is no second authoritative runtime copy of any v7.5 rule. The v7.0 reference and project documentation may quote or summarize rules for history and provenance, but they do not define current runtime behavior. If a deployment needs a compact variant, it must be **generated** from the working file, never hand-maintained.

## Version workflow

1. Changes arrive as **scoped sprints** (cleanup or capability), each limited to a declared focus.
2. Additions integrate into the **owning section** — no appendix patches, no parallel governance, no new modules.
3. Deletions and merges happen only in dedicated consolidation sprints, with each removal traceable and restorable from `hyper_v7_0.md`.
4. Every sprint ends with a **measured report**: word delta, sections touched, compatibility assessment, and manual-review items.
5. Word count is tracked per sprint; the working file must stay under the v7.0 reference unless an eval-justified exception is recorded.
6. **Freeze status:** the source is version-frozen (Phase 5.1, 2026-07-11; see `../rfc/v7_5_freeze_manifest.md`). Steps 1–5 describe the historical change process; they reactivate only under an explicit freeze exception with renewed review.

## Editing rules

- Never modify `hyper_v7_0.md`.
- Never add a rule that duplicates an existing one — if a concept exists, strengthen it in place.
- Never claim capabilities requiring absent infrastructure; infrastructure-dependent rules must be capability-gated ("when file tools are available…", "if the platform compacts…").
- Never fix a regression by adding a guard clause — regressions become **evaluation cases** (see [docs/README.md](../docs/README.md)); the clause is added only if the eval proves it necessary.
- Cross-references must resolve: run the reference lint (§-refs vs. defined headings) after any structural edit. Historical ghost references (FRESHNESS_GATE, SOURCE_GATE) are the cautionary precedent.
