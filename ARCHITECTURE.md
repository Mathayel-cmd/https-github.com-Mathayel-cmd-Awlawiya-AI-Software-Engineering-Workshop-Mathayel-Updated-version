# Architecture

How Awlawiya is put together, how a request moves through it, and how a change travels from the notebook to a verified release.

---

## 1. Components

The code is split so that each part has **one job**, and each can be tested on its own.

| Layer | File | Responsibility | Knows about HTTP? |
|---|---|---|:---:|
| API | `app/main.py` | Validates the request (`TicketRequest`), calls the use case, returns the response or the right status code | ✅ |
| Use case | `app/domain.py` | The decision rule: `score >= 0.5` → `high`, otherwise `normal` | ❌ |
| Model adapter | `app/model_adapter.py` | Reads and checks `priority.json`, then computes the score (logistic function) | ❌ |
| Settings | `app/settings.py` | Chooses the model file through `MODEL_PATH` | ❌ |
| Model artifact | `model/priority.json` | Versioned weights (`synthetic-lr-v1`, 400 synthetic rows, seed 204) | ❌ |

```mermaid
flowchart LR
    S[settings.py<br/>MODEL_PATH] --> A[model_adapter.py<br/>load + check JSON]
    J[(model/priority.json)] --> A
    M[main.py<br/>FastAPI + validation] --> D[domain.py<br/>score ≥ 0.5 → high]
    A -- LinearModel --> D
```

**Why this split matters:** `domain.py` depends only on a small `Predictor` protocol (a `version` and a `score()`), not on FastAPI or the JSON file. So `tests/test_core.py` can check the 0.5 boundary with a dummy model in milliseconds. That's exactly the test that caught the Day 3 regression.

---

## 2. Request flow

```mermaid
sequenceDiagram
    participant C as Client (ticketing system)
    participant API as main.py (FastAPI)
    participant UC as domain.py
    participant M as LinearModel

    C->>API: POST /v1/predict {hours_open, followups, service_interrupted}
    alt input breaks the contract
        API-->>C: 422 + field errors
    else model not loaded
        API-->>C: 503 "Model not ready"
    else valid and ready
        API->>UC: predict(Ticket, model)
        UC->>M: score(ticket)
        M-->>UC: 0..1
        UC-->>API: Prediction(priority, score, version)
        API-->>C: 200 {priority, score, model_version}
    end
```

**Validation:** `TicketRequest` uses `strict=True` and `extra="forbid"`, so:
- `"0"` is not accepted as a number
- `0.5` is not accepted as a count
- `1` is not accepted as a boolean
- unknown fields are rejected

All of these return **422**.

---

## 3. Settings, startup and readiness

```mermaid
flowchart TD
    E[MODEL_PATH env var<br/>default: model/priority.json] --> L{load_model at startup}
    L -- valid --> R[app.state.model = LinearModel]
    L -- "missing, not JSON or wrong shape" --> N[app.state.model = None<br/>warning logged]
    R --> OK["/health 200 · /ready 200 · /v1/predict 200"]
    N --> NR["/health 200 · /ready 503 · /v1/predict 503"]
```

- **Changing the model only changes `MODEL_PATH`.** No route or code changes. The Day 1 demo shows this by pointing at `model/unknown.json`.
- **Liveness ≠ readiness.** `/health` answers *is the process running?*; `/ready` answers *can it actually predict?* A missing or corrupt model never produces a made-up priority.
- `load_model` rejects a file that isn't JSON, isn't an object, has the wrong features or order, has no version, doesn't have exactly three weights, or has non-finite or huge numbers. The tests cover: missing file, `not JSON`, `[]`, and `{}`.

---

## 4. Runtime: container and ports

```mermaid
flowchart LR
    subgraph Host["GitHub Actions runner (host)"]
        P["127.0.0.1:8081<br/>(loopback only)"]
        subgraph Net["Compose network"]
            API["api container<br/>uvicorn :8000<br/>USER 10001"]
            SM["smoke container<br/>(short-lived)"]
        end
    end
    P -- maps to --> API
    SM -- "http://api:8000" --> API
```

