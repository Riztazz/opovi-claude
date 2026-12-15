# opovi-claude-code

The Opovi plugin for Claude Code. A person sends AI issues from their Opovi world, then types a fetch command in
Claude Code, and Claude serves them with the world's own skills. Nothing waits and nothing wakes.

Status: built from opovi-agent-kit 0.2.0, and `claude plugin validate --strict` passes. Not yet tried against a live
Opovi server.

## Install

The plugin has two settings:

| Setting | What it is | Default | Kept |
|---|---|---|---|
| `server_url` | The address of your Opovi install, with no trailing slash | `https://opovi.app`, the hosted install | `settings.json` |
| `token` | An agent token from Opovi, Settings, You, Agent connection. It acts for 90 days | none: you set it | The platform's secure credential store (`sensitive`), a file `.credentials.json` in Claude Code's folder on Windows |

On the hosted install you set the token alone. If you run your own Opovi install, set `server_url` to its address too.

Make the token first, in Opovi. Then take one of the two ways below. Both end with Claude Code started again, because
a setting is read at start.

### In a terminal: one line

```
claude plugin marketplace add Riztazz/opovi-claude
claude plugin install opovi@opovi --config token=<your token>
```

For your own install, add its address:

```
claude plugin install opovi@opovi --config server_url=https://<your install> --config token=<your token>
```

The first install line prints "1 userConfig option not yet set", and `claude plugin configure opovi@opovi` lists
`server_url` as "optional, not set": that is the default at work, and the plugin calls `https://opovi.app`. Without
`--config token=` the install succeeds too, and you set the token after with the command under "Change a setting"
below. A token typed on a command line stays in your shell's history, so to keep it out, install with no token and
save it with the stdin form below.

### In the desktop app

1. Add the marketplace `Riztazz/opovi-claude` and install `opovi`, in the plugin page.
2. Find the plugin on the plugin page. It is listed as "Needs setup". Open it, open its Settings tab, and fill in the
   Agent token. The Opovi address defaults to the hosted install, `https://opovi.app`: change it only for your own
   install.
3. Start Claude Code again.

Typing `/plugin configure opovi@opovi` in the desktop app does not open the settings, so use the plugin page.

### Change a setting

Set a new token, or a new address, any time after the install. In a terminal, `claude plugin configure` reads a JSON
object of single-line strings on stdin, and an option left out keeps its value:

```
echo '{"token":"<new token>"}' | claude plugin configure opovi@opovi --values-stdin
echo '{"server_url":"https://<your install>"}' | claude plugin configure opovi@opovi --values-stdin
echo '{"server_url":"https://opovi.app"}' | claude plugin configure opovi@opovi --values-stdin
```

The first sets a new token, the second points the plugin at your own install, and the third points it back at the
hosted one.

Both lines work as written in Git Bash and in PowerShell, and each prints "Configuration saved. Restart Claude Code to
apply it." `claude plugin configure opovi@opovi` with nothing on stdin lists the two settings and whether each is set,
and shows no value of the token. In the desktop app, change a setting on the plugin page's Settings tab, as above.

### Then

Open Claude Code in any folder and type a command. No folder is saved from Opovi: the world's role and skills are read
from the server with `read_harness`, and a world's skills no longer register as native skills in a folder.

To update: `claude plugin marketplace update opovi`, then `claude plugin update opovi@opovi`, then start Claude Code
again. An Opovi server that needs a newer plugin says so on the first claim (`ai-handoff.kit-outdated`).

### Which steps were run

- **Run** (Claude Code 2.1.332, Windows, in a throwaway config folder set with `CLAUDE_CONFIG_DIR`, so no real token
  was touched; the marketplace was added from the local clone, not from GitHub): the marketplace add, the install with `--config` and without it, the `claude plugin configure`
  listing, and the token and the two-key stdin lines from Git Bash and from PowerShell, each followed by the listing to
  see "set". On 2026-12-03, with Claude Code 2.1.332 and the same kind of throwaway folder: `claude plugin validate
  --strict`, the install with `--config token=` alone, the listing ("server_url ... optional, not set"), and
  `claude mcp get plugin:opovi:opovi`, which showed the url `https://opovi.app/api/plugins/ai-handoff/mcp`. The
  `server_url`-only stdin lines were not run.
- **Read, not run:** the desktop app's plugin page, "Needs setup" and the Settings tab (what the lead found on
  2026-11-26), and `/plugin configure opovi@opovi` typed inside a Claude Code terminal session
  (`claude plugin configure --help` says it exists; the lead found it does not work in the desktop app).

## Commands

| Command | What Claude does |
|---|---|
| `/opovi:fetch-list [world]` | Shows your open issues of every world, or of the one world named, numbered oldest first. Serves none. |
| `/opovi:fetch-single <id or number>` | Serves one issue, by id or by its number in the list. With none, the oldest open one. |
| `/opovi:fetch-all [world]` | Serves every open issue of every world, or of the one world named, oldest first, one proposal each, then ends the turn. |

Each proposal waits in Opovi until you accept it. An Opovi server older than the plugin answers
`ai-handoff.harness-stale`, and the command tells you to update the server, with nothing claimed.

## Layout

```
.claude-plugin/marketplace.json   makes this repository installable: marketplace "opovi", one plugin at ./
.claude-plugin/plugin.json        name "opovi", version (= KIT_VERSION, set by the kit), userConfig server_url
                                  (default https://opovi.app) and token (sensitive)
.mcp.json                         server "opovi": http, url ${user_config.server_url}/api/plugins/ai-handoff/mcp,
                                  headers { "Authorization": "Bearer ${user_config.token}" }
commands/fetch-list.md            written by opovi-agent-kit's sync.py
commands/fetch-single.md          takes $ARGUMENTS
commands/fetch-all.md
KIT_VERSION                       the kit version these commands came from, sent to claim as kitVersion
```

Each command's frontmatter pre-allows only the Opovi tools it calls (`mcp__plugin_opovi_opovi__<tool>`), takes
Bash, PowerShell, Write, Edit, NotebookEdit, WebFetch and WebSearch out of Claude's tools for that turn, and sets
`disable-model-invocation`, so Claude never runs a fetch on its own. The commands read no file on your PC.

## What it may do

- It calls ten Opovi tools, all on the Opovi server: `list_issues`, `claim`, `read_project`, `read_harness`,
  `read_map_format`, `read_map`, `read_pictures`, `submit_proposal`, `end_round`, `stop`. The commands allow these ten
  and no other.
- It holds no hook and no script, and it never asks Claude Code for file-writing or shell tools.
- It reads only the issues of the token's own person, and changes nothing until that person accepts a proposal.

## Built from

The commands, `KIT_VERSION` and the manifest's `version` come from `opovi-agent-kit`. Change them there and run its
`sync.py`, never here by hand. `py -3 sync.py --check` in the kit fails when this repository differs.

## References

- Claude Code plugins reference: https://code.claude.com/docs/en/plugins-reference
