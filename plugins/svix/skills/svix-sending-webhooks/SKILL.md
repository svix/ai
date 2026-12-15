---
name: svix-sending-webhooks
description: >-
  Everything for working with Svix webhooks: first-time setup (API key,
  SDK install, first message), Dispatch (sending webhooks to your
  customers), Ingest (receiving third-party webhooks), Applications,
  Channels, customer UIDs, idempotency, App Portal embedding,
  operational webhooks, the Svix CLI, and — only when the user
  explicitly asks for one — a written integration plan (repo
  investigation, tenancy design, event type catalog, migrating off an
  existing webhook system). Use whenever you add, review, modify, or
  debug a Svix integration. For a robust webhook receiver that isn't
  Svix-specific, use the receiving-webhooks skill.
# Claude Code only: other agents ignore allowed-tools.
allowed-tools: Read(./**), Grep(./**), Glob
---

## Mode

**Default to building.** Use the routing table below and write the code. A request to integrate Svix is a request for working code.

**Plan only when the user explicitly asks for one.** "Write me a plan", "how should I approach this?", "design this before we code", "what's the architecture?" — that, and nothing weaker, sends you to [planning.md](references/planning.md), which is plan-first: no code until the plan is confirmed.

Size is not a trigger. Multi-tenant routing, an event type catalog, App Portal embedding, a migration — build them. Don't answer a request for code with a document, and don't stop to ask whether they'd like a plan first; if they wanted one they'd have said so.

One thing to say out loud while you build, without pausing for permission: **replacing an existing webhook sender changes the signature your customers verify against.** Their handlers break on cutover unless they re-verify with Svix's scheme. Flag that in your summary, note it in the code where the cutover happens, and keep going — see the migration guidance in [dispatch-questions.md](references/dispatch-questions.md) for what a cutover has to cover.

## Integration routing (Building)

**First, check whether Svix is already wired into the repo.** Look for a Svix SDK in the language's manifest (`package.json`, `pyproject.toml`, `go.mod`, `Gemfile`, …) and for references to the name `SVIX_AUTH_TOKEN` in source code, config, or `.env.example`. Do not open `.env` files or print the value of a token. If it isn't there, start with [quickstart.md](references/quickstart.md) — the setup steps come before anything below. If it is, skip the quickstart; that work is done.

| Building…                                                | Recommended approach        | Details                    |
| -------------------------------------------------------- | --------------------------- | -------------------------- |
| Adding Svix to a project for the first time              | Quickstart setup path       | [quickstart.md](references/quickstart.md) |
| Sending webhooks to your customers                       | Dispatch (`message.create`) | [dispatch.md](references/dispatch.md)   |
| Receiving third-party webhooks                           | Ingest Sources              | [ingest.md](references/ingest.md)     |
| Multi-tenant routing within one customer                 | Channels (not Event Types)  | [dispatch.md](references/dispatch.md)   |
| Embedded webhooks management for endpoints, logs, replay | App Portal session URL      | [dispatch.md](references/dispatch.md)   |
| Monitoring your customers' endpoint health               | Operational webhooks        | [dispatch.md](references/dispatch.md)   |
| Local development against the cloud                      | `svix listen`               | [cli.md](references/cli.md)        |
| Shell scripting, bulk ops, one-off provisioning          | CLI + `jq`                  | [cli.md](references/cli.md)        |

Read the relevant reference file before answering any integration question or writing code.

## Reference map

Building (the default): the routing table above.

Planning (only on an explicit request): [planning.md](references/planning.md) drives, pulling in [triage.md](references/triage.md) (what to look for in the repo), then [dispatch-questions.md](references/dispatch-questions.md) or [ingest-questions.md](references/ingest-questions.md) (what to ask), then [plan-template.md](references/plan-template.md) (what to write).

## Key documentation

The files in `references/` contain the instructions for this skill. The pages below are optional API reference for facts such as method signatures. Add `.md` to the end of a docs.svix.com path to get the markdown version.

- [Quickstart](https://docs.svix.com/quickstart) — Setup examples for each language.
- [API reference](https://api.svix.com/docs) — Overview of Svix's API surface.
- [Verifying payloads](https://docs.svix.com/receiving/verifying-payloads/how) — Reference for handler-side verification.
