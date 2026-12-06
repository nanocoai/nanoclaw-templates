---
schedule: "0 8 * * 1-5"
---

# Weekday Queue Check

The schedule "0 8 * * 1-5" is a default: confirm the time at onboarding and
adjust it. Call `list_accounts`, then `list_posts` for scheduled posts in the
next three days. If any active channel has nothing scheduled in that window,
use the `collect-post-ideas` skill to add three ideas for it to the Ideas board
and tell the team which channels have gaps. Do not create, schedule or publish
posts in this task. Stay silent when every channel is covered.
