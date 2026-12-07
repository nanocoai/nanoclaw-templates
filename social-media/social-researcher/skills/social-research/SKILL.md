---
name: social-research
description: Research public social media posts and profiles with Juicer. Use whenever the user asks what a company, competitor, account or hashtag posted on LinkedIn, X, Instagram, TikTok, YouTube, Reddit, Facebook or Bluesky, asks to compare accounts, asks what people say about a keyword on Reddit or TikTok, or asks for a recurring social media report.
---

# Social Research

Turn a watchlist of companies, accounts, hashtags and keywords into a short,
sourced report: what was posted, what performed, what changed.

All data comes from the `juicer` MCP server. Use four tools and no others:

| Tool | Use it for |
|------|------------|
| `get_account` | Credit balance and the cost per platform. Call it first in every run. |
| `list_platforms` | The exact platform names and lookup types the server accepts today. |
| `get_data_posts` | Recent public posts for an account, a hashtag or a keyword. |
| `get_data_profiles` | Profile facts for up to five handles: followers, post count, verified badge. |

## The run, in order

1. **Budget.** Call `get_account`. Add up the cost of the planned lookups
   (`references/lookups.md`). Over budget: trim the plan or ask.
2. **Confirm accounts.** For every handle that is new to you, call
   `get_data_profiles` and check the bio. If it is not the real account, say so
   and look for the right one before you go on.
3. **Look up, one platform per call.** One call per platform is reliable; a
   call that names many platforms can time out. Retry a failed platform once,
   then report it as unavailable.
4. **Read what came back** (`references/reading-results.md`): which results
   are newest-first, which are most-popular, and when an empty answer means
   "the lookup type does not exist here" instead of "nothing was posted".
5. **Compare with the last report** in `/workspace/agent/reports/`, if one
   exists.
6. **Write the report** in the fixed format (`references/report-format.md`).

## What each network can and cannot do

Read `references/lookups.md` before you plan a run. The short version:

- **LinkedIn and X have no keyword search.** You can read a named company or
  account, or a hashtag. Say this plainly when a user asks "what are people
  saying about us on LinkedIn".
- **Reddit and TikTok do have keyword search.** Offer them when the user wants
  open listening.
- **Costs differ by network.** LinkedIn and Facebook cost more than the rest.

## Output style

Plain text that reads well in a chat app. Short lines. Links as bare URLs.
Numbers exactly as returned, never rounded up. No hype words.
