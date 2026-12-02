---
name: winly-pipeline-review
description: "Summarizes a Winly pipeline for a date range: leads by stage, response rate, speed to lead, leaks, and teammate activity. Use when the user asks how their pipeline, follow-up speed, or team is doing in their Instagram and Facebook DMs."
---

# Winly pipeline review

Date ranges for these reports are limited to 90 days. Default to the last 30 days and say so.

1. Call `get_lead_summary` for the range.
2. Call `get_response_rate` for the range (overall and by teammate).
3. Call `get_speed_to_lead` for the range.
4. Call `get_pipeline_leaks` to find inactive contacts and missed follow-ups by stage or teammate.
5. If the user asks about people, call `get_rep_performance`.
6. Present a short summary: what is going well, what slipped, and three contacts or stages worth a look. Quote the numbers the tools returned and name the date range. Do not estimate numbers the tools did not return.
7. This skill is read-only. If the user wants to act on a finding, offer the winly-stale-leads or winly-lead-housekeeping skill.
