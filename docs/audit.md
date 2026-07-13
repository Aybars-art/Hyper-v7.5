# Hyper v7.5 — Architecture Audit (Sprint 4.2)

**Subject:** `source/hyper_v7_5_working.md` at 8,752 words (`wc -w`; v7.5 freeze label applied in Phase 5.1), originally audited post Phases 0–3 (14 sprints, ~60 edits).
**Method:** mechanical verification (reference lint, duplication signatures, section balance) + judgment audit across the 18 mandated areas. Read-only; no source changes.
**Baseline for comparison:** `source/hyper_v7_0.md` (9,310 words) and the Phase-0/1 audit findings.

---

## Overall architecture health: GOOD (text-level) — measurement-blocked (release-level)

The v7.5 working file is structurally healthier than v7.0 by every criterion this audit can measure from text: single ownership registry (§3) with zero scattered re-declarations ("sole owner" count: 0, was 3+), single research-activation authority (§6.1; exactly one "research trigger" mention in the whole file, inside its owner — v7.0 had 13), zero dangling references (v7.0 shipped ghost identifiers), zero open verified defects (v7.0-composed had 18 findings), a composition rule where v7.0 had ten uncomposed sibling behaviors, and 6.3% fewer words carrying ~50 more behaviors. What text auditing cannot establish is behavioral non-regression — see Release readiness.

## Critical issues

**C-1 — Release evidence absent. Severity: High. Location: `build/` (empty).**
Not a text defect, but the audit's only High finding: three deliberate behavior-changing mechanisms (decision-support composition §5.6, revision guard §12, saturation stop §6.9) plus two consolidation deltas (escalation-list union §5.1, §12 salience reduction) are unmeasured. The specification's own retention rule (inherited from v7.0's preamble, honored throughout this project) makes controlled comparison a release precondition. ~18 named eval cases are queued across sprint reports. **Action: Sprint 4.0 before any release decision. No text edit can close this.**

## Medium issues

**M-1 — §10 conditional dead mass. Location: §10 (~670 words).** Inactive by its own hard gate in virtually all deployments; its three surviving obligations are owned by §4/§6.8. Impact: ~1,300 always-paid tokens with near-zero runtime yield; the audit-1 finding stands, untouched because every Phase-3 sprint was scoped away from it. Action: move to deployment documentation at the next major version, or make it a build-variant module if conditional assembly (roadmap R-B) lands. Not release-blocking.

**M-2 — §5 density. Location: §5, esp. §5.2.** §5 is now 39% of the file (v7.0: 32%) — Phase 3 concentrated additions in Runtime. The problem-frame paragraph retains its ~3:1 guard-to-content ratio (roadmap P1 example-for-prose compression was never executed; only the example was added). Impact: mid-document attention burden lands exactly on the densest, highest-value rules. Action: none within preserved-architecture constraints; P1/W1 remain the v8 lever, gated on eval coverage. Not release-blocking.

**M-3 — Monolithic loading. Location: whole file.** ~16.9k tokens always-on vs. the compiler-report optimum (~7.5k core + conditional modules). Infrastructure-gated (G0 decision never made); within a single-file constraint the file is near its floor. Action: deployment-profile decision, then R-B/R-D packaging. Not release-blocking.

## Low issues

- **L-1 — §13 vestigial:** two lines retained for numbering stability; carries no rules by design. Harmless; delete at a major renumbering.
- **L-2 — §9 Conditional Citation/Provenance Validator paragraph (~150 tokens):** speculative-infrastructure text, honestly capability-gated but of near-zero yield; removable (standing audit-1 finding R8, never in any sprint's whitelist).
- **L-3 — Decision-material predicate variants:** ~15 sites still phrase "changes conclusion/confidence/risk/action" with slightly differing lists (compiler C-12). Ruled non-identical in consolidation; a defined term remains a v8 option. Token cost ~150.
- **L-4 — §11 eval rubric weight (~400 tokens):** fires only on explicit request; externalizable to the eval pack once it exists.
- **L-5 — Wording ambiguity (new, found this audit):** §5.1's "do not re-open a directly supported Compact answer" could be misread as exempting an L2-in-Compact answer from §12's pre-release verification pass. Intended semantics differ (re-opening is post-release; the pass is pre-release) and §12's L2-or-L3 trigger is mode-independent, but one clarifying clause or an eval case would pin it. Recommend: eval case first, per project rules. **[CLOSED — repaired as Sprint 4.6 finding F-1; repair verified in Sprint 4.7. The eval case remains queued as a regression check.]**
- **L-6 — §11 has no §3 ownership row:** correct in substance (eval is not a runtime decision) but worth an explicit note at the next registry maintenance.
- **L-7 — Intentional general/specific rule layering:** §9 parallelism over §6.10's research instance; §9 minimal-revision over F11's code instance. Documented at introduction; acceptable; watch for a third layer forming.
- **L-8 — §6.1 activation trigger is epistemically circular** ("research when source quality *may change* the conclusion" — often unknowable pre-research). Inherited from v7.0, softened by §6.1's freshness signals and knowledge-boundary rule; accepted limitation, documented here rather than patched.
- **L-9 — Negation density:** 141 negative imperatives (v7.0: 135) — Phase 3's prohibitions offset Phase 2's cuts. Positive-form conversion (roadmap P4) remains unexecuted, form-level, v8 scope.

## Duplicate rule summary

**No material duplicates found.** Three dedicated consolidation passes (Sprints 2.2, 2.3, post-3.3 refactor) removed the v7.0 stock (12 research-trigger disclaimers, ownership re-declarations, §12/§13 restatement bodies, 6 residues); Phase-3 additions were duplicate-checked at introduction and re-verified here — the only layering that remains is the two documented general/specific pairs (L-7). Mechanical signatures corroborate: "sole owner" 0, "research trigger" 1 (in owner), canonical markers uniform.

## Ownership consistency summary

**Consistent.** Every rule traces to exactly one §3-registered owner; Phase-3 placements all landed in owning sections; cross-module touchpoints (§6.2→Security Guard envelope extension, §6.7→§4.3/§4.4 navigation boundary, §5.2→§4 recency limits) are reference-based, never redefining. The single deliberate exception survives review: retained safety-salience restatements (§9 Security-subordination clause, §4.6 private→external bullet), documented at each dedup pass.

## Conflict resolution assessment

**Intact and improved.** §3's priority order and ownership table unchanged from v7.0; the two live conflicts audit-1 found are resolved (reframe-vs-answer-first via §8.1's exception; the ten-behavior pile-up via §5.6 composition with safety-caveat exemptions). Phase-3 cross-rule compositions were verified pairwise at introduction and hold under this re-review: recency⊂§4 limits, non-accumulating authorization vs. scoped bulk requests, revision guard vs. legitimate cross-turn change, fail-closed vs. clean classifications. Residual tensions are all L-5-class wording nuances with eval cases queued, not contradictions.

## Maintainability assessment

**Substantially improved over v7.0, with one structural debt.** Improvements: single-source-of-truth policy enforced in text (§13 defanged — the v6.9.x drift channel is gone); regressions-become-eval-cases discipline documented; reference lint established with zero findings; README layer accurate. Debt: M-2 — §5's density means future decision-layer changes have the highest collision risk; any v8 effort should start there (roadmap G1/W1). The sprint-template process itself proved robust: repeat templates produced diminishing residuals (+33, +21 words) rather than duplicate growth — evidence the architecture now resists accretion.

## Release readiness assessment

**Text: READY. Release: BLOCKED on C-1.**
All 18 audited areas pass at text level or carry only Low/Medium non-blocking findings; the defect register is empty; backward compatibility is preserved by construction in every sprint's discipline — but "by construction" is an argument, not a measurement, and five behavior deltas are deliberate. Classification: **Needs Measurement** — one sprint (4.0: eval pack, ~18 queued cases + §11 metamorphic protocol + security/injection set, run identically against `hyper_v7_0.md` per §11's same-test-cases rule) separates this file from a defensible ship/no-ship decision. Nothing else on this audit's list is release-blocking.

