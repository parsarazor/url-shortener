# AGENTS.md

Guidance for coding agents working in `parsarazor/url-shortener` (Go module `github.com/url-shortener`).

## Commands

### CI checks (`.github/workflows/ci.yml`)

Required check name on push to `main` and pull requests: **`Build, vet & test`** (Go `1.26.12`).

```sh
go build ./...
go vet ./...
test -z "$(gofmt -l .)"
go test -v -race ./...
go run golang.org/x/vuln/cmd/govulncheck@latest ./...
```

### Local development (`Makefile`)

- `make setup` — runs `go mod download` and copies `.env.example` to `.env` if absent.
- `make run` — `go run ./cmd/api/main.go`
- `make dev` — hot reload via `air -c .air.toml` (requires `air`).
- `make build` — builds `./build/url-shortener` and `./build/migrate` (does **not** build `./cmd/healthcheck`).
- `make build-linux` — `CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o ./build/url-shortener-linux ./cmd/api/main.go`
- `make migrate` — `go run ./cmd/migrate/main.go`
- `make seed-admin` — `go run ./cmd/migrate/main.go -seed-admin` (also supports `-admin-email`, `-admin-password`, `-admin-name`, or `ADMIN_PASSWORD`).
- `make test` / `make test-verbose` / `make test-cover` / `make test-integration` (`go test ./tests/...`).
- `make fmt` (`gofmt -s -w .`), `make vet` (`go vet ./...`), `make lint` (`golangci-lint run ./...`, optional — not in CI), `make check` (`fmt vet lint test`).
- `make clean` — removes `./build`, `coverage.out`, `coverage.html`.

### Docker & Compose

- Development (`docker-compose.yml`): `docker-compose up -d` (or `make docker-up`) starts Postgres 15 (`:5432`), API with `air` (`:8080`), and Adminer (`:8081`). Other targets: `make docker-build`, `make docker-down`, `make docker-logs`, `make docker-shell`, `make docker-db-shell`, `make docker-clean`.
- Production (`docker-compose.prod.yml`):
  ```sh
  docker compose -f docker-compose.prod.yml up -d --build
  docker compose -f docker-compose.prod.yml run --rm migrate
  docker compose -f docker-compose.prod.yml run --rm migrate \
    -seed-admin -admin-email=admin@example.com -admin-password="$(openssl rand -base64 24)"
  ```
  Startup order: `db` (waits for `pg_isready`) → one-shot `migrate` (`/app/migrate`) → `app` (`/app/main`).
- `Dockerfile.prod` builds three static `CGO_ENABLED=0` binaries (`main`, `migrate`, `healthcheck`) into a `scratch` image running as `nobody` with `HEALTHCHECK CMD ["/app/healthcheck"]`.

## Code Layout

```text
cmd/
  api/main.go           # Composition root, Fiber setup, middleware, routes, graceful shutdown
  migrate/main.go       # Schema AutoMigrate + idx_urls_user_id + optional -seed-admin
  migrate/main_test.go  # Unit tests for resolveAdminPassword
  healthcheck/main.go   # GET http://127.0.0.1:$APP_PORT/health (2s timeout) for scratch image
internal/
  config/config.go      # .env loader (godotenv), env parsing, non-dev fail-fast validation
  database/database.go  # Postgres connection (GORM, TranslateError: true), pool tuning, AutoMigrate
  model/                # GORM models (User with soft delete, URL) and request/response DTOs
  core/
    ports/              # Repository, security, shortcode interfaces + ErrNotFound / ErrAlreadyExist
    usecase/            # AuthUseCase and URLUseCase business rules
  adapter/
    security/           # BcryptHasher (DefaultCost) and JWTManager (HS256, issuer "url-shortener")
    shortcode/          # RandomGenerator delegating to internal/utils/shortcode.go
  repository/           # GORM implementations of UserRepository and URLRepository
  service/              # Compatibility facades wiring adapters to use cases; URLService owns async click queue
  handler/              # Fiber handlers: auth, url, admin, health (/health, /ready)
  middleware/           # JWT Authenticate/OptionalAuthenticate and RequireAdmin/RequireRoles
  utils/                # JSON response helpers, custom Validator/SanitizeString, crypto/rand short codes
tests/
  unit/                 # auth_service_test.go, shortcode_test.go, validator_test.go
  integration/          # auth_test.go, url_test.go (Fiber app.Test + in-memory SQLite)
```

Root config files: `.github/workflows/ci.yml`, `Makefile`, `Dockerfile`, `Dockerfile.prod`, `docker-compose.yml`, `docker-compose.prod.yml`, `.air.toml`, `.env.example`, `.gitignore`.

## Conventions

