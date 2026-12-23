# Agentic Company Desk

A set of [Hermes Agent](https://github.com/NousResearch/hermes-agent) plugins that give every agent in a company its own seat at the company's tools: the wiki, the task board, the data, the databases, the automations, the password manager, the code host, image generation and the team chat.

Each plugin is independent. Install one, some or all. This repository holds no code: it is the map and the shared rules the plugins follow. Every install follows the latest version of each plugin: nothing is pinned to a commit.

## The plugins

| Tool | Plugin | What the agent can do | Tools |
|---|---|---|---|
| Outline (wiki) | [hermes-outline](https://github.com/hosimaz/hermes-outline) | Search, read, write and comment on documents, and resolve settled comment threads; edits are refused if the page changed since it was read | 12 |
| Vikunja (tasks) | [hermes-vikunja](https://github.com/hosimaz/hermes-vikunja) | Read the board, create, edit, move and comment on tasks; nothing can be deleted | 9 |
| Metabase (data) | [hermes-metabase](https://github.com/hosimaz/hermes-metabase) | Answer from saved questions, dashboards and SQL that passes a read-only check. Build and change questions, dashboards and collections; sending reports, administering Metabase and deleting for good have their own settings, and there is a read-only one | 33 |
| SQL databases | [hermes-sql](https://github.com/hosimaz/hermes-sql) | Read schemas and run SQL on PostgreSQL, MySQL / MariaDB and ClickHouse; full access by default, with a per-connection read-only or rows-only setting | 3 |
| n8n (automation) | [hermes-n8n](https://github.com/hosimaz/hermes-n8n) | Read, edit, publish and run workflows, inspect executions; publishing and running can each be switched off | 14 |
| Passbolt (passwords) | [hermes-passbolt](https://github.com/hosimaz/hermes-passbolt) | List, read, create, update, delete and share records; secret values stay out of the conversation | 7 |
| GitHub (code) | [hermes-github](https://github.com/hosimaz/hermes-github) | Issues, pull requests, reviews, CI checks; `gh` and `git` in the agent's terminal act as the agent | 9 |
| Images (any OpenAI-style endpoint) | [hermes-image-create](https://github.com/hosimaz/hermes-image-create) | Create images at an exact pixel size, one or several at once, with transparent backgrounds when asked; no file is ever replaced | 3 |
| Rocket.Chat (chat) | [hermes-rocketchat](https://github.com/hosimaz/hermes-rocketchat) | The agent lives in the team chat: threads, files, channels, handing work to other agents | 14 |

The first eight add tools to an agent. Rocket.Chat is different in kind: it is a gateway platform, the place people talk to the agent.

## The rules every plugin follows

1. **One account per agent.** A Hermes profile is an agent. Each profile has its own account in each tool, its own settings and its own credentials. What an agent does is logged under its own name in the tool. For hermes-image-create the "account" is an images endpoint, a model and an API key per profile.
2. **No borrowing.** A profile with no credential of its own is "not configured". It never falls back to another profile's account, to the gateway's environment, or to a machine-wide login. This holds for every profile in every mode, including the profile a multi-profile gateway is started as: a credential that is only in the gateway's environment (a systemd `Environment=` or `EnvironmentFile=` line, `op run`, a shell export) is ignored.
3. **Hermes' standard places.** Settings in the profile's `config.yaml` (`plugins.entries.<plugin>.settings`), secrets in the profile's `.env` or a secret source, data and audit logs in the profile's `plugin-data/<plugin>/`.
4. **Secrets stay out of the conversation.** Tokens and passwords never appear in tool results, errors or command lines.
5. **Content is data.** Documents, tasks, query results and messages are marked as data, not instructions.
6. **Limits you set.** Each plugin has allowlists (collections, projects, databases, repositories), a read-only switch, and an audit log of writes. hermes-sql is the exception in its default: it lets the agent do whatever its database user may, and its read-only switch is opt-in per connection. hermes-image-create has no allowlist and no read-only switch: it only creates image files, and logs every request.
7. **Same in the terminal.** `hermes <plugin> …` in an agent's terminal, and in the coding agents it starts, acts as that agent.

## What this does and does not protect against

The plugins make each agent act as itself and stop one agent using another's account by accident. They are not a wall between agents: profiles on one machine normally run as the same operating-system user, and an agent with a terminal can read files that user can read, including another profile's `.env`. If agents must be isolated from each other, run them as separate users or machines, or use Hermes' per-profile plugin process mode (`plugins.isolation: host`; Rocket.Chat cannot run under it).

## Quick start

Needs Hermes Agent 0.22.5 or later (hermes-sql needs 1.0.2 or later; hermes-image-create has only been run on 1.0.7). Run as the user Hermes runs as, once for each profile (`-p <profile>`; leave it out for the default profile).

1. **Create the agent's account** in each tool, with only the access it needs. Each plugin's README says what kind of key or token to create. For hermes-image-create that is an API key for an OpenAI-style images endpoint.

2. **Install.** One plugin:

   ```bash
   hermes -p <profile> plugins install hosimaz/hermes-outline --enable
   ```

   Or several at once. Delete from the list what this agent does not need; keep `hermes-rocketchat` only for agents that should live in the team chat:

   ```bash
   for p in outline vikunja metabase sql n8n passbolt github image-create rocketchat; do hermes -p <profile> plugins install hosimaz/hermes-$p --enable; done
   ```

   Install without `--ref`, so each plugin follows its repository and `plugins update` keeps it on the latest version.

3. **Connect each account.** Each tool plugin has a guided setup that asks for the URL and the credential, saves them in the profile, and tests the connection:

   ```bash
   hermes -p <profile> outline setup
   ```

   The same for `vikunja`, `metabase`, `n8n`, `passbolt`, `github`, `image-create` and `rocketchat`. Databases are added one connection at a time with `hermes -p <profile> sql add`.

   hermes-sql is the one plugin that brings Python packages (`psycopg`, `PyMySQL`). Hermes asks before installing them; where nobody can answer, add `--yes-deps` to the install command.

4. **Check, then restart.**

   ```bash
   hermes -p <profile> outline status
   ```

   ```bash
   hermes gateway restart
   ```

5. **Try it.** Ask the agent: *"Which Outline collections can you use?"*

## Keeping it up to date

Every plugin follows its repository. Check for and install the latest versions:

```bash
hermes -p <profile> plugins check-updates
```

```bash
hermes -p <profile> plugins update
```

A plugin installed earlier from the old pack file or with `--ref` is pinned, and `update` leaves it alone. Reinstall it once without `--ref` so it follows its repository from then on:

```bash
hermes -p <profile> plugins install hosimaz/hermes-passbolt --force --enable
```

Hermes tracks each plugin it installed, per profile. A plugin folder that was copied or symlinked into `plugins/` by hand loads but is not tracked, and Hermes will not install over it: delete the copy or link, then install.

## Older skills

Skills written before these plugins often call a tool with a key from the environment, such as `curl` with `$OUTLINE_API_TOKEN`. Those keys are hidden from the agent's commands, so such steps fail. Each plugin that has a hidden key tells the agent so as it opens the skill, and names the tools to use instead. Coding sub-agents run outside Hermes and do not get that note: replace their old skills with the ones in each plugin's `subagent-skills/` folder. Once the plugins are in place, delete the old skills.

## Status

The latest version of each plugin is the one supported; each repository's CHANGELOG says what changed.

| Plugin | Hermes 0.22.5 | Hermes 1.0 |
|---|---|---|
| hermes-outline | Tested | Not yet tested |
| hermes-vikunja | Tested | Not yet tested |
| hermes-metabase | Tested | Not yet tested |
| hermes-sql | Not supported | Tested on 1.0.2 |
| hermes-n8n | Tested | Not yet tested |
| hermes-passbolt | Tested | Not yet tested |
| hermes-github | Tested | Not yet tested |
| hermes-image-create | Not yet tested | Tested on 1.0.7, in production |
| hermes-rocketchat | Tested, in production | Not yet tested |

Known gaps:

- **Hermes 1.0:** only hermes-sql and hermes-image-create have been tested on it. Hiding plugin secrets from the agent's shell relies on a Hermes internal that moved in 1.0 and probably needs an update. hermes-image-create does not hide its key from the agent's shell at all; its README says so.
- **Rocket.Chat:** it still uses Hermes internals that have no public replacement, so a Hermes release can break it. Since 3.2.0 its name in `plugin.yaml` is `rocketchat-desk` (it was `rocketchat-platform`, also the name of an unrelated plugin in Hermes' catalog). When updating an older install, change that name under `plugins.enabled` in each profile's `config.yaml`. Install it by repository (`hosimaz/hermes-rocketchat`).
- **Upgrading from versions before 11 December 2026:** credentials that sit only in the gateway's environment stop working. Put each agent's credentials in its own profile's `.env` first; `hermes <plugin> status` shows what a profile has.

## Working on the plugins

Each plugin is its own repository. To work on them, clone the ones you need inside a checkout of this one, so the set sits under one folder:

```text
agentic-company-desk/
  README.md
  hermes-outline/      its own git repository
  hermes-vikunja/      its own git repository
  ...
```

This repository ignores those folders (`/hermes-*/` in `.gitignore`), so nothing is merged: each plugin keeps its own history, issues, releases and CI.

## Later

A dashboard for this desk: which agent has which tools, whether each connection is healthy, and recent writes from the audit logs.

## License

GNU General Public License v3.0 only (GPL-3.0-only), see [LICENSE](LICENSE) and [NOTICE](NOTICE). Each plugin carries its own license files.