---
*Audit performed read-only against the working file; mechanical checks reproducible via the reference-lint and signature greps recorded in project history.*

---

**Status addendum (Phase 5.1, 2026-07-11):** Sprint 4.6 compiler result — PASS WITH MINOR REPAIRS; repairs F-1/F-2/F-3 applied and verified. Sprint 4.7 Final RFC Review — APPROVED FOR PHASE 5 WITH RELEASE CONDITIONS. C-1 (evaluation baseline) remains open as a release condition. Historical findings above are preserved; statuses are updated in place.

---

**Repository-reconciliation correction (2026-07-12):** Historical audit text records the v7.0 reference as 9,310 words and the size difference as 6.3%. The canonical Phase 5.1 measurement is 9,309 words, making the frozen 8,752-word source approximately 6.0% smaller. Historical “`build/` empty” wording describes the incomplete local lineage; the reconciled tree contains only `build/README.md`, while `build/eval/` remains absent. “Sprint 4.0” is a superseded planning label, not the current phase route. The historical ownership summary's “Every rule traces to exactly one §3-registered owner” wording is overbroad: §3 assigns final owners only to the runtime decisions it lists. Other rules remain authoritative in their owning source sections, and §11's evaluation/storage boundary remains outside that runtime-decision table, as L-6 records. These corrections do not change C-1: evaluation evidence remains the release-blocking condition.
