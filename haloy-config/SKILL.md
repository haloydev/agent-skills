---
name: haloy-config
description: Create, update, or validate Haloy deployment configs. Use for "create haloy.yaml", "configure Haloy deployment", "publish TCP or UDP ports on Haloy", "require mTLS", or "restore Cloudflare visitor IPs" in a Haloy project. Covers Docker builds, registry images, multiple targets, databases, and secrets. For Dockerfile creation use dockerize.
---

# Haloy Configuration

Create or edit the project's [Haloy](https://haloy.dev) deployment config. Keep unrelated settings intact, especially existing domain authentication and target overrides.

## How It Works

1. Locate the active config. Haloy searches for `haloy.json`, `haloy.yaml`, `haloy.yml`, then `haloy.toml`. Respect a custom `--config` path. Default to `haloy.yaml` for a new project.
2. Identify the requested targets and how they inherit settings. Check the Dockerfile, start command, existing image, database dependencies, and actual listeners. Use the tables below when the project leaves details open.
3. Determine which traffic goes through Haloy's HTTP proxy, which needs direct TCP/UDP access, and which stays internal. Ask only for missing decisions such as server, hostname, intended exposure, or client CA.
4. Write the smallest change that supports those requirements. Review the effective configuration of every affected target and validate it locally. A config request alone does not authorize deployment.

For field details including private registries, SOPS, 1Password, hooks and presets, consult [the configuration reference](references/config-reference.md). For complete scenarios see [examples](references/examples.md).

## Project Detection

Detect the framework to determine the default port:

| Framework | Indicator | Default Port |
|-----------|-----------|--------------|
| Next.js | `next` in package.json dependencies | 3000 |
| TanStack Start | `@tanstack/react-start` in package.json | 3000 |
| Express/Node.js | `express` in package.json or generic Node | 3000 |
| Vite | `vite` in package.json | Check the production web server |
| Django | `django` in requirements.txt or pyproject.toml | 8000 |
| FastAPI | `fastapi` in requirements.txt or pyproject.toml | 8000 |
| Flask | `flask` in requirements.txt or pyproject.toml | 5000 |
| Go | `go.mod` present | 8080 |
| Rust | `Cargo.toml` present | 8080 |
| Ruby/Rails | `rails` in Gemfile | 3000 |
| PHP/Laravel | `laravel` in composer.json | 8000 |
| Default | Unknown framework | 8080 |

Prefer the actual production listener. Check the final Dockerfile stage for a matching TCP `EXPOSE` and resolve discrepancies. A UDP or admin port is not evidence of an HTTP listener.

## Database Detection

Scan for database dependencies to determine if the project uses a database:

| Indicator | Database Type |
|-----------|---------------|
| `@prisma/client`, `prisma` in package.json | Check schema for provider |
| `drizzle-orm` in package.json | Check config for driver |
| `pg`, `postgres` in package.json | PostgreSQL |
| `mysql2` in package.json | MySQL |
| `better-sqlite3`, `sqlite3` in package.json | SQLite (no service needed) |
| `sequelize`, `typeorm` in package.json | Check config for dialect |
| `psycopg2`, `asyncpg` in requirements.txt | PostgreSQL |
| `sqlalchemy` in requirements.txt | Check config for driver |
| `django` in requirements.txt | Check settings for database |
| `prisma/schema.prisma` file exists | Check `provider` in datasource block |

**Prisma schema example** - look for the provider:
```prisma
datasource db {
  provider = "postgresql"  // or "mysql", "sqlite"
  url      = env("DATABASE_URL")
}
```

## Decision Flow

Use defaults unless a critical value is missing. Only ask the user when necessary.

### App Name

Prefer the existing name, package name, or project folder. Use letters, digits, hyphens and underscores, starting with a letter or digit. Each target needs a distinct name and defaults to its target key.

### Image Strategy

Prefer the simplest valid image configuration for the user's setup.

1. **Default local build**:
   - If a Dockerfile exists at the project root and the user did not ask for a published image, registry auth, custom Dockerfile path, custom build context, or multiple target-specific images, use the minimal Haloy config and omit `image` entirely.
   - This matches Haloy's default flow: it looks for a Dockerfile in the same directory, builds locally, and uploads to the server.

