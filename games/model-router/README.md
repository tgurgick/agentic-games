# model-router

**Traffic & Budget Optimizer** — an eight-level simulation of production LLM economics. Start with a fleet that sends every request to Frontier at high reasoning effort, then route each workload so it meets cost, tail latency, and quality service-level agreements (SLAs) at the same time.

## What it teaches

- Right-size model tiers: Small is economical for routine work, but harder tool calls and debugging need more capability.
- Use confidence-gated cascades: paying for a second, stronger call can recover quality on hard cases, but false alarms drive up spend and P95. The cascade scenario lets you reach roughly 92% quality at about 21% of Frontier-only spend at the same reasoning effort.
- Cache a repeated prompt prefix when it buys more than downsizing. It cuts input cost and time to first token on hits without affecting quality; misses still matter at the tail.
- Budget reasoning effort by workload, then compare passing policies. A Pareto improvement lowers cost or latency, or raises quality, without hurting either of the other metrics.

## How to play

1. Read the scenario and inspect the traffic mix. Choose a model tier and reasoning effort for each traffic bucket.
2. Optionally enable the confidence cascade and set its retry threshold. Small or Mid calls below that threshold retry on Frontier at the same effort. Enable prompt caching for workloads with a reusable prefix.
3. Watch the live gauges and the split between first-pass and retry spend. Use the operator notes to see what to change when an SLA fails.
4. Select **Submit policy** when all three gauges pass. Clear all eight scenarios to certify the fleet. The scenario selector lets you jump between levels; **Reset policy** restores the current level's starting policy without undoing a clear.

## Levels

| # | Scenario | Focus |
| --- | --- | --- |
| 1 | Startup Support Desk | Move routine triage off Frontier. |
| 2 | Tool-Calling Assistant | Use a tier that can reliably make structured calls. |
| 3 | Confidence Cascade | Recover quality on a difficult minority without paying Frontier prices on every request. |
| 4 | Long-Context Docs Copilot | Cache a large shared prefix rather than giving up model capability. |
| 5 | Reasoning Effort Budget | Spend reasoning on difficult reviews, not routine runbook calls. |
| 6 | Latency-Critical Agent | Keep sequential retries rare enough to meet a tight P95 target. |
| 7 | Multi-Turn Agent Fleet | Balance four queues with distinct workload and cache characteristics. |
| 8 | Peak Production Fleet | Combine tier routing, reasoning, selective retries, and caching under tight SLAs. |

## Running

Open `games/model-router/index.html` in a browser, or run the following from the repository root:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/games/model-router/
```

No build step, API key, or backend is required. The page loads React, Babel, and fonts from CDNs.

## Design rationale

Each level defines fixed traffic shares, difficulty mixes, and prefix hit rates. The simulator weights base and retry calls by those shares to compute expected spend per 1,000 requests and the share of task checks that pass. P95 comes from the weighted fleet-wide latency distribution, not an average of per-bucket percentiles. Retries pay both calls in sequence; cache hits discount only the repeated input and its prefill time. The same settings always produce the same results, so you can change one lever and see its effect.

## Known limitations

- Prices, latencies, confidence bands, and quality scores are illustrative, not provider benchmarks. Confidence is a simplified signal; production thresholds need calibration on representative traffic.
- Prefix hit rates are fixed. The game does not model eviction, queueing, rate limits, or session-dependent cache warmth.
- Progress is kept in the current browser session until the page is reloaded.

## Ideas for extension

- Plot the non-dominated policies for a scenario on an interactive trade-off chart.
- Add time-varying traffic and cache hit rates, or let players compare policies against held-out traffic.
