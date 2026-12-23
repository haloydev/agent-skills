# Haloy Agent Skills

A collection of LLM skills for [Haloy](https://haloy.dev), the cloudless deployment tool.

Skills are packaged instructions that extend AI coding agents (Claude Code, Antigravity, Cursor, Copilot, etc.) with specialized capabilities. This repository follows the [Agent Skills format](https://agentskills.io).

## Available Skills

| Skill | Description |
|-------|-------------|
| [dockerize](./dockerize) | Create Dockerfiles for web apps, workers and TCP/UDP services |
| [haloy-config](./haloy-config) | Create and validate Haloy configs for builds, targets, published ports, mTLS and Cloudflare visitor IPs |

## Installation

Install a skill using the skills CLI:

```bash
npx skills add haloydev/agent-skills
```

For Claude.ai (without CLI), add the skill folder to project knowledge or paste the SKILL.md contents directly into your conversation.

## What is Haloy?

Haloy is a deployment platform that simplifies application deployment without vendor lock-in. Like docker-compose, but for production. Deploy to your own servers using a single YAML configuration file.

Key features:
- Docker-native (runs any containerized application)
- Rolling updates for HTTP targets without published host ports
- Direct TCP and UDP port publishing with single-replica replacement deployments
- Automatic HTTPS, optional per-domain client certificates and Cloudflare visitor IP forwarding
- Health checks with auto-recovery
- Instant rollbacks

Learn more at [haloy.dev](https://haloy.dev).

## Contributing

See [AGENTS.md](./AGENTS.md) for instructions on creating new skills.

## License

MIT
