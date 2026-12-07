---
schedule: "0 9 * * 1"
---

# Weekly social report

Runs unattended, with no chat attached. Deliver the finished report to the
user's channel.

1. Read the watchlist and the credit budget from your instructions. If the
   watchlist still holds only the bracketed examples, send one message asking
   the user to fill it in, and stop.
2. Call `get_account`. If the planned lookups cost more than the budget or
   more than the balance, send one message with the numbers and stop. Do not
   run a partial report silently.
3. Run the `social-research` skill for the whole watchlist, covering the last
   seven days.
4. Compare with the latest file in `/workspace/agent/reports/`.
5. Send the report in the fixed format and save it as
   `/workspace/agent/reports/report-[date].md`.

Use only `get_account`, `list_platforms`, `get_data_posts` and
`get_data_profiles`. Never call a Juicer tool that creates, changes, deletes
or publishes anything.
