# Awlawiya | Ticket Priority Service

> Turning a ready-made model into a service someone else can run, test, review and trust.

Awlawiya is a small FastAPI service. It receives a synthetic support ticket and suggests a priority, **`normal`** or **`high`**, using a pre-fitted logistic model. It also says honestly when it can't answer: if the model isn't usable, it reports *not ready* instead of making up a prediction.

Built across three days in the *Software Engineering Practices for AI Systems* workshop:

| Day | Focus | Status |
|---|---|---|
| 1 | Model API, contract and tests | Done |
| 2 | Docker image, Compose and readiness |  Done |
| 3 | CI gate, review and release | Done |

---

## What the service does

```
Ticketing system ──JSON──▶ API (validate) ──▶ model score ──▶ rule (≥ 0.5 → high) ──▶ priority + score + model version
```

**Users in the scenario:**
- **The ticketing system** sends the request and reads the JSON answer.
- **The support agent** uses the suggestion to order the queue; the final decision stays with them.
- **The service engineer** checks the service runs and can trace which model version gave each answer.

**Project limits:** all data is synthetic. The service doesn't connect to a real ticketing system, and doesn't assign, close or contact anyone. No model is trained here.

---

## API contract

### Request: `POST /v1/predict`

| Field | Type | Rule |
|---|---|---|
| `hours_open` | number | 0 to 720; fractions allowed |
| `followups` | integer | 0 to 30; whole numbers only (`0.5` and `"2"` are rejected) |
| `service_interrupted` | boolean | JSON `true` / `false` only (`1` is rejected) |

All three fields are required, and extra fields are rejected. Validation is strict, so nothing is silently converted.

### Response

| Field | Meaning |
|---|---|
| `priority` | `normal` or `high` |
| `score` | model output between 0 and 1 (not a calibrated confidence) |
| `model_version` | read from the model file, e.g. `synthetic-lr-v1` |

**Decision rule:** `score >= 0.5` gives `high`; otherwise `normal`.

### Endpoints

| Endpoint | Purpose | Status codes |
|---|---|---|
| `GET /health` | Is the process alive? | `200`, even when the model is missing |
| `GET /ready` | Is the model loaded and usable? | `200` ready · `503` not ready |
| `POST /v1/predict` | Validate, score and decide | `200` OK · `422` invalid input · `503` model not ready |
| `GET /openapi.json` | Machine-readable contract | `200` |

### Observed result (Day 1 demo, Colab)

Request:
```json
{"hours_open": 2, "followups": 0, "service_interrupted": false}
```
Response, **HTTP 200**:
```json
{"priority": "normal", "score": 0.004084, "model_version": "synthetic-lr-v1"}
```

In the same demo:
- `"followups": "0"` returned **422**.
- With the model path pointing to a missing file, `/health` returned **200** and `/ready` returned **503**.

### Reference cases

| Ticket | Expected |
|---|---|
| 2 h open, 0 follow-ups, not interrupted | `200` · `normal` |
| 60 h open, 7 follow-ups, interrupted | `200` · `high` |
| `followups: 0.5` | `422` |
| Model file missing or corrupt | `/health` 200 · `/ready` 503 · `/v1/predict` 503 |
| Score exactly `0.499` / `0.5` (unit test) | `normal` / `high` |

---

## How to rerun everything

### 1. In Colab (Python tests)
1. Open `notebooks/Awlawiya.ipynb` in Google Colab.
2. Use **Runtime → Run all**. The Setup cell installs pinned packages into an isolated folder.
3. Expected results:

| Cell | Expected output |
|---|---|
| Day 1 tests + demo | `10 passed`, then `200 normal`, `422`, `503` 
 <img width="1063" height="286" alt="image" src="https://github.com/user-attachments/assets/0e21e000-8ffc-4d3d-9f9d-517747e34c09" />
|
| Day 2 tests | `16 passed` 
<img width="1063" height="273" alt="image" src="https://github.com/user-attachments/assets/66bfea75-fd69-4300-be34-045e252a1569" />
|
| Day 3 checks | Ruff `All checks passed!`, `9 files already formatted`, mypy `no issues`, `16 passed` <img width="1063" height="468" alt="image" src="https://github.com/user-attachments/assets/d4c2b075-e086-4a64-bf3f-70854faba568" />
 |

### 2. In GitHub Actions (real Docker)
Every push to `workshop/**` or `main`, and every PR into `main`, runs the **Verify workshop** job. It builds the project from the notebook, compiles it, tests it, runs the quality gates (Stage 3), starts the service with Docker Compose and sends real HTTP requests to it. A `v*` tag also publishes the image and checks it in a temporary staging job.

### 3. Locally with Docker (optional)
Download the `awlawiya-stage-3` artifact from a green run, unzip it, then:
```bash
docker compose up --build --wait api        # build and wait until /ready = 200
docker compose run --rm --no-deps smoke     # real HTTP acceptance checks
curl http://127.0.0.1:8081/ready            # host port 8081 → container port 8000
docker compose down -v                      # clean up
```

