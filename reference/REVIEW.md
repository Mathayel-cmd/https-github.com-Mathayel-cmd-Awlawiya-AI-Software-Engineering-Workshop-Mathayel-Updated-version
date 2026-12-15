

- Contract: request fields, limits and response names in `app/main.py` match the README and
  `/openapi.json`; 200 / 422 / 503 confirmed in the D1.C demo. Evidence: <Day 1 run link>
- Failure and repair: `score > 0.5` made `test_threshold_boundary` fail (red: <red run link>);
  restoring `>=` made it pass (green: <green run link>). The test itself was not changed.
- Feedback: review requested on PR #1 on 15 Dec 2026; no reviewer comment from a friend to add fix the code.
  This section will be updated with the comment and my response once the review happens.
- Limit: the tests use fixed synthetic tickets. They prove the service behaves as designed,
  not that the model is accurate or fair on real tickets, and nothing covers auth or drift.
''')


## Repository structure

```
Awlawiya-AI-Software-Engineering-Workshop-Mathayel/
├── .github/
│   └── workflows/
│       └── workshop.yml            # CI/CD: Verify workshop · Publish image · Temporary staging
│                                   #   (+ my Day 3 "Compile Python source" step)
├── notebooks/
│   └── Awlawiya.ipynb              # ⭐ the single source of truth: every project file is a
│                                   #   marked "# project-file" cell; STAGE sets the CI stage
├── docs/
│   ├── RUBRIC_COMPLIANCE.md        # every grading item → its evidence
│   └── evidence/                   # screenshots from real Colab and Actions runs
│       ├── awlawiya-dashboard.png
│       ├── day1-*.png              # Stage 1 run · 10 passed
│       ├── day2-*.png              # Compose PASS · port 8081 · image title · 16 passed
│       ├── day3-*.png              # compile step · red run · restored run · quality gates
│       └── pr-review-*.png         # reviewer comments on PR #1
├── tools/
│   └── materialize.py              # turns the notebook cells into the build/ project
├── templates/                      # workshop README / architecture templates
├── reference/                      # reference results for comparison
├── sync/                           # workshop sync helpers
├── README.md                       # this file
├── ARCHITECTURE.md                 # components, request flow, ports, release path
├── COURSE_PLAN.md · GLOSSARY.md · INSTRUCTOR.md   # workshop material (from the template)
└── .gitignore
```

### Generated project (built by GitHub Actions → `awlawiya-stage-3` artifact)

These files are produced from the notebook on every run. They're **never copied into the repo by hand**; to change one, I edit its cell in the notebook.

```
build/
├── app/
│   ├── __init__.py
│   ├── main.py                     # HTTP layer · strict TicketRequest contract · 200/422/503
│   ├── domain.py                   # decision rule: score ≥ 0.5 → high (no HTTP)
│   ├── model_adapter.py            # loads + checks priority.json · logistic score
│   └── settings.py                 # MODEL_PATH (default model/priority.json)
├── model/
│   └── priority.json               # synthetic-lr-v1 · 400 synthetic rows · seed 204
├── tests/
│   ├── test_core.py                # unit: 0.499 → normal · 0.5 → high
│   ├── test_api.py                 # API: 1 valid (200) + 8 invalid (422)
│   └── test_behavior.py            # fixed normal/high · repeatability · 4 broken models → 503
├── scripts/
│   └── smoke.py                    # real HTTP checks (Compose healthcheck + staging)
├── Dockerfile                      # python:3.12-slim · USER 10001 · OCI title label
├── compose.yaml                    # api (127.0.0.1:8081 → 8000) + smoke · waits for /ready
├── .dockerignore                   # keeps tests, caches, .env out of the image
├── .env.example                    # API_PORT=8081 · MODEL_PATH (documentation only)
├── requirements.txt                # pinned runtime packages
├── requirements-dev.txt            # + pytest · ruff · mypy
├── pyproject.toml                  # Ruff + mypy (strict) settings
└── REVIEW.md                       # PR review record · checked by the quality gate
```
