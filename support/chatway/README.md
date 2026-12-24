# Chatway – Omnichannel Customer Support

Turn NanoClaw into your AI customer support agent with [Chatway](https://chatway.app),
an omnichannel helpdesk and live chat platform. Manage website live chat, WhatsApp
Business, Instagram DMs, Facebook Messenger and email from one shared inbox. Search
and triage conversations, draft or send customer replies, add private notes, assign
conversations to teammates, hand off to human agents, manage tags, resolve or reopen
conversations, look up contacts, and search your help center.

Connect your Chatway account through the official MCP server and use five
ready-to-use workflow skills for support triage, AI replies, smart routing,
customer context and support insights. The agent asks before sending any
customer-facing reply. Chatway offers a free plan, paid plans for advanced
features, and iOS and Android apps for managing support on the go.

Template by [Chatway](https://chatway.app).

## Plan and pricing

- **Chatway is a hosted service and you connect your own Chatway account.** The
  template ships no key and no shared account.
- **The Chatway MCP server is available on every Chatway plan, including Free.**
  Everything this template does by default (reading conversations, help center
  search, drafting and sending replies, notes, assignment, handoff, resolving)
  works on Free.
- **Tags and contact custom data need a paid Chatway plan.** Without one, those
  tools are not offered and the agent skips them. See
  [Chatway pricing](https://chatway.app/pricing) for the plans.
- Only workspace **owners and admins** can connect an agent.

## Layout

```
chatway/
├── plugin.json                        # Agent Plugins manifest
├── mcp.json                           # Chatway's hosted MCP server (streamable-http), no credentials
├── ai.nanoco.nanoclaw/
│   ├── context/
│   │   └── instructions.md            # the agent's standing brief
│   └── tasks/
│       └── unanswered-chats-check.md  # weekdays 09:00 and 14:00, created paused
├── skills/
│   ├── chatway-support-triage/        # rank unresolved conversations
│   ├── chatway-ai-reply-assistant/    # draft replies from the help center, send only on approval
│   ├── chatway-customer-context/      # a customer's history before replying or handing off
│   ├── chatway-smart-routing/         # who should own a conversation, AI-to-human handoff
│   └── chatway-support-insights/      # recurring issues and help center gaps
└── README.md
```

## Stamp an agent from this template

```bash
ncl groups create --template support/chatway --name "Support Agent"
```

Then wire it to a channel as usual (`/manage-channels`). The skills
auto-trigger by task.

## Connect Chatway

| Service | API host | Auth style | Scopes |
|---|---|---|---|
| Chatway MCP | `mcp.chatway.app` (path `/mcp`) | `Authorization: Bearer <token>` | `mcp:use`, limited to the widgets, channels and permissions you pick |

No credential lives in this template. The OneCLI gateway holds it and attaches
it to requests for `mcp.chatway.app`, so it never reaches `mcp.json`, the
container environment or chat.

**Getting the token.** Chatway's MCP server issues access tokens through
browser-based OAuth 2.1 sign-in (dynamic client registration and client ID
metadata documents).

1. In the OneCLI web UI (**http://127.0.0.1:10254**), add a generic secret for host
   `mcp.chatway.app`, path `/*`, injected as `Authorization: Bearer`.
2. Attach the secret to the agent. OneCLI agents only get the secrets attached
   to them: find the IDs with `onecli agents list` and `onecli secrets list`,
   then run `onecli agents grants attach-secret --id <agent-id> --secret-id <secret-id>`.
   Restart the agent with `ncl groups restart --id <agent-group-id>`.
3. Ask the agent to "check my Chatway connection". It calls `check-connection`
   and reports the account and permissions it can use.

**What you grant.** When you authorize Chatway you choose which widgets,
channels and permissions the connection gets. Tools without a granted permission
are not offered to the agent:

| Permission | Tools |
|---|---|
| Read conversations and messages | `list-conversations`, `search-conversations`, `get-conversation`, `list-conversation-messages` |
| Contacts and visitors | `search-contacts`, `get-visitor` |
| Knowledge base | `search-knowledge-base` |
| Send replies | `send-message` |
| Notes | `add-note` |
| Assign and hand off | `list-agents`, `assign-conversation`, `handoff-to-human` |
| Resolve and reopen | `resolve-conversation`, `unresolve-conversation` |
| Tags and custom data (paid plans) | `view-tags`, `add-tag`, `remove-tag`, `view-custom-fields`, `add-custom-data`, `update-custom-data`, `remove-custom-data` |

For a read-only agent, grant only the read and knowledge base permissions.
Change or revoke access any time under **AI → External AI** in Chatway.

## Approvals

**Soft (behavioral).** `instructions.md` and the skills tell the agent to show
the exact reply and wait for an explicit "yes" before `send-message`, and before
any note, tag, assignment, handoff, resolve or reopen.

**Server-side (Chatway).** Resolving, reopening or assigning more than one
conversation returns a one-time confirmation token first; the action runs only
when the agent calls again with it.

**Hard (OneCLI gateway).** To enforce approval on sends regardless of the agent,
add an approval rule in the OneCLI web UI for `POST` requests to
`mcp.chatway.app/mcp`. NanoClaw then DMs an approver before the request leaves.
This holds every Chatway call that goes over `POST`, reads included, since MCP
uses one endpoint for all tools.

## Scheduled task

`unanswered-chats-check` runs on weekdays at 09:00 and 14:00 and reports
customers waiting on a reply, conversations that need a human, and held drafts
for the top five. It only reads. It is created **paused**:

```bash
ncl tasks list --status paused
```

Resume it when you want it, and change the schedule to match your support hours.

## Example prompts

- "Which unresolved chats need a reply right now?"
- "Draft a reply to the latest WhatsApp conversation using our help center."
- "What has jane@example.com contacted us about before?"
- "Which conversations should go to a human, and who should take them?"
- "What are customers asking about most this week that the help center doesn't cover?"

## Links

- [Chatway MCP overview](https://developers.chatway.app/mcp/guides.mcp_overview)
- [Tool reference](https://developers.chatway.app/mcp/guides.mcp_tool_reference)
- [Permissions and access](https://developers.chatway.app/mcp/guides.mcp_permissions_and_access)
- [Chatway MCP server repository](https://github.com/Chatway-app/chatway-mcp-server)
