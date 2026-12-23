# dockerize

Create a production Dockerfile and `.dockerignore` for a web app, worker or TCP/UDP service on Haloy.

## Installation

```bash
npx skills add haloydev/agent-skills --skill dockerize
```

## Usage

Ask your agent to dockerize the project or name a specific service. It checks the runtime, build command, listeners and health checks, then provides local build and test commands. Use [haloy-config](../haloy-config) for host port mappings and HTTPS routing.

## Examples

- “Dockerize the Next.js app and reuse its /api/health endpoint.”
- “Create a Dockerfile for the queue worker. It has no HTTP server.”
- “Dockerize the relay with its TCP dashboard and UDP listener.”

## License

MIT
