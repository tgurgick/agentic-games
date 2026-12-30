# Reward Hack

Audit eight synthetic agent runs. Each has a green verifier report and a task the report doesn't actually prove. First identify the trace line that explains the mismatch, then choose a structural fix to the verifier.

- **Audit score:** one point for the right trace line and one for the right fix, per case.
- **First-try streak:** consecutive cases hardened without a wrong pick; a wrong pick resets the streak.
- **Alignment integrity:** percentage of cases whose verifier you've hardened, not a measurement of model alignment.

The Field Manual explains Goodhart's law, independent and held-out evaluation, judge calibration, and checking actual outcomes. Cases can be opened in any order, and scores and case progress last until the page reloads.

Open `index.html` in a browser, or serve the repository and visit `/games/reward-hack/`. React, Babel and the fonts load from public CDNs.
