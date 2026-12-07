# Reading results

## Order of results differs by network

- **Account lookups** (`username`, `channel`) return the account's recent
  posts. These carry real engagement numbers and are the best source for "what
  performed".
- **Hashtag lookups on LinkedIn, X and Instagram** return the newest posts,
  often minutes old with almost no reactions. Use them for "what is being
  posted", never for "top posts".
- **Hashtag lookups on YouTube and TikTok** return popular videos of any age.
  Check the date before calling something recent.

## Empty answers

Each platform in the answer has its own status. Read it before you interpret
an empty list.

- Success with zero posts: the lookup worked and found nothing. Report "no
  posts returned", with the network and the term.
- An invalid term: the handle, slug or lookup type is wrong for that network.
  Fix the term (for LinkedIn, the exact company slug) and try once more.
- A timeout or platform error: retry once. If it fails again, list the
  network under "Could not be read" in the report.

A `mentions` lookup on X that returns nothing does not prove that nobody
mentioned the account. Say that the lookup returned nothing.

## What counts as a change

Compared with the last saved report: a new post, a clear jump or drop in
posting frequency, a post with several times the account's usual reactions, a
new recurring topic or format, a change in follower count.

## Never

- Never merge two posts into one quote.
- Never report a number the answer does not contain. Some networks do not
  share views or shares; write "not shared by the network".
- Never judge tone without quoting the words it is based on.
