# orchestrator

A node-graph blueprint puzzle about multi-agent and workflow topology. Each of eight workloads starts with a broken or inefficient blueprint. Rewire it, run the animated workload trace, and meet all four SLAs without dropping required work.

## What it teaches

- **Use the simplest topology that works.** Extra model calls increase cost and latency; extra handoffs can also introduce drift.
- **Choose the right control flow.** Validate exact rules in code, route a request to just one specialist, or fan out independent checks and wait for their results together.
- **Define a handoff contract.** Pass the full request when the receiver needs it, then use structured summaries to carry intent and evidence without replaying the whole conversation.
- **Isolate failures.** Retry only the failed task, cap retries, and route rare exceptions to a terminal human review instead of bouncing them between agents.

## How to play

1. Open a workload and run its starter trace. Watch the active nodes, handoffs, and four SLA meters as requests flow through the graph.
2. Select a node on the blueprint. In the handoff inspector, connect, replace, or disconnect destinations. The Parallel port accepts multiple destinations; other ports accept one each.
3. Toggle a wire between **Full History** and **Structured Summary**, or set a Verifier Gate's local retry budget.
4. Run the trace again. A blueprint passes only when it both meets the SLAs and does the required work on each request path. The workload log and wiring hint can help when you're stuck.

## Levels

| # | Scenario | The lesson |
|---|----------|-----------|
| 1 | Single-Agent Baseline | Remove redundant reviewers to avoid coordination overhead. |
| 2 | Deterministic Gate First | Reject malformed input with a code gate before calling a model. |
| 3 | Intent Router | Route requests to the right desk without calling both specialists. |
| 4 | Parallel Fan-Out / Fan-In | Run independent checks together and join their results. |
| 5 | Handoff Contract | Keep the full intake but pass compact, structured evidence onward. |
| 6 | Evaluator-Optimizer Loop | Retry a failing worker within a finite local budget. |
| 7 | Breaking the Circular Handoff | Replace a feedback cycle with an exception path to a human. |
| 8 | Production Incident Triage | Combine validation, routing, parallel evidence, verification, and escalation. |

## Running

```bash
open games/orchestrator/index.html
```

Or from the repository root:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/games/orchestrator/
```

No build step. React 18 and Babel Standalone load from CDN.

## Design rationale

- **A trace, not an answer key.** Metrics are calculated from the player's graph. A shared downstream node waits for active incoming branches and executes once. Cycles and unbounded retries are rejected before dispatch.
- **The workload matters.** Cases exercise normal, rejected, and escalated paths as applicable. Removing required work or running the wrong specialist fails even if the SLA figures look good.
- **Small, deterministic workloads make the tradeoffs visible.** Latency and model context are worst-case estimates across the test workload; cost and reliability are weighted by case frequency. Bounded retries use expected cost and worst-case latency. These are teaching estimates, not production forecasts.

## Known limitations

- The node inventory and test cases are fixed per level. Blueprints and completion markers reset on refresh.
- The simulator does not call models or external services. It treats retries as independent attempts and does not model correlated failures or real queueing.