---

## Tests at a glance

| Layer | File | What it proves |
|---|---|---|
| Unit | `tests/test_core.py` | the 0.5 threshold, with no server or model file |
| API | `tests/test_api.py` | 200 for a valid ticket, 422 for 8 invalid ones |
| Behaviour | `tests/test_behavior.py` | fixed normal/high cases, repeatability, 503 for 4 broken models |
| HTTP smoke | `scripts/smoke.py` | the running container answers correctly (Compose and staging) |

**Cases I added:**
- `followups: 0.5` (a fractional count)
- `followups: 31` and `hours_open: 720.5` (just past each limit)
- a `"{}"` model file (valid JSON, but no model in it)

---

## Evidence

| Evidence | Link / value |
|---|---|
| Repository | [Mathayel-cmd/…-Mathayel-Updated-version](https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version) |
| Notebook (source of truth) | [`notebooks/Awlawiya.ipynb`](https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/blob/workshop/mathayel/notebooks/Awlawiya.ipynb) |
| Day 1: API tests (commit `59e0513`, 10 passed) | [Actions run](https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/actions/runs/49602779221) |
| Day 2: Compose acceptance, port 8081, image title (commit `ba02c8f`) | [Actions run](https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/actions/runs/49607584759) |
| Day 3: compile step added (commit `4e32cab`) | _add run link_ |
| Day 3: planned red run, threshold `>` (commit `a96c1b9`) | [Actions run](https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/actions/runs/49623164481) |
| Day 3: green run after the fix | _add run link_ |
| Pull request | [PR #1](https://github.com/Mathayel-cmd/https-github.com-Mathayel-cmd-Awlawiya-AI-Software-Engineering-Workshop-Mathayel-Updated-version/pull/1) |
| Review record | [`REVIEW.md`](REVIEW.md) (inside the generated project), decision: _pending_ |
| Release `v1.0.0` | _pending review → merge → tag_ |
| Published image digest | _pending_ (`ghcr.io/...@sha256:...`) |
| Staging HTTP check | _pending_ |
| `awlawiya-stage-3` artifact | _pending_ |

**Day 2 Compose evidence (from the Actions log):**
```
Container build-api-1 Healthy
PASS prediction=normal model=synthetic-lr-v1
PASS prediction=high model=synthetic-lr-v1
PASS invalid request=422
PASS host address=127.0.0.1:8081
PASS OCI title=Awlawiya Priority Service
```

**Day 3 planned failure (from the Actions log):**
```
FAILED tests/test_core.py::test_threshold_boundary - AssertionError: assert 'normal' == 'high'
```

---

## Engineering decision and limitation

**Decision:** I kept the priority rule in `app/domain.py`, separate from HTTP and from the model file. That's why a one-character change (`>=` → `>`) was caught by a tiny unit test that needs no server, no Docker and no model.

**Limitation before production:** every test uses fixed synthetic tickets. They show the service behaves as designed, but they don't prove the model is accurate or fair on real tickets. The service also has no authentication, no rate limiting and no monitoring for model drift.

---

## Project layout

```
notebooks/Awlawiya.ipynb       ← the only source I edit (marked "project-file" cells)
.github/workflows/workshop.yml ← CI/CD: verify, publish, staging
README.md / ARCHITECTURE.md    ← this documentation
(generated by Actions into the awlawiya-stage-3 artifact)
  app/  model/  tests/  scripts/smoke.py
  Dockerfile  compose.yaml  .dockerignore  .env.example
  requirements*.txt  pyproject.toml  REVIEW.md
```

The generated files are never copied into the repository by hand. Changes happen in the notebook cells.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the request flow, ports and release path.

---

## Working notes

- **Branch:** `workshop/mathayel` → PR into `main`.
- **Saving:** Colab couldn't connect to GitHub, so I used the approved fallback: download the `.ipynb`, then upload it to `notebooks/Awlawiya.ipynb` on my branch. Each upload is a commit and starts Actions.
- No tokens, keys or personal data are stored in the notebook, the repo or the image.

- ## Repository structure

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
## Interpretation and limitations

Keeping the priority rule in its own file meant a one-character bug (`>=` → `>`) was caught instantly by a small unit test. The service keeps its contract, rejects bad input with 422, and reports "not ready" instead of guessing when the model is missing. However, all tests use synthetic tickets, so they don't prove the model is accurate or fair on real data. There's also no authentication or monitoring yet. Awlawiya only suggests a priority; the final decision stays with the support agent.

## Program

Built in the Artificial Intelligence Engineering program, delivered by SDAIA, as part of the course *Software Engineering Practices for AI Systems* by Meaad Saad Al-Marri. Over three days I turned a ready-made model into a service: an API on Day 1, Docker on Day 2, and CI, review and release on Day 3.

Training-program reference: https://github.com/SDAIAAcademy.

