# haloy-config

Create, update and validate a Haloy deployment config for a Docker build or published image. The skill handles single apps and multi-target projects, including databases, private registries and secrets.

## Installation

```bash
npx skills add haloydev/agent-skills --skill haloy-config
```

## Usage

Ask your agent to create or edit `haloy.yaml` in the project. Include the server hostname, target and intended access when you know them. The agent checks the project and explains how to validate and deploy the result.

Use Haloy v0.1.0-beta.76 or newer for published ports and v0.1.0-beta.78 or newer for domain mTLS and Cloudflare visitor IP forwarding. Check the CLI in CI as well as the server and proxy.

## Examples

- “Create a Haloy config for api.example.com using the Dockerfile in apps/api.”
- “Publish UDP 27015 on the game target and keep the admin port on loopback.”
- “Require mTLS on console.example.com and its alias using certs/client-ca.pem.”
- “Configure Cloudflare visitor IP forwarding for our authenticated origin.”

See [sample configurations](references/examples.md) and [field details](references/config-reference.md).

## License

MIT
