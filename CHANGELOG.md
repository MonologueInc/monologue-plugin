# Changelog

## Unreleased

- Per-feature permissions chosen when connecting: No access, Read, or Read and edit for notes, the dictionary, and modes and instructions, plus switches for public sharing and dictation history.
- New MCP tools: `get_account`, `notes_read`, `notes_write`, `tags_write`, `dictionary_read`, `dictionary_write`, `modes_read`, `modes_write`, and `dictations_read`. Older connections keep the original five tools until they reconnect.
- Skills, README, and listings describe editing, the 30-day trash, and the read-only URL `https://api.monologue.to/mcp/readonly`.

## 1.0.0 — 2026-11-18

- Add portable Agent Plugins manifests (`plugin.json`, `mcp.json`).
- Add Codex, Claude Code, Cursor, Grok, and Gemini CLI adapters, published by Monologue Inc. from `MonologueInc/monologue-plugin`.
- Add the Monologue MCP integration over OAuth: list, search, and read notes with `notes:read`, read shared and public notes, and, with the `notes:write` permission, turn a note's public share link on or off.
- Add meeting preparation, meeting follow-up, weekly review, and general context skills.
- Add OpenAI review test cases, publication notes, a support URL, and a composer icon to the Codex manifest.
- Add marketplace submission packets and automated validation.
- Ship the Claude plugin as the self-contained `claude/` folder for Claude's plugin directory, with validation that keeps its copies in sync.
