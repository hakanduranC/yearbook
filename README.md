# Yearbook

An event photo album that guests can join with a QR code. Open the link on a phone, upload photos without an account, and watch the gallery fill as each image is processed.

[Try it locally](#run-with-docker) · [System design](docs/SDD.md) · [Upload sequence](docs/diagrams/seq-upload.png) · [OpenAPI contract](packages/openapi/openapi.yaml)

## From upload to gallery

The browser uploads directly to object storage using a signed URL. A Go API queues the work in PostgreSQL, and Python workers generate thumbnails, read metadata and group duplicates. The TypeScript client receives server-sent events as each image becomes available. Uploads larger than 64 MiB can resume in parts.

[Ingestion pipeline](docs/diagrams/ingest-pipeline.png) · [Data model](docs/diagrams/er-diagram.png) · [Search assistant](docs/diagrams/seq-agent.png)

## Services

| Path | What | Runs as |
|---|---|---|
| `apps/api` | Go API: auth, events, uploads, media, likes, zip, live updates | `:8080` |
| `apps/worker` | Python workers: light pipeline (variants, HEIC, EXIF, video, hashes, dedupe, imports) and ML pipeline (faces, embeddings, quality, captions, age, clustering); ML server for text search | background, `:8090` |
| `apps/web` | TanStack Start web app: landing, upload, gallery, lightbox, people, search and assistant, home, your year, manage, import | `:3000` |
| `apps/agent` | LangGraph chat assistant: talks to the API's tools over MCP and to OpenAI; keeps conversations in Postgres | `:8091` |
| `apps/sandbox` | Runs assistant-written code in throwaway, network-less containers | `:8092` |
| `packages/openapi` | The contract; Go stubs and TypeScript types are generated from it | |
| `infra` | Compose, migrations, S3 init, Caddy configs | |

## Run with Docker

Start the local stack with Docker Compose v2.

```sh
git clone https://github.com/hakanduranC/yearbook.git
cd yearbook
docker compose -f infra/compose.yaml --profile app up --build -d
```

Open [the local gallery](http://localhost:8000). To create a sample event, run the seed command below.

```sh
docker compose -f infra/compose.yaml --profile app run --rm --entrypoint /app/ybctl api seed --fixtures /fixtures
```

It prints the event link and a sign-in link for the demo host.

**Email in development never reaches a real inbox.** Every magic link lands in Mailpit at http://localhost:8025; open the newest message there and click the button. Production uses a real SMTP provider (Resend, Postmark) through `SMTP_HOST`, `SMTP_PORT` and `SMTP_FROM`; no code changes.

What runs: Postgres with pgvector, SeaweedFS as the S3 store (`:8333`), Mailpit, the API, two worker processes, the web server, and a Caddy gateway on `:8000` that serves the web app and routes `/api` to the API so cookies stay on one origin.

Stop with `docker compose -f infra/compose.yaml --profile app down` (add `-v` to wipe data).

## Develop on the host

Services run in Docker, the three apps run on your machine with hot reload. Toolchains are pinned per project by [mise](https://mise.jdx.dev), so you do not install Go, Node or Python yourself.

1. Install mise once: `curl https://mise.run | sh` (or `sudo pacman -S mise` / `brew install mise`), and activate it in your shell as the installer prints. Docker must be running.
2. In the repo:

```sh
mise install            # Go 1.27, Node 26, pnpm, Python 3.12, uv, sqlc, goose, air
cp .env.example .env    # dev defaults, loaded automatically by mise
mise run up             # Postgres, SeaweedFS (+ bucket init), Mailpit
mise run migrate        # applies infra/migrations to the dev database
pnpm install            # web workspace
mise run gen            # Go + TypeScript code from openapi.yaml and the sqlc queries
cd apps/worker && uv sync && cd ../..
```

3. One terminal per process (a tmux session works well):

```sh
mise run api            # http://localhost:8080, hot reload; Swagger UI at http://localhost:8080/api/docs
mise run worker         # light pipeline: variants, dedupe, imports
mise run ml-worker      # faces, embeddings, quality, captions, age, clustering (downloads models on first run)
mise run ml             # text-embedding server for search, :8090
mise run agent          # chat assistant, :8091 (needs OPENAI_API_KEY in .env to answer)
mise run sandbox        # assistant code execution, :8092 (needs Docker)
mise run web            # http://localhost:3000, proxies /api to the API
```

Only `api`, `worker` and `web` are needed for uploading and browsing. The others switch on people, search, the assistant and its tools.

4. Seed a demo event with the fixture photos and open the printed link:

```sh
mise run seed
```

Sign in via the printed link (or any email: the magic link is in Mailpit at http://localhost:8025 and also in the API log).

### Everyday commands

| Command | Does |
|---|---|
| `mise run test` | Go, Python and web unit and integration tests |
| `mise run test:system` | System tests over HTTP and SSE against the running stack (`BASE_URL`, default :8000) |
| `mise run lint` | go vet, ruff, tsc + biome |
| `mise run gen` | regenerate after editing `openapi.yaml` or a `.sql` query |
| `mise run ci` | what GitHub Actions runs |
| `cd apps/web && pnpm test:e2e --project=pixel-7` | Playwright with a mocked API; `E2E_LIVE=1` to hit the real stack |
| `cd apps/web && node scripts/screenshots.mjs <slug>` | phone-sized screenshots of the key screens into `test-results/screens` |
| `cd apps/api && go run ./cmd/ybctl magic you@example.com` | print a sign-in link without email |
| `docker compose -f infra/compose.yaml --profile proxy up -d caddy` | optional single-origin proxy at :8000 for the host setup |

### Ports

| Port | Service |
|---|---|
| 3000 | web (host dev) |
| 8080 | API |
| 8000 | Caddy gateway (containers) or optional dev proxy |
| 8333 | S3 (SeaweedFS), public bucket readable, private bucket presigned only |
| 8025 / 1025 | Mailpit UI / SMTP |
| 5432 | Postgres (`yearbook` / `yearbook`, DBs `yearbook`, `yearbook_test`, `yearbook_test_worker`) |

## Testing

| Level | Where | Command |
|---|---|---|
| Unit | each app | `go test ./...`, `uv run pytest -m "not ml"`, `pnpm test` |
| Integration | API (real Postgres + S3), worker (real models with `-m ml`), agent (real Postgres checkpointer, fake model and MCP), sandbox (real Docker) | `mise run test` |
| System | `tests/system`: real HTTP, SSE, mail, storage and workers through the gateway; browser flows with `cd apps/web && E2E_LIVE=1 pnpm test:e2e` | `mise run test:system` |

## Project status

The local stack supports event creation, guest uploads, live galleries, albums, access controls, photo search and a chat assistant. The [delivery plan](docs/SDD.md#12-delivery-plan) lists the remaining launch work.

See the [development conventions](docs/CONVENTIONS.md) and [diagram generator](docs/diagrams/build.py) for implementation details.
