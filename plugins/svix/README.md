# Svix Agent Skills

[Agent Skills](https://agentskills.io/) that teach Claude, Cursor, and other AI coding agents how to integrate [Svix](https://www.svix.com/) the way Svix's own engineers would. This folder is their canonical source, packaged as a plugin for Claude Code, Codex, and any [Agent Plugins](https://agent-plugins.org/) client.

## The skills

- **`svix-sending-webhooks`**: everything for working with Svix, so the agent uses it as intended. It builds by default, routing on what you're doing: first-time setup (API key, SDK install, first message), [Dispatch](https://www.svix.com/) (sending webhooks: tenancy, `message.create`, idempotency, [App Portal](https://docs.svix.com/app-portal)), [Ingest](https://www.svix.com/ingest/) (receiving webhooks: Source Types, fanout, transformations, handlers), and the [Svix CLI](https://docs.svix.com/tutorials/cli) (`svix listen`, scripting). Ask it for a plan — and only if you ask — and it switches modes instead: investigate the repo, ask the handful of questions it can't answer on its own, write an integration plan, and stop before any code.
- **`receiving-webhooks`**: provider-agnostic guidelines for building a robust webhook receiver. Use when writing, reviewing, or debugging a handler that consumes incoming webhooks, from Svix or anyone else.

## Example prompts

Sending webhooks:

- "Add Svix to this project and send a webhook when a user is created."
- "Add the Svix App Portal to our settings page so customers can manage their own endpoints."
- "Write a plan to migrate our homegrown webhook sender to Svix. Don't write code yet."

Receiving webhooks:

- "Receive Stripe webhooks through Svix Ingest and verify them in our handler."
- "Review our webhook receiver for signature verification and replay protection."

## How they load

Each skill is a `SKILL.md`, the instructions that enter the agent's context when the skill activates, plus a `references/` folder of per-topic files the agent pulls in on demand. `SKILL.md` is a router: it holds the decision, not the content. So `svix-sending-webhooks` doesn't spend context on Ingest guidance while the agent is working on Dispatch, and doesn't carry the planning workflow while it's writing code.

## What the plugin runs

Nothing on its own. The plugin is mostly instructions: no hooks or scripts. The Claude Code and Codex packages also connect the [Dashboard MCP](https://docs.svix.com/ai/dashboard-mcp) (`https://mcp.eu.svix.com/dashboard`). To authorize it, sign in to the Svix Dashboard, select an environment, and approve access. In Claude Code, run `/mcp` to start this step. If your account is in another region, add the server for that region yourself (`https://mcp.<region>.svix.com/dashboard`). All of the skill instructions ship with the plugin. The agent does not download instructions. Following the skills, the agent reads files in your project and installs the Svix SDK or CLI only when you're setting Svix up. It can also read public reference pages on docs.svix.com, api.svix.com, and the `svix/svix-webhooks` GitHub repository to check API facts. The skills tell it to keep `SVIX_AUTH_TOKEN` in your environment or secret manager and never to commit it.

## Install

```bash
npx skills add svix/ai
```

Or install the plugin:

```
/plugin marketplace add svix/ai        # Claude Code
/plugin install svix@svix
```

```bash
codex plugin marketplace add svix/ai   # Codex
codex plugin add svix@svix
```

## Troubleshooting

- **The skill does not load.** Make sure that the plugin is installed and enabled, then start a new session. You can also name the skill in your prompt, for example "use the svix-sending-webhooks skill".
- **`message.create` returns a 401 error.** `SVIX_AUTH_TOKEN` is missing or is not valid. Create a token on the [API Access page](https://dashboard.svix.com/api-access).
- **Svix cannot deliver to `localhost`.** Endpoints must have a public HTTPS URL. For local development, use `svix listen`.
- **Signature verification fails.** Verify the raw request body, and use the `whsec_…` secret of the endpoint. Do not use the API token.

## Support and privacy

- Support and security concerns: <https://www.svix.com/contact/>
- Bugs in the plugin: <https://github.com/svix/ai/issues>
- Privacy policy: <https://www.svix.com/legal/privacy/>
- Terms of service: <https://www.svix.com/terms/>

## What else Svix gives an agent

Skills are the instruction layer. Alongside them:

- LLM-readable docs at <https://docs.svix.com/>. Append `.md` to any docs URL.
- Official server SDKs that handle signature verification, retries, idempotency, and sending.
- The [Svix CLI](https://docs.svix.com/tutorials/cli) (`npx svix-cli`) for scripting and `svix listen` (local relay).
- [MCP servers](https://github.com/svix/ai#mcp-servers) for setting up and debugging live webhooks, and [agent plugins](https://github.com/svix/ai#personal-agent-plugins) that deliver webhooks into an agent runtime.