| Item | Value | Why |
|---|---|---|
| Base image | `python:3.12-slim` | small, matches CI Python |
| Runs as | `USER 10001:10001` | non-root; a break-in doesn't get root in the container |
| Image title | `Awlawiya Priority Service` (OCI label) | identifies the image; checked in CI |
| Container port | **8000** | unchanged since Day 1 |
| Host port | **127.0.0.1:8081** (`${API_PORT:-8081}`) | only reachable from the machine itself |
| Model inside | `/service/model/priority.json` | `MODEL_PATH` default in Compose |
| Not in the image | tests, caches, `.env`, venvs (`.dockerignore`), the notebook | smaller image, nothing local leaks in |

**Build vs run:** `RUN pip install` happens once, when the image is built. `CMD` starts uvicorn each time a container starts.

**Waiting for readiness:** the `api` healthcheck runs `smoke.py --ready-only` every 2 s (up to 20 retries). `smoke` depends on `api: service_healthy`, so the full HTTP check only runs once `/ready` is 200. If the healthcheck asked for a wrong path (e.g. `/does-not-exist`), `api` would never become healthy and the run would stop at readiness, even with uvicorn running.

`.env.example` documents `API_PORT=8081` and `MODEL_PATH`. Compose does not load it automatically, so the default lives in `compose.yaml`.

---

## 5. Source vs generated files

| | Where | What |
|---|---|---|
| **Source** (edited by me) | repository: `notebooks/Awlawiya.ipynb` (only the marked `# project-file` cells), `.github/workflows/workshop.yml`, `README.md`, `ARCHITECTURE.md` | the one place changes are made |
| **Generated** (by Actions) | `build/` in the runner → **`awlawiya-stage-3`** artifact | `app/`, `model/`, `tests/`, `scripts/`, Dockerfile, compose.yaml, requirements, `pyproject.toml`, `REVIEW.md` |

`tools/materialize.py` reads the notebook, writes every marked cell into `build/`, and reports the `STAGE` value, which switches CI steps on and off. Generated files are never copied back into the repository by hand.

---

## 6. Build and release path

```mermaid
flowchart LR
    A[Colab notebook] -->|"download + upload to notebooks/"| B["commit on<br/>workshop/mathayel"]
    B --> C[Verify workshop]
    C --> D["PR 1 → main<br/>+ human review"]
    D -->|merge| E[green run on main]
    E -->|tag v1.0.0| F[Publish checked image<br/>→ GHCR @sha256]
    F --> G[Temporary staging<br/>pull by digest + HTTP checks]
```

### Verify workshop (push and PR)
| Step | Runs from | Checks |
|---|---|---|
| Materialize project | Stage 1 | the notebook becomes `build/`; the stage is read |
| Compile Python source | Stage 1 (added Day 3) | `python -m compileall -q app` (syntax only) |
| Install and test | Stage 1 | `pytest`: unit, API and behaviour |
| Review quality gates | Stage 3 | `ruff check`, `ruff format --check`, `mypy` (strict), `REVIEW.md` says `accept` |
| Run Compose acceptance | Stage 2 | `docker compose up --build --wait api` + smoke |
| Verify the Day 2 port and image label | Stage 2 | live mapping `127.0.0.1:8081`, OCI title, example setting |

### On a `v*` tag
| Job | Permission | Does |
|---|---|---|
| Publish the checked image | `packages: write` | pushes the verified image to GitHub Container Registry and records its digest |
| Run published image in temporary staging | `packages: read` | a **fresh** job pulls the image **by `@sha256` digest** (not by name or cache), starts it and runs the HTTP checks; the container is removed afterwards. There is no public endpoint. |

Verification itself only needs `contents: read`. The workflow uses GitHub's built-in token; no personal token is created or stored.

### Three different IDs
| ID | Identifies | Example |
|---|---|---|
| Commit SHA | the source code | `59e0513` |
| Tag | the release name pointing at one commit | `v1.0.0` |
| Image digest | the exact image content that ran | `ghcr.io/…@sha256:…` |

---

## 7. What CI proves, and what it doesn't

**Proves (for that commit):** the contract holds, the threshold is right, broken models give 503 and not fake answers, the container builds and answers over real HTTP on the expected port, and (on release) the published image is the one that passed.

**Doesn't prove:** model accuracy or fairness on real tickets, behaviour under real traffic, authentication, monitoring, or model drift. These would need to be addressed before any production use.
