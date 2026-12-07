# Social Researcher Template

A NanoClaw agent template for social media research: it reads public posts and
profiles for the companies, accounts and hashtags on a watchlist, and reports
what was posted, what got the most reactions and what changed since the last
report. It is read-only. It never posts, replies or follows.

Typical asks:

- "What did our three competitors post on LinkedIn and X this week?"
- "Compare our Instagram with theirs: followers, posting frequency, best post."
- "What is being posted on #b2bmarketing?"
- "What is Reddit saying about our product?"

## Paid service: Juicer

This template depends on one external service, and you supply **your own
key**.

- **Service:** [Juicer](https://www.juicer.io/api), a social media data API
  with an MCP server.
- **It is a paid service with a free tier.** Lookups spend Juicer credits.
- **Tier needed:** the free **Sandbox** plan is enough to try the template: it
  needs no credit card and includes a one-time credit allowance. A weekly
  report on a real watchlist needs a paid API plan or pay-as-you-go credits.
  See [Juicer API pricing](https://www.juicer.io/api/pricing).
- **What is limited on the free tier:** only the number of lookups. Every
  network and lookup type the template uses is available on Sandbox.

Two limits of the data, so nobody finds them after stamping:

- LinkedIn and X can be read by named company or account and by hashtag. They
  have **no keyword search**. Keyword search works on Reddit and TikTok.
- LinkedIn and Facebook lookups cost more credits than the other networks.
  The agent reads the live cost from Juicer before each run.

## Layout

```
social-researcher/
├── plugin.json                       # Agent Plugins manifest
├── mcp.json                          # one MCP server: Juicer (streamable-http), no secrets
├── ai.nanoco.nanoclaw/
│   ├── context/
│   │   └── instructions.md           # standing brief: watchlist, read-only rule, credit budget
│   └── tasks/
│       └── weekly-social-report.md   # Mondays 09:00, created paused
├── skills/
│   └── social-research/
│       ├── SKILL.md                  # the run, in order, and what each network can do
│       └── references/
│           ├── lookups.md            # lookup types per network, cost, planning a run
│           ├── reading-results.md    # result order, empty answers, what counts as a change
│           └── report-format.md      # the fixed report layout
└── README.md
```

## Stamp an agent from this template

```bash
ncl groups create --template social-media/social-researcher --name "Social Researcher"
```

Then wire it to a channel as usual (`/manage-channels`), and fill in the
**Watchlist** block in the agent's instructions: your own accounts, your
competitors, hashtags, keywords and a credit budget per report.

The weekly task is created paused. Resume it once the watchlist is filled in:

```bash
ncl tasks list --status paused
```

## Credentials: via OneCLI, not env vars

**No API key lives in this template.** `mcp.json` carries only the server URL.
The OneCLI gateway holds your Juicer key in its vault and injects it into
outbound HTTPS calls, so the key never sits in `mcp.json`, the container
environment or the chat.

Register one secret in the OneCLI vault (web UI at **http://127.0.0.1:10254**,
or `onecli secrets --help`):

| Service | API host to match | Auth style | Scopes | Where to get the key |
|---------|-------------------|------------|--------|----------------------|
| Juicer  | `api.juicer.io`   | `Authorization: Bearer <key>` | Juicer keys have no scopes. A key acts with the role of the user who created it. | [Juicer API dashboard](https://www.juicer.io/dashboard-api). Account owners and managers create keys. Every key starts with `jcr_`. |

### Attach the secret to the agent, before the first message

A stamped agent sees only the secrets attached to it. Saving the Juicer key in
the vault is not enough: attach it to this agent, either on the agent's page in
the OneCLI dashboard or from the command line:

```bash
onecli agents list      # find the agent named after this group, note its id
onecli secrets list     # note the id of the Juicer secret
onecli agents grants attach-secret --id <agent-id> --secret-id <secret-id>
```

Do this **before you send the agent its first message**. If the agent starts
without the key, its first call to Juicer is refused, the runtime remembers the
server as "needs sign-in" and stops trying.

### If the agent says the Juicer tools are not loaded

This happens when the agent ran once before the key was attached. Attach the
key, then clear what the runtime remembered and restart the group:

```bash
docker ps --format '{{.Names}}' | grep ncl-    # the agent's container
docker exec <container> rm -f /home/node/.claude/mcp-needs-auth-cache.json
ncl groups restart <agent-group-id>
```

If the tools are still missing, the runtime also stored a half-finished sign-in
for the server. Remove the `juicer` entry under `mcpOAuth` in
`/home/node/.claude/.credentials.json` inside the container and restart the
group again. (Seen with the Claude runtime on NanoClaw v2, December 2026.)

## Read-only, and how to keep it that way

The Juicer MCP server exposes more than this template uses, including tools
that create feeds, delete things and publish posts. The template restricts the
agent in its instructions to four read tools: `get_account`, `list_platforms`,
`get_data_posts` and `get_data_profiles`.

Instructions are not an access control. If you want a hard limit, create the
key on a separate Juicer account that has no feeds and no connected social
channels. A key on such an account has nothing to change or publish to.

## Predefined task

| Task | Schedule | What it does |
|------|----------|--------------|
| `weekly-social-report` | Mondays 09:00 (`0 9 * * 1`) | Checks the credit balance against the budget, runs the watchlist, compares with the last saved report and sends the report to the channel. Stops with one message if the watchlist is not filled in or the budget is too small. |

## Credit

Written by [Juicer](https://www.juicer.io).
