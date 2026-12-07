# Consolidated Findings: Beam 1.0 Contributor (Reflection AI, 501B-A23B)

## Identity

- **Product name:** Beam 1.0 Contributor (gateway/model ID `reflection/beam-contributor`); underlying model is Reflection's "Beam" (arXiv naming) / "Beam 1.0" (product & Artificial Analysis naming) — same entity.
- **Creator:** Reflection AI (US).
- **Architecture:** Sparse Mixture-of-Experts (MoE); **501.3B total / 23.4B active** parameters per token; 52 layers (3 dense + 49 MoE); 256 experts; Gated GQA + Sliding Window Attention; 152K vocabulary; Modified Harmony chat template.
- **Modalities:** Text input / text output only (not multimodal).
- **License:** Apache 2.0.
- **Knowledge cutoff:** June 30, 2026.
- **Language:** Developed predominantly for English (not English-only).
- **Context window:** 1,048,576 (1M) tokens; max output 131,072 tokens (attributed to HF config / Reflection docs, not the model card).
- **Reasoning:** Yes (extended thinking). Reasoning-level enum: `{none (alias of minimal), minimal, low, medium, high, xhigh, max (Reflection API only)}`. `none` is an alias of `minimal`, not a separate level. `max` is available only via the Reflection native API (not the Vercel gateway enum, which tops out at `xhigh`).
- **Weights:** Same underlying model/weights as base Beam 1.0 (inferred from naming and provider; not explicitly stated; not confirmed by Reflection).
- **Base weights on Hugging Face:** `reflection/Beam-1.0-501B-A23B` (BF16 / FP8 / NVFP4).

## Metadata

- **Hugging Face card:** `reflection/Beam-1.0-501B-A23B` (arXiv 2611.26358; Apache 2.0).
- **Technical report:** "Beam Model Technical Report," arXiv 2611.26358 (published as Hugging Face paper).
- **Numerics released:** BF16, FP8, NVFP4.
- **Eval settings (HF card):** temp=0.7, top_p=0.99.
- **Safety suite:** Open Safety Framework (Reflection's own safety evaluation and red-teaming framework, introduced alongside the Beam technical report; details in Reflection's safety documentation) + third-party assurance + Iris Safety Evaluations (ISE) — Reflection's safety evaluation suite spanning single-turn, multi-turn, jailbreak, and agentic evaluations (introduced in the Beam technical report / "Introducing Iris Safety Evaluations v1", Nov 30, 2026).
- **Iris Safety (Combined All Harm Areas):** BF16 — Refusal/Pivot 88.9%, Compliance 81.5%; FP8 — 89.7% / 81.6%; NVFP4 — 88.5% / 82.1% (BF16 pinning explicit; FP8/NVFP4 differ slightly). Public Iris v1 results: 91.25% refusal/pivot, 83.05% compliance (different variant/quantization).
- **AA class:** AA Large open-weights class (>150B params), evaluated on AA Intelligence Index v5.0.2.
- **Model IDs (ID-based mapping):** `reflection/Beam-1.0-501B-A23B` (HF weights repo), `reflection/beam` (Vercel AI Gateway model ID), `reflection-beam` (AA model page slug), `reflection/beam-contributor` (Vercel gateway ID, contributor variant).

## Release timeline

- **Reflection blog:** October 2026 (month only).
- **Third-party announce date:** 2026-10-05 (BenchLeader) — attributed to third-party sources; Reflection's blog cites month only.
- **Artificial Analysis FAQ:** released October 16, 2026.
- **FP8 checkpoint:** released October 16, 2026 (per BenchLM).
- **Vercel AI Gateway availability date:** 2026-12-01 (ISO); distinct from model release 2026-10-16.
- **Iris Safety family (Iris-Content-Guard / Iris-Cyber-Probe):** released November 30, 2026.

## Technical report (arXiv 2611.26358)

- Sparse MoE; 501.3B total / 23.4B active; 52 layers; 256 experts; 152K vocab; 1M context.
- Pretrained on **23.8T** diverse, curated, high-quality tokens.
- Claims **3–4x less inference compute** and **~3x fewer inference-time reasoning tokens** than many models of its class — flagged as marketing-relative claims without stated baseline or measurement method (vs. GLM-5.2 and Qwen3.8-Max mentioned but not fully specified).
- Data: general web, source code, technical docs, reference/educational/scientific material; mid-training on curated real-world examples; RL environments spanning coding, agentic tasks, STEM (synthetic + proprietary vendor + open-source).
- Processing: quality filtering, dedup (exact/approx), eval decontamination, PII/harmful-content reduction.