- **Go version:** `go 1.26.0`, `toolchain go1.26.12` (`go.mod`); CI pins `1.26.12` (`Dockerfile` and `Dockerfile.prod` still use `golang:1.26.11-alpine`).
- **Commit style:** short sentence-case imperative subjects (e.g., `Harden auth, add prod migrations and readiness probe, bump Go to 1.26.11`, `Bump gofiber/fiber/v2 to v2.52.9`, `Fix production-readiness review findings`), occasionally scoped (`restructure: ...`).
- **Formatting:** standard `gofmt` (`gofmt -l .` must be empty).
- **Architecture:** hexagonal ports & adapters wired through `internal/service` facades into `cmd/*/main.go`.
- **Errors & DB conflicts:** `internal/database` and integration tests enable GORM `TranslateError: true` so unique-index violations become `gorm.ErrDuplicatedKey`, mapped in repositories to `ports.ErrAlreadyExist` (and `gorm.ErrRecordNotFound` to `ports.ErrNotFound`). Short-code generation retries up to 10 times on collision instead of check-then-insert.
- **HTTP routes & responses:**
  - Probes: `GET /health` (static liveness) and `GET /ready` (DB ping with 2s timeout, returns `503` if unreachable).
  - `/api/v1/auth/register` and `/api/v1/auth/login` are public and use the stricter `authLimiter`.
  - `/api/v1/auth/me`, `/api/v1/auth/change-password`, and `/api/v1/urls/*` require JWT auth; `/api/v1/admin/*` additionally requires `middleware.RequireAdmin()`.
  - `GET /:shortCode` (302 Found) must stay registered **last** so it does not shadow API or health routes.
  - Handlers return `utils.Response` (`{success, message?, data?, error?: {code, message}}`) with string error codes (`INVALID_REQUEST`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `VALIDATION_ERROR`, `INTERNAL_ERROR`). Note: Fiber's global `customErrorHandler` in `cmd/api/main.go` returns a numeric HTTP status in `error.code` and sets `Retry-After: 60` on `429` if unset.
  - Admin pagination (`GetAllURLs`) defaults `page < 1` to `1` and `page_size < 1 || page_size > 100` to `20`.
- **Validation & auth rules:**
  - Emails are lowercased (trimmed/sanitized); URLs must use `http` or `https` with a non-empty host.
  - Passwords require at least 8 characters via `utils.Validator.ValidatePassword`; admin seeding outside `development` requires at least 12 characters and rejects denylisted values.
  - Short codes default to 6 characters from a `crypto/rand` charset excluding `0`, `1`, `i`, `l`, `o`, `I`, `L`, `O`; `IsValidShortCode` accepts length `1..10`.
- **Testing:** uses `stretchr/testify` (`assert`, `suite`, `mock`). Integration tests use `app.Test(req, -1)` against in-memory SQLite (`gorm.io/driver/sqlite`), so no Postgres instance is needed to run `go test`. Concurrent SQLite `:memory:` tests pin `sqlDB.SetMaxOpenConns(1)` so goroutines share one database.

## Gotchas & Prerequisites

- **Env vars & fail-fast validation (`internal/config/config.go`, `.env.example`):**
  - `APP_ENV` (`development`), `APP_PORT` (`8080`), `APP_BASE_URL` (`http://localhost:8080`), `ALLOWED_ORIGINS` (defaults to `*` in `development`, `APP_BASE_URL` otherwise).
  - `TRUSTED_PROXIES`: comma-separated proxy IPs/CIDRs. Empty trusts nobody; when set, rate limiters walk `X-Forwarded-For` right-to-left.
  - `DB_HOST` (`localhost`), `DB_PORT` (`5432`), `DB_USER` (`postgres`), `DB_PASSWORD` (`postgres`), `DB_NAME` (`urlshortener`), `DB_SSLMODE` (`disable`).
  - `JWT_SECRET` (fallback allowed only when `APP_ENV=development`), `JWT_EXPIRY` (`24h`, must be a positive duration).
  - `RATE_LIMIT_GLOBAL` (`300`), `RATE_LIMIT_AUTH` (`10`) — requests per minute per IP, must be positive integers.
  - `ADMIN_PASSWORD`: read by `cmd/migrate -seed-admin` when `-admin-password` is omitted.
  - Outside `APP_ENV=development`, `config.Load()` rejects empty/`"postgres"` `DB_PASSWORD`, known weak `JWT_SECRET` values, and `JWT_SECRET` shorter than 32 chars. `docker-compose.prod.yml` also passes `JWT_SECRET` to `migrate` because `cmd/migrate` calls `config.Load()`.
- **Database & migrations:** `cmd/api` and `cmd/migrate` require PostgreSQL (no SQLite runtime fallback). `cmd/api/main.go` runs `database.Migrate()` (`AutoMigrate`) on startup in addition to `cmd/migrate`.
- **Async click counting:** `service.URLService` uses one worker goroutine and a bounded channel (`clickQueueSize = 1024`). Redirects drop clicks when the queue is full instead of blocking; callers must call `urlService.Close()` to drain queued writes on shutdown.
- **CGO requirement for tests:** integration tests depend on `github.com/mattn/go-sqlite3`, so `go test -v -race ./...` needs CGO and a C compiler.
- **Known drift & quirks:**
  - `make test-unit` runs `go test ./internal/...`, which has no `*_test.go` files; unit tests live in `tests/unit/` and `cmd/migrate/main_test.go`.
  - `Makefile` uses `docker-compose` (v1), while `README.md` uses `docker compose` (v2) for production.
  - `README.md` is outdated in a few places: it mentions Go 1.21+, Viper, and `tests/mocks/`, and says core does not depend on GORM, whereas the repo uses Go 1.26 (`toolchain go1.26.12`), `godotenv`, has no `tests/mocks/`, and `internal/core/usecase/auth_usecase.go` imports `gorm.io/gorm` for `gorm.ErrRecordNotFound`.
  - `internal/utils/validator.go`: `ValidateMinLength` and `ValidateMaxLength` format bounds via `string(rune(n+'0'))`, which only works for single-digit bounds (`0`–`9`).
  - `tests/integration/url_test.go`: `TestClickCounting` sleeps 100ms and only asserts `click_count >= 0`.
  - `internal/repository/url_repository.go`: `FindByShortCode` already filters `is_active = true`; deactivated URLs return `404` on redirect.
  - `Dockerfile` installs `github.com/cosmtrek/air@latest`; keep `.env`, `build/`, `tmp/`, root `main`, `/migrate`, `url-shortener`, and `*.db`/`*.sqlite` untracked (`.gitignore`).
