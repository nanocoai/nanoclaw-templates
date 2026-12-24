# Social Media Manager Template

A NanoClaw agent template for running a team's social media: collect post ideas,
draft and schedule posts across up to 16 networks (Instagram, TikTok, YouTube,
X, LinkedIn, Threads, Facebook, Bluesky, Pinterest, Google Business and more),
and report each week on what performed.

The agent works through [PosteAhora](https://posteahora.com), a social media
scheduler with a hosted MCP server. It never publishes without an explicit yes
in the chat; ideas go to PosteAhora's Ideas board without asking.

> **Paid service.** PosteAhora is a paid product. API and MCP access is included
> on every paid plan, starting with **Standard**; see
> [posteahora.com/pricing](https://posteahora.com/pricing). New accounts start
> with a 7-day trial. You bring **your own** PosteAhora account and API key.

## Layout

```
social-media-manager/
├── plugin.json                         # Agent Plugins manifest
├── mcp.json                            # PosteAhora's hosted MCP server (streamable-http), no secrets
├── ai.nanoco.nanoclaw/
│   ├── context/
│   │   └── instructions.md             # the agent's standing brief
│   └── tasks/
│       ├── weekday-queue-check.md      # weekdays 08:00: flag channels with nothing scheduled (paused)
│       └── weekly-performance-report.md # Mondays 09:00: last 7 days per platform (paused)
├── skills/
│   ├── collect-post-ideas/             # brainstorm into the Ideas board, never publishes
│   ├── schedule-content/               # draft, schedule and publish posts
│   │   └── references/                 #   caption format, content themes, media rules
│   └── analytics-report/               # summarize performance, seed ideas from what worked
└── README.md                           # this file
```

The skills are the same ones published in
[posteahora/agent](https://github.com/posteahora/agent).

## Stamp an agent from this template

```bash
ncl groups create --template social-media/social-media-manager --name "Social Media Manager"
```

Then wire it to a channel as usual (`/manage-channels`). On the first task the
agent asks for the team's voice, content pillars and timezone and saves them to
`content-themes.json` in its workspace.

Both recurring tasks start paused. Check them with
`ncl tasks list --group <agent-group-id> --status paused` and resume the ones
you want with `ncl tasks resume <task-id>`.

## Credentials: via OneCLI, not env vars

**No API key lives in this template.** `mcp.json` declares only the server URL.
The OneCLI gateway holds your PosteAhora key in its vault and adds it to
requests for the MCP host at the proxy boundary.

Register one secret in the OneCLI vault (web UI at **http://127.0.0.1:10254**,
or `onecli secrets --help`):

| Service | API host to match | Auth style | Where to get the key |
|---------|-------------------|------------|----------------------|
| PosteAhora | `mcp.posteahora.com` | `Authorization: Bearer <key>` | posteahora.com → **API** page (`/api`) → Create key |

When you create the key, grant these scopes:

```
accounts:read
posts:read
posts:write
ideas:read
ideas:write
analytics:read
media:write
```

A key is bound to the PosteAhora workspace that was active when you created it;
the agent sees and posts to that workspace's channels only. Connect the social
accounts themselves in PosteAhora (Connections) before the first task. A key
from a workspace where you are a viewer can read but not post.

## Credits

Template by [PosteAhora](https://posteahora.com).
