# Svix for AI Agents

Everything Svix builds to make AI agents good at webhooks: teaching them how to [send and receive webhooks](https://www.svix.com/) the way Svix's own engineers would, giving them tools to debug a broken delivery, and letting them receive webhooks without hosting a public HTTP server.

Three kinds of things live here:

| | What it is | For |
| --- | --- | --- |
| [**Skills**](#skills) | [Agent Skills](https://agentskills.io/): instructions that load into the agent's context on demand | Coding agents (Claude, Cursor, …) writing or reviewing a Svix integration |
| [**MCP servers**](#mcp-servers) | Tools an agent can call against a live Svix account | Debugging real webhook deliveries from your editor |

The skills are packaged as a plugin in [`plugins/svix/`](plugins/svix/), an [Agent Plugins](https://agent-plugins.org/) package with dedicated manifests for other clients:

| Client | Manifest | Install |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/plugins) | [`.claude-plugin/`](plugins/svix/.claude-plugin/) | `/plugin marketplace add svix/ai` then `/plugin install svix@svix` |
| [Codex](https://developers.openai.com/codex/plugins) | [`.codex-plugin/plugin.json`](plugins/svix/.codex-plugin/plugin.json) | `codex plugin marketplace add svix/ai` then `codex plugin add svix@svix`, or `/plugins` in the Codex CLI |
| Any [Agent Plugins](https://agent-plugins.org/) client | [`plugin.json`](plugins/svix/plugin.json) | point the client at `plugins/svix` in a clone of the repo |

## Skills

Instructions an agent loads when it's about to touch Svix: planning an integration, wiring up the first webhook, reviewing an existing one, or writing a receiver. Two of them live in [`plugins/svix/skills/`](plugins/svix/skills/), and the [plugin README](plugins/svix/README.md) has the full rundown.

Install them into any project:

```bash
npx skills add svix/ai
```

## MCP servers

See the docs for the [Dashboard MCP](https://docs.svix.com/ai/dashboard-mcp) and the [App Portal MCP](https://docs.svix.com/ai/app-portal-mcp).


## Personal Agent Plugins

Agent runtimes usually receive webhooks by exposing an inbound HTTP route, which means a public URL, an open port, or a tunnel. These plugins invert that: they **poll** a Svix sink with the SDK's [`AutoConfigConsumer`](https://docs.svix.com/receiving/webhooks-autoconfig) and hand each message to the runtime exactly as an inbound `POST` would. Nothing listens, so they work from a laptop behind NAT or a locked-down network, and the buffer in front means events survive a restart.

- **[`svix-openclaw`](svix-openclaw/)**: [OpenClaw](https://docs.openclaw.ai/) plugin. Polled payloads become TaskFlow actions, or get POSTed to the gateway's `/hooks/wake` and `/hooks/agent` automation hooks.
- **[`svix-hermes`](svix-hermes/)**: [Hermes Agent](https://github.com/NousResearch/hermes-agent) gateway plugin. Each event flows through a route, prompt, and delivery pipeline, with responses going to a log, a GitHub comment, or any connected platform.

Each plugin's README covers install and configuration.

## License

MIT
