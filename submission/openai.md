# OpenAI submission packet

## Listing

The listing, review test cases, and release notes live in [`.codex-plugin/plugin.json`](../.codex-plugin/plugin.json) and import with the plugin ZIP. The root `plugin.json` has no `extensions.com.openai` object, so OpenAI reads these settings from the Codex manifest.

- Name: Monologue
- Category: Productivity
- Short description: Search and review your notes
- MCP server: `https://api.monologue.to/mcp` (OAuth with Dynamic Client Registration)
- Website: `https://www.monologue.to`
- Support: `https://www.monologue.to/docs/support/contact-support`
- Privacy: `https://www.monologue.to/privacy`
- Terms: `https://www.monologue.to/terms`
- Logo and composer icon: `assets/logo.png`

## Tool annotations

| Tool | readOnlyHint | destructiveHint | openWorldHint |
| --- | --- | --- | --- |
| `get_account` | true | false | false |
| `notes_read` | true | false | false |
| `dictionary_read` | true | false | false |
| `modes_read` | true | false | false |
| `dictations_read` | true | false | false |
| `notes_write` | false | true | true |
| `tags_write` | false | true | false |
| `dictionary_write` | false | true | false |
| `modes_write` | false | true | false |

Write tools are destructive because they can move items to the trash (restorable for 30 days). `notes_write` is open-world because its `share` action publishes a note at a public URL. Connections approved before per-feature permissions still list the original `list_recent_notes`, `search_notes`, `get_note`, `get_shared_note` (read-only) and `set_note_share` (destructive, open-world). Verify the live annotations in the portal's tool scan before submitting.

## Test cases

The five positive and three negative cases in `.codex-plugin/plugin.json` use the fictional notes that the backend script `scripts/seed_directory_reviewer.py` seeds into the reviewer account. Run each one with that account before recording the walkthrough, and turn sharing off again after the share case.

## Portal-only checklist

- Submit from an OpenAI account with Apps Management Write permission and verified developer or business identity.
- Complete the MCP domain challenge at `/.well-known/openai-apps-challenge`. Set the portal's token as `OAUTH__OPENAI_APPS_CHALLENGE_TOKEN` on the API and deploy.
- Enter the reviewer account and the video walkthrough URL in **Review details**. Never commit them here.
- When connecting the reviewer account, choose Read and edit for every feature and turn on Share notes publicly, so the write and share test cases work.
