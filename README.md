# agentic-games

A collection of interactive games and exercises for building intuition about agentic LLM systems — how they fail, how to diagnose them, and how to make them more reliable.

Each game lives in its own subfolder under `games/` and is a self-contained HTML file with no build step required.

## Games

| Game | Path | What it teaches |
| --- | --- | --- |
| **agent-debug** | [`games/agent-debug/`](games/agent-debug) | Diagnosing bad outputs in production agents. 38 scenarios across 5 difficulty tiers, including chained-fix incident response. |
| **eval-lab** | [`games/eval-lab/`](games/eval-lab) | Building evaluation infrastructure across an agent maturity ladder. Sim/tycoon loop covering 23 metrics from exact-match to multi-agent cascade analysis. |
| **lethal-trifecta** | [`games/lethal-trifecta/`](games/lethal-trifecta) | Agent security. Ship an agent without making it exploitable by breaking the lethal trifecta — private data + untrusted content + exfiltration — across 8 constraint-puzzle levels. |
| **context-budget** | [`games/context-budget/`](games/context-budget) | Context engineering. Assemble a cacheable agent prompt without losing required evidence across 8 harness puzzles. |
| **reward-hack** | [`games/reward-hack/`](games/reward-hack) | Verifier hardening. Audit 8 misleading perfect scores and choose fixes that make each verifier measure the actual task. |

## Running locally

Each game is a single `index.html` file. Open it directly in a browser:

```
open games/agent-debug/index.html
open games/eval-lab/index.html
open games/lethal-trifecta/index.html
open games/context-budget/index.html
open games/reward-hack/index.html
```

Or serve the whole repo for clean URLs (and a landing page at the root):

```
python3 -m http.server 8000
# then visit http://localhost:8000/             (landing page)
#       or  http://localhost:8000/games/agent-debug/
#       or  http://localhost:8000/games/eval-lab/
#       or  http://localhost:8000/games/lethal-trifecta/
#       or  http://localhost:8000/games/context-budget/
#       or  http://localhost:8000/games/reward-hack/
```

## Repo layout

```
agentic-games/
├── index.html              # landing page linking to every game
├── README.md
└── games/
    ├── agent-debug/
    │   ├── index.html      # the game
    │   └── README.md       # game-specific notes, design rationale
    ├── eval-lab/
    │   ├── index.html
    │   └── README.md
    ├── lethal-trifecta/
    │   ├── index.html
    │   └── README.md
    ├── context-budget/
    │   ├── index.html
    │   └── README.md
    └── reward-hack/
        ├── index.html
        └── README.md
```

## Roadmap

- [ ] Evals for `agent-debug` (scenario coverage, difficulty calibration, answer-key audits)
- [ ] Expand `eval-lab` scenario pool and add boss-fight incidents with conflicting metrics
- [ ] Sandbox/attacker modes for `lethal-trifecta`
- [x] Additional games covering other agent failure modes (skills, harness patterns, reward hacking)

## License

TBD.
