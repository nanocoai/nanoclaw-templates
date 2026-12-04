# GreenTick

A NanoClaw template for the signed-in owner's WhatsApp Business account in GreenTick: list accounts and approved templates, read an open chat, draft a reply, send a message they asked to send, schedule or cancel a broadcast, file a template, import contacts, and publish an automation.

GreenTick is paid. The owner needs a Starter, Standard, or Premium plan and signs in to their own account. Plans are at https://greentick.ai. This template quotes no price. It has no affiliate link, billing, or shared key.

NanoClaw's `/add-whatsapp` skill links a personal WhatsApp number with a QR code. This template uses the WhatsApp Business account the owner already connected in GreenTick.

## Credentials

The owner signs in with OAuth. The template ships no key. A `gt_live_` API key cannot connect. `mcp.json` has the server URL only: no `headers`, no `env`, and no placeholder. This server starts without an environment variable.

| Service | API host | Auth | Scopes | Where the owner signs in |
| --- | --- | --- | --- | --- |
| GreenTick | `api.greentick.ai` | OAuth 2.1, `Authorization: Bearer`. PKCE `S256`. Public client, no client secret. | `mcp`, `offline_access` | https://dashboard.greentick.ai |

Server URL: `https://api.greentick.ai/mcp`. Use that exact URL. It does not redirect. Transport: Streamable HTTP.

- Authorization endpoint: `https://api.greentick.ai/oauth/authorize`
- Token endpoint: `https://api.greentick.ai/oauth/token`
- Protected resource metadata: `https://api.greentick.ai/.well-known/oauth-protected-resource`
- Authorization server metadata: `https://api.greentick.ai/.well-known/oauth-authorization-server`
- Issuer: `https://api.greentick.ai`
- Resource: `https://api.greentick.ai/mcp`

OneCLI's custom connection stores an API key. That key cannot call this server. Sign-in needs a GreenTick OAuth connection that refreshes tokens. Access tokens last 1 hour and start with `gt_oauth_`. Refresh tokens last 30 days and rotate on each refresh.

Docs: https://docs.greentick.ai/mcp-server. Privacy: https://greentick.ai/privacy-policy/.

The template reads personal data: contacts, phone numbers, message and template content, labels, and conversation history. It sends that data to GreenTick and then to WhatsApp through Meta, keeps nothing in the template files, and is not for people under 18. It does not take payment.

## Layout

```
greentick/
├── plugin.json
├── mcp.json
├── ai.nanoco.nanoclaw/
│   └── context/
│       └── instructions.md
├── skills/
│   └── <one skill per task>
└── README.md
```

## Stamp

```bash
ncl groups create --template support/greentick --name "GreenTick"
```

Copy this folder into the install's `templates/support/` first. `ncl groups create --template` reads that directory and does not download a repository.

A send, schedule, enroll, publish, or delete runs only after the owner asks for that action. A draft is not a send. A scheduled message is not delivered until its time.
