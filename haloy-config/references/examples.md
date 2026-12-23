# Haloy configuration examples

## Web app with an existing Dockerfile

> Prepare my Next.js app for Haloy on haloy.example.com. Serve app.example.com and redirect www.app.example.com there.

The production process listens on 3000 and the project implements `/api/health`. Use the default local build. Point both hostnames at the server.

```yaml
name: my-nextjs-app
server: haloy.example.com
domains:
  - domain: app.example.com
    aliases: [www.app.example.com]
port: 3000
health_check_path: /api/health
```

Run `haloy validate-config`. The deployment command is `haloy deploy`.

## Published worker image

> Deploy ghcr.io/acme/event-worker:v1.2.3 as an internal worker on haloy.example.com.

```yaml
name: event-worker
server: haloy.example.com
image: ghcr.io/acme/event-worker:v1.2.3
```

No Dockerfile, host port or domain is needed. Haloy defaults to replacement. If other containers must address a service by a fixed name, consider static naming with one replica.

## HTTP and UDP in a multi-target project

> Keep the website rolling with two replicas. The game server has an HTTPS dashboard on port 3000, needs public UDP 27015 and has a host-only TCP admin listener on 9000.

```yaml
server: haloy.example.com
replicas: 2
targets:
  web:
    image: ghcr.io/acme/web:v1.2.3
    domains:
      - domain: www.example.com
    port: 3000
  game:
    image: ghcr.io/acme/game:v1.2.3
    domains:
      - domain: game.example.com
    port: 3000
    replicas: 1
    ports:
      - "27015:27015/udp"
      - "127.0.0.1:9000:9000/tcp"
```

The web target defaults to rolling. The game target replaces its single container, briefly interrupting service. The public UDP binding should produce a warning from `haloy validate-config`. Only the dashboard goes through HTTPS. Use `haloy deploy -t game` to update the game alone.

## Protect an existing hostname

> Require client certificates for the console and its old hostname. We already have certs/client-ca.pem.

```yaml
name: console
server: haloy.example.com
image: ghcr.io/acme/console:v1.2.3
port: 3000
domains:
  - domain: console.example.com
    aliases: [old-console.example.com]
    client_auth:
      ca_file: ./certs/client-ca.pem
```

Use the issuing CA bundle beside the config. The alias requires a certificate before redirecting over HTTPS. No Cloudflare trust is needed. If adding another domain later, decide separately whether it may expose this backend. See [Domain authentication](config-reference.md#domain-authentication) for Cloudflare and compatibility checks.

## Named images

> Use the same published web image in staging and production and a separate worker image for background jobs.

```yaml
server: haloy.example.com
images:
  web: ghcr.io/acme/web:v1.2.3
  worker: ghcr.io/acme/worker:v1.2.3
targets:
  production:
    image_key: web
    domains:
      - domain: app.example.com
  staging:
    image_key: web
    domains:
      - domain: staging.example.com
  jobs:
    image_key: worker
```

Validate with `haloy validate-config`. Use `haloy deploy -t staging` to deploy only staging. See [image configuration](config-reference.md#image-configuration) if an older CLI rejects the key.

## Separate local builds

> Build the web and worker images from their Dockerfiles in apps/web and apps/worker, using the repository root as context.

```yaml
server: haloy.example.com
targets:
  web:
    image:
      build_config:
        context: .
        dockerfile: ./apps/web/Dockerfile
    domains:
      - domain: app.example.com
    port: 3000
  jobs:
    image:
      build_config:
        context: .
        dockerfile: ./apps/worker/Dockerfile
```

Validate both builds with `haloy validate-config` to check the paths. Use `haloy deploy -t web` or `haloy deploy -t jobs` for one target, or `haloy deploy --all` for both.

## Database detection

If a project's Prisma datasource uses PostgreSQL, check whether the user already has a database. For a managed database, source `DATABASE_URL` via `from.env` or `from.secret`. For a self-hosted database, see [the PostgreSQL example](../SKILL.md#with-self-hosted-database-multi-target). Keep the database internal. Its protected target requires an explicit first deployment.

## No registered server

If the user supplies a hostname, use it even when the CLI has no registered servers. Otherwise ask for the hostname. Explain how to [install the CLI](https://haloy.dev/docs/client-installation) if needed and configure credentials locally with `haloy server add` or use `HALOY_API_TOKEN` in CI.
