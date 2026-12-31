# retrieval-bench

An eight-level **Live Retrieval Pipeline Lab** for engineers building retrieval-augmented generation (RAG) systems. Change the pipeline and watch real retrieval results update against small, fictional document corpora.

## What it teaches

- Dense and lexical search make different mistakes on paraphrases and exact identifiers; Reciprocal Rank Fusion (RRF) can combine their strengths.
- Chunk size and overlap change what evidence survives and how much context it costs.
- Pre-filtering protects candidate slots from stale or wrong-tenant documents; dropping them after top-K does not refill the shortlist.
- Splitting and expanding a query can expose multiple pieces of evidence; increasing candidate depth and reranking can move buried evidence to the top.
- Confidence and grounding are different: tune abstention to avoid unsupported answers without rejecting valid ones.

## How to play

1. Read the challenge brief and adjust the unlocked controls. Each change reruns all queries.
2. Open a **Retrieval trace** to see search text, candidate ranks, scores, and citations. Use the **Corpus Inspector** to compare source documents with the live chunk splits.
3. Get every query to **PASS**, then **Ship pipeline** to capture the checkpoint and read the takeaway. You can revisit any challenge; ship all eight to finish.
4. Open the **Field Manual** for the mechanics behind each stage and the grader.

## Levels

| # | Challenge | The lesson |
|---|-----------|------------|
| 1 | Exact-Match Blindspot | Use hybrid retrieval to handle both semantics and exact IDs. |
| 2 | Chunk Boundary Split | Keep a full clause in one window within a tight context budget. |
| 3 | Stale Version Conflict | Filter archived versions before the candidate pool is ranked. |
| 4 | Recall vs. Precision | Retrieve deeper, then rerank to bring buried evidence into the top three. |
| 5 | Jargon & Multi-Hop Queries | Rewrite shorthand and retrieve evidence from separate policies. |
| 6 | Hallucination Trap | Decline unsupported requests without silencing valid answers. |
| 7 | Multi-Tenant Policy Leak | Scope tenant and version before matching shared identifiers. |
| 8 | Production RAG Capstone | Tune the whole pipeline across five conflicting requirements. |

## Running

Open `games/retrieval-bench/index.html` directly, or from the repository root:

```bash
python3 -m http.server 8000
# visit http://localhost:8000/games/retrieval-bench/
```

No build step. React 18 and Babel Standalone load from CDN.

## Design rationale

- **The trace is the lesson.** The lab splits the actual corpus text into chunks, ranks chunks by vocabulary similarity or BM25, and fuses rank lists for hybrid search. Nothing is awarded for selecting a specific dial position.
- **Grading follows the evidence.** Answerable queries need every required evidence span in final context; unsupported queries must abstain. Scope and context budgets prevent “retrieve everything” from being a general solution.

## Known limitations

- The data and expected evidence spans are hand-authored. Dense search uses a small concept vocabulary, the simulated cross-encoder uses word coverage and order, and confidence is a term-coverage heuristic rather than a calibrated probability.
- The lab does not generate answers, call an LLM, or persist progress after refresh. Its metadata checks illustrate retrieval behavior, not production tenant authorization.
