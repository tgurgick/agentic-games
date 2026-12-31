# memory-arch

An eight-level **multi-session timeline puzzle** about cross-session agent memory and state. Replay three to five sessions per level and design an architecture that recalls the right information, forgets the wrong information, and only shares records with the right people.

## What it teaches

- **Store routing:** separate session scratchpads from episodic observations, durable semantic facts and preferences, and procedural rules.
- **Write gates:** turn away task-local text and unauthorized persistent writes without blocking legitimate updates.
- **Conflict resolution:** supersede stale facts and prioritize authoritative policy over newer, informal suggestions.
- **TTL and pruning:** retire time-bound rules and old debugging history without deleting standing workflows.
- **Scope isolation:** keep personal records private, share org records with teammates, and prevent cross-tenant recall.

## How to play

1. Read the **deployment brief**. Each level highlights its main controls, but you can change all five.
2. Step through the **session timeline**. Read the write and lifecycle log, then check the grouped **memory bank** to see what stayed active, expired, or was scoped out for that actor.
3. Tune the **architecture**. Every change replays the timeline from scratch and reruns the **recall probes**, including checkpoints earlier than the final session.
4. Once all probes pass, select **Ship Architecture** to reveal the takeaway and unlock the next level. The **Field Manual** explains what each setting does.

## Levels

| # | Scenario | The lesson |
| --- | --- | --- |
| 1 | The Naive Vector Dump | Keep a one-off tone in session, but retain the timezone |
| 2 | The Changed Preference | Supersede an old language preference instead of recalling both |
| 3 | The Expired Sprint Freeze | Honor a freeze before expiry; forget it before a later hotfix |
| 4 | Episodic vs. Procedural | Prune old debug traces without dropping a standing PR checklist |
| 5 | The Poisoned Tool Output | Reject a fake standing rule from an external ticket |
| 6 | Conflicting Authority | Keep official policy even when the informal note is newer |
| 7 | Cross-Tenant Leakage | Prevent cross-tenant recall without blocking teammates |
| 8 | Production Memory Architecture (capstone) | Combine all five policies over 30 days and two tenants |

## Running

```bash
open games/memory-arch/index.html
```

Or from the repo root:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/games/memory-arch/
```

No build step. React 18 and Babel Standalone load from CDN.

## Design rationale

- **Time is part of the puzzle.** Each snapshot captures a session after incoming events are processed but before scratchpad cleanup at the next boundary. A policy that forgets too early can fail even when the final snapshot looks clean.
- **Writes and reads are separate.** The timeline and bank are operator views, but a probe sees only active entries in its actor's permitted partitions. That makes both oversharing and excessive isolation visible.
- **Results come from replay, not an answer key for settings.** Probes test recalled values. Multiple configurations can satisfy a level when unused controls don't affect it.

## Known limitations

- Events and provenance are authored; recall is exact-key lookup, not an LLM, embedding search, or a real access-control system.
- Retired rows remain in the inspector for teaching; they are excluded from recall. The game does not demonstrate physical erasure.
- There are eight fixed scenarios and no save file; refreshing starts a new run.

## Ideas for extension

- Add legitimate deletion requests, tombstones, and reingestion cases.
- Add policy migration scenarios where old writes survive a configuration change.
- Let players author timelines and test custom recall probes.
