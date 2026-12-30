# Context Budget

Configure a production agent harness across eight constraint puzzles. Toggle transforms and watch how the context window changes. Ship only when the prompt fits, meets the cache and signal targets, and retains the evidence needed for the task.

- **Context usage:** tokens in the assembled prompt.
- **KV cache hit rate:** estimated warm-cache share, using the contiguous stable prefix before the first dynamic block.
- **Signal-to-noise:** token-weighted usefulness of loaded blocks.
- **Task integrity:** required evidence and capabilities survive the chosen transforms.

The Field Manual explains the simulator's assumptions and the techniques it models: deferred tool discovery, progressive skill loading, subagent offloading, compaction and structured scratchpads.

Open `index.html` in a browser, or serve the repository and visit `/games/context-budget/`. React, Babel and the fonts load from public CDNs.
