# Architecture | Awlawiya

## Repository source of truth

```text
lujain-sdaia-awlawiya/
├── README.md
├── ARCHITECTURE.md
├── notebooks/Awlawiya.ipynb
├── tools/materialize.py
└── .github/workflows/workshop.yml
```

## Generated Stage 3 artifact

```text
awlawiya-stage-3/
├── app/                  # API, domain rule, model adapter, settings
├── model/priority.json   # Synthetic model parameters and version
├── tests/                # Unit, HTTP integration, and model behavior
├── scripts/smoke.py
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── compose.yaml
├── pyproject.toml
└── REVIEW.md
```

## Runtime

The API listens on container port 8000 and Docker Compose publishes it on host port 8081. Predictions are served at `/v1/predict`.

## Request flow

```mermaid
flowchart LR
  Client["Client"] --> API["FastAPI: validate input"]
  API --> UseCase["Prediction use case: label rule"]
  UseCase --> Model["Model adapter: score"]
  Config["Settings: MODEL_PATH"] --> Model
  Weights["JSON model and version"] --> Model
  UseCase --> API
  API --> Response["Priority, score, model version"]
```

## Delivery flow

```text
Colab GitHub save → workshop branch commit → Actions verification → artifact
            → reviewed PR to own main → new release tag → GHCR image digest
            → fresh staging job pulls that digest and checks HTTP
```

## Explain your decisions

- **Separation:** The label rule (`score >= 0.5`) lives in the domain layer and takes a plain score, so a unit test can check it without importing FastAPI or starting Docker. That is why the threshold regression was caught by a fast unit test.
- **Failure behavior:** `/health` returns 200 as long as the process is alive, even when the model file is missing. `/ready` and `/v1/predict` return 503 in that case, so an orchestrator can tell "running" from "able to serve", and invalid input returns 422.
- **Reproducibility:** A reviewer can trace a result from the source commit to the `awlawiya-stage-3` artifact, to the model version (`synthetic-lr-v1`), and to the exact image `@sha256` digest. Staging pulls that same digest, so what was checked is what was run.
- **Limit:** The model and examples are synthetic, so they do not prove accuracy on real data, behavior under real load, or how the model drifts over time.
