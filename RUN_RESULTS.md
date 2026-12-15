# Reference results

## Observed locally

| Check | Result |
|---|---|
| Day 1 starter | 7 tests passed before adding your own validation case. |
| Day 1 request example | 200; `priority: normal`, `score: 0.004084`, `model_version: synthetic-lr-v1`. |
| Day 1 contract errors | Wrong follow-up type → 422. Missing model → ready 503 while health remains 200. |
| Days 2 and 3 starter | 12 tests passed; adds deterministic behavior, readiness and degraded service checks. |
| Real HTTP on local Uvicorn | Normal and high both passed with the correct model version; missing fields returned 422. This is not a Docker or hosted staging result. |
| Day 3 review tools | Ruff checks and formatting passed; mypy reported no errors across 5 app source files. |
| Controlled failure and repair | Replacing `>= 0.5` with `> 0.5` caused one threshold test to fail. Restoring it returned to 12 passes. |
| Slide-to-lab targets | 60 links checked against the cell IDs in the notebook file. |
| Optional autosync logic | Local simulated services: matching initial state, output-only no-op, one source commit, repeat no-op, conflict protection. Not a live Google/GitHub test. |

Learners may have more tests after adding a case. Judge by the results and evidence, not an exact total.

## Expected, not yet verified in a learner account

- A learner can attach Colab to the correct repository, reopen their Drive copy, and commit the same notebook to their workshop branch.
- Compose runs on a GitHub-hosted runner and prints both priority classes and `PASS invalid request=422`.
- GHCR publishes an image digest and the fresh staging job pulls and checks that exact image.
- A reviewer with approved access can open the package, PR, workflow and final artifact.
- The optional Apps Script can read the Drive file format and write to the chosen branch after authorization. Begin with the built-in Colab save unless this pilot succeeds.
