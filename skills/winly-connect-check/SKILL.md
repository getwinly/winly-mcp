---
name: winly-connect-check
description: Checks that Winly is connected and answering for the right account. Use when the user has recently installed Winly, asks if Winly is working, or says tools are missing. Runs one read-only lead summary over a short date range.
---

# Winly connection check

1. Ask the user which Winly account they expect to see, if they have more than one.
2. Call `get_lead_summary` for the last 7 days. This is read-only.
3. Tell the user what came back in one or two plain sentences (lead volume and stages) and ask them to confirm it matches their account.
4. If tools are missing or the call fails, point them to https://docs.getwinly.ai/articles/3164737322-mcp and tell them to sign in again from their client's connector or MCP settings.
5. Do not change anything in Winly during this check.
