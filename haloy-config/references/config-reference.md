# Haloy configuration reference

Use these notes for advanced settings. The [full reference](https://haloy.dev/docs/configuration-reference) covers the wider schema. YAML and TOML use snake_case, JSON uses camelCase. For a custom path, pass `--config path/to/config.yaml` to both validation and deployment.

## Published ports

Use `port` for the HTTP listener inside the container. Use [`ports`](https://haloy.dev/docs/ports) only when a client needs a direct host socket. A mapping bypasses Haloy's HTTPS proxy, redirects, client authentication and visitor IP handling. Internal communication between containers on the Haloy network needs no published port.

Each quoted entry follows `[host_ip:]host_port:container_port[/tcp|udp]`. For example, an app with HTTPS on its web UI, a public UDP range and a host-only admin socket could use the following settings.

```yaml
name: relay
server: haloy.example.com
image: ghcr.io/acme/relay:v1.2.3
domains:
  - domain: relay.example.com
port: 3000
ports:
  - "49152-49155:50000-50003/udp"
  - "127.0.0.1:9001:9000"
```

- Both ports must be explicit and in 1–65535. Ranges must have the same length. TCP is the default. Bracket IPv6 addresses, e.g. `"[::1]:9001:9000/tcp"`.
- Omitted IPs, `0.0.0.0` and `::` bind all interfaces. Flag public bindings and confirm the intended exposure. [Docker publishing](https://docs.docker.com/engine/network/port-publishing/) can bypass host firewall rules. Use loopback for server-only access and check upstream firewall policy for public ports.
- TCP **host** ports 80, 443, 8080 and 9922 are reserved, including on loopback. A different host port can map to container 8080. UDP is independent.
- Check for conflicting bindings within a target and across targets on the same server. A wildcard address overlaps any IP for the same host port and protocol. Haloy also checks for occupied sockets on the server at deployment.
- Keep the default `haloy` network. Haloy rejects `host` and `none` with published ports. One replica and `replace` are required. Omit both fields when defaults suffice. Override inherited `rolling` and `replicas` as needed. Plan for a gap while the old container releases the port.
- A target that omits `ports` inherits the root list. A target list replaces it in full. Prefer target-specific mappings when only one target needs them.

## Domain authentication

Ordinary HTTPS requires no additional fields. To require a client certificate on one hostname and its redirect aliases, configure mutual TLS (mTLS) on that domain entry.

```yaml
name: console
server: haloy.example.com
image: ghcr.io/acme/console:v1.2.3
domains:
  - domain: console.example.com
    aliases: [admin.example.com]
    client_auth:
      ca_file: ./certs/client-ca.pem
```

- Choose **exactly one** of `client_auth.ca_file` and `client_auth.ca_pem`. Both accept one or more public PEM CA certificates suitable for signing. Keep private keys and leaf certificates out of the bundle. Use a dedicated CA for the intended clients.
- Prefer `ca_file` for an existing file. The CLI resolves relative paths beside the config and sends the validated bundle. Include it in CI. For inline certificates use a YAML literal block (`ca_pem: |`) preserving the original PEM line breaks. Never invent PEM data.
- The policy covers HTTPS for the canonical domain and aliases, including alias redirects. Separate entries have independent policies. Check every route to a protected service, including other domains, raw host ports and untrusted containers on the shared network. HTTP redirects, ACME challenges and internal health checks are separate.
- Each domain and alias must be unique within a target, ignoring case. A target's `domains` replaces the whole inherited list. Retain the existing authentication settings on every retained domain.
- Check `haloy version` locally and in CI. Older CLIs can silently ignore security fields. Before rollout check `haloy server version --components` for the chosen server (use `-s <server>` if needed). The beta.78 daemon requires proxy generation 5 or newer and schema 2 or newer. If support cannot be confirmed, keep the policy and report the incompatibility.
- Validate locally and describe how to verify on staging. A request with a trusted client certificate should work, and an HTTPS request without one should fail the handshake. Repeat for aliases. Check that any rollback configuration retains the required policy.

### Cloudflare visitor IPs

Only add `trusted_proxy: cloudflare` to a domain with `client_auth` when Cloudflare connects directly to Haloy and the app needs the visitor address. For plain mTLS omit `trusted_proxy`. Cloudflare is the only supported value.

```yaml
name: storefront
server: haloy.example.com
port: 3000
domains:
  - domain: shop.example.com
    client_auth:
      ca_file: ./certs/cloudflare-aop-ca.pem
    trusted_proxy: cloudflare
```

1. Check proxied DNS, Full (strict) HTTPS and [custom Authenticated Origin Pulls](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/) for all hostnames including aliases. Use the public CA that signed Cloudflare's **client** certificate. The global AOP certificate is shared across accounts. The origin server certificate serves a different purpose.
2. Haloy checks the client certificate, the direct peer's Cloudflare IP range and exactly one valid `CF-Connecting-IP`. An intervening proxy that hides the peer address breaks this check. DNS-only mode cannot satisfy it either.
3. Haloy strips incoming visitor headers and sets `X-Forwarded-For` to the single visitor IP. Check that the app reads that header only from the trusted proxy and does not depend on receiving `CF-Connecting-IP`. Avoid any alternate path to the backend that permits spoofed headers. See the [Haloy Cloudflare guide](https://haloy.dev/docs/cloudflare) for staging checks and rotation.

## Environment variables and secrets

Use exactly one of `value`, `from.env`, or `from.secret` per value source. Use non-sensitive literals for build arguments. A runtime variable with `build_arg: true` also becomes a build argument on local builds. An explicit argument of the same name takes precedence.

```yaml
env:
  - name: NODE_ENV
    value: production
    build_arg: true
  - name: DATABASE_URL
    from:
      env: PRODUCTION_DATABASE_URL
```

- Haloy merges root and target `env` by name. The target wins. Inside `value` strings, `${VAR_NAME}` interpolates another variable in the effective config. Undefined references remain literal. Self-references and cycles fail.
- Supply `from.env` on the CLI machine. Haloy loads `.env` and overriding `.env.local` files from the working directory, Haloy config directory and any separate project config directory. Explicit target selection can also fill unset values from `.env.<target>`. Validation checks all targets without `-t`, so make required variables available to that command.
- Reference secrets as `provider:source:key`. Define the source under root `secret_providers`. Use an authenticated `op` CLI for 1Password or `sops` with decryption access for SOPS. SOPS paths are relative to the config. Optional formats are `yaml`, `json` and `dotenv`.

```yaml
secret_providers:
  onepassword:
    production:
      vault: Production
      item: App
  sops:
    billing:
      file: secrets/billing.enc.yaml
env:
  - name: DATABASE_URL
    from:
      secret: "onepassword:production:database_url"
  - name: BILLING_TOKEN
    from:
      secret: "sops:billing:api.token"
```

The CLI resolves secrets during `haloy validate-config`. Avoid `--show-resolved-config` because it prints plaintext credentials. For API authentication the CLI checks `api_token` (e.g. `from.env`), the server's configured `token_env`, then `HALOY_API_TOKEN` as a CI fallback.

## Image configuration

Omit `image` for a default local Dockerfile build. A string such as `image: "ghcr.io/acme/api:v1.2.3"` selects a published image. For a custom build, resolve `build_config.context` relative to the config directory and `dockerfile` relative to that context. Build arguments are a list.

```yaml
image:
  repository: my-app
  build_config:
    context: .
    dockerfile: ./apps/web/Dockerfile
    platform: linux/amd64
    args:
      - name: NODE_ENV
        value: production
  history:
    strategy: local
    count: 3
```

- A target `image` overrides individual fields of the root image. A target `image_key` selects a complete entry from root `images`. See [named images](examples.md#named-images).
- Older CLIs including beta.75 and beta.78 can reject a valid `image_key` with “cannot specify both 'image' and 'imageRef'”. Check for an actual conflict first. If only the key is set, use a fixed CLI or inline the referenced image on affected versions. Check for inherited root build settings when converting to inline images.
- For local builds, `build: true` or a `build_config` enables building. Explicit `build: false` disables it. Uploads default to `push: server` without registry credentials. `push: registry` requires `image.registry` and is inferred when supplied. Explicit server uploads conflict with registry credentials.
- For private pulls, reuse credentials already configured with `haloy server registry login` when available. Otherwise use `image.registry` as below. Haloy infers the registry host from the repository unless `registry.server` overrides it.

```yaml
image:
  repository: ghcr.io/acme/api
  tag: v1.2.3
  registry:
    username:
      from:
        env: GHCR_USER
    password:
      from:
        env: GHCR_TOKEN
```

- `pull_policy` accepts `always` (default), `if_missing` and `never`.
- `history.strategy` defaults to `local` with `count: 6`. For `registry`, use an explicit immutable `tag`, a positive `count` and a `pattern`. Use `none` to disable rollback.

## Volumes, presets and hooks

- Prefer named volumes such as `app-data:/app/data`. Bind mounts need an absolute Linux path on the server and an absolute container path, e.g. `/srv/assets:/app/assets:ro`. Check the image version's data directory.
- `naming_strategy` defaults to `dynamic`. Use `static` for a stable container name with `replace` and one replica.
- Both `preset: service` and `preset: database` default to static naming, replacement, `image.pull_policy: if_missing` and `image.history.strategy: none` for explicit images. The database preset also enforces `protected: true`.
- `haloy deploy --all` skips protected targets. Use `haloy deploy -t <key>` for a specific target. Only suggest `--all --include-protected` if every protected target is intended.
- Hooks run locally on the CLI machine. Use root `global_pre_deploy` and `global_post_deploy` for commands run once, and `pre_deploy` and `post_deploy` for each target. Each is a list of commands.
