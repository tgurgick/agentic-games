# loop-breaker

A fault-injection simulator for production agents. Take the controls of a working agent workflow, inject an infrastructure fault, and replay the trace with runtime policies attached. The objective is safe recovery with **zero duplicate side effects** and a bounded step and cost budget.

## What it teaches

- A timeout does not tell you whether a write committed. Retrying a read, reusing an idempotency key, and reconciling an ambiguous write are different choices.
- Backoff with jitter and a retry bound give an overloaded service room to recover. Repeated calls that cannot make progress need a circuit breaker instead.
- Version checks prevent lost updates; compensation unwinds committed work when a later step fails.
- Irreversible recovery actions need human approval. Holding an unsafe operation and escalating can be a valid outcome.

## How to play

1. Read the workflow brief and injected fault. Run an unprotected trace to see the baseline failure.
2. Use the **Runtime Policy Rack** to attach controls. Each policy adds a fixed cost in simulator units.
3. Select **Run Chaos Trace** and watch the telemetry and event log. The post-mortem explains the outcome, including when a tempting shortcut makes things worse.
4. Recover safely, complete the workflow or reach its safe fallback, and stay within budget to solve the level. Use **Next Level** to advance or the level selector to replay any incident.

## Levels

| # | Scenario | The lesson |
|---|----------|------------|
| 1 | Double-Charge Checkout | Reuse a stable idempotency key across payment attempts. |
| 2 | Flaky Inventory & Receipt | Retry reads; reconcile an email whose delivery is uncertain. |
| 3 | Rate-Limit Storm | Back off with jitter instead of piling on retries. |
| 4 | The Self-Correction Doom Loop | Detect repeated work and cap steps and tokens. |
| 5 | Stale Balance Update | Check the expected version, then re-read and recalculate on conflict. |
| 6 | Half-Booked Trip | Cancel and refund committed steps when the hotel fails. |
| 7 | Destructive Recovery | Gate an irreversible operation and escalate safely. |
| 8 | Black Friday Chaos | Compose a policy stack that covers every fault without exceeding the budget. |

## Running locally

```bash
open games/loop-breaker/index.html
```

Or from the repo root:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/games/loop-breaker/
```

No build step. React 18 and Babel Standalone load from unpkg.

## Design rationale

- **Replay, not a quiz.** A run starts with fresh state, applies selected policies at the relevant tool boundaries, and surfaces failures in a step-by-step trace. Faults and jitter are repeatable so changing a policy is the only variable.
- **Safety is not just availability.** A green run may complete normally, compensate a partial failure, or escalate when continuing is unsafe. Simply stopping at the first error isn't a recovery plan.
- **Policies have a budget.** Attaching every plausible safeguard is not free. The capstone makes you cover several distinct faults without paying for controls the workflow doesn't use.

## Known limitations

- Eight scripted workflows; no real tool calls, payments, or data changes.
- The cost units are for comparison within the simulator, not a cloud pricing model. Solved-level markers reset on refresh.
