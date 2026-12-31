# tool-forge

A Tool Workbench & Simulator for designing APIs that agents can use reliably. Each level starts with a raw tool surface and a baseline run. Refactor the surface, then replay the same tasks to see what changed in the agent’s calls.

## What it teaches

- Human-oriented CRUD endpoints can turn one user task into a brittle sequence of calls. Bundle reads that naturally belong together and split writes with different input contracts.
- Similar descriptions can route a request to the wrong tool; explicit use and non-use cases give the agent a boundary.
- Enums and standardized formats make it easier to generate valid arguments, and structured errors make it possible to recover from invalid ones.
- Field projection and pagination cut context use without making later results inaccessible.
- An agent pays for every advertised tool. Remove obsolete aliases and rarely useful primitives without breaking the workflows that remain.

## How to play

1. Read the mission and its four release targets: task accuracy, average calls, suite tokens and active tool count.
2. Select a task to inspect its baseline calls, arguments and responses. Some tasks produce the right result but miss a resource target.
3. Toggle design levers and check the live Tool Surface Inspector. Cheaper is not always better: a missing field or cursor can leave the task impossible.
4. Run Simulator to test the refactored surface. Meet all targets to unlock the next level. Use the Field Manual for design principles, or the level selector to replay unlocked levels.

## Levels

| # | Scenario | The lesson |
|---|----------|------------|
| 1 | REST Wrapper Overload | Replace a repetitive CRUD sequence with a named workflow. |
| 2 | Twin Descriptions | Make the public-docs and staff-runbook boundaries explicit. |
| 3 | Loose Strings, Bad Calls | Expose required filters, enums and ISO dates. |
| 4 | Opaque 500s | Give a failing call structured retry arguments. |
| 5 | Context Flood | Project fields and paginate without hiding later results. |
| 6 | The 24-Tool Swamp | Prune aliases and unused getters, not core workflows. |
| 7 | Split or Consolidate? | Bundle related reads but split writes with different contracts. |
| 8 | Production Surface | Combine multiple refactors without sacrificing coverage. |

## Running

```bash
open games/tool-forge/index.html
```

Or from the repo root:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/games/tool-forge/
```

No build step. React 18, ReactDOM 18, Babel Standalone and fonts load from CDNs.

## Design rationale

- **A repeatable workbench.** A fixed task suite lets you compare surface designs directly. The live definitions change immediately; metrics and traces change only when you test that revision.
- **Coverage and cost both matter.** A generic tool or aggressive output cap can make the registry look cheaper while making a task impossible. The release gates force you to inspect both.
- **Inspectable estimates.** Steps count actual tool calls and retries. Suite tokens estimate serialized definitions once per task, plus call and response costs, with a modeled cost for oversized raw logs. The selection-pressure threshold is illustrative, not a universal model limit.

The game uses scripted fixtures, not a live LLM or API. Progress is in memory and resets on refresh.
