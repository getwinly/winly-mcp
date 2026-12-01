---
name: winly-lead-housekeeping
description: Applies tags, sets a conversation status, or reassigns an owner in Winly after the user confirms each change. Use when the user asks to tag leads, archive or close a conversation, mark spam, or hand a lead to a teammate.
---

# Winly lead housekeeping

1. Use `list_contacts` to find the exact contacts. Confirm the list with the user.
2. Tags must already exist in Winly. `add_tag` and `remove_tag` match the exact name (not case sensitive) and do not create tags. If the tag is missing, tell the user to create it in Winly first.
3. Before each change, show the contact, the change, and the new value:
   - `add_tag` or `remove_tag`: the tag name.
   - `set_contact_status`: `open`, `close` (Archived in the Inbox) or `spam`.
   - `assign_contact_owner`: the teammate. This removes the conversation from the previous owner's assigned view.
4. Wait for a clear yes, then make that one change. Report the result. Do not batch several contacts into one approval unless the user approved that exact list.
5. If a call returns 429 Too Many Requests, wait and tell the user. Do not resubmit a write that may have gone through.
