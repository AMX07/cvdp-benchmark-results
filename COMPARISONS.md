# Published model comparisons

Checked November 26, 2026. These are published results, not new evaluations run by this repository.

## Same 302-problem subset

CVDP v1.1.0, non-agentic code generation, no commercial simulators.

| Model | Pass rate | Passed / 302 | Samples per problem |
|---|---:|---:|---:|
| GPT-5.6 Sol | 64.90% | 196 | 1 |
| GPT-6 Astra (ours) | 64.24% | 194 | 1 |
| Claude Fable 5 | 63.25% | 191 | 1 |
| GPT-6 Sol (ours) | 61.26% | 185 | 1 |
| GPT-6 Luna (ours) | 59.93% | 181 | 1 |
| DeepSeek v4 Pro xhigh | 49.34% | 149 averaged | 5 |
| NemoTron Ultra v3 xhigh | 45.89% | 138.6 averaged | 5 |
| Qwen3.5 397B A17B xhigh | 37.02% | 111.8 averaged | 5 |

Source: [Si2 LBC-bench submission data](https://raw.githubusercontent.com/si2org/lbc-bench.github.io/main/data/leaderboards.json). External entries are self-reported and marked unverified. Five-sample scores estimate pass@1, not pass@5; effort settings differ.

GPT-5.6 Sol and Claude Fable 5 are the closest single-run references. Their leaderboard headline scores combine 394 problems; the table extracts only the matching 302-problem subset. Archived per-problem files match our problem IDs.

Gemini 3.1 Pro Preview reports 64.42% on v1.1.0, but its entry does not specify the denominator; exact subset comparability is unconfirmed.

## Newer models on a different CVDP evaluation

[Mercor's CVDP leaderboard](https://www.mercor.com/apex/oss-benchmarks/oss-cvdp-leaderboard/) covers **517 tasks**, including verification and comprehension. These scores cannot be ranked against our 302-task results.

| Model / effort | Published pass@1 |
|---|---:|
| Claude Opus 5.5 Max | 64.1% |
| Claude Fable 5.1 Max | 62.6% |
| Claude Opus 5 Max | 62.2% |
| Claude Sonnet 5.5 Max | 60.6% |
| Muse Wonder 1.0 Max | 59.2% |

For these newer models, this review did not establish published results on our exact subset. A direct comparison requires running them through the same dataset and harness.
