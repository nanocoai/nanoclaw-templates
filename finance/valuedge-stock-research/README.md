# ValuEdge Stock Research

Resolve an ambiguous stock ticker to the right company and exchange, then build a research brief if the required data is available. Try: “Find the US listing for Apple and tell me which exchange it trades on.”

**Works without a ValuEdge account:** public ticker lookup, subject to rate limits. This template does not provision ValuEdge sign-in. Additional research calls may require the operator's own ValuEdge OAuth connection, and availability depends on the account and plan. See the [connection guide](https://valuedge.app/connect/stock-analysis-mcp) and [plan details](https://valuedge.app/pricing). If your NanoClaw runtime does not support this sign-in, use only the guest workflow; do not put credentials in this template.

- **Host:** `valuedge.app`; HTTPS Streamable HTTP at `/mcp/stock-analysis`.
- **Authentication for the documented guest workflow:** none; no OAuth scopes, key, credential placeholder, or gateway setup for ticker lookup.
- **Data sent:** the operator's ticker or company query and, where authorized, requested research parameters. The hosted MCP also advertises optional feedback tools; this template tells the agent not to use them.
- **Setup:** copy this template into your NanoClaw `templates/finance/` directory and run `ncl groups create --template finance/valuedge-stock-research`. Use your existing NanoClaw model provider. The template includes no jobs, scripts, or provider credentials.

Template authored by ValuEdge. Research only, not trading or investment advice.
