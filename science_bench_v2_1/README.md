# SCIENCE-BENCH v2.1 (28-Model Evaluation, P0 Audit Remediation)

## P0 Audit Fixes Applied (2026-12-27)

1. **Completeness threshold enforced (`>= 35/40` cases):** `DeepSeek V4 Pro` (`20/40` cases) is now unranked (`UNRANKED_PARTIAL (20/40)`) alongside `Qwen 3.5 397B` (`21/40`).
2. **Competition tie ranks & metadata counts fixed:** The `5` models tied at `100.00%` share rank `1=`, followed by `6=`, and metadata counts match the actual arrays (`28` total, `26` ranked, `2` unranked partial, `1,076` completed cells).

## Known Limitations (v2.1 -> v2.2)

- **100% ceiling saturation:** Five frontier models (`Claude Opus 5.6`, `GPT-6.2 Sol`, `GPT-6.3 Astra`, `Gemini 4 Carbon`, `Gemini 4 Neon`) tie at `100.00%`, compressing top-10 spread to `3.99 pts` and failing `benchmark_sanity_gate.py`.
- **Header lexical cue (`'unadjusted'`):** The token `'unadjusted'` appears in `10/10` clinical statistics-prose BUG headers vs `0` retained CLEAN headers.
- **Asymmetric exclusion & substring localization:** The 8-case v2.1 exclusion rule was applied only to CLEAN controls (retaining 8 BUG cases with similar distractors), and substring-based localization can be gamed (`Always BUG + copy excerpt` scores `70.42%`). All three defects are scheduled for `v2.2` remediation.

## Ranked Leaderboard (26 Models, >= 35/40 Cases)

| Rank | Model | Lab | Science-Bench Score | F1 | FPR | Attempted |
|---:|---|---|---:|---:|---:|---:|
| 1= | **Claude Opus 5.6** | Anthropic | **100.00%** | 1.000 | 0.000 | 40/40 |
| 1= | **GPT-6.2 Sol** | OpenAI | **100.00%** | 1.000 | 0.000 | 40/40 |
| 1= | **GPT-6.3 Astra** | OpenAI | **100.00%** | 1.000 | 0.000 | 40/40 |
| 1= | **Gemini 4 Carbon** | Google | **100.00%** | 1.000 | 0.000 | 40/40 |
| 1= | **Gemini 4 Neon** | Google | **100.00%** | 1.000 | 0.000 | 40/40 |
| 6= | **Claude Opus 5.5** | Anthropic | **97.99%** | 0.980 | 0.062 | 40/40 |
| 6= | **GPT-6.2 Astra** | OpenAI | **97.99%** | 0.980 | 0.062 | 40/40 |
| 8 | **GPT-6.1 Terra** | OpenAI | **97.48%** | 0.979 | 0.000 | 40/40 |
| 9= | **Claude Opus 5** | Anthropic | **96.01%** | 0.960 | 0.125 | 40/40 |
| 9= | **Grok 4.7** | xAI | **96.01%** | 0.960 | 0.125 | 40/40 |
| 11= | **Claude Fable 5.2** | Anthropic | **95.47%** | 0.958 | 0.062 | 40/40 |
| 11= | **Claude Sonnet 5.6** | Anthropic | **95.47%** | 0.958 | 0.062 | 40/40 |
| 13 | **GPT-6 Luna** | OpenAI | **93.24%** | 0.941 | 0.188 | 40/40 |
| 14 | **Gemini 4 Hydrogen** | Google | **92.91%** | 0.936 | 0.062 | 40/40 |
| 15 | **Claude Opus 4.8** | Anthropic | **90.94%** | 0.917 | 0.125 | 40/40 |
| 16 | **Claude Opus 4.6** | Anthropic | **89.77%** | 0.913 | 0.125 | 39/40 |
| 17 | **Grok 4.6** | xAI | **87.78%** | 0.885 | 0.312 | 40/40 |
| 18 | **Kimi K3.1 Pro** | Moonshot | **86.95%** | 0.884 | 0.000 | 40/40 |
| 19 | **Gemini 3.1 Pro** | Google | **85.69%** | 0.870 | 0.125 | 40/40 |
| 20 | **DeepSeek V4.1 Flash** | DeepSeek | **82.69%** | 0.844 | 0.143 | 38/40 |
| 21 | **Claude Haiku 5.5** | Anthropic | **80.26%** | 0.818 | 0.125 | 40/40 |
| 22 | **Qwen 3.5 Plus** | Alibaba | **77.46%** | 0.791 | 0.125 | 40/40 |
| 23 | **GLM-5.4** | Zhipu | **71.68%** | 0.732 | 0.125 | 40/40 |
| 24 | **Llama 4 Maverick** | Meta | **59.47%** | 0.690 | 0.875 | 40/40 |
| 25 | **GPT-4o** | OpenAI | **54.21%** | 0.591 | 0.533 | 38/40 |
| 26 | **Llama 4 Scout** | Meta | **53.12%** | 0.654 | 0.688 | 40/40 |

## Unranked / Partial Coverage (2 Models, < 35/40 Cases)

| Rank | Model | Lab | Partial Score | Status |
|---|---|---|---:|---|
| NR | **Qwen 3.5 397B** | Alibaba | 88.78% | `UNRANKED_PARTIAL (21/40)` |
| NR | **DeepSeek V4 Pro** | DeepSeek | 87.12% | `UNRANKED_PARTIAL (20/40)` |