## Full benchmark card (23 rows; BF16 / FP8 / NVFP4)

| Benchmark | Beam (BF16) | Beam (FP8) | Beam (NVFP4) |
|---|---|---|---|
| **Agentic Coding / Terminal** | | | |
| DeepSWE v1.1 | 43.3% | 43.0% | 42.7% |
| SWE Bench Pro v2-Hard | 76.5% | 78.4% | 78.6% |
| SWE Bench Pro v1 | 66.1% | 65.9% | 65.6% |
| Terminal Bench v2.1 | 80.1% | 78.9% | 78.4% |
| SWE Atlas Codebase QnA | 31.8% | 32.2% | 31.4% |
| SWEBench Multilingual | 78.3% | 78.1% | 77.5% |
| SWEBench Verified | 81.6% | 80.2% | 80.7% |
| **Reasoning** | | | |
| AIME 2026 | 97.7% | 98.0% | 97.5% |
| HLE (no tools) | 36.0% | 36.0% | 34.8% |
| HLE (with tools) | 51.1% | 51.1% | 51.1% |
| SciCode | 49.2% | 48.3% | 46.9% |
| CriPT AA | 16.3% | 17.4% | 15.4% |
| GPQA Diamond | 90.6% | 90.3% | 89.3% |
| LiveCodeBench | 88.3% | 88.1% | 88.3% |
| **Tool Calling / Search** | | | |
| AutomationBench (public split only) | 39.3% | 38.2% | 39.8% |
| MCP Atlas | 80.8% | 81.5% | 80.5% |
| Tau3 Banking | 36.1% | 36.8% | 35.4% |
| BrowseComp w/ context management | 76.8% | 76.7% | 75.6% |
| DeepSearchQA w/ context management | 80.5% | 79.6% | 81.1% |
| **General Capabilities** | | | |
| AA-LCR | 78.2% | 79.4% | 78.7% |
| LongBench v2 | 67.5% | 67.6% | 67.2% |
| IFBench | 79.6% | 80.7% | 79.2% |
| AA Omniscience (index, public split only) | 10.8 | 8.8 | 9.8 |

(Source: Hugging Face model card, self-reported by Reflection.)

## AA Intelligence Index

