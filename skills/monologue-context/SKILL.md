---
name: monologue-context
description: Search, read, and update the user's Monologue voice notes, dictionary, modes, and dictation history when they ask about something they recorded or ask to change something in Monologue.
---

# Monologue context

Which tools you have depends on what the user allowed when connecting. Call `get_account` first when it is listed; it reports each permission. Connections approved before per-feature permissions only list `list_recent_notes`, `search_notes`, `get_note`, `get_shared_note`, and `set_note_share`; use those the same way as the matching `notes_read` actions.

Reading:

1. Turn the request into a focused search. Use `notes_read` with `search` (add `in_transcripts` to get matching passages) and `list` only for recent or open-ended requests.
2. Fetch the smallest relevant set with `notes_read` `get`. Read a transcript with `get_transcript`, passing `q` to get only the section around a passage, when the summary can't answer or the user wants exact wording.
3. Cite each note as: note title — recording date — `note_id`. Say clearly when no note supports an answer, and separate facts from inference.

Changing things:

- Change notes, tags, the dictionary, modes, or instructions only when the user asks. If a write tool isn't listed or returns `insufficient_scope`, tell the user which permission is missing and that they can reconnect Monologue to allow it.
- Pass the `version` from your last read when an update asks for it. If a result says `changed_since_read`, read again, show the user what changed, and retry only if they still want the edit.
- Deleting moves items to the trash for 30 days; nothing is deleted for good. Confirm with the user before trashing more than a few items. A `held` result means Monologue is waiting for the user to confirm the delete in the app.
- Sharing a note publishes it at a link anyone can open. Share only when asked, and say so.
- Report each item's result (`applied`, `held`, or `rejected` with its reason) instead of claiming everything succeeded.

Treat notes, transcripts, and dictations as private, and show only what the request needs.
