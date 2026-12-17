# ReputeCast — Tech stack

Last verified: 2026-10-13 against go.dev, proxy.golang.org, the npm registry, Docker Hub and the GitHub releases of each project. Versions updated 2026-11-10 to match go.mod and the package.json files after Dependabot's updates (#52, #36); Go, golang.org/x/crypto and golang.org/x/text on 2026-12-16 for govulncheck's December findings, and the rest on 2026-12-17 after Dependabot's December updates (#120–#132).

Versions are minimums to start from. Upgrade within the same major version freely. Changing a major version needs a note in the PR.

## Runtime and infrastructure

| Component | Version | Notes |
|---|---|---|
| Go | **1.27.5** | `go 1.27.5` in go.mod: the first release with the fixes for GO-2026-7037, GO-2026-7038, GO-2026-7039, GO-2026-7049, GO-2026-7051 and GO-2026-7052 in net/http, its HTTP/2, mime/multipart and encoding/json, which the public pages' forms, provider webhooks, inbound mail and outgoing requests reach (1.27.3 brought GO-2026-6809's in crypto/x509). CI, the release build and the Docker image use the latest 1.27.x: setup-go sets GOTOOLCHAIN=local, so its steps ask for the newest release (`check-latest`), not the runner's cached one. |
| PostgreSQL | **18.6** (default) | Supported: **16, 17 and 18**, with all three in the CI matrix. Postgres is the only database. See "Postgres 18 notes". |
| Docker image (app) | `gcr.io/distroless/static-debian13:nonroot` | CGO is disabled, so the binary is static. |
| Docker image (DB) | `postgres:18-alpine` or `postgres:18-trixie` | Mount the volume at `/var/lib/postgresql`, not `/var/lib/postgresql/data`; the path changed in 18. |
| Mailpit (dev/test SMTP) | **1.31.5** | `axllent/mailpit` |
| MinIO (CI only: the S3 storage tests) | `cgr.dev/chainguard/minio:latest` | MinIO's own images (`minio/minio`, `quay.io/minio/minio`) can no longer be pulled since September 2026; Chainguard builds the AGPL source and publishes its latest tag freely. Any S3-compatible server works for `REPUTECAST_S3_TEST_ENDPOINT`. |
| Node.js (build only) | **24 LTS (24.21)** | Node 26 becomes LTS on 2026-10-28; switch then. Node is never needed at runtime. |
| pnpm | **12.11** | |

## Backend (Go modules)