2. **Ask about image details only when needed**:
   - No Dockerfile exists
   - The user mentions an existing/published image, Docker Hub, GHCR, ECR, or a private registry
   - The Dockerfile is not in the config directory or the project is a monorepo and needs a custom build context
   - Multiple targets need different images (for example, web and worker)
   - The user explicitly wants registry push behavior or rollback/history settings

3. **For single-image deployments with an existing image**:
   - Use string shorthand when only the repository/tag is needed:
     ```yaml
     image: "ghcr.io/acme/my-app:v1.2.3"
     ```
   - Use object form for separate tags, `registry`, `pull_policy`, `history`, or `build_config`.
   - Omit `registry.server` unless Haloy cannot infer it from the repository host.

4. **For local builds that need explicit image config**:
   - Use `image.build_config` when the Dockerfile or build context is not the default.
   - Use the current field names from the docs:
     ```yaml
     image:
       build_config:
         context: "."
         dockerfile: "Dockerfile"
     ```
   - Resolve `context` relative to the config directory and `dockerfile` relative to that context.
   - Prefer omitting `build_config.push`; Haloy auto-detects the common `server` vs `registry` cases.
   - If the same non-sensitive value is needed both at runtime and as a build argument, prefer `env[].build_arg: true` over duplicating it in `build_config.args`.

