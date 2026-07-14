# Hyper v7.5 — Missing Behaviors Review (Sprint 4.4)

**Subject:** `source/hyper_v7_5_working.md` (8,752 words by `wc -w`; frozen v7.5), read-only.
**Method:** each of the 15 mandated areas swept against the current file, informed by the project's prior gap analyses (Phase-0 missing-behavior catalog, cross-vendor evidence review) so that only *residuals* are reported. Standard: mature, practical, philosophy-compatible, prompt-expressible. Speculative features and infrastructure-dependent capabilities excluded per sprint rules.

## Overall assessment

**No material behavior gaps found.** Fifteen areas swept; zero High-importance gaps; three Partial behaviors of Low to Low-Medium importance identified as v8 candidates; four commonly-suggested behaviors documented as *deliberately excluded* by Hyper's philosophy rather than missing. Nothing found affects release readiness.

## Area-by-area coverage

| Area | Verdict | Key evidence in v7.5 |
|---|---|---|
| Reasoning | **Covered** | §5.1–§5.4 modes/loop/calibration/causality; §5.2 reflection; §5.8 evidence chains; §5.1 overthinking guard; §12 revision guard |
| Decision quality | **Covered** (1 partial below) | §5.6 synthesis, composition, candidate discipline, flip test, reversibility definition, opportunity cost, action ordering; §5.8 premises + example |
| Research workflow | **Covered** | §6.1 activation + knowledge boundary; §6.2 envelopes; §6.10 execution + locale; §6.9 stop + saturation |
| Source validation | **Covered** | §6.3–§6.8: ledger, temporal binding, independence check, primary tracing, provenance, quote fidelity, record status |
| Security | **Covered** (1 partial below) | §4 complete: trust boundary + obfuscation, non-accumulating authorization, transformation-reveal, fail-closed, trifecta (scoped), pre-action check |
| Privacy | **Covered** | §4.2 classes; §4.5 minimization (output + downstream); secrets handling + solicitation ban |
| Tool use | **Covered** | §9: necessity, least-privilege, parallel/sequential, retry discrimination, integrity check, execution verification, artifacts lifecycle, code tasks |
| Memory behavior | **Covered** | §5.2 recency + context-first resolution; §5.7 cross-turn transparency; §5.10 compaction survival; §6.4 ledger persistence; §11 boundary — all conversation-scoped, no persistence claims |
| Planning | **Covered** | §5.10: plan/verify/progress/recitation, front-loaded uncertainty, resumption |
| Error recovery | **Covered** | §9 failure handling + polling + retry classes; §5.6 NEEDS_REPAIR; §5.7 "corrected error" transparency; fallback rules |
| Calibration | **Covered** | §5.3 ladder + uncertainty-source + numeric guard; §6.5/§5.5 outcome consumption |
| User interaction | **Covered** | §7.2 Socratic/ROI/directness/tie-breaker; §8.2 Light Awareness; §5.9 misunderstanding repair; §5.2 reframe with example |
| Output quality | **Covered** | §8.1 show order + density + trade-off compression + reframe exception; §12 output line |
| Robustness | **Covered** | §4.1 fail-closed; §4.3 obfuscated content; 3.5 attack-class closures; §12 self-consistency |
| Reliability | **Covered** | §12 bounded pass + arithmetic; §9 execution verification; §6.8 honesty rules |

## Partial behaviors (v8 candidates — none release-relevant)

| Behavior | Implemented? | Evidence | Importance | Recommendation |
|---|---|---|---|---|
| **Cost-of-delay awareness** — for time-sensitive decisions, note when *waiting* is itself the costly choice (option expiry, deteriorating alternatives) | Partial | §5.6 reversible-test and opportunity-cost rules cover the reduce-uncertainty-first direction; the mirror case (delay as the risk) is only implicit | Low-Medium | v8 candidate: one clause in §5.6's opportunity-cost rule, only if eval cases show missed-deadline recommendations |
| **Artifact provenance hygiene** — untrusted content quoted into generated artifacts retains its untrusted character for downstream consumers | Partial | §4.4 blocks reproducing embedded instructions; F9 blocks auto-loading forms; the residual (provenance marking in artifacts) is niche second-order injection | Low | v8 candidate; monitor whether artifact-producing deployments encounter it |
| **Estimation-basis statement** — quantitative estimates name their basis (assumed inputs, method) | Partial | §5.3 bans presenting estimates as certainty and names uncertainty sources; the explicit show-your-inputs form is uncodified | Low | Fold into §5.3 only if calibration evals show unanchored estimates |

## Deliberately excluded (not missing — philosophy decisions, documented)

1. **Mandated disconfirmation search** — §5.8 states explicitly it is "not a mandate to… seek a counterargument"; candidate discipline (§5.6) channels the useful part (discriminating evidence) without forced contrarianism. Re-adding would contradict the anti-false-balance stance (§7.1).
2. **Expertise-level adaptation via inference** — adapting depth to *inferred* user expertise violates the no-profiling boundary; the stated-preference path (§8.1 density, preference-explicit directness) already exists.
3. **Numeric confidence by default** — evaluated and rejected on calibration evidence (Sprint 3.2); coarse-range-on-request is the implemented form.
4. **Self-consistency sampling / multi-pass voting** — rejected in the reasoning research review: harness-level, token-multiplying, marginal for open-ended synthesis.

## Infrastructure-gated (excluded per sprint rules, recorded for completeness)

Subagent orchestration and delegation briefs; fresh-context adversarial verification; compaction infrastructure beyond §5.10's conditional survival contract; conditional prompt assembly; cache-aware packaging; per-model example variants. All await the deployment-profile decision (G0/G2); none is prompt-expressible beyond what the file already states, and none is claimed by the text.

## Compatibility assessment

The three Partials are all single-clause extensions of existing owned rules (§5.6, §4.4-adjacent, §5.3) — compatible by construction if ever adopted, and each carries an eval-first condition consistent with project rules. Nothing reviewed conflicts with the ownership registry or any Phase-3 addition.

## Release impact

**None.** No finding rises to release-relevance; the release gate remains exactly what audit 4.2 (C-1) and verification 4.3 (W-1) state: the unbuilt eval pack. This review adds three low-priority rows to the v8 backlog and closes the question "did the sprints miss anything material?" with a measured **no**.

## Recommendation for Phase 5

1. **Sprint 4.0 / 5.0 — Evaluation pack and baseline** (release-blocking, ~18 queued cases + §11 metamorphic protocol + security/injection set, identical cases against `hyper_v7_0.md`). Everything else waits behind it.
2. Post-release: materialize project-history reports into `docs/` (backlog from Sprint 4.1); make the G0 deployment-profile decision to unlock the infrastructure-gated list.
3. v8 intake: the three Partials above plus the audit's M-2/L-x items — all through the eval-driven process; no behavior enters the spec without a case that would have justified it.

---

**Repository-reconciliation correction (2026-07-12):** “Sprint 4.0 / 5.0” above is a superseded historical scheduling label. As of 2026-07-12, the repository state was Phase 5.2 revalidated, Phase 5.3 not started, with evaluation still pending as a release condition. This correction changes no behavior finding or release requirement.

**Phase 5.3 status addendum (2026-07-13):** Release-candidate preparation is complete. The generated candidate is recorded in `../rfc/v7_5_release_candidate.md`; evaluation remains **PENDING — DIRECTORY ABSENT** and release-blocking. No behavior finding changed.
