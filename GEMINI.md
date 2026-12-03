# Monologue

Use the Monologue MCP server to work with the user's voice notes, dictionary, modes, and dictation history. Access is scoped to the authenticated user's account and to the permissions they chose when connecting.

- Call `get_account` first when it is listed; it reports which permissions this connection has. Older connections list only `list_recent_notes`, `search_notes`, `get_note`, `get_shared_note`, and `set_note_share`.
- Search with `notes_read` (`search`, with `in_transcripts` for passages) and read the smallest relevant set with `get`. Read transcripts with `get_transcript` only when necessary.
- Change notes, tags, the dictionary, modes, or instructions only when the user asks. Pass the `version` from your last read when an update asks for it; on `changed_since_read`, read again first.
- Deleting moves items to the trash for 30 days. Confirm before trashing more than a few items. `held` means the user must confirm the delete in the Monologue app.
- Share a note only when the user asks. Tell them the link is public.
- Cite the note title, recording date, and `note_id` when presenting information from a note.
- Separate explicit facts from your own inference. Never invent missing note content.
- Do not expose private note content beyond what the user asked for.
