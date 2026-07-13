# Hyper v7.5

Behavior specification for **Hyper Research Synthesizer** — a source-validated synthesis, reasoning, research, decision, and clarity assistant. This repository contains the specification source, its frozen v7.0 reference, and the project's documentation.

## Current status

- **Specification: VERSION FROZEN (Phase 5.1, 2026-07-11).** Accepted by the Sprint 4.7 Final RFC Review (APPROVED FOR PHASE 5 WITH RELEASE CONDITIONS). Architecture edits now require an explicit freeze exception and renewed review.
- **Size:** 8,752 words (`wc -w`) — 6.0% smaller than the v7.0 reference (9,309 words, same method), despite ~50 behavior additions.
- **Open source defects:** 0 (V-04/V-05/V-06/V-08/V-10/V-12/V-14 closed in Phase 3; compiler findings F-1/F-2/F-3 repaired in Sprint 4.6, verified in Sprint 4.7).
- **Release status: NOT final.** Evaluation (controlled baseline against v7.0 on identical cases) is **pending** and remains a release condition per the retention rule; no release decision may be made from text review alone.
- **Repository reconciliation:** documentation revalidated on 2026-07-12 against the final assembled tree; the architecture source and immutable v7.0 reference were unchanged.

## Repository structure

```
hyper v7.5/
├── .gitattributes                 ← pins Markdown files to LF for stable freeze hashes
├── README.md                      ← this file
├── source/
│   ├── hyper_v7_0.md              ← frozen v7.0 reference (read-only)
│   ├── hyper_v7_5_working.md      ← THE specification (single source of truth)
│   └── README.md                  ← source-of-truth policy and editing rules
├── docs/
│   ├── README.md                  ← documentation taxonomy and workflows
│   ├── audit.md                   ← Sprint 4.2 architecture audit (statuses maintained in place)
│   ├── verification.md            ← Sprint 4.3 implementation verification (statuses maintained in place)
│   ├── missing_behaviors.md       ← Sprint 4.4 behavior-gap review
│   ├── cross_model_review.md      ← Sprint 4.5 cross-model review
│   └── compiler_report.md         ← materialized Sprint 4.6 compiler closure record
├── rfc/
│   ├── v7_5_freeze_manifest.md    ← Phase 5.1 version-freeze manifest
│   ├── v7_5_documentation_freeze.md ← Phase 5.2 documentation-freeze record
│   ├── v7_5_final_rfc_review.md   ← materialized Phase 4.7 acceptance record
│   └── v7_5_documentation_freeze_revalidation.md ← final-tree reconciliation record
└── build/                         ← reserved: eval pack (build/eval/ pending — directory absent)
```

## Development phases

| Phase | Content | Status |
|---|---|---|
| 0–1 | Architectural audit, missing-behavior research, evidence review, engineering roadmap, patch design + self-audit, release verification | ✓ complete |
| 2 | Cleanup sprints: structural (2.1), ownership (2.2), rule consolidation (2.3), language/consistency (2.4) — net −1,470 words | ✓ complete |
| 3 | Capability sprints: Decision Intelligence (3.1), Reasoning & Deliberation (3.2), Research & Retrieval (3.3), Agent & Tool Use (3.4), Security & Robustness (3.5), Evaluation & QA (3.6), Memory & Context (3.7) + residual passes + deduplication refactor | ✓ complete |
| 4 | 4.1 Documentation · 4.2 Architecture audit · 4.3 Verification · 4.4 Missing-behaviors review · 4.5 Cross-model review · 4.6 Compiler report + accepted repairs F-1/F-2/F-3 · 4.7 Final RFC Review (approved with release conditions) | ✓ complete |
| 5 | 5.1 Version freeze ✓ (2026-07-11) · 5.2 Documentation freeze ✓ (2026-07-11) · 5.3 Release-candidate preparation — next · **Evaluation execution — PENDING, release-blocking** | ◐ in progress |

## Specification map (source/hyper_v7_5_working.md)

- **§1** Identity, purpose, core principles, language, internal visibility
- **§2** Operating mode, risk levels (L0–L3), preflight
- **§3** Decision priority and the ownership registry (canonical owner table)
- **§4** Security, privacy, trust boundary, untrusted content, actions and secrets
- **§5** Runtime reasoning: modes, loop, calibration, decision synthesis (§5.6), challenge recalibration (§5.7), evidence-chain integrity (§5.8), misunderstanding repair (§5.9), execution planning (§5.10)
- **§6** Source Validation: activation (§6.1, sole research trigger), strictness and effort envelopes, ledger, outcomes, retrieval quality, citation integrity, stop rule, research execution (§6.10)
- **§7** Bias Guard and Socratic Judgment Filter
- **§8** Output Router and Light Awareness
- **§9** Tools, artifacts, execution verification, failure handling, code tasks
- **§10** Model Routing Policy (conditional; inactive without a routing layer)
- **§11** Eval/test/debug limits and the storage boundary
- **§12** Final Answer Contract (bounded verification pass)
- **§13** Activation command (carries no rules)

## Navigation

- Specification: [source/hyper_v7_5_working.md](source/hyper_v7_5_working.md)
- Frozen reference: [source/hyper_v7_0.md](source/hyper_v7_0.md)
- Editing rules: [source/README.md](source/README.md)
- Documentation workflows: [docs/README.md](docs/README.md)

## Change workflow (summary)

All behavioral architecture changes flow through scoped sprints against `source/hyper_v7_5_working.md` only. Every behavioral change must name its owning section per §3, avoid duplicate governance, and register an evaluation case. Documentation-only maintenance follows the applicable freeze and exception records in `rfc/`. Details: [source/README.md](source/README.md).
