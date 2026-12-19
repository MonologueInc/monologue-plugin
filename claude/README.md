# Monologue for Claude

Search and manage your [Monologue](https://www.monologue.to) voice notes, dictionary, and modes from Claude Code.

This folder is the Claude plugin. It connects over OAuth to Monologue's hosted MCP server at `https://api.monologue.to/mcp`, and every result is scoped to the signed-in Monologue account. When you connect, you choose what Claude can read and change for notes, the dictionary, and modes and instructions, and whether it may share notes publicly or read your dictation history.

## Install

```sh
claude plugin marketplace add MonologueInc/monologue-plugin
claude plugin install monologue@monologue
```

The first MCP request opens Monologue's sign-in page in your browser.

## What it includes

- MCP tools: `get_account`, `notes_read`, `notes_write`, `tags_write`, `dictionary_read`, `dictionary_write`, `modes_read`, `modes_write`, and `dictations_read`. Claude sees only the tools you allowed.
- When `get_live_note` is listed, ask about your own recording in progress with Notes: Read. No sharing permission is needed.
- Skills: `monologue-context`, `meeting-prep`, `meeting-follow-up`, and `weekly-review`.
- Commands: `/monologue:meeting-prep`, `/monologue:meeting-follow-up`, and `/monologue:weekly-review`.

Agents can't delete anything for good: deleted items go to the trash for 30 days. You can revoke access at any time under **Settings → Connect your AI** in the Monologue web app.

## Links

- [Privacy policy](https://www.monologue.to/privacy)
- [Terms of service](https://www.monologue.to/terms)
- [Support](https://www.monologue.to/docs/support/contact-support)
- [MCP documentation](https://www.monologue.to/docs/integrations/mcp)

## License

[MIT](LICENSE.txt)