- **Index version:** v5.0.2 (9 evals: AA-Briefcase v1.1, AutomationBench-AA, Terminal-Bench 4.1, FrontierCode-AA 2.0, AA-Omniscience v1.1, GDP.pdf, HLE-Diamond, CritPt v2 Hard Subset, Terminal-Bench-Science 0.1).
- **Beam score:** 18 on current v5.0.2 (AA model page); the Oct 16, 2026 AA article (v4.3) scored Beam 30 (10 evals: MMLU-Pro, GPQA Diamond, HLE, LiveCodeBench, SciCode, AIME 2025, IFBench, AA-LCR, Terminal-Bench Hard, τ²-Bench Telecom). **These two numbers are not directly comparable** — AA states v4.3 and v5.0.2 use different eval sets and that "the scale will move again"; a numeric delta (30 vs 18) is misleading.
- **Context on current v5.0.2 leaderboard:** GPT-6 Astra (max) = 57; Claude Fable 5.2 = 65 (#1).
- **Class:** AA Large open-weights (>150B params); Beam 18 vs. class median 24; #26 of 36.
- **Cyber Index:** 34% of tasks completed — leading US open-weights model **among models AA has tested**.
- **Coding Agent Index:** 28 in the Mirror harness; 15 behind "Claude Code with Qwen3.8 Max" (43); 40 behind leaders (68).
- **Token efficiency:** ~26k output tokens per Intelligence Index task (~19k reasoning + ~7k answers); only 26% of output is final answers.
- **Speed/cost:** 1.6 min per task; $0.28 per task; 356 tok/s output; $0.40/M input, $1.20/M output (AA median).
- **AA-evaluated values (distinct from HF card self-reported):** AA-Briefcase v1.1 (976 Elo); AA-LCR v1.1 (78.0%); AA-Omniscience accuracy 30.73%; non-hallucination 59.00%; AutomationBench-AA 48.5%; Code2Video-AA 675; CritPt 13.1%; CritPt v2 Hard 26.5%; FrontierCode 1.1 24.3%; FrontierCode-AA 2.0 5.1%; GDP.pdf 11.6%; GDPval-AA v2.1 1177; HLE-Diamond 12.8%; HLE 34.7%; MLCR-AA 17.8%; SciCode 48.5%; Terminal-Bench 4.0 3.0%; Terminal-Bench 4.1 3.0%; Terminal-Bench-Science 0.1 0.5%; AA-PersonalityBench (axes/values not listed in provided sources).
- **AA-LCR:** HF card reports 78.2 (public split); AA-run reports 78.0% (different split/run).
- **Terminal-Bench:** AA-run 3.0% (4.0 and 4.1); official Terminal-Bench 4.1 leaderboard reports 6.40% (harness/version differences).

## AA-Omniscience (knowledge & hallucination)

- **Accuracy:** 30.73% (AA-Omniscience v1.1 headline, full set).
- **Non-hallucination rate:** 59.00% → hallucination rate 41.0%.
- **Omniscience Index:** 2.3 — reported by Artificial Analysis for Beam 1.0 on AA-Omniscience v1.1 (full set); source: https://artificialanalysis.ai/models/reflection-beam (AA model page, 'AA-Omniscience v1.1' benchmark row); not derivable from the published rounded percentages because raw counts (c, p, i, a) are not published. Value as reported by AA; verify against the linked page.
- **Reconciliation caveat:** Under a naive reading of the formula OI = 100·(c−i)/(c+p+i+a), substituting the published headline rates (30.73% accuracy, 41.0% hallucination) yields approximately −10.27, not 2.3. This discrepancy indicates that accuracy and hallucination are not simple shares of the same denominator, or that partial answers (p) and abstentions (a) alter the computation in ways not disclosed by the published rounded figures. AA does not publish raw counts or denominator definitions, so the exact relationship between 2.3 and 30.73%/41.0% cannot be verified; they must be treated as independently reported values, not as mutually derivable quantities.
- **Formula:** OI = 100·(c−i)/(c+p+i+a), where c = correct, p = partial, i = incorrect, a = abstained (not attempted) — from Jackson et al., AA-Omniscience (arXiv:2511.13029 §2.4.1). The index is bounded [-100, 100] with 0 meaning as many correct as incorrect; it rewards correct answers and penalizes incorrect ones equally (penalty p=1), with zero penalty for abstention.
- **Comparators:** K2 Horizon 375B-A23B 18.6% accuracy, 29.0% hallucination; Qwen3.8 27B ~17.3% accuracy, ~28.6% hallucination.
- **Version/split note:** Three sets of numbers come from different evaluation versions/splits and must not be compared numerically or used to back-calculate one another:
  1. **2.3 / 30.73% / 59.00% / 41.0%** — AA-Omniscience v1.1 (full set, 3,000 questions, 6 domains).
  2. **33% / 47% / 1.5** — AA-Omniscience v1 (earlier evaluation, 6,000-question dataset, different split/version).
  3. **13.0** — Reflection's own measurement on the public split only (Reflection blog).
  - **Public-split note:** The benchmark table reports "AA Omniscience (index, public split only) 10.8/8.8/9.8" (HF card, self-reported BF16/FP8/NVFP4 on the public split); 13.0 is Reflection's own measurement on the same public split reported in their blog. These are different runs/harnesses on the same public split and are not reconcilable from provided sources; they must not be compared numerically.
- **Strengths context:** AA-Omniscience 30.7% correct (ahead of K2 Horizon 18.6%, Qwen3.8 27B ~17.3%); hallucination rate 41.0% (vs K2 Horizon 29.0%, Qwen3.8 27B ~28.6%); net Omniscience Index 2.3.

## Contributor tier

- **Pricing:** Free under contributor terms (Vercel AI Gateway; Command Code lists live pricing).
- **Contributor terms:** Reflection may use prompts and outputs to improve its models. **No ZDR guarantee**; prompts/outputs may be used to improve models.
- **ZDR / No-Training flags (Vercel):** self-reported ZDR — none; No Training — none.
- **Reasoning levels exposed via gateway:** `none` / `minimal` / `low` / `medium` / `high` / `xhigh` (Reflection API also supports `max`).
- **Base Beam API pricing (AA median):** $0.40/M input, $1.20/M output.
- **Underlying model:** same as base Beam 1.0 (inferred from naming/provider; not explicitly stated; not confirmed).

## Strengths / weaknesses

**Strengths**
- Token-efficient reasoning (~3x fewer reasoning tokens; ~26k output tokens per AA task).
- Strong agentic coding: SWEBench Verified 81.6%, Terminal Bench v2.1 80.1%, MCP Atlas 80.8%.
- AutomationBench-AA 48.5% (ahead of K2 Horizon; margin not stated in provided sources).
- AA-Omniscience: 30.7% correct (ahead of K2 Horizon 18.6%, Qwen3.8 27B ~17.3%).
- Fast: 1.6 min per AA task, 356 tok/s, 5.66s time-to-first-answer-token.
- Concise: 53.7M output tokens vs. 106M median.

**Weaknesses**
- AA Intelligence Index 18 (below class median 24).
- Terminal-Bench 4.0/4.1 3.0% (AA-run); official Terminal-Bench 4.1 leaderboard 6.40% (harness/version differences).
- Hallucination rate 41.0% (vs K2 Horizon 29.0%, Qwen3.8 27B ~28.6%); net Omniscience Index 2.3.
- Text-only (no image/multimodal input).
- English-predominant training.
- BF16/FP8/NVFP4 benchmark values vary slightly (e.g., Iris Safety refusal rates 88.9/89.7/88.5).

## Sources

1. https://reflection.ai/blog/introducing-beam — Reflection's Beam announcement (capabilities, ISE mention, safety, "AA Omniscience (index) - public split only: 13.0").
2. https://arxiv.org/abs/2611.26358v1 — Beam Model Technical Report (ISE, safety, architecture, 23.8T tokens).
3. https://huggingface.co/reflection/Beam-1.0-501B-A23B — model weights repo ID (BF16/FP8/NVFP4, model card, 23-row benchmark table).
4. https://artificialanalysis.ai/models/reflection-beam — AA model page (Intelligence Index 18 v5.0.2, Omniscience 30.73%/59.00%/2.3, reasoning enum context, AA-evaluated benchmarks).
5. https://artificialanalysis.ai/articles/reflection-beam — AA article (Intelligence Index 30 v4.3, Omniscience 33%/47%/1.5, Cyber 34%, Coding Agent Index, token efficiency, Oct 16 release).
6. https://vercel.com/ai-gateway/models/reflection/beam — Vercel gateway (model ID reflection/beam, reasoning enum, reflection/beam-contributor, release date 2026-12-01, ZDR/no-training, pricing).
7. https://github.com/reflection-oss/iris-safety-evals — Reflection's open-sourced Iris Safety Evaluations (ISE).
8. https://artificialanalysis.ai/evaluations/omniscience — AA-Omniscience benchmark page (methodology, v1 vs v1.1 dataset differences, formula source via arXiv:2511.13029).

## Notes / qualifiers

- Reasoning levels stated as `{none (alias of minimal), minimal, low, medium, high, xhigh, max (Reflection API only)}` per challenge resolution.
- ZDR/training: no ZDR guarantee; prompts/outputs may be used to improve models (contributor terms) per challenge resolution.
- Cyber Index 34% qualified as "among models AA has tested" per challenge resolution.
- "Same weights as base model" softened to "same underlying model/weights (inferred from naming and provider; not explicitly stated; not confirmed)" per challenge resolution.
- AA class: "AA Large open-weights class (>150B params), v5.0.2" per challenge resolution.
- AA eval values source-tagged (AA page vs. HF card) and harness names included (e.g., "Claude Code with Qwen3.8 Max") per challenge resolution.
- Announce date 2026-10-05 attributed to third-party sources (Reflection blog cites month only) per challenge resolution.
- "English-predominant" wording retained; not implied English-only per challenge resolution.
- Naming: "Beam" (arXiv) = "Beam 1.0" (product/AA naming) per challenge resolution.
- Context stated as 1,048,576 / "1M (1,048,576)" per challenge resolution.
- Iris Safety keeps BF16 pinning explicit (FP8/NVFP4 differ slightly) per challenge resolution.
- GPT-6 Astra (max) = 57 on current v5.0.2 leaderboard (53 only in Oct 16 v4.3 article); Claude Fable 5.2 = 65 #1 per challenge resolution.
- Omniscience Index 2.3 labeled as "reported by AA for Beam 1.0 on AA-Omniscience v1.1 (full set); source: https://artificialanalysis.ai/models/reflection-beam (AA model page, 'AA-Omniscience v1.1' benchmark row); not derivable from published rounded percentages because raw counts (c, p, i, a) are not published. Value as reported by AA; verify against the linked page."
- AA Intelligence Index 18 (v5.0.2) vs 30 (v4.3) annotated as non-comparable scales (different eval sets; AA states "scale will move again").
- Efficiency claims flagged as marketing-relative without stated baseline/measurement method.
- ISE defined on first use as Iris Safety Evaluations (single-turn, multi-turn, jailbreak, agentic).
- Max output 131,072 attributed to HF config / Reflection docs, not the model card.
- Three AA-Omniscience number sets (2.3/30.73%/59.00%/41.0% v1.1 full set; 33%/47%/1.5 v1; 13.0 Reflection public split) labeled as non-comparable across versions/splits; must not be used to back-calculate one another.