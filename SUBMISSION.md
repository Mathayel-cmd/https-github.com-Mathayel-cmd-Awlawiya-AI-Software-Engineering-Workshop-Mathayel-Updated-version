# Awlawiya: final submission

| Field | Value |
|---|---|
| Name / trainee ID | Mathayel · _ID_ |
| Repository | https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version |
| ID of the last verified commit on `main` | _pending (after review and merge)_ |
| Final notebook | https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/blob/workshop/mathayel/notebooks/Awlawiya.ipynb |
| README | https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/blob/workshop/mathayel/README.md |
| Rubric compliance matrix | https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/blob/workshop/mathayel/docs/RUBRIC_COMPLIANCE.md |
| ARCHITECTURE.md | https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/blob/workshop/mathayel/ARCHITECTURE.md |
| Reviewed pull request | https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/pull/1 (reviewed by Bi38in: line comments on the threshold rule and the compile step; final approval pending) |
| Intended red run | https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/actions/runs/49623164481 (commit `a96c1b9`, `test_threshold_boundary` failed) |
| Green run after the fix | _add link_ |
| Compose evidence | run https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/actions/runs/49607584759 · SHA `ba02c8f` · HTTP: `PASS normal`, `PASS high`, `PASS invalid request=422` · port `127.0.0.1:8081` · title `Awlawiya Priority Service` |
| Release and tag | _not created yet: waiting for the human review before merge_ |
| Staging link and HTTP result | _not run_ |
| Full GHCR image reference (`@sha256`) | _digest not produced_ |
| Run containing `awlawiya-stage-3` | _add link (first fully green Stage 3 run)_ |
| An engineering decision I made | I kept the priority rule in `app/domain.py`, separate from HTTP and the model file. Because of that, a one-character change (`>=` → `>`) was caught by a unit test that needs no server, Docker or model (red run above). |
| A limitation to address before production | Every test uses fixed synthetic tickets, so they prove the service behaves as designed, but not that the model is accurate or fair on real tickets. There's also no authentication and no drift monitoring. |

**Notes**
- Colab couldn't link to GitHub, so I used the approved fallback (download the `.ipynb` and upload it to `notebooks/` on `workshop/mathayel`).
- Day 1 evidence: https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/actions/runs/49602779221 (commit `59e0513`, 10 passed).
- If something is still pending at submission time, it's because the review hasn't happened yet, not because the service failed.

**Five-point check before sending**
- [x] The service runs and returns the expected cases (200 / 422 / 503)
- [x] The Compose run proves the result, the port and the title
- [ ] The tested version and the release match the correct commit (_after merge and tag_)
- [x] There is evidence of a human review (PR #1, Bi38in's comments; record `accept` after approval)
- [ ] The reviewer can open every link and the artifact
