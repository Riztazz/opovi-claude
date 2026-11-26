# opovi-claude-code

The Opowi plugin for Claude Code. A person sends AI issues from their Opowi world, then types a fetch command in
Claude Code, and Claude serves them with the world's own skills. Nothing waits and nothing wakes.

Status: built from opovi-agent-kit 0.2.0, and `claude plugin validate --strict` passes. Not yet tried against a live
Opowi server.

## Install

In Claude Code:

```
/plugin marketplace add <owner>/opovi-claude-code
/plugin install opovi@opovi
```

Claude Code then asks for two values. `/plugin configure opovi@opovi` asks again, for a new token.

| Setting | What it is | Kept |
|---|---|---|
| `server_url` | The address of your Opowi install, such as `https://opowi.example.com`, with no trailing slash | `settings.json` |
| `token` | An agent token from Opowi, Settings, You, Agent connection. It acts for 90 days | The platform's secure credential store (`sensitive`) |

Then, in Opowi, open the world's Agent connection panel and save the world's harness for Claude Code into a folder of
its own. Open Claude Code in that folder and type a command.

To update: `claude plugin marketplace update opovi`, then `claude plugin update opovi@opovi`, then start Claude Code
again. An Opowi server that needs a newer plugin says so on the first claim (`ai-handoff.kit-outdated`).

## Commands

| Command | What Claude does |
|---|---|
| `/opovi:fetch-list` | Shows this world's open issues, numbered oldest first. Serves none. |
| `/opovi:fetch-single <id or number>` | Serves one issue, by id or by its number in the list. With none, the oldest open one. |
| `/opovi:fetch-all` | Serves every open issue, oldest first, one proposal each, then ends the turn. |

Each proposal waits in Opowi until you accept it. A folder with no `opovi.json` gets the steps to save one, and a
folder whose harness is older than the world's gets the panel's address, with nothing claimed.

## Layout

```
.claude-plugin/marketplace.json   makes this repository installable: marketplace "opovi", one plugin at ./
.claude-plugin/plugin.json        name "opovi", version (= KIT_VERSION, set by the kit), userConfig server_url and token (sensitive)
.mcp.json                         server "opovi": http, url ${user_config.server_url}/api/plugins/ai-handoff/mcp,
                                  headers { "Authorization": "Bearer ${user_config.token}" }
commands/fetch-list.md            written by opovi-agent-kit's sync.py
commands/fetch-single.md          takes $ARGUMENTS
commands/fetch-all.md
KIT_VERSION                       the kit version these commands came from, sent to claim as kitVersion
```

Each command's frontmatter pre-allows only the Opowi tools it calls (`mcp__plugin_opovi_opovi__<tool>`), takes
Bash, PowerShell, Write, Edit, NotebookEdit, WebFetch and WebSearch out of Claude's tools for that turn, and sets
`disable-model-invocation`, so Claude never runs a fetch on its own. Reading the world folder uses Claude Code's
read-only file tools, which need no grant.

## What it may do

- It calls four Opowi tools, all on the Opowi server: `list_issues`, `claim`, `read_project`, `submit_proposal`. The
  commands allow these four and no other.
- It holds no hook and no script, and it never asks Claude Code for file-writing or shell tools.
- It reads only the issues of the token's own person, and changes nothing until that person accepts a proposal.

## Built from

The commands, `KIT_VERSION` and the manifest's `version` come from `opovi-agent-kit`. Change them there and run its
`sync.py`, never here by hand. `py -3 sync.py --check` in the kit fails when this repository differs.

## References

- Claude Code plugins reference: https://code.claude.com/docs/en/plugins-reference
