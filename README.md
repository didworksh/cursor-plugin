# DidWork for Cursor

**Your agent said it's done. Did it work?**

This repository packages [DidWork](https://didwork.sh) as a Cursor plugin. DidWork independently verifies that the outcomes software claims to have produced are actually true: it receives a **claim**, gathers **evidence** from the authoritative system (Stripe, GitHub, GitLab, Linear, Jira, Sentry, email, any HTTP endpoint), and returns a **verdict** — `verified`, `failed`, or `unknown` — that helps the agent confirm completion or continue authorized recovery.

## First run

Run the **Set up DidWork** skill or `/didwork:setup` where slash commands are supported:

> Set up DidWork for this repository. Explain what data is sent, ask for my consent,
> and offer to save that consent for future tasks.

Setup asks before sending private repository metadata or saving authorization.
It supports a one-time check, saved repository-specific consent, and declining.
Codex tool approval settings are a separate optional choice; they do not disable
its automatic reviewer or guarantee approval. See the [setup workflow](plugins/didwork/skills/setup/SKILL.md).

## What's in the plugin

- **MCP server** — `did_verify`, `did_get`, `did_list`, `did_watch`, `did_watches`, `did_unwatch`, `did_usage`, and `did_inspect_tool` (Capability Trust: what a project's agent tools can actually affect, with evidence), provided by the published [`@didwork/mcp`](https://www.npmjs.com/package/@didwork/mcp) and [`@didwork/inspect`](https://www.npmjs.com/package/@didwork/inspect) packages (run via `npx`, nothing vendored here).
- **Rule** (`verify-outcomes`) — nudges the agent to verify external side effects before reporting success.
- **Skill** (`verify-outcomes`) — the full workflow and claim-type reference.
- **Command** (`/demo`) — see a false claim get caught, in under a minute, with no key.
- **Command** (`/verify`) — verify a claimed outcome on demand.

## Setup

Install the plugin, then set `DIDWORK_API_KEY` in your environment (get a key at [didwork.sh/console](https://didwork.sh/console)). `http.ok` claims — "is this URL healthy?" — work with no key at all:

```sh
curl -s https://api.didwork.sh/v1/verify \
  -H 'content-type: application/json' \
  -d '{"type":"http.ok","expected":{"url":"https://your.app/health"}}'
```

Using Claude Code instead? The same plugin is packaged for Claude Code at [didworksh/claude-plugin](https://github.com/didworksh/claude-plugin).

## About this repository

This repo contains only the plugin packaging: manifests, rules, skills, and the MCP configuration. The DidWork verification service itself is a hosted API at `https://api.didwork.sh`; the client SDKs are published as [`@didwork/sdk`](https://www.npmjs.com/package/@didwork/sdk) (TypeScript) and `didwork` (Python).

Docs: https://didwork.sh/docs · Contact: https://didwork.sh

## License

The contents of this repository (plugin configuration and documentation) are licensed under the Apache License, Version 2.0 — see [LICENSE](LICENSE). The DidWork hosted service is a separate commercial offering and is not licensed by this repository.

DidWork supplies evidence; the agent or workflow carries out repairs. Failed and unknown checks do not revoke existing authorization. Reconcile provider state before repeating consequential actions, and ask for help only when a concrete dependency requires user input or new permission.
