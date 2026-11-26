# opovi-claude-code

The Opovi plugin for Claude Code. A person sends AI issues from their Opovi world, then types a fetch command in
Claude Code, and Claude serves them with the world's own skills. Nothing waits and nothing wakes.

Status: built from opovi-agent-kit 0.2.0, and `claude plugin validate --strict` passes. Not yet tried against a live
Opovi server.

## Install

The plugin needs two settings, and installing it sets neither:

| Setting | What it is | Kept |
|---|---|---|
| `server_url` | The address of your Opovi install, such as `https://opovi.example.com`, with no trailing slash | `settings.json` |
| `token` | An agent token from Opovi, Settings, You, Agent connection. It acts for 90 days | The platform's secure credential store (`sensitive`), a file `.credentials.json` in Claude Code's folder on Windows |

Make the token first, in Opovi. Then take one of the two ways below. Both end with Claude Code started again, because
a setting is read at start.

### In a terminal: one line

```
claude plugin marketplace add Riztazz/opovi-claude
claude plugin install opovi@opovi --config server_url=https://opovi.example.com --config token=<your token>
```

Without the two `--config` flags the install succeeds and prints "2 userConfig options not yet set". Set them after
with the command under "Change a setting" below. A token typed on a command line stays in your shell's history, so to
keep it out, install with `--config server_url=...` alone and save the token with the stdin form below.

### In the desktop app

1. Add the marketplace `Riztazz/opovi-claude` and install `opovi`, in the plugin page.
2. Find the plugin on the plugin page. It is listed as "Needs setup". Open it, open its Settings tab, and fill in the
   Opovi address and the Agent token.
3. Start Claude Code again.

Typing `/plugin configure opovi@opovi` in the desktop app does not open the settings, so use the plugin page.

### Change a setting

Set a new token, or a new address, any time after the install. In a terminal, `claude plugin configure` reads a JSON
object of single-line strings on stdin, and an option left out keeps its value:

```
echo '{"token":"<new token>"}' | claude plugin configure opovi@opovi --values-stdin
echo '{"server_url":"https://opovi.example.com","token":"<new token>"}' | claude plugin configure opovi@opovi --values-stdin
```

Both lines work as written in Git Bash and in PowerShell, and each prints "Configuration saved. Restart Claude Code to
apply it." `claude plugin configure opovi@opovi` with nothing on stdin lists the two settings and whether each is set,
and shows no value of the token. In the desktop app, change a setting on the plugin page's Settings tab, as above.

### Then

In Opovi, open the world's Agent connection panel and save the world's harness for Claude Code into a folder of its
own. Open Claude Code in that folder and type a command.

To update: `claude plugin marketplace update opovi`, then `claude plugin update opovi@opovi`, then start Claude Code
again. An Opovi server that needs a newer plugin says so on the first claim (`ai-handoff.kit-outdated`).

### Which steps were run

- **Run** (Claude Code 2.1.332, Windows, in a throwaway config folder set with `CLAUDE_CONFIG_DIR`, so no real token
  was touched; the marketplace was added from the local clone, not from GitHub): the marketplace add, the install with `--config` and without it, the `claude plugin configure`
  listing, and both stdin lines above from Git Bash and from PowerShell, each followed by the listing to see "set".
- **Read, not run:** the desktop app's plugin page, "Needs setup" and the Settings tab (what the lead found on
  2026-11-26), and `/plugin configure opovi@opovi` typed inside a Claude Code terminal session
  (`claude plugin configure --help` says it exists; the lead found it does not work in the desktop app).

## Commands

| Command | What Claude does |
|---|---|
| `/opovi:fetch-list` | Shows this world's open issues, numbered oldest first. Serves none. |
| `/opovi:fetch-single <id or number>` | Serves one issue, by id or by its number in the list. With none, the oldest open one. |
| `/opovi:fetch-all` | Serves every open issue, oldest first, one proposal each, then ends the turn. |

Each proposal waits in Opovi until you accept it. A folder with no `opovi.json` gets the steps to save one, and a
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

Each command's frontmatter pre-allows only the Opovi tools it calls (`mcp__plugin_opovi_opovi__<tool>`), takes
Bash, PowerShell, Write, Edit, NotebookEdit, WebFetch and WebSearch out of Claude's tools for that turn, and sets
`disable-model-invocation`, so Claude never runs a fetch on its own. Reading the world folder uses Claude Code's
read-only file tools, which need no grant.

## What it may do

- It calls four Opovi tools, all on the Opovi server: `list_issues`, `claim`, `read_project`, `submit_proposal`. The
  commands allow these four and no other.
- It holds no hook and no script, and it never asks Claude Code for file-writing or shell tools.
- It reads only the issues of the token's own person, and changes nothing until that person accepts a proposal.

## Built from

The commands, `KIT_VERSION` and the manifest's `version` come from `opovi-agent-kit`. Change them there and run its
`sync.py`, never here by hand. `py -3 sync.py --check` in the kit fails when this repository differs.

## References

- Claude Code plugins reference: https://code.claude.com/docs/en/plugins-reference
