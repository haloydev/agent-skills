---
name: dockerize
description: Create or update a production Dockerfile and .dockerignore for a Haloy web app, worker, or TCP/UDP service. Use for "dockerize", "create a Dockerfile", "containerize my app", or "prepare a service for Haloy". For deployment settings such as host port mappings, domains or mTLS, use haloy-config.
---

# Dockerize for Haloy

Create a production Dockerfile for the requested [Haloy](https://haloy.dev) target. In multi-target projects check which image, build context and Dockerfile the target uses. Targets can share images or use published images without a local build. Keep Compose and Kubernetes orchestration outside this skill.

## How It Works

1. **Detect the project type** by examining:
   - `package.json` with `@tanstack/react-start` (TanStack Start)
   - `package.json` with `next` (Next.js)
   - `package.json` (Node.js/JavaScript/TypeScript)
   - `bun.lockb`, `pnpm-lock.yaml`, `package-lock.json`, or `yarn.lock` (Node package manager)
   - `requirements.txt`, `pyproject.toml`, `Pipfile` (Python)
   - `uv.lock`, `poetry.lock`, or `[tool.poetry]` in `pyproject.toml` (Python package manager)
   - `go.mod` (Go)
   - `Cargo.toml` (Rust)
   - `Gemfile` (Ruby)
   - `pom.xml`, `build.gradle` (Java)
   - `composer.json` (PHP)
   - Other indicators

2. **Analyze the application** to determine:
   - Build process and dependencies
   - Runtime requirements
   - Entry point / start command
   - Required environment variables
   - Static assets or build outputs
   - Actual listeners, protocols, and existing Haloy configuration (see below)

3. **Choose a health check** suited to the process. Only look for an HTTP endpoint when the app serves HTTP.

4. **Create an optimized Dockerfile** following best practices:
   - Multi-stage builds to reduce image size
   - Base images compatible with the runtime and dependencies
   - Proper layer ordering for cache efficiency
   - Non-root user for security
   - A meaningful HEALTHCHECK when the runtime supports one

5. **Check the Dockerfile against the deployment config** and flag mismatches. Offer the `haloy-config` skill when deployment configuration is needed.

## Listeners and Haloy Routing

- Match `EXPOSE` to the process's **container** ports and protocols. For a web dashboard and game traffic use e.g. `EXPOSE 3000/tcp 27015/udp`. Ensure the process listens on an interface reachable from the container network. Omit `EXPOSE` for a worker with no listeners.
- Haloy's `port` selects the container HTTP listener for `domains`. The separate `ports` list publishes TCP/UDP sockets on the host. Dockerfile `EXPOSE` alone publishes nothing. Never infer host bindings from it. A mixed HTTP and raw service can use both fields, with one replica and replacement deployments.
- Haloy handles HTTPS, domain mTLS and Cloudflare visitor IP forwarding at the proxy. Keep the backend reachable by internal HTTP probes. Avoid direct host mappings to the protected HTTP listener. Keep client credentials and private keys outside the image and build context.

## Health Check Endpoint

For domain-routed apps, Haloy checks Docker health when available during startup and otherwise probes the configured HTTP path. Ongoing HTTP checks use `port` and `health_check_path` (defaults 8080 and `/`). Align the image probe and Haloy config. A useful probe must run with tools available in the final image.

For a domainless worker or raw TCP/UDP service, skip the HTTP route examples. Use a service-native probe if available. Do not add an HTTP server just for Haloy or assume a published socket receives HTTP health checks.

### Check for Existing Health Endpoint

Search for existing health endpoints:
- `/health`, `/healthz`, `/api/health`, `/_health`
- Look for route definitions returning status 200 or `{ status: "ok" }`

### Missing Endpoint

If no suitable path exists, ask whether to add a lightweight route. When requested, implement it in the project's framework.

**TanStack Start** (`src/routes/health.tsx`):
```tsx
import { createFileRoute } from "@tanstack/react-router";

export const Route = createFileRoute("/health")({
  server: {
    handlers: {
      GET: async () => {
        return Response.json({ status: "ok" });
      },
    },
  },
});
```

**Express/Node.js**:
```javascript
app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});
```

**Next.js App Router** (`app/health/route.ts`):
```typescript
export async function GET() {
  return Response.json({ status: 'ok' });
}
```

**FastAPI**:
```python
@app.get("/health")
def health():
    return {"status": "ok"}
```

**Go (net/http)**:
```go
http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    w.Write([]byte(`{"status":"ok"}`))
})
```

### Health Check Best Practices

- Return quickly (avoid database queries in the basic health check)
- Return HTTP 200 for healthy, non-200 for unhealthy
- Keep the response minimal: `{"status": "ok"}` is sufficient
- Place at a consistent path: `/health` is the convention

## Decision Flow

Use defaults unless a critical value is missing. Only ask the user when needed.

- **Health endpoint**: For HTTP apps, reuse a working path before proposing a new route.
- **Start command**: Use existing `scripts.start` or framework default. Ask if no clear entry point exists.
- **Port**: Verify the production listener against the start command, environment, and any existing target configuration.
- **Package manager**: Infer from lockfiles. If none exist, default to npm for Node and pip for Python.

## Base Image Versions

**IMPORTANT**: Always detect the local runtime version to ensure dev/prod consistency. Do not rely on your training data for version numbers.

**Version selection priority:**
1. **Project config files** (highest priority) - `.nvmrc`, `.node-version`, `engines.node`, `.python-version`, `go.mod`, `rust-toolchain.toml`, `.ruby-version`, etc.
2. **Local installed version** - run the runtime's version command
3. **Fallback to `references/base-images.md`** - only if above methods fail

See `references/base-images.md` for the full version detection guide, config file locations, version-to-tag mappings, and current recommended fallback versions.

Use `slim` variants by default, `alpine` for smaller images (some compatibility tradeoffs). Always use specific major.minor tags, never `latest`.

## Dockerfile Best Practices

### General Principles

- Use specific version tags, not `latest` (see Base Image Versions above)
- Minimize layers by combining RUN commands
- Order instructions from least to most frequently changing
- Use `.dockerignore` to exclude unnecessary files
- Run as non-root user in production
- Document actual listeners with EXPOSE

### Multi-stage Build Pattern

```dockerfile
# Build stage (verify current LTS version in references/base-images.md)
FROM node:24-slim AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ENV NODE_OPTIONS="--max-old-space-size=4096"
RUN npm run build

# Production stage
FROM node:24-slim AS runner
WORKDIR /app
COPY --from=builder --chown=node:node /app/dist ./dist
COPY --from=builder --chown=node:node /app/node_modules ./node_modules
USER node
EXPOSE 3000/tcp
CMD ["node", "dist/index.js"]
```

### Framework-Specific Considerations

**TanStack Start**: See `references/tanstack-start.md` for detailed instructions. Key points:
- Requires `"type": "module"` in package.json
- Requires `vite.config.ts` with `tanstackStart()` and `nitro()` plugins
- Build output goes to `.output/server/index.mjs`
- Use Node 24 slim with pnpm via corepack
- Include a `/health` route for health checks

**Next.js**: Use standalone output mode, copy `.next/standalone` and `.next/static`

**Vite/React**: Build static files, serve with nginx or a Node server

**Python/FastAPI**: Use slim images, install with `--no-cache-dir`

**Go**: Build static binary, use scratch or distroless for minimal image

## Output Format

After creating the Dockerfile, provide output in this order:

1. The complete Dockerfile
2. A `.dockerignore` file if one doesn't exist
3. Build and test commands matched to the project. Bind local tests to loopback, include `/udp` for UDP, and omit `-p` for workers. For example, for HTTP on port 3000 use
   ```bash
   docker build -t myapp .
   docker run --rm -p 127.0.0.1:3000:3000 myapp
   ```
4. Report any mismatches with the active Haloy config. If none exists, suggest `haloy-config` or the [Haloy documentation](https://haloy.dev/docs).

## Reference Files

Read the appropriate reference file for detailed instructions:

- **Base Images**: `references/base-images.md` - Current recommended versions for all runtimes (check this first!)
- **TanStack Start**: `references/tanstack-start.md` - Complete guide including health checks, database setup, and deployment steps

## When to Create .dockerignore

Check the actual build context for `.dockerignore` and Dockerfile-specific ignore rules. Preserve existing rules and add exclusions suited to the project, for example

```
node_modules
.git
.env
.env.*
*.log
dist
.next
.output
.vinxi
__pycache__
*.pyc
.venv
target
haloy.yaml
```

Exclude the active deployment config (including alternate filenames) unless the build needs it. Exclude any private keys, local secrets and deployment-only CA files in the build context. The Haloy CLI reads `client_auth.ca_file` directly from the local filesystem.
