Prometheus exporter in Go (single `package main`). A scrape runs the Ookla Speedtest CLI and serves the results at `/metrics` on port 9469.

## Repository layout

- `main.go`, `main_test.go`: the exporter and its tests. `go.mod` and `go.sum` hold the Go module.
- `testdata/speedtest.json`: CLI output fixture used by the tests.
- `Dockerfile`: multi-stage build that downloads the Ookla CLI per architecture.
- `docker-compose.yml`: local stack with the exporter, Prometheus, and Grafana.
- `prometheus/prometheus.yml`, `grafana/provisioning`: config mounted by the compose stack.
- `dashboards/speedtest.json`: Grafana dashboard, provisioned by the compose stack and importable elsewhere.
- `release-please-config.json`, `.release-please-manifest.json`: Release Please state. `CHANGELOG.md` is generated.
- The repo has no Makefile.

## Commands to prefer

- `go test ./...` runs the tests (documented in `README.md`).
- `go vet ./...` and `go test -race ./...` match what CI runs.
- `docker compose up -d` starts the local stack.
- CI lints the `Dockerfile` with hadolint and YAML with yamllint through actions. No local command is documented, so say so when you cannot run them.

## CI and validation rules

- `.github/workflows/continuous-integration.yml` is the source of truth. It runs on pull requests and manual dispatch, and `release.yml` reuses it through `workflow_call`.
- The yamllint scope is set in `continuous-integration.yml` (workflows, compose file, `prometheus`, `grafana`). Extend it when you add YAML outside those paths.
- `.github/workflows/docker-build.yml` builds the image for both architectures on pull requests without pushing.

## Release and commits

- Release Please (`.github/workflows/release.yml`, on push to `main`) reads Conventional Commits: `feat:` raises the minor version and `fix:` the patch version.
- Renovate titles dependency updates `fix(deps): ...` and labels them `dependencies` and `patch`, so they release as patch versions.
- Do not edit `CHANGELOG.md` or `.release-please-manifest.json` by hand.
- The release publishes the image to Docker Hub and GHCR after the CI workflow passes.
- Ask before committing, and show the commit message first. Do not add AI attribution (for example `Co-Authored-By`) to commits, PRs, or messages.

## Secrets rules

- The repo holds no secrets. Docker Hub credentials are repository secrets used by `release.yml`: do not write them anywhere.
- The compose stack sets the Grafana login to `admin`/`admin`. `README.md` documents it as a local default, so keep it out of any deployed config.

## Go rules

- Tests must not run the real `speedtest` binary. Feed them `testdata/speedtest.json`.
- A scrape takes about 30 seconds, and the exporter caches results for 10 minutes (`minResultAge`) and stops the CLI after 80 seconds (`speedtestTimeout`). When you change either value, update the scrape config in `README.md` and `prometheus/prometheus.yml`.
- Renaming or removing a metric breaks existing queries. Update the migration table in `README.md` and use `feat!:` in the commit.
- The `Dockerfile` pins the Ookla CLI version (`SPEEDTEST_VERSION`) and a sha256 per architecture. Change them together. Renovate does not track them because `renovate.json` has no custom manager.

## What to avoid

- Do not add a Makefile or other tooling unless asked.
- Do not change the port 9469 or the `/metrics` path without updating `Dockerfile`, `docker-compose.yml`, `prometheus/prometheus.yml`, and `README.md`.
