<div align="center">

# NitroTemplate

<p><strong>High-performance, containerized TypeScript backend template powered by Nitro v3, Bun, and Model Context Protocol (MCP) tooling.</strong></p>

[![Nitro CI](https://github.com/shba007/nitrotemplate/actions/workflows/integrate.yml/badge.svg)](https://github.com/shba007/nitrotemplate/actions/workflows/integrate.yml)
[![Nitro CD](https://github.com/shba007/nitrotemplate/actions/workflows/deploy.yml/badge.svg)](https://github.com/shba007/nitrotemplate/actions/workflows/deploy.yml)
[![BetterStack Uptime](https://uptime.betterstack.com/status-badges/v3/monitor/10aqw.svg)](https://shirsendu-bairagi.betteruptime.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/shba007/nitrotemplate/blob/main/LICENSE)
[![Bun Engine](https://img.shields.io/badge/bun-%5E1.2.9-black?logo=bun)](https://bun.sh)
[![Node Engine](https://img.shields.io/badge/node-%5E22.11%20%7C%7C%20%5E24.14-green?logo=node.js)](https://nodejs.org)

</div>

---

`NitroTemplate` is a production-ready starter template for building modern, lightweight TypeScript backend services. Built on [Nitro v3](https://nitro.build) with [Rolldown](https://rolldown.rs) bundling and native [Bun](https://bun.sh) support, it features first-class AI integration via [nitro-mcp-toolkit](https://github.com/nuxt-modules/mcp-toolkit) to expose Model Context Protocol (MCP) servers alongside standard REST APIs. It is packaged with sub-millisecond Rust linting and formatting via Ox tools, automated pre-commit secret scanning, and multi-stage Docker containerization ready for Docker Swarm and GitHub Container Registry (GHCR).

### Features

- ⚡️ **Nitro v3 & Rolldown Engine** — Ultra-fast builds producing compact runtime bundles (~224 kB) with instant cold starts on Node and Bun.
- 🤖 **Native Model Context Protocol (MCP)** — Auto-discovers tools, resources, and prompts under `server/mcp/` and serves MCP over HTTP/SSE at `/mcp` with dual-era (2026-07-28 & 2025) client compatibility.
- 🦀 **Sub-Millisecond Ox Toolchain** — Lightning-fast linting with `oxlint` (130+ rules) and formatting with `oxfmt`, replacing slower legacy JavaScript linters.
- 🔒 **Automated Secret Detection & Hooks** — Husky-managed pre-commit scans with `gitleaks` and commit message linting via Commitlint (`@commitlint/config-conventional`).
- 🐋 **Production-Ready Multi-Stage Docker** — Multi-stage Alpine Bun image (`oven/bun:1-alpine`), with pre-configured Docker Compose for development and Docker Swarm stack deployments for production.
- 🪄 **Full CI/CD Pipeline** — GitHub Actions for automated integration checks, automated PR version bumps via `changelogen`, provenance attestations, and GHCR multi-platform publishing.

---

## Getting Started

### 1. Scaffold a New Project

Clone the template into a new directory using `giget`:

```bash
# Using Bun (recommended)
bunx giget@latest gh:shba007/nitrotemplate my-project

# Using npm / npx
npx giget@latest gh:shba007/nitrotemplate my-project

# Using pnpm
pnpm dlx giget@latest gh:shba007/nitrotemplate my-project
```

Alternatively, clone directly with Git:

```bash
git clone https://github.com/shba007/nitrotemplate.git my-project
cd my-project
```

### 2. Install Dependencies

```bash
bun install --frozen-lockfile
```

> **Runtime Requirements:**
>
> - **Bun**: `^1.2.9` (default package manager: `bun@1.4.5`)
> - **Node.js**: `^22.11.0 || ^24.14.0` (supported when running with Node)
> - **pnpm**: `^9.15.0 || ^10.2.0 || ^11.0.0` (optional)
> - **External CLI**: [gitleaks](https://github.com/gitleaks/gitleaks) (for pre-commit secret scanning)

### 3. Configure Environment

Copy the example environment configuration:

```bash
cp .env.example .env
```

For production or container execution, create `.env.prod`:

```bash
cp .env.example .env.prod
```

### 4. Start Development Server

```bash
bun run dev
```

The Nitro development server starts at `http://localhost:3000`.

---

## Template Customization Checklist

When creating a new application from this template, update the following placeholders:

| File                           | Setting                      | Default in Template                                  | Recommended Value                          |
| ------------------------------ | ---------------------------- | ---------------------------------------------------- | ------------------------------------------ |
| `package.json`                 | `"name"`                     | `"nitrotemplate"`                                    | Your project name                          |
| `package.json`                 | `"description"`              | `"Nitro + Typescript Template"`                      | Your project description                   |
| `package.json`                 | `"author"`                   | `"Shirsendu Bairagi ..."`                            | Your name and email                        |
| `package.json`                 | `"repository.url"`           | `"git+https://github.com/shba007/nitrotemplate.git"` | Your repository URL                        |
| `package.json`                 | `"scripts.docker:build"`     | `-t nitrotemplate:dev`                               | `-t <your-app>:dev`                        |
| `package.json`                 | `"scripts.docker:start"`     | `--name nitrotemplate-dev ... nitrotemplate:dev`     | `--name <your-app>-dev ... <your-app>:dev` |
| `docker-compose.yml`           | `name`                       | `'nitrotemplate-dev'`                                | `'<your-app>-dev'`                         |
| `docker-compose.prod.yml`      | `services.app.image`         | `ghcr.io/shba007/nitrotemplate:latest`               | `ghcr.io/<your-org>/<your-app>:latest`     |
| `docker-compose.prod.yml`      | `volumes.nitrotemplate_data` | `nitrotemplate_data`                                 | `<your-app>_data`                          |
| `docker-compose.prod.yml`      | `driver_opts.device`         | `/root/nitrotemplate/data`                           | `/root/<your-app>/data`                    |
| `.github/workflows/deploy.yml` | Repository Variables         | `vars.USERNAME`, `vars.SITE_URL`                     | Set in GitHub Repository Variables         |

---

## Architecture & Endpoints

The server mounts both traditional HTTP API endpoints and Model Context Protocol (MCP) endpoints simultaneously.

```
server/
├── api/
│   └── health.ts          # REST endpoint: GET /api/health
└── mcp/
    └── tools/
        └── health.ts      # MCP tool: "health" served at POST /mcp
```

### 1. REST API: `GET /api/health`

Returns application operational status, container node identifier, and version information.

- **File:** [`server/api/health.ts`](file:///server/api/health.ts)
- **Method:** `GET`
- **Path:** `/api/health`
- **Response Format:** JSON

```bash
curl -s http://localhost:3000/api/health
```

**Response Payload:**

```json
{
  "status": "OK",
  "version": "0.1.1",
  "buildTime": "2026-10-15T17:16:40.042Z",
  "node": "nitrotemplate-app-1"
}
```

_Note: `node` resolves from `process.env.HOSTNAME` (fallback: `'unknown-node'`). `version` and `buildTime` populate from `NITRO_APP_VERSION` and `NITRO_APP_BUILD_TIME`._

### 2. MCP Server: `/mcp`

The server integrates [nitro-mcp-toolkit](https://github.com/nuxt-modules/mcp-toolkit), which automatically scans definitions under `server/mcp/` and mounts an MCP server at `/mcp` with HTTP and SSE transports.

- **Endpoint:** `/mcp`
- **Supported Transports:** JSON-RPC over HTTP (`POST /mcp`) and Server-Sent Events (`GET /mcp`)
- **Protocol Versions:** Dual era (negotiates modern `2026-07-28` and legacy `2025` revisions)

#### Discover Available Tools (`tools/list`):

```bash
curl -s -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'
```

**Response Payload:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "health",
        "title": "Health",
        "description": "Get health, version, buildtime, and node",
        "inputSchema": {
          "type": "object"
        }
      }
    ]
  }
}
```

#### Execute the `health` Tool (`tools/call`):

```bash
curl -s -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {"name": "health", "arguments": {}}}'
```

**Response Payload:**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\n  \"status\": \"OK\",\n  \"version\": \"0.1.1\",\n  \"buildTime\": \"2026-10-15T17:16:40.042Z\",\n  \"node\": \"nitrotemplate-app-1\"\n}"
      }
    ]
  }
}
```

### Adding New Endpoints & MCP Tools

- **Add an HTTP Endpoint:** Drop any file in `server/api/` (e.g., `server/api/hello.ts`). Nitro automatically exposes `GET /api/hello`:
  ```ts
  import { defineEventHandler } from 'nitro/h3'

  export default defineEventHandler(() => {
    return { message: 'Hello from Nitro!' }
  })
  ```
- **Add an MCP Tool:** Drop a definition file in `server/mcp/tools/` (e.g., `server/mcp/tools/calculator.ts`). Zod and Standard Schema schemas are fully supported:
  ```ts
  import { defineMcpTool } from 'nitro-mcp-toolkit'
  import { z } from 'zod'

  export default defineMcpTool({
    description: 'Add two numbers',
    inputSchema: z.object({
      a: z.number().describe('First number'),
      b: z.number().describe('Second number'),
    }),
    handler: ({ a, b }) => {
      return { sum: a + b }
    },
  })
  ```
- **Add MCP Resources / Prompts:** Place files in `server/mcp/resources/` (`defineMcpResource`) or `server/mcp/prompts/` (`defineMcpPrompt`).

---

## Environment Variables

| Variable                             | Type     | Default          | Description                                                                      |
| ------------------------------------ | -------- | ---------------- | -------------------------------------------------------------------------------- |
| `NODE_ENV`                           | `string` | `'development'`  | Environment mode (`'development'` or `'production'`). Defined in `.env.example`. |
| `PORT` / `NITRO_PORT`                | `number` | `3000`           | Port on which the HTTP server listens.                                           |
| `HOST` / `NITRO_HOST`                | `string` | `'0.0.0.0'`      | Network interface binding.                                                       |
| `HOSTNAME`                           | `string` | `'unknown-node'` | Node/container hostname returned by the health endpoints.                        |
| `NITRO_APP_VERSION`                  | `string` | `undefined`      | Version tag injected into the runtime config at build or run time.               |
| `NITRO_APP_BUILD_TIME`               | `string` | `undefined`      | ISO timestamp of the build injected into the runtime config.                     |
| `NITRO_PRESET`                       | `string` | `'node-server'`  | Target deployment preset (`'bun'` in Dockerfile).                                |
| `SITE_URL` / `NITRO_PUBLIC_SITE_URL` | `string` | `undefined`      | Public domain / site URL used in production builds and CI.                       |

---

## Docker & Deployment

### Local Build & Test (`docker-compose.yml`)

Use `docker-compose.yml` for **local builds and testing** (builds the image from source with `build: .` and exposes host port `3500`):

1. **Build Container Image:**

   ```bash
   bun run docker:build
   ```

   _Runs: `docker build --build-arg VERSION=dev --build-arg BUILD_TIME=now -t nitrotemplate:dev .`_

2. **Run Container:**

   ```bash
   bun run docker:start
   ```

   _Runs the container in the background, maps host port `3500` to container port `3000`, and passes `.env.prod`._

3. **Or Build & Test via Docker Compose:**
   ```bash
   docker compose up --build
   ```
   _Configured in `docker-compose.yml` for local build & test (reads explicit `environment:` vars from `.env`, maps host port `3500` to container port `3000`, and includes an `/api/health` healthcheck)._

### Cloud / Production Deployment (`docker-compose.prod.yml`)

Use `docker-compose.prod.yml` for **cloud / production deployments** on Docker Swarm (pulls the prebuilt image from `ghcr.io`, uses `expose: 3000` on the `front-tier` overlay network, and includes an `/api/health` healthcheck):

1. **Initialize Swarm on Manager Node:**

   ```bash
   docker swarm init --advertise-addr <MANAGER-IP>
   ```

2. **(Optional) Join Worker Nodes:**

   ```bash
   docker swarm join --token <WORKER-TOKEN> <MANAGER-IP>:2377
   ```

3. **Create Host Data Directory & Persistent Volume:**
   The production compose file binds a local directory to `/app/data`:

   ```bash
   mkdir -p /root/nitrotemplate/data

   docker volume create \
     --name nitrotemplate_data \
     --driver local \
     --opt type=none \
     --opt device=/root/nitrotemplate/data \
     --opt o=bind
   ```

4. **Deploy the Stack:**

   Export `.env` into your shell first (Docker Swarm ignores `.env` files during `stack deploy`):

   ```bash
   set -a; source .env; set +a
   docker stack deploy -c docker-compose.prod.yml nitrotemplate
   ```

5. **Scale Services:**

   ```bash
   docker service scale nitrotemplate_app=3
   ```

6. **Verify Swarm Status:**
   ```bash
   docker service ls
   docker service ps nitrotemplate_app
   ```

---

## CI/CD Pipeline

The repository includes three automated GitHub Actions workflows:

| Workflow          | File                                                                         | Trigger                            | Actions                                                                                                                                                                                                             |
| ----------------- | ---------------------------------------------------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nitro CI**      | [`.github/workflows/integrate.yml`](file:///.github/workflows/integrate.yml) | Push to `develop` branch           | Installs dependencies, builds artifact, executes `oxlint`, formats with `oxfmt`, automatically commits code fixes, bumps version via `changelogen`, and opens a pull request.                                       |
| **Nitro CD**      | [`.github/workflows/deploy.yml`](file:///.github/workflows/deploy.yml)       | Published GitHub Release           | Builds multi-arch Docker image with QEMU/Buildx, tags with semver and commit SHA, injects `VERSION` and `BUILD_TIME`, pushes to `ghcr.io`, and signs provenance attestations via `actions/attest-build-provenance`. |
| **Nitro Release** | [`.github/workflows/release.yml`](file:///.github/workflows/release.yml)     | Push to `main` with `ci(release):` | Automatically generates release notes and creates the GitHub release tag using `changelogen`.                                                                                                                       |

---

<details>
<summary><strong>🛠️ Local Development & Scripts Reference</strong></summary>

<br>

All commands are defined in [`package.json`](file:///package.json) and executed via Bun:

| Script                 | Command                                              | Description                                                               |
| ---------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------- |
| `bun run dev`          | `nitro dev`                                          | Starts local development server with hot module reloading.                |
| `bun run build`        | `nitro build`                                        | Builds the production bundle using Nitro v3 and Rolldown into `.output/`. |
| `bun run preview`      | `nitro preview`                                      | Starts a local server to test the production build output.                |
| `bun run start`        | `node --env-file=.env.prod .output/server/index.mjs` | Runs the compiled server using Node.js with `.env.prod`.                  |
| `bun run generate`     | `nitro generate`                                     | Pre-renders static routes into `.output/public`.                          |
| `bun run clean`        | `nitro cleanup`                                      | Cleans `.nitro` cache and generated type output.                          |
| `bun run lint`         | `oxlint . --fix`                                     | Runs Rust-based Oxlint to detect and auto-fix code issues.                |
| `bun run format`       | `oxfmt . --write`                                    | Formats all source files with Oxfmt based on `.oxfmtrc.json`.             |
| `bun run detect`       | `gitleaks git --verbose`                             | Scans git repository history for leaked secrets or credentials.           |
| `bun run docker:build` | `docker build ... -t nitrotemplate:dev .`            | Builds the local development Docker image.                                |
| `bun run docker:start` | `docker run --detach ... nitrotemplate:dev`          | Runs the containerized development image in background.                   |
| `bun run prepare`      | `husky \|\| true`                                    | Configures Husky git hooks for pre-commit and commit-msg checks.          |

</details>

---

## License

Published under the [MIT](https://github.com/shba007/nitrotemplate/blob/main/LICENSE) license.
<br><br>
<a href="https://github.com/shba007/nitrotemplate/graphs/contributors">
<img src="https://contrib.rocks/image?repo=shba007/nitrotemplate" alt="Contributors" />
</a>