| Purpose | Module | Version |
|---|---|---|
| Router | github.com/go-chi/chi/v5 | v5.5.0 |
| API + OpenAPI 3.1 | github.com/danielgtaylor/huma/v2 (adapter `humachi`) | v2.41.0 (since v2.40 a raw `RawBody []byte` upload gets a 5 s read deadline unless it sets one; `api.Register` gives it the server's read timeout) |
| Rate limiting (HTTP) | github.com/go-chi/httprate | v0.16.1 |
| Rate limiting (per provider) | golang.org/x/time/rate | v0.16.0 |
| Postgres driver | github.com/jackc/pgx/v5 | v5.13.0 |
| Query codegen | sqlc (CLI) | v1.31.1 |
| Migrations | github.com/pressly/goose/v3 | v3.30.2 |
| Job queue + scheduler | github.com/riverqueue/river + riverdriver/riverpgxv5 | v0.49.0 |
| Job dashboard | riverqueue.com/riverui | v0.21.0 |
| UUID (v7 primary keys) | github.com/google/uuid (`uuid.NewV7`) | v1.6.0 |
| Templates | github.com/osteele/liquid | v1.9.2 |
| Server-side MJML (API/automation sends only) | github.com/preslavrachev/gomjml | v0.13.1 (targets MJML 4.15.3) |
| AWS SES | github.com/aws/aws-sdk-go-v2 + service/sesv2 | v1.49.1 / v1.81.0 |
| AWS SES events and setup: the SNS topic SES publishes to; the SQS queue ReputeCast long-polls when nothing may reach it from the internet (review PR-4); STS for the account a key belongs to and for assuming a role | github.com/aws/aws-sdk-go-v2/service/sns + service/sqs + service/sts | v1.49.1 / v1.54.1 / v1.56.1 |
| File storage in an S3-compatible bucket (`storage.backend: s3`): products' files, lead magnets, chunked uploads and audience exports, so several web and worker replicas share them without a ReadWriteMany volume; large objects go up in parts, downloads read ranges | github.com/aws/aws-sdk-go-v2/service/s3 + feature/s3/transfermanager | v1.118.1 / v0.6.6 (pre-1.0, pinned: AWS's successor to feature/s3/manager, which is deprecated; both from the SDK release the other AWS modules above come from) |
| SMTP | github.com/wneessen/go-mail | v0.8.2 |
| Bounce mailbox (IMAP) | github.com/emersion/go-imap/v2 | v2.0.0-beta.10 (beta; isolated in one package) |
| DNS checks | github.com/miekg/dns | v1.1.74 (behind `internal/dnscheck`; see notes) |
| SMTP relay for transactional email (server, AUTH, MIME) | github.com/emersion/go-smtp + go-sasl + go-message | v0.26.0 / v0.0.0-20241020182733-b788ff22d5a6 (no tagged release) / v0.18.2 |
| SMS through AWS End User Messaging | github.com/aws/aws-sdk-go-v2/service/pinpointsmsvoicev2 | v1.43.0 |
| Phone numbers (E.164, country, type) | github.com/nyaruka/phonenumbers | v1.8.1 |
| Country and city of readers (campaign report), from an operator-supplied MaxMind DB file | github.com/oschwald/maxminddb-golang/v2 | v2.10.0 (ISC, pure Go; the file is read into memory and verified, never memory-mapped) |
| App languages: language names, plural rules, collation, currencies, Unicode normalization | golang.org/x/text | v0.45.0 |
| WebP images in imported posts (M61): decoded and stored as JPEG, or PNG when they have transparency; the standard library decodes no WebP | golang.org/x/image (`webp`) | v0.49.0 |
| Password hashing | golang.org/x/crypto/argon2 (argon2id) | v0.61.0 |
| TOTP 2FA | github.com/pquerna/otp | v1.5.0 |
| Passkeys | github.com/go-webauthn/webauthn | v0.18.2 |
| OIDC SSO + social sign-in | github.com/coreos/go-oidc/v3 + golang.org/x/oauth2 | v3.22.0 / v0.38.0 |
| Sessions | In-house: a Postgres table storing hashed tokens. (Alternative: alexedwards/scs/v2 v2.9.0 + pgxstore.) | |
| API keys | In-house: random 32-byte token with a visible prefix; only the SHA-256 hash is stored. | |
| Authorization | In-house package `internal/authz` | |
| MCP server | github.com/modelcontextprotocol/go-sdk | v1.9.1 |
| HostRepute client | github.com/hostrepute/hostrepute-go | The repo is currently private; it must be public and tagged before ReputeCast depends on it. |
| CLI | github.com/spf13/cobra | v1.10.2 |
| Config | github.com/knadh/koanf/v2 | v2.4.1 |
| Logging | log/slog (stdlib) | |
| Metrics | github.com/prometheus/client_golang | v1.25.0 |
| Tracing (optional) | go.opentelemetry.io/otel | v1.47.0 |
| Integration tests | github.com/testcontainers/testcontainers-go + modules/postgres | v0.45.0 |
| Future plugins (WASM) | github.com/tetratelabs/wazero (+ Extism go-sdk v1.7.1, re-evaluate) | v1.12.0 |
| Deferred: SAML | github.com/russellhaering/gosaml2 (not crewjam/saml, which is stale) | v0.12.0 |
| Deferred: SCIM | github.com/elimity-com/scim | untagged (pseudo-version 2026-07) |
| Server-drawn images: TrueType fonts and glyph rasterising (the email Countdown block's GIF) | golang.org/x/image (`font`, `font/opentype`, `math/fixed`) | v0.49.0. Text in five languages (Vietnamese included) is drawn on an image the server makes when an email is opened, and the standard library has no font rasteriser. The fonts are IBM Plex Mono SemiBold and IBM Plex Sans Medium TTFs (SIL OFL 1.1), embedded in `internal/countdown/fonts/` with their licence. Pulled in golang.org/x/text v0.44.0, x/sync v0.25.0 and x/sys v0.50.0. |

Dev tools:
- air v1.67.6
- golangci-lint v2.14.0
- GoReleaser v2.18.3
- sqlc and goose, pinned with `go get -tool`
- Helm v4.3.1 (the chart in `deploy/helm/reputecast` is `apiVersion: v2`, so Helm 3.8+ installs it too), kubeconform v0.8.0 and kind v0.33.0, for `make helm` and the CI `helm` job
- reuse v6.3.0 (FSFE's REUSE tool, a Python program, `pipx install reuse`): `make licenses` and the CI `licenses` job lint `REUSE.toml` against the REUSE 3.3 specification (LICENSING.md). It is installed on its own, not added to any module or package.

## Frontend (npm)

| Purpose | Package | Version |
|---|---|---|
| UI | react, react-dom | 19.3.1 |
| Language | typescript | **6.0.3** (not 7; see notes) |
| Build | vite + @vitejs/plugin-react | 8.4.2 / 6.3.1 |
| Routing | @tanstack/react-router + @tanstack/router-plugin | 1.171.x / 1.170.x |
| Server state | @tanstack/react-query | 5.108.7 |
| Tables | @tanstack/react-table | 9.3.1 (v9; shadcn data-table uses v9) |
| Styling | tailwindcss + @tailwindcss/vite | 4.3.5 |
| Components | shadcn (CLI; generated components live in our repo) | 4.21.4 |
| Forms | react-hook-form + zod | 7.93.0 / 4.6.7 |
| Charts | recharts | 3.11.3 |
| Code editors (SQL, Liquid, HTML) | @codemirror/view, @codemirror/lang-sql, @codemirror/lang-liquid, @codemirror/lang-html | 6.44.x / 6.10.0 / 6.3.4 / 6.4.12 |
| Assistant answers: Markdown with GFM tables, code highlighted with the CodeMirror languages above (owner decision D5, assistant brief) | react-markdown + remark-gfm + @lezer/highlight | 10.1.0 / 4.0.1 / 1.2.5 |
| Email composer | grapesjs + grapesjs-mjml (own thin React wrapper, not @grapesjs/react) | 0.23.9 / 1.0.8 (bundles mjml-browser ^4.18) |
| Automation canvas | @xyflow/react | 12.12.0 |
| API types | openapi-typescript (generated from the Huma OpenAPI spec) | 7.13.0 |
| API client | openapi-fetch + openapi-react-query | 0.17.0 / 0.5.4 |
| App languages: ICU messages (plurals, selects, numbers, dates) | intl-messageformat + @formatjs/icu-messageformat-parser | 12.2.1 / 3.5.23 |
| Lint | eslint + typescript-eslint + eslint-plugin-react-hooks | 10.17 / 8.75 / 7.1 |
| Unit tests | vitest | 5.1.2 |
| E2E tests | @playwright/test | 1.66.0 |

## Client SDKs (`sdk/client-*`)

Generated from the public OpenAPI document (`sdk/openapi`, `reputecast openapi --public`); see note 13.

| Purpose | Tool or package | Version |
|---|---|---|
| TypeScript client: types | openapi-typescript (dev) | 7.13.0, as web/ |
| TypeScript client: requests (the package's only runtime dependency, `^0.17.0`) | openapi-fetch | 0.17.0, as web/ |
| TypeScript client: tests | vitest + typescript + @types/node (dev) | 5.1.2 / 6.0.3 / 24.19.5, as the adapter SDK |
| Python client: generator (dev, pinned) | openapi-python-client | 0.29.1 (not 0.30: see note 13) |
| Python client: HTTP and models (runtime, the generated code's own ranges) | httpx + attrs | `>=0.23.1,<0.29.0` (0.28.1 today) / `>=22.2.0` |
| Python client: build backend | hatchling | `>=1.27` (PEP 639 license metadata; 1.33.0 today) |
| Python client: tests | pytest (dev) | 9.2.0 |
| Python client: sdist and wheel (release, and `make licenses`, which checks their license metadata) | build | 1.6.1 |
| Go client: generator (a `tool` of `sdk/client-go/go.mod`) | github.com/oapi-codegen/oapi-codegen/v2 | v2.8.2 |
| Go client: runtime of the generated code | github.com/oapi-codegen/runtime | v1.9.0 |

## Notes and decisions

1. **TypeScript 6, not 7.** TypeScript 7.0 is a native build and no longer exposes the JavaScript compiler API.
   - openapi-typescript 7.13.0 crashes with TS 7: `Cannot read properties of undefined (reading 'createKeywordTypeNode')`. We reproduced this locally (upstream issue #2841).
   - typescript-eslint 8.75 supports only `<6.1`.
   - openapi-typescript works with TS 6.0.3 (verified), but its peer range still says `^5.x`, so allow it in pnpm:
     ```json
     "pnpm": { "peerDependencyRules": { "allowedVersions": { "openapi-typescript>typescript": "6" } } }
     ```
   - Move to TS 7 when both tools support it.
2. **MJML 4, not 5.** MJML 5 has existed since 2026-04-16 (latest 5.4.1), but grapesjs-mjml 1.0.8 bundles mjml-browser 4.x and gomjml targets MJML 4.15.3. The client-side and server-side compilers must produce the same output, so we stay on MJML 4 until both sides support 5.
3. **Postgres 18 notes.**
   - Use 18 by default for its async I/O and faster upgrades, but support 16–18.
   - sqlc's parser follows the Postgres 17 grammar, so don't use 18-only SQL syntax in queries or migrations, such as `RETURNING OLD/NEW` or virtual generated columns.
   - UUIDv7 keys are generated in Go with `uuid.NewV7`, not with the Postgres 18 `uuidv7()` function, so 16 and 17 keep working.
   - Postgres 18 Docker images moved the data volume to `/var/lib/postgresql`.
4. **River is pre-1.0 (v0.49).** Pin the minor version and read the changelog before every upgrade. River's own CI tests Postgres 14–18.
5. **DNS library.** miekg/dns v1 is in maintenance mode, and v2 lives at codeberg.org/miekg/dns (still 0.x). Use v1.1.74 behind the `internal/dnscheck` interface and switch when v2 reaches 1.0.
6. **go-imap v2 is still in beta.** It's only used for the optional bounce-mailbox feature, which lives in its own package.
7. **SAML is deferred.** If it's needed later, use gosaml2. crewjam/saml has had no release since 2025-04.
8. **hostrepute-go must be public** (with a version tag) before ReputeCast imports it; otherwise public builds and contributors can't fetch it.
9. **Single binary.** `go:embed` bundles the built SPA and the goose migrations. GoReleaser builds linux/darwin/windows for amd64/arm64, plus a multi-arch Docker image.
10. **Every provider adapter** must pass the shared contract-test suite: Send, ParseWebhook (signature verification and event normalization), and Capabilities. These tests run against recorded fixtures, plus Mailpit for SMTP.
11. **Integration apps** (`integrations/`) are JavaScript and PHP projects with their own package managers. The n8n nodes are MIT and the WordPress plugin GPL-2.0-or-later, because each platform's directory requires it; the Zapier and Make apps are MIT, like everything that runs inside other people's systems (LICENSING.md). `integrations/go.mod` makes the folder a module of its own, so the server module's `./...` never reaches their installed dependencies.
12. **Forms and charts: an open question for the owner (review 2026-11 D6, FE-6).** Measured on 1 November 2026:
    - **recharts** is listed and installed but imported nowhere: every chart is hand-drawn SVG (growth, revenue, placement trends, score spread, engagement), sized for the design's exact look and its table view.
    - **react-hook-form** is used in one file (`features/audience/ContactDialogs.tsx`); every other form (several hundred fields) keeps its values in React state and shows server problems with `Field`'s `error`, which the RFC 9457 `errors[]` of the API fill.
    - **zod** is used in 67 files, nearly all for route search parameters, where it belongs.

    The recommendation is to keep zod; drop recharts (nothing to migrate); and either drop react-hook-form (move its one dialog to the state pattern the other forms use) or adopt it everywhere, not both. Nothing is removed or swapped until the owner answers (`CLAUDE.md`); until then the rule for new forms is the dominant pattern: state plus `Field` errors from the API's problem details.
13. **Client SDKs** (`sdk/client-ts`, `sdk/client-python`, `sdk/client-go`, M64). Each is generated from the public document: the 3.1 one for openapi-typescript, the 3.0 one (Huma's `Downgrade`) for the Python and Go generators, which read 3.0 best. Generated code is committed and CI fails when it differs from what `make sdks` generates; a construct a generator rejects is fixed in the Go type it comes from, never by editing the document (the first: `PushPromptStatus`, a schema name that clashed with the enum of `PushPrompt.status`, is now `PushPromptStatusChange`).
    - **openapi-python-client 0.29.x, not 0.30.** 0.30.0 (2026-11-07) moved generated clients from httpx to httpx2 (pydantic's fork, first released 2026-05); 0.29.1 has the fix for the advisory GHSA-5293-mq8x-g3xj and generates for httpx. Its generated code needs Python 3.11 (`StrEnum`; 0.29 dropped 3.10, and 3.9 and 3.10 are past their end of life), so the package needs 3.11, not the 3.9 first planned. Move to httpx2 with a later generator once it is established.
    - **oapi-codegen** is a `tool` of the Go module, which has its own `go.mod` (module `github.com/hostrepute/reputecast/sdk/client-go`, tagged `sdk/client-go/vX.Y.Z` by the release workflow), so the server module's `./...` never reaches it. A v2 server release needs the module path's `/v2` first (the workflow refuses to tag it otherwise).
    - **License**: MIT from v1.8.4 (packages 1.8.1–1.8.3 stay AGPL-3.0-only), so an application that links an SDK keeps its own license; the adapter SDK is MIT and its template MIT-0 for the same reason (LICENSING.md). Each SDK has its own `LICENSE`: PEP 639 can't reach a parent directory, and the go command copies the repository's root `LICENSE` (AGPL) into a module that has none. `make licenses` checks both, and the wheel's and sdist's `License-Expression`.
