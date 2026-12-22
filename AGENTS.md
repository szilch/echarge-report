# AGENTS.md

## Build and verification

- Go 1.26 is the module/CI baseline. `make build` creates the ignored `bin/echarge-report` binary and stamps `pkg/version.Version` with the exact Git tag or `dev`.
- Match CI in this order: `go build -v ./...`, then `go test -v -coverprofile=coverage.out -covermode=atomic ./...`. For a quicker check, run `go test ./...`.
- Run one package or test with, for example, `go test ./pkg/report` or `go test ./pkg/report -run '^TestService_GenerateReportData$'`.
- Tests are self-contained: HTTP/WebSocket APIs and mail sending are mocked, and PDF tests use temporary directories. No wallbox, Home Assistant, SMTP server, or real credentials are needed.
- `.github/workflows/lint-pr.yml` validates semantic PR titles; it is not a Go lint job. Use Conventional Commit-style PR titles such as `feat: ...` or `fix: ...`.
- Before editing Go code, follow the repository-local `golang-style` skill in `.agents/skills/golang-style/SKILL.md`.

## Architecture and change points

- `main.go` only calls `cmd.Execute`. Cobra commands and process-global Viper setup live in `cmd/`; reusable logic lives in `pkg/`.
- Report flow: `cmd/report.go` composes a wallbox adapter and optional car-info provider, `pkg/report` filters/aggregates sessions, `pkg/formatter` writes terminal/PDF output, then `pkg/pdf` and `pkg/mail` optionally merge attachments and send the report.
- Add wallbox and smart-home implementations behind the interfaces and factories in `pkg/wallbox` and `pkg/carinfo`. Factory auto-detection depends on both `SupportedTypes` and the branch/leaf-key detection logic, not just the constructor switch.
- Configuration keys are centralized in `pkg/config`. A key must also be added to `allowedKeys` in `cmd/config.go` to work with `config-set`, `config-get`, and `config-list`.

## Configuration and testing hazards

- Default config is `~/.echarge-report/config.yml`; `--config` selects another file. Environment variables use prefix `ECHARGEREPORT_` and replace dots with underscores: `wallbox.goe.local.apiUrl` maps to `ECHARGEREPORT_WALLBOX_GOE_LOCAL_APIURL` (not `..._API_URL`).
- Viper, Cobra commands, and command flag variables are global. Do not run tests that mutate them in parallel; reset Viper after such tests as the existing suites do.
- Several Cobra `Run` functions call `os.Exit(1)`. Do not invoke their failure paths directly in an in-process unit test; test reusable logic in `pkg/` or use a subprocess.

## Runtime and release side effects

- `status` and `report` make live network requests when run normally. Use mocks for verification and an isolated `--config` for manual checks; avoid the developer's default config and never use `--send-mail` as a smoke test.
- PDF reports are written to the current working directory. `--attach-pdfs` and `--send-mail` require `--pdf`; attachments are read from `~/.echarge-report/*.pdf` even when `--config` points elsewhere.
- `make release` creates and pushes a Git tag. Any pushed tag triggers GoReleaser, including binaries, multi-architecture GHCR images, and the Homebrew tap; never use it for build verification.
- The Dockerfile's default `local` stage builds from source, while GoReleaser uses the `goreleaser` stage with its prebuilt `echarge-report` binary. Preserve that distinction when changing Docker/release configuration.
