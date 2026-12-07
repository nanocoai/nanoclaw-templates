# Lookups: what each network accepts

Always confirm against `list_platforms`, which is the server's own current
answer. This table is the state when the template was written.

| Network | Lookup types for posts | Notes |
|---------|------------------------|-------|
| LinkedIn | `username`, `hashtag` | `username` is the company slug from the page address, for example `acme` in linkedin.com/company/acme. No keyword search. |
| X | `username`, `hashtag`, `mentions` | `mentions` takes an account handle, not a free keyword. |
| Instagram | `username`, `hashtag` | No keyword search. |
| TikTok | `username`, `hashtag`, `mentions` | `mentions` takes a keyword or phrase. |
| YouTube | `username`, `channel`, `hashtag` | |
| Reddit | `channel`, `mentions` | `channel` is a subreddit. `mentions` takes a keyword. |
| Facebook | `username`, `hashtag` | |
| Bluesky | `username`, `hashtag` | `username` is the full handle, for example `acme.bsky.social`. |
| Pinterest, Tumblr | `username`, `hashtag` | |
| Vimeo, Flickr, Giphy | `username` | |
| Google | `reviews` | Reviews of a named business. |

Profiles (`get_data_profiles`) exist for LinkedIn, X, Instagram, TikTok,
YouTube, Facebook, Bluesky, Pinterest and Google. Up to five handles per call.

## Cost

Each call spends credits per platform. Read the live numbers from
`get_account` (`credits.cost_per_call`). When the template was written,
Facebook and LinkedIn cost more than one credit per call and every other
platform cost one.

- A lookup the server rejects as an invalid term is not charged.
- A lookup that succeeds with zero posts is charged.
- Each further page of the same lookup is another call.

## Planning a weekly run

Count one call per (platform, account or hashtag). Example: three companies on
LinkedIn and X, plus two hashtags on each, is 3 x 2 + 2 x 2 = 10 calls. Work
out the credits from the live cost per platform before you start.
