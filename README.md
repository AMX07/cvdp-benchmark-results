# CVDP benchmark results

Single-run evaluation of **GPT-6 Luna, Sol, and Astra** on CVDP v1.1.0's 302 non-agentic code-generation problems that use open-source simulators. Runs completed October 23, 2026.

| Model | Problems passed | Pass rate | Tests passed |
|---|---:|---:|---:|
| **gpt-6-astra** | **194 / 302** | **64.2%** | **233 / 342** |
| gpt-6-sol | 185 / 302 | 61.3% | 224 / 342 |
| gpt-6-luna | 181 / 302 | 59.9% | 220 / 342 |

Astra solved 13 more problems than Luna (+4.3 percentage points) and 9 more than Sol (+3.0 points). **None of the three pairwise differences is statistically significant at p < 0.05** in an exact paired McNemar test. These single-run results do not establish a reliable ranking.

Published references on the same subset: **GPT-5.6 Sol 64.90%** and **Claude Fable 5 63.25%**. See [published model comparisons](COMPARISONS.md) for sources, additional models, and newer results on a different CVDP evaluation.

## Where the gains came from

| Problem category | Luna | Sol | Astra |
|---|---:|---:|---:|
| RTL code completion (94) | 51.1% | 55.3% | 54.3% |
| Specification to RTL (78) | 62.8% | 60.3% | 64.1% |
| RTL code modification (55) | 65.5% | 63.6% | 69.1% |
| Lint / power-performance improvement (40) | 57.5% | 65.0% | 72.5% |
| Debugging and bug fixing (35) | 71.4% | 71.4% | 74.3% |

Astra's largest category gain over Luna was lint / power-performance improvement (+15.0 points). All three solved 156 problems; 85 were solved by none. Medium problems remained harder: pass rates were 45.0–50.7%, versus 71.0–75.9% for easy problems.

## Methodology and limits

- **Dataset:** `cvdp_v1.1.0_nonagentic_code_generation_no_commercial.jsonl`; 302 problems, 342 tests. A problem passes only when all its tests pass.
- **Setup:** same harness, dataset, and environment across runs; one scored answer per problem, four workers, simulator image `nvidia/cvdp-sim:v1.0.0`.
- **Requests:** OpenAI Chat Completions, SDK 1.109.1; model and messages supplied. No explicit temperature, seed, token limit, or reasoning effort was sent, so server defaults apply.
- **Retries:** malformed JSON triggered 0 / 1 / 2 format retries for Luna / Sol / Astra. These were not retries after failed tests. Hung simulations failed after a 600-second timeout.
- **Local harness changes:** OpenAI SDK upgraded from 1.64.0 to 1.109.1 and model-name routing extended to recognize these model identifiers.
- **Uncertainty:** one sample per problem. Exact McNemar p-values: Luna–Sol 0.6271; Luna–Astra 0.0789; Sol–Astra 0.1877. Repeated runs are needed to assess run-to-run variation. Cost and token usage were not recorded; wall time includes simulation and timeouts.

## Data

- [Summary](data/summary.json): problem/test counts, difficulty, category, and failure-mode breakdowns. Count pairs are `[passed, total]`.
- [Per-problem outcomes](data/problem_results.csv): 302 rows; `1` = passed, `0` = failed.
- [Paired comparisons](data/pairwise.json): discordant counts and exact two-sided McNemar p-values.

Results are derived from the local run archives and checked against their harness reports. This repository contains the key results, not the full run artifacts or an executable benchmark harness.

Benchmark credit: [NVIDIA CVDP](https://github.com/NVlabs/cvdp_benchmark) and the [CVDP dataset](https://huggingface.co/datasets/nvidia/cvdp-benchmark-dataset). This is an independent results repository.

Dataset SHA-256: `cbcd81295561ebb16e4d857e096f4d9908d042c33aff3b58abf236e868411857`.
