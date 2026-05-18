# sample-go-app

Minimal Go HTTP server used to exercise the Ownkube repo → Docker deployment flow.

## Endpoints

- `GET /` — JSON greeting with hostname + timestamp
- `GET /health` — liveness probe (`200 ok`)
- `GET /ready` — readiness probe (`200 ready`)

## Run locally

```bash
go run .
# or
docker build -t sample-go-app . && docker run -p 8080:8080 sample-go-app
```

Defaults: listens on `:8080`; override with `PORT`.
