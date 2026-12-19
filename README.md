# Monologue plugin

The official agent plugin for [Monologue](https://www.monologue.to). Search and manage your private voice notes, dictionary, modes, and dictation history from Codex, Claude Code, Cursor, Grok, Gemini CLI, and any client that supports the Agent Plugins specification.

Monologue connects over OAuth to `https://api.monologue.to/mcp`. Every result is scoped to the authenticated Monologue account. When you connect, you choose No access, Read, or Read and edit for notes, the dictionary, and modes and instructions, and whether the agent may share notes publicly or read your dictation history. Changes an agent makes show up on all your devices right away.

## What it can do

- Search notes by text, date, or transcript passage, and read notes, transcripts, and notes shared with you.
- Edit note titles and summaries, tags, speaker names, and notes to self, and move notes to the trash or restore them.
- Read and edit your dictionary, modes, and global instructions.
- Read your dictation history, with formatted and raw text, when dictation history sync is on.
- Turn a note's public share link on or off, if you allow sharing.
- Prepare for meetings, create follow-ups, and synthesize weekly reviews.

## Install

### Codex

```sh
codex plugin marketplace add MonologueInc/monologue-plugin
codex plugin add monologue@monologue
```

### Claude Code

```sh
claude plugin marketplace add MonologueInc/monologue-plugin
claude plugin install monologue@monologue
```

The Claude plugin lives in [`claude/`](claude/), a self-contained copy that holds only file types Claude's plugin directory accepts. Its skills, commands, logo, and license are copies of the shared files, and `make validate` fails if they drift.

### Cursor

Install Monologue from the Cursor Marketplace when the listing is approved. For local development, clone this repository and symlink it into Cursor's plugin directory:

```sh
git clone https://github.com/MonologueInc/monologue-plugin.git
mkdir -p ~/.cursor/plugins
ln -s "$(pwd)/monologue-plugin" ~/.cursor/plugins/monologue
```

### Grok

Install Monologue from the Grok plugin marketplace once the listing is approved. The Grok manifest is [`.grok-plugin/plugin.json`](.grok-plugin/plugin.json); it uses the same skills, commands, and [`.mcp.json`](.mcp.json) as Claude Code.

### Gemini CLI

```sh
gemini extensions install https://github.com/MonologueInc/monologue-plugin
```

Gemini's extension gallery discovers this repository through the `gemini-cli-extension` GitHub topic.

### Agent Plugins clients

The portable entry points are [`plugin.json`](plugin.json) and [`mcp.json`](mcp.json).

## Available MCP tools

| Tool | Purpose | Permission |
| --- | --- | --- |
| `get_account` | The signed-in account, this connection's permissions, and whether dictation history sync is on. | Any |
| `notes_read` | List, search (titles, summaries, or transcript passages), and read notes; read transcripts, shared notes, tags, and the notes trash. | Notes: Read |
| `get_live_note` | When listed, read your own recording in progress. Defaults to the last five minutes of transcript. | Notes: Read |
| `notes_write` | Edit titles and summaries, set tags, rename speakers, add or edit notes to self, move notes to the trash and restore them. `share` and `unshare` turn a public link on or off. | Notes: Read and edit; sharing needs Share notes publicly |
| `tags_write` | Create, rename, reorder, trash, and restore tags. | Notes: Read and edit |
| `dictionary_read` | List and search dictionary words and replacements, and the dictionary trash. | Dictionary: Read |
| `dictionary_write` | Add, edit, trash, and restore dictionary entries. | Dictionary: Read and edit |
| `modes_read` | List and read modes, the global instructions, and the modes trash. | Modes and instructions: Read |
| `modes_write` | Create, edit, trash, and restore modes, and set the global instructions. | Modes and instructions: Read and edit |
| `dictations_read` | List, search, and read dictation history (formatted and raw text) and usage stats. Works only when dictation history sync is on. | Dictation history |

Connections approved before per-feature permissions keep the original tools (`list_recent_notes`, `search_notes`, `get_note`, `get_shared_note`, `set_note_share`) until the user connects again.

For example, ask “What did we decide in the last two minutes of my current recording?” The agent can call `get_live_note` with `{"last_minutes": 2}`, including on older connections that list it. The transcript may change as speakers and words are corrected.

Agents can't delete anything for good. Deleted items go to the trash for 30 days, and deleting 5 or more dictionary entries or modes at once waits for the user to confirm in the Monologue app. Edits to text need the version from the agent's last read, so they never overwrite a change made since.

## Authentication and privacy

The first MCP request opens Monologue's browser-based OAuth flow, where you choose the permissions above. Each one is an OAuth scope: `notes:read` or `notes:edit`, `notes:write` (public sharing), `dictionary:read` or `dictionary:write`, `modes:read` or `modes:write`, and `dictations:read`. `offline_access` keeps you signed in. A tool call without the permission it needs returns `insufficient_scope` and changes nothing. To allow more, connect again. The read-only URL `https://api.monologue.to/mcp/readonly` never offers write tools, whatever you allowed. Credentials are managed by the host client and are not stored in this repository. Revoke access at any time under **Settings → Connect your AI** in the Monologue web app.

- [Privacy policy](https://www.monologue.to/privacy)
- [Terms of service](https://www.monologue.to/terms)
- [Support](https://www.monologue.to/docs/support/contact-support)
- [MCP documentation](https://www.monologue.to/docs/integrations/mcp)

## Development

```sh
make validate
make validate-network
claude plugin validate claude --strict --profile directory
```

Marketplace submission materials live in [`submission/`](submission/). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for release requirements.

## License

[MIT](LICENSE)
