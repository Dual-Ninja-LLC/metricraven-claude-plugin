# MetricRaven for Claude

The Claude plugin for [MetricRaven](https://metricraven.com), privacy-friendly web analytics with revenue
attribution: see which traffic actually pays. It connects Claude to your MetricRaven account through
MetricRaven's remote MCP server, so you can ask about your websites in plain language in Claude chat,
Cowork and Claude Code, and get answers and charts back:

- "Chart my visitors and revenue for the last 30 days."
- "Which channels brought the most revenue this month?"
- "Which referrers brought paying customers in the last 90 days?"
- "Show my top pages by visitors this week."

You need a MetricRaven account with a website: sign up at https://metricraven.com.

## Install

Claude Code (this repository is also a plugin marketplace):

```
/plugin marketplace add Dual-Ninja-LLC/metricraven-claude-plugin
/plugin install metricraven@metricraven
```

From a shell: `claude plugin marketplace add Dual-Ninja-LLC/metricraven-claude-plugin`, then
`claude plugin install metricraven@metricraven`. To try it for one session from a clone instead:
`claude --plugin-dir ./metricraven-claude-plugin`.

Without the plugin, you can add the same MCP server yourself:

```sh
claude mcp add --transport http metricraven https://metricraven.com/api/mcp
```

In Claude Desktop and claude.ai: **Customize → Connectors → + Add → Add custom connector**, name it
MetricRaven and paste `https://metricraven.com/api/mcp`. Setup for other clients (ChatGPT, Cursor,
VS Code, Codex) is in the [MCP docs](https://metricraven.com/docs/mcp).

## What's inside

- `.mcp.json`: the MetricRaven MCP server, `https://metricraven.com/api/mcp` (remote, Streamable HTTP over HTTPS). If you also added MetricRaven as a connector, it is the same server, so you see one set of tools.
- `skills/get-started`: tells Claude which MetricRaven tools to use for charts, numbers, goals and funnels, the default period, and to ask before making any change.
- `.claude-plugin/plugin.json`: the plugin manifest, with `.claude-plugin/icon.png` for the directory listing.

The plugin contains no scripts, hooks or local servers. It runs nothing on your computer.

## What you can ask about

Traffic, revenue and MRR by channel, referrer, campaign, page and country; goals, funnels and paths to
payment; realtime visitors; AI crawlers and AI visibility; search keywords, ad spend and page speed. The
full list of tools and their inputs is in the [tool reference](https://metricraven.com/docs/mcp-tools).

## Sign-in and permissions

The first time you use a MetricRaven tool, connect MetricRaven from the plugin's Connectors tab (or `/mcp` in Claude Code). Claude opens MetricRaven's sign-in (OAuth 2.1 with PKCE). You choose the access (read reports by default; visitor details and write access are optional) and which websites the connection can read. Write access adds websites, chart notes and alerts, changes goal labels, and creates or updates funnels, segments and page or link goals. An update replaces the saved definition, so Claude asks before making it. Through Claude, MetricRaven never deletes anything and never changes your team, bot settings or billing: those tools exist only for account tokens you create yourself. Disconnect any time on the API & MCP page in MetricRaven.

## Privacy

Your questions and the tool requests Claude makes (website, period, filters) go to MetricRaven at `https://metricraven.com/api/mcp`, and MetricRaven returns analytics for the websites you approved. What MetricRaven returns depends on the access you choose:

- Read reports: aggregated analytics (visitors, sources, pages, countries, revenue, goals, funnels). It also includes your own team's member names, emails and roles (`list_members`), the names, scopes and last use of your access tokens (never their values), and the public author names of posts that mention your site (`list_mentions`).
- Visitor details (off unless you allow it): names, emails, visitor IDs, customer traits and journeys of the visitors you identified, raw events and payments, and session recording details (IDs, length, pages, never the recordings).

Without visitor details access, reports never include your visitors' names, emails or visitor IDs. The plugin sends data nowhere else and stores nothing itself. See the [privacy policy](https://metricraven.com/legal/privacy).

## Links

- Docs: https://metricraven.com/docs/mcp
- Tool reference: https://metricraven.com/docs/mcp-tools
- Dashboard and sign-up: https://metricraven.com
- Privacy policy: https://metricraven.com/legal/privacy
- Terms: https://metricraven.com/legal/terms
- Support: support@metricraven.com

## License

MIT. See [LICENSE](LICENSE). Published by Dual Ninja LLC.
