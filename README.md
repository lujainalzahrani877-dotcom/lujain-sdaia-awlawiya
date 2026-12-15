# Awlawiya Risk API

A FastAPI service that classifies a request as `high` or `normal` risk with the rule `score >= 0.5`. It was built across three workshop days: the API and its tests, Docker Compose packaging, and a pull-request, review and release workflow on GitHub Actions. Completed for the SDAIA Awlawiya AI Software Engineering Workshop.

## Key results

| Area | Result |
|---|---|
| `GET /health` | 200 when the process is alive |
| `GET /ready` | 200 when the model is loaded |
| `POST /v1/predict` (valid) | 200, returns `normal` or `high` |
| `POST /v1/predict` (invalid) | 422 |
| New test | `followups` above 30 is rejected |
| Compose | host port 8081 maps to container port 8000, image title label set, non-root user 10001 |
| Regression rehearsal | threshold changed to `>`: `test_threshold_boundary` failed (red), restored to `>=` (green) |
| Peer review | PR #1 reviewed by a classmate, decision recorded in `REVIEW.md` |
| Release | `v1.0.1`: checked image published to GHCR and passed temporary staging |

## What each day delivered

- **Day 1, the API:** strict Pydantic validation (`extra="forbid"`, `followups` 0-30, `hours_open` 0-720), the threshold rule in `app/domain.py`, and parametrized tests for invalid input.
- **Day 2, packaging:** Dockerfile and `compose.yaml`, with `API_PORT` read from `.env.example` and a smoke test in CI.
- **Day 3, delivery:** a deliberate regression to prove CI catches it, a human review gate (`REVIEW.md`), merge to `main`, a new release tag and staging.

## API

- `GET /health`: liveness.
- `GET /ready`: 200 with a model, 503 without one.
- `POST /v1/predict`: pr
