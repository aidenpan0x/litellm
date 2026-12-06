<h1 align="center">
    🦀 LiteLLM (Rust)
</h1>
<p align="center">
    <b>LiteLLM AI Gateway, rewritten in Rust</b>
</p>
<p align="center">
    Open source AI gateway for 100+ LLMs. Self-hosted. Call any LLM in the OpenAI format, served by a single native binary.
</p>

<p align="center">
    <img src="https://img.shields.io/badge/rust-1.98.0-orange?logo=rust" alt="Rust 1.98.0">
    <img src="https://img.shields.io/badge/edition-2024-orange" alt="Rust edition 2024">
    <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License">
</p>

> [!IMPORTANT]
> This is an **unofficial Rust rewrite** of the [LiteLLM](https://github.com/BerriAI/litellm) AI Gateway (Proxy Server). It is **not affiliated with or endorsed by BerriAI**. It is based on upstream `main` at commit `a713ed6bab` (2026-10-31). For the official Python SDK and proxy, use [BerriAI/litellm](https://github.com/BerriAI/litellm) and [docs.litellm.ai](https://docs.litellm.ai).

---

## What is LiteLLM (Rust)

LiteLLM is an AI gateway that gives you one unified, OpenAI-compatible interface to many LLM providers: OpenAI, Anthropic, Gemini / Vertex AI, Bedrock, Azure, and more.

This repository reimplements the **AI Gateway (Proxy Server)** in Rust. The Python code is gone. The project ships:

| Component | What it is |
|---|---|
| `litellm-server` | The gateway: data plane, management API and the web console, in one binary |
| `litellm` | The command line client: login, keys, models, agent integration |
| `console/` | The admin web console (Vite + TypeScript), embedded in `litellm-server` and served at `/ui` |
| `deploy/` | Docker images, a local Docker Compose stack, a Helm chart, Terraform modules for AWS and GCP |
| `clients/` | A VS Code extension and a Terraform provider |

### Differences from the Python LiteLLM

- **No Python SDK.** There is no `import litellm`. Talk to the gateway over HTTP with any OpenAI-compatible client.
- **TOML bootstrap configuration** (`config/litellm.example.toml`) replaces `config.yaml`. Unknown keys are rejected, and the file can be validated offline.
- **PostgreSQL is required.** It is the only authority for keys, budgets and the spend ledger. Redis is optional.
- **Secrets are references.** A value written as `secret://<backend>/...` (for example `secret://file/...` or `secret://env/<VAR>`) is resolved at startup.

---

## Features

### OpenAI-compatible data plane

All under `/v1`. Among them:

- **Chat and text:** `/chat/completions`, `/completions`, `/responses` (with `/responses/{id}`, `cancel`, `input_items`, `compact`, `input_tokens`), `/messages` and `/messages/count_tokens` (Anthropic format)
- **Embeddings and ranking:** `/embeddings`, `/rerank`, `/moderations`
- **Media:** `/images/generations`, `/images/edits`, `/images/variations`, `/audio/speech`, `/audio/transcriptions`, `/audio/translations`, `/videos`, `/ocr`
- **Realtime:** `/realtime` (WebSocket), `/realtime/calls`, `/realtime/client_secrets`, `/live/sessions`
- **Files and batches:** `/files`, `/batches`, `/fine_tuning/jobs`, `/vector_stores`
- **Retrieval and search:** `/rag/ingest`, `/rag/query`, `/search`, `/indexes`
- **Agents:** `/agents`, A2A server routes, `/workflows/runs`, `/memory`, `/skills`, sandboxed harness sessions (`/harness/sessions`)
- **Guardrails:** `/guardrails/{name}/apply`
- **Provider pass-through** routes

Run `litellm-server openapi data-plane` to print the complete OpenAPI document.

### Providers

Provider adapters are grouped into crates under `crates/infra-providers-*`:

| Crate | Covers |
|---|---|
| `infra-providers-openai` | OpenAI and OpenAI-family APIs |
| `infra-providers-anthropic` | Anthropic |
| `infra-providers-google` | Gemini and Vertex AI |
| `infra-providers-aws` | Amazon Bedrock and other AWS services |
| `infra-providers-azure-ai` | Azure OpenAI and Azure AI |
| `infra-providers-compat` | OpenAI-compatible providers |
| `infra-providers-native` | Providers with their own native APIs |
| `infra-providers-media` | Image, audio and video providers |
| `infra-providers-agents` | Agent providers |
| `infra-providers-vector` | Vector store providers |

### Gateway capabilities

- **Virtual keys, teams and organizations** with budgets, rate limits and per-request spend settled in a PostgreSQL ledger
- **Routing and load balancing** across deployments, with retries, fallbacks and smart routing
- **Caching:** in-memory, semantic and object-storage caches
- **Guardrails:** local, SaaS and cloud guardrail adapters
- **MCP gateway** with OAuth, and an **A2A** client and server
- **Identity:** SSO (OIDC / SAML), SCIM provisioning, JWT
- **Observability:** Prometheus metrics, OpenTelemetry (OTLP) traces, request logs, logging and FinOps integrations, alerting
- **Admin web console** at `/ui`, plus OpenAPI documents for the management API and the data plane

---

## Quick start (Docker Compose)

The stack in `deploy/compose` runs the gateway with PostgreSQL and Redis on one machine. It is **for trying the gateway, not for production**: PostgreSQL is a single node with `postgres.durability = "single_node_dev"`.

1. Build the gateway image from the repository root:

   ```sh
   docker build --file deploy/docker/Dockerfile --tag litellm-server:0.1.0 .
   ```

2. Generate the secret files once in `deploy/compose`. No secret is checked in:

   ```sh
   cd deploy/compose
   mkdir -m 700 secrets
   openssl rand -base64 36 > secrets/litellm_master_key   # at least 32 characters
   openssl rand -base64 32 > secrets/litellm_kek_k1       # back it up: losing it loses every credential it wraps
   openssl rand -hex 16 > secrets/litellm_drain_token     # at least 16 characters
   openssl rand -hex 24 > secrets/postgres_password       # letters and digits only
   printf 'postgres://litellm:%s@postgres:5432/litellm\n' "$(cat secrets/postgres_password)" > secrets/litellm_pg_url
   chmod 444 secrets/*
   ```

3. Start the stack:

   ```sh
   docker compose up -d
   docker compose ps
   ```

   The `db-init` service creates the schema once, then the `server` service starts. The gateway listens on `127.0.0.1:4000`, and the console is at <http://127.0.0.1:4000/ui>.

See [`deploy/compose/README.md`](deploy/compose/README.md) for the security settings, the observability profile and image pinning.

### Make a request

Create a virtual key in the console. Then call the gateway with any OpenAI client:

```python
import openai

client = openai.OpenAI(api_key="<your-virtual-key>", base_url="http://127.0.0.1:4000/v1")
response = client.chat.completions.create(
    model="gpt-4o",  # a model group configured on the gateway
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)
```

```sh
curl http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer <your-virtual-key>" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-4o", "messages": [{"role": "user", "content": "Hello!"}]}'
```

---

## Build from source

Requirements:

- The Rust toolchain pinned in `rust-toolchain.toml` (1.98.0, edition 2024). `rustup` installs it automatically.
- PostgreSQL 16 to run the gateway. Compiling needs no database: the `sqlx` query metadata in `.sqlx/` is used offline (`SQLX_OFFLINE=true` in `.cargo/config.toml`).
- Node.js (see `console/.node-version`), only to rebuild the console.

```sh
# The gateway
cargo build --release -p litellm-server

# The command line client
cargo build --release -p litellm-cli
```

The binaries are `target/release/litellm-server` and `target/release/litellm`.

### Configure and run

```sh
cp config/litellm.example.toml litellm.toml
# Edit litellm.toml: postgres.url, postgres.listen_url, auth.master_key, [[kek]], ...

# Validate the file offline
./target/release/litellm-server check-config litellm.toml

# Install the schema into an empty database (a no-op when it is already installed)
./target/release/litellm-server --config litellm.toml db init

# Start the gateway (all components)
./target/release/litellm-server --config litellm.toml
```

`--role` picks the components an instance runs: `all` (the default), `data-plane` or `admin`.

### `litellm-server` commands

| Command | Purpose |
|---|---|
| *(none)* | Run the gateway |
| `check-config <file> [--seed <seed>]` | Validate a bootstrap configuration (and seed file) offline |
| `db init` | Install the schema into an empty database |
| `healthcheck [--ready]` | Exit 0 when the instance answers `/health/live` (or `/health/ready`) |
| `drain` | Call `/health/drain`, for a pre-stop hook |
| `schema-hash` | Print the hash of the database schema this binary was built for |
| `openapi [admin\|data-plane]` | Print an OpenAPI document |
| `billing-import`, `restore-gate` | Ledger and revocation replay after a point-in-time restore |

---

## Deployment

| Target | Location |
|---|---|
| Container images | `deploy/docker/Dockerfile` (gateway), `deploy/docker/Dockerfile.cli` (CLI) |
| Local trial | `deploy/compose` |
| Kubernetes | Helm chart in `deploy/helm/litellm` |
| Cloud | Terraform modules in `deploy/terraform/aws` and `deploy/terraform/gcp` |
| Monitoring | Prometheus rules in `deploy/prometheus` |

Production deployments need PostgreSQL with synchronous replication (`postgres.durability = "sync_replicated"`). See `docs/adrs/adr_013_runtime_environment_assumptions.md` and `docs/release/`.

---

## Repository layout

```text
crates/
  domain/            business rules and domain models
  app/               use cases and orchestration
  ports/             trait contracts (repositories, external services)
  infra-*/           implementations: PostgreSQL, Redis, providers, caches, identity, MCP, telemetry, ...
  api-http/          HTTP layer (data plane, management API, console routes)
  protocol/          wire formats and protocol families
  server/            the litellm-server binary
  cli/, client/      the litellm command line and its client library
  sandbox-runner/    sandbox runner for code execution and harness sessions
console/             admin web console
config/              example bootstrap configuration
scripts/schema.sql   the database schema
deploy/              Docker, Compose, Helm, Terraform, Prometheus
clients/             VS Code extension, Terraform provider
docs/                architecture decision records, release runbooks, benchmarks
tests/test_suite/    the test suite
xtask/               build and repository tooling
```

Architecture decisions are recorded in [`docs/adrs/`](docs/adrs).

---

## Testing

```sh
cargo test --release --test test_suite
```

---

## License

MIT, the same as upstream LiteLLM. See [LICENSE](LICENSE). The original LiteLLM is Copyright (c) 2023 Berri AI.

## Acknowledgements

This project is built on the design and behavior of [LiteLLM](https://github.com/BerriAI/litellm) by [BerriAI](https://github.com/BerriAI). All credit for the original project goes to its authors and contributors.