5. **For multi-target setups**, use root `image` for shared defaults and target `image` for overrides. To select reusable images independently of the root default, define `images` at the root and set `image_key` on each target. Never set both `image` and `image_key` on the same target. See the [image reference](references/config-reference.md#image-configuration) for older CLI compatibility.

6. **If neither a Dockerfile nor a published image exists**, offer to create a Dockerfile with the `dockerize` skill when available.

### Server

Reuse the requested or existing server. If missing, check `haloy server list` or the server keys in `~/.config/haloy/client.yaml`. Ask which hostname to use if unclear. A missing CLI or server registration need not block writing the file. Keep tokens out of the config and chat.

### Routing and Deployment Strategy

Decide per target **after inheritance**. A target's `domains` or `ports` list replaces the corresponding root list. To keep a worker internal when the root defines either list, explicitly clear it with `domains: []` or `ports: []`.

| Intended access | Configure | Default strategy without a preset |
|---|---|---|
| HTTP(S) through Haloy | `domains` and the container HTTP `port` | `rolling` |
| Internal service or worker | No effective `domains` or `ports` | `replace` |
| Direct TCP/UDP | `ports` | `replace` |
| HTTP(S) plus direct sockets | `domains`, HTTP `port`, and separate `ports` mappings | `replace` |

- For HTTP, ask for the canonical hostname if missing. Use `aliases` for redirects and separate domain entries for distinct hosts. Check DNS for each name. For workers and raw-only services, skip domain and HTTP health questions.
- For direct sockets, read [Published ports](references/config-reference.md#published-ports). Use quoted mappings such as `"127.0.0.1:9001:9000"`. Omitted host IPs bind all interfaces. Never infer public exposure from `EXPOSE`. Published ports bypass the proxy and its TLS policies.
- Any nonempty `ports` requires one replica and `replace`, even with a domain. This introduces a brief interruption. Override inherited `rolling` or multiple replicas on that target. If uninterrupted service is required, resolve the conflict with the user before changing topology. Domainless targets also reject `rolling`.
- For mutual TLS or Cloudflare visitor IPs, read [Domain authentication](references/config-reference.md#domain-authentication). Configure `client_auth` per domain using exactly one public CA source, `ca_file` or `ca_pem`. Only set `trusted_proxy: cloudflare` with `client_auth` and a direct Cloudflare connection. Check for other routes to the same backend. Never publish the protected HTTP listener directly.

### HTTP Health Checks

For a routed app, set `port` to its internal HTTP port (default 8080). Prefer an existing unauthenticated endpoint such as `/health`, `/healthz` or `/api/health`. Set `health_check_path` if it differs from the default `/`. Check that it returns a healthy response over internal HTTP. Match any Docker `HEALTHCHECK`. For apps that crash soon after startup, consider `min_ready_seconds` (0–600, default 0) to require stable uptime before routing. Haloy measures the interval from container start.

### Database

- Check for an existing managed service. For an external database, source the connection details the app expects, often `DATABASE_URL`. SQLite typically needs only a persistent volume.
- If hosting is undecided, ask whether to use a managed service or self-host. For self-hosting, create a separate target with `preset: database`, a persistent volume and the required environment variables. Source credentials with `from.env` or `from.secret` and limit them to the targets that need them.
- Match the data path to the exact image version. For example, mount `postgres:18` at `/var/lib/postgresql` (port 5432) or `mysql:8` at `/var/lib/mysql` (port 3306).

## Configuration Reference

Haloy supports two modes:

1. **Single Deployment**: No `targets` defined, root configuration is the deployment target
2. **Multi-Target**: `targets` defined, root acts as base/default configuration

### Minimal Configuration (Single Deployment)

```yaml
name: "my-app"
server: "haloy.yourserver.com"
```

This is the default choice when the project already has a root Dockerfile and does not need custom image settings.

### With Domain and Port

```yaml
name: "my-app"
server: "haloy.yourserver.com"
domains:
  - domain: "my-app.example.com"
    aliases:
      - "www.my-app.example.com"
port: "3000"
health_check_path: "/health"
```

### With a Published Image

```yaml
name: "my-app"
server: "haloy.yourserver.com"
image: "ghcr.io/acme/my-app:v1.2.3"
domains:
  - domain: "my-app.example.com"
port: 3000
```

### With a Custom Local Build

```yaml
name: "my-app"
server: "haloy.yourserver.com"
image:
  repository: "my-app"
  tag: "latest"
  build_config:
    context: "."
    dockerfile: "./apps/web/Dockerfile"
domains:
  - domain: "my-app.example.com"
port: 3000
```

### With Environment Variables

```yaml
name: "my-app"
server: "haloy.yourserver.com"
domains:
  - domain: "my-app.example.com"
port: "3000"
env:
  - name: "NODE_ENV"
    value: "production"
  - name: "DATABASE_URL"
    from:
      env: DATABASE_URL
```

### With Volumes (for persistent data)

```yaml
name: "my-app"
server: "haloy.yourserver.com"
domains:
  - domain: "my-app.example.com"
volumes:
  - "app-data:/app/data"
```

### With Self-Hosted Database (Multi-Target)

```yaml
server: "haloy.yourserver.com"
env:
  - name: POSTGRES_USER
    value: "postgres"
  - name: POSTGRES_PASSWORD
    from:
      env: POSTGRES_PASSWORD
  - name: POSTGRES_DB
    value: "my_app"

targets:
  postgres:
    preset: database
    image: "postgres:18"
    port: 5432
    volumes:
      - postgres-data:/var/lib/postgresql

  my-app:
    domains:
      - domain: "my-app.example.com"
    port: 3000
    env:
      - name: DATABASE_URL
        value: "postgres://postgres:${POSTGRES_PASSWORD}@postgres:5432/my_app"
      - name: NODE_ENV
        value: "production"
```

Supply a URL-safe `POSTGRES_PASSWORD` for this interpolation example. If the password needs percent-encoding, source a properly encoded `DATABASE_URL` separately. The app reaches `postgres` on the shared network. No host mapping is needed. Deploy the protected database explicitly before the app.

### Multi-Target Example

```yaml
# Base settings inherited by all targets
image:
  repository: "my-app"
  tag: "latest"
  build_config:
    context: "."
    dockerfile: "Dockerfile"
port: 3000

targets:
  production:
    server: "prod.haloy.com"
    domains:
      - domain: "my-app.com"
    replicas: 2
  staging:
    server: "staging.haloy.com"
    domains:
      - domain: "staging.my-app.com"
    replicas: 1
```

## Output Format

1. Identify the config written, affected targets, assumptions, and any required DNS, CA files, or secret names. For local builds exclude the deployment config from the build context via `.dockerignore` unless the build needs it.
2. Check `haloy version` for feature support. Published ports arrived in `v0.1.0-beta.76`. Domain authentication and Cloudflare forwarding arrived in `v0.1.0-beta.78`. Include CI when checking CLI compatibility.
3. Run `haloy validate-config` when available. Use `haloy targets` to review inherited domains, replicas and protection flags. Pass `--config <path>` for custom files. Report warnings and missing inputs. Avoid `--show-resolved-config`, which prints secrets. Never remove a protection to make an older CLI pass.
4. Give the matching deployment command, including the same config path if needed. Use `haloy deploy` for single deployments. For `targets`, use `haloy deploy -t <key>` or `haloy deploy --all` for all unprotected targets. For the database example, use `haloy deploy -t postgres` first, then `haloy deploy -t my-app`.
5. If the CLI is missing, link the [installation guide](https://haloy.dev/docs/client-installation) and provide the validation command. State what remains unverified.
