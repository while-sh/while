<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://while.sh/icon-dark.png"><img src="https://while.sh/icon-light.png" width="96" height="96" alt=""></picture></p>

# while.sh

while (while.sh) is the platform that puts everyone's AI, ChatGPT, Claude, Copilot or Mistral, to work for the whole
company: access to your software, with each person's own access; your tools online, behind your company sign-in;
your rules, including a person's approval before what you choose.

Over the while.sh MCP server, your agent reads the company's software with your access and deploys apps on
while's hosting: web services, workers and scheduled jobs, each with its PostgreSQL database backed up every day,
storage and an optional custom domain. The credentials of the software you connect stay in while.sh. They go with each
call to that software, and no tool returns them. The MCP server works with Claude, ChatGPT, Cursor and any MCP agent.

This repository holds what you need to connect your agent to while, and example apps that deploy as they are.

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=while&config=eyJ1cmwiOiJodHRwczovL2FwcC53aGlsZS5zaC9tY3AifQ==)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_while-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=while&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.while.sh%2Fmcp%22%7D)

## Connect your agent

The MCP server is `https://app.while.sh/mcp` (Streamable HTTP). When a tool needs your account, a page opens in your browser: sign
in to while and authorize your agent. Claude Code, Cursor, Codex and VS Code open it at the first call. Without an
account, in Claude or ChatGPT, your agent shows you what it built at an unlisted trial link. It stays online for an
hour. Sign up within 24 hours to keep it.

The simplest way: paste this into your agent.

```text
Read while.sh/agents and help me get started with while.
```

Your agent connects with your account if you have one. Without one, in Claude or ChatGPT, it shows you what it
built at an unlisted trial link, online for an hour. Sign up within 24 hours to keep it.

Or connect it yourself:

| Agent | How |
|---|---|
| Claude Code | `claude mcp add --transport http --scope user while https://app.while.sh/mcp`, or this repository as a plugin: `/plugin marketplace add while-sh/while`, then `/plugin install while@while-sh` |
| Codex | `codex mcp add while --url https://app.while.sh/mcp`, then `codex mcp login while` |
| Hermes Agent | `hermes mcp add while --url https://app.while.sh/mcp --auth oauth --connect-timeout 300`, then add `trust: untrusted` to the `mcp_servers.while` entry in `config.yaml`: Hermes then asks before every tool that is not read-only |
| Gemini CLI | `gemini extensions install https://github.com/while-sh/while` |
| Cursor, VS Code | The buttons above |
| ChatGPT | Install the [while plugin](https://chatgpt.com/plugins/plugin_asdk_app_6aff264192dc819192f7d686a9468c74) from Plugins, on any plan |
| Claude, Mistral Vibe | Add a custom connector with the server address above |
| All of them at once | `curl -fsSL https://app.while.sh/install.sh \| sh` (writes only their config files, in your home folder) |

## What the tools can do

The agent has only the access of the person it works for. The tools that change something fall into five families.

| Family | What the tools do | What stops them |
|---|---|---|
| Publish | `deploy_app`, `rollback_app` and `create_preview` put an app online, with the person's own access. | An admin accepts before an app goes public, opens without an account, or links to another company account. A destructive change in production, a key left visible in the code, or a critical vulnerability always waits for a person. |
| Send | `invite_member` sends an invitation email. `request_access` sends a request to the people who can accept it. Alert channels send emails. `send_feedback` writes to the while team. `call_connection` calls the API of software your company connected. | A person confirms an invitation for someone outside the team. Alerts go only to team members, or to a public HTTPS address the team gives. `call_connection` reaches only a connection a person accepted, under its rules. |
| Delete | Tools delete apps, their data, members, roles, groups and credentials, and restore backups. | Deleting an app, its production version or its production data, or restoring a backup, always waits for a person. Removing members, roles, groups or credentials waits for the person to confirm that call. Some small cleanups run without it: an alert channel, a link between two apps, a cache, files the agent replaces itself. |
| Pay | No tool pays. | Changing the plan or a limit gives a link where the person does it. |
| Change access | Admin tools invite people and manage roles, groups, credentials, service accounts and the company's AIs. | The person confirms each call. A person grants an access request, changes the company sign-in, or creates or deletes a company account, in while. No tool does it. |

The full list, tool by tool: https://while.sh/en/docs/reference/mcp-tools/

## Example apps

Each folder deploys as is: open your agent in it and ask it to deploy with while.

| Example | What it shows |
|---|---|
| [express-postgres](examples/express-postgres) | A Node API with its PostgreSQL database |
| [express-cache](examples/express-cache) | A Redis-compatible cache |
| [express-s3-bucket](examples/express-s3-bucket) | Files in an S3 bucket |
| [scheduled-job](examples/scheduled-job) | A Python script that runs every morning |
| [discord-bot](examples/discord-bot) | A worker that runs around the clock, with no public address |
| [docker-container](examples/docker-container) | Your own Dockerfile |
| [static-page](examples/static-page) | A single HTML page, such as one made in a conversation |
| [nextjs-internal](examples/nextjs-internal) | An app open only to the people of your company account |

Each app is described by a short `while.yaml`. Its JSON Schema, for your editor:
`https://app.while.sh/schema/while.v1.json`.

## Learn more

- Docs: https://while.sh/en/docs/
- The MCP tools: https://while.sh/en/docs/reference/mcp-tools/
- Guides: https://while.sh/en/guides/
- Pricing: https://while.sh/en/pricing/

## Privacy and security

while is operated by Nextmap (NXT Initiative SAS, Paris). The privacy policy is at https://while.sh/en/privacy/ and
the terms at https://while.sh/en/terms/. Report a vulnerability to security@while.sh (see [SECURITY.md](SECURITY.md)).

## License

The example apps and configuration files in this repository are under the [MIT license](LICENSE). The while service
itself is not open source.
