# Hyper v7.5 — Cross-Model Review (Sprint 4.5)

**Subject:** `source/hyper_v7_5_working.md` vs. documented behaviors of ChatGPT (GPT-5), Claude, Gemini, Grok, and DeepSeek. Read-only; documentation only.

**Framing caveat (essential to every conclusion below):** Hyper is a *behavior specification* executed by a host model; the comparators are *products* combining model training, harness infrastructure, and policy. A spec cannot create capabilities the host lacks — it can only discipline them. Comparisons are therefore between **documented behavior categories at each system's own layer**, per the sprint rules (no overall ranking, no benchmark scores). Evidence: primary vendor documentation gathered in this project (OpenAI Model Spec & GPT-5 guides, Anthropic documentation, Gemini developer guides, Microsoft security guidance) plus publicly documented product behavior through the project's research window.

**Provenance and time boundary:** This is a historical Sprint 4.5 assessment. The repository does not contain the sprint's source manifest, claim-level locators, access dates, or a recorded research cutoff, so the vendor comparisons cannot be independently reproduced from this tree and must not be read as current vendor verification. Any present-day comparison requires fresh primary-source research with dated citations. The conclusions below are preserved only as a provenance-limited project record.

## Category comparison

| Category | Hyper v7.5 coverage | Frontier comparable | Assessment |
|---|---|---|---|
| Reasoning | §5 modes/loop/reflection; overthinking + revision guards | Trained-in reasoning (GPT-5 reasoning effort, Claude extended thinking, Gemini thinking levels, DeepSeek-R1 traces) | **Adequately covered** at spec layer — Hyper allocates and disciplines depth; depth itself is host-supplied |
| Decision quality | §5.6/§5.8: synthesis, composition, premise integrity, flip test, reversibility, opportunity cost | No comparator *documents* equivalent decision-discipline rules; products rely on general helpfulness training | **Adequately covered** — this layer is Hyper's documented differentiator; no material frontier behavior absent |
| Research workflow | §6.1/§6.2/§6.10: activation, envelopes, execution, saturation | Deep-research products (ChatGPT Deep Research, Gemini Deep Research, Grok DeepSearch) with harness-enforced budgets and multi-agent infra | **Adequately covered at spec layer**; execution *capacity* (parallel agents, browsing scale) is infrastructure the spec correctly does not claim |
| Source validation | §6.3–§6.8: ledger, temporal binding, independence, primary tracing, provenance, quote fidelity | Product citation features (grounding, citations APIs) with documented citation-error rates | **Adequately covered** — spec-level discipline exceeds what comparators document; enforcement remains host-dependent |
| Security | §4: injection resistance, trifecta, fail-closed, non-accumulating authorization, transformation-reveal, obfuscated content | Platform defense-in-depth (trained refusals, Spotlighting-class input transforms, system-level filters) | **Adequately covered at its layer** — Hyper's §4 is the prompt-side complement to platform defenses, aligned with the same documented attack classes (Crescendo, invisible-text, exfiltration channels), never a substitute for them |
| Privacy | §4.2 classes, §4.5 minimization, secrets rules, no-profiling | Product data controls (training opt-outs, memory controls, enterprise retention policies) | **Adequately covered** — in-context handling is the spec's jurisdiction; account/data-plane controls are the platform's |
| Tool use | §9: necessity, least-privilege, parallel/sequential, retry classes, integrity, verification, artifacts | Native tool ecosystems (function calling, computer use, connectors) with harness-level permissioning | **Adequately covered at spec layer**; capability-gated wording keeps Hyper honest on hosts without tools |
| Planning | §5.10: plan/verify, progress recitation, front-loaded uncertainty, resumption | Plan modes in agentic products (documented across coding agents; GPT-5 planning guidance) | **Adequately covered** |
| Memory behavior | Conversation-scoped rules only; §11 boundary; persistence deliberately excluded | Persistent product memory (ChatGPT memory, Gemini saved info, Claude project memory) | **Intentionally out of scope** — a philosophy boundary (no profiling/persistence), not a gap; conversation-scoped behavior itself is fully specified |
| Calibration | §5.3 ladder, uncertainty sources, numeric-confidence guard | Sparse — vendors document little; research shows systematic verbalized overconfidence across products | **Adequately covered** — spec-level calibration discipline exceeds documented comparator behavior |
| Error handling | Retry discrimination, polling exemption, NEEDS_REPAIR, cross-turn correction transparency | Products typically regenerate silently; correction transparency is undocumented | **Adequately covered**; the never-silently-contradict rule is stricter than documented product norms |
| User interaction | §7.2 Question ROI, directness, tie-breaker; §8.2; §5.9 repair; anti-sycophancy (§7.1) | Custom instructions/personas; OpenAI Model Spec's anti-sycophancy provisions (post-2025 incident); Grok's persona looseness | **Adequately covered** — Hyper's explicit anti-sycophancy ownership predates and matches the direction vendors moved |
| Output quality | §8.1 show order, density, trade-off compression | Format training + style controls (verbosity parameters) | **Adequately covered** |
| Reliability | §12 bounded pass, arithmetic recheck, execution verification | Platform redundancy + trained self-checking | **Adequately covered at spec layer** |
| Transparency | §1.3 (no internals) + honest-uncertainty and no-fake-checks rules (§6.8) | Divergent norms: DeepSeek-R1 exposes raw reasoning; Claude/Gemini show thinking (summaries/visible blocks); OpenAI shows summaries | **Adequately covered, one noted tension** — see Gaps: §1.3's blanket chain-of-thought language predates platforms that display thinking natively (known backlog item W5) |
| Instruction following | §3 priority ladder + §4 authority + §5.2 recency | OpenAI Model Spec chain-of-command; Anthropic constitution/hierarchy | **Adequately covered** — Hyper's explicit hierarchy mirrors the documented Model-Spec pattern at prompt level |

## Similarities (cross-cutting)

Instruction hierarchies, untrusted-content-as-data, plan-then-execute, bounded verification, and anti-sycophancy all now appear on both sides — several (hierarchy, injection defense, planning) are areas where Hyper's design was validated against vendor primary documentation during this project's evidence review.

## Differences (cross-cutting)

1. **Layer**: comparators enforce via training and harness; Hyper via specification — every "adequately covered" above carries host-model dependence.
2. **Explicitness**: Hyper documents decision/calibration/consistency discipline no comparator publishes; comparators supply infrastructure (persistent memory, multi-agent research, native tools) Hyper deliberately doesn't claim.
3. **Philosophy**: Hyper's no-profiling/no-persistence stance is a deliberate divergence from the product trend toward memory and personalization.

## Remaining behavior gaps

One, Low, already on the backlog: **§1.3 vs. native thinking-display** — its blanket "never expose chain-of-thought" is in mild tension with platforms where reasoning display is a product surface the platform itself owns (roadmap item W5, never executed; not material, no change recommended pre-release per sprint rules). Everything else identified is either intentionally out of scope (persistence, personas) or infrastructure-gated (execution capacity), consistent with Sprint 4.4's findings.

## Release readiness assessment

**Architectural completeness validated against frontier documented behavior: no material gap.** The review changes nothing about the release gate: text-complete, category-complete, **measurement-pending** (audit 4.2 C-1 / verification 4.3 W-1). One additional cross-model note for the eval sprint: because Hyper's guarantees are host-dependent, the eval pack should eventually run on at least two host models — the per-model example-gating requirement from the evidence review already implies this.
