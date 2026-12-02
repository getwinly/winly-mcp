---
name: winly-inbox-search
description: "Looks through Winly conversations and the inbox: unanswered chats, a topic or objection across conversations, or one contact's details. Use when the user asks to find, review or search DMs in Winly."
---

# Winly inbox and search

- For "what is waiting on me", call `list_inbox_conversations` with the unanswered filter and any status, channel or owner filter the user gave.
- For "who mentioned X", call `search_conversations` with the phrase and summarize the pattern. Quote short snippets only.
- For "tell me about this contact", call `list_contacts` with the name or filter.
- This skill is read-only. Do not change a status, tag, owner or message from here.
