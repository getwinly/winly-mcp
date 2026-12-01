---
name: winly-stale-leads
description: Finds Winly contacts who received the latest message and have not replied, and drafts follow-ups for the user to review. Use when the user asks who they should follow up with or which leads went quiet.
---

# Winly stale leads

1. Call `get_stale_leads` (default: the last 14 days, say so). Use `list_contacts` to narrow by owner, tag or status if the user names one.
2. Show the list with name, last message, and how long it has been quiet. Offer to search conversations (`search_conversations`) if the user wants context on a person.
3. If the user wants a follow-up, draft the message in the chat and wait. Drafts are suggestions for the user to edit.
4. Send only when the user asks you to send and has approved the exact text for that contact. Then call `send_dm` once for that contact. The contact must already exist in Winly, and the text is limited to 1,000 characters.
5. After sending, say what was sent and to whom. Do not retry a send that returned an error until the user confirms; the first request may already have gone through.
6. Never send to a list in one step. Each message needs its own approval.
