<p align="center"><img src="logo.png" width="96" alt="AutoWP"></p>

# AutoWP MCP server

**Automate WordPress from any AI assistant.** AutoWP writes, illustrates and publishes SEO-ready posts to your
WordPress sites on a schedule. This remote MCP server gives Claude, ChatGPT, Cursor, VS Code and any other MCP client
the whole platform: sites, automations, runs, posts, custom workflows, WordPress settings, domain search and the AutoWP
API & MCP market.

- **Server URL:** `https://mcp.autowp.cloud/mcp/autowp` (streamable HTTP)
- **Auth:** OAuth 2.1 sign-in (dynamic client registration); or `Authorization: Bearer awp_…` with a personal token
  from AutoWP › Settings › API and MCP
- **Sign up:** [app.autowp.cloud](https://app.autowp.cloud) (new accounts get free runs)
- **Website:** [autowp.cloud](https://autowp.cloud)
- **REST API:** the same operations at `https://api.autowp.cloud/v1`
  ([OpenAPI 3.1](https://api.autowp.cloud/v1/openapi.json), [docs](https://api.autowp.cloud/v1/docs))

This repository holds the connection files and documentation only; the server is hosted by AutoWP, nothing to install.

## Connect

**Claude (claude.ai, Desktop):** Settings › Connectors › Add custom connector › paste
`https://mcp.autowp.cloud/mcp/autowp`, then sign in to AutoWP.

**Claude Code**
```bash
claude mcp add --transport http autowp https://mcp.autowp.cloud/mcp/autowp
```

**Cursor** (`~/.cursor/mcp.json`), **Windsurf**, **Cline** and other clients that read `mcpServers`:
```json
{
  "mcpServers": {
    "autowp": { "url": "https://mcp.autowp.cloud/mcp/autowp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):
```json
{
  "servers": {
    "autowp": { "type": "http", "url": "https://mcp.autowp.cloud/mcp/autowp" }
  }
}
```

**Personal token instead of OAuth** (scripts, agents without a browser): add the header
`Authorization: Bearer awp_…`.

**Every market tool in one server:** `https://mcp.autowp.cloud/mcp` adds the tools of the market products you
connected (Google search, SEO data, trends, your own MCP servers and APIs), named `<product>__<tool>`.

## Try asking

- "List my WordPress sites and show which automations failed this week."
- "Create a daily automation on my blog that writes one post from Google News about electric cars."
- "Suggest five available domain names for a vegan recipe blog."
- "Run the travel automation now and show me the published post."
- "Turn off comments on my site and undo it if anything breaks."

## Pricing

Tools that read or change your own account are free to call. Automation runs and paid market tools are charged from
your AutoWP wallet (paid tools say their price in their description). See [autowp.cloud](https://autowp.cloud) for
plans; new accounts get free runs.

## Tools

96 tools (account tools; admin tools are hidden from non-admins).

| Tool | What it does |
|---|---|
| `add_my_market_product` | Add your own MCP server (kind mcp, endpoint) or OpenAPI API (kind openapi, specUrl or specText); its tools are read at once. |
| `call_market_tool` | Call a market tool with arguments (a real call; paid tools are charged per successful call). |
| `check_domain_availability` | Whether each domain name can be registered through AutoWP now and its price (first year and renewal, USD); premium names and names above the price ceiling come back unavailable with the reason. |
| `check_feed` | Check an RSS or Atom feed before using it: items, full text, newest date. |
| `check_own_domain` | Before create_hosted_site on your own domain: the domain's DNS provider, whether it can point a root domain (example.com) with a CNAME (if not, use a subdomain such as www), and whether the records can be added automatically. |
| `check_wordpress_source` | Check a WordPress site as a source: REST API, post count and categories. |
| `close_support_ticket` | Close one of your support tickets. |
| `connect_market_product` | Connect a market product to your account (AutoWP key, or your own key with mode byok); each call adds a named connection, so a product can have a key per site. |
| `connect_wordpress_site` | Connect a WordPress site hosted elsewhere, with a WordPress username and an application password (WordPress › Users › Profile › Application Passwords). |
| `create_automation` | Create an automation: a ready-made workflow (workflowId tpl_content_rss, tpl_content_google_news, tpl_content_wordpress, tpl_content_research, tpl_agentic_wordpress, tpl_comment, tpl_pbn_site), one site (none for tpl_pbn_site), its parameters and a schedule. |
| `create_hosted_site` | Open a new WordPress site on AutoWP hosting (needs a hosting package with a free site): its address (an AutoWP subdomain, your own domain, or with domainMode register and domainId a domain AutoWP registered for you, whose DNS is set up for you), language, plugins from list_hosting_plugins, pages, and its own WordPress administrator. |
| `create_site_categories` | Create categories on a site (hosted or connected) for automations to publish into; categories it already has are kept. |
| `create_support_ticket` | Open a support ticket (channel ticket) or a live chat (channel chat). |
| `create_workflow` | Create a workflow from nodes, like n8n: a graph of nodes and edges, saved as a draft (publish_workflow makes it run). |
| `delete_automation` | Delete an automation; its run history stays. |
| `delete_my_market_product` | Delete one of your own products. |
| `delete_planner` | Delete one of your content planners. |
| `delete_site` | Delete a site from AutoWP. |
| `delete_workflow` | Delete a workflow you built and its versions; its runs stay in the history. |
| `disconnect_market_product` | Disconnect a market product. |
| `get_automation` | One automation with its parameters and filters. |
| `get_default_settings` | Account-wide content defaults (writer, SEO and check models, image chain, limits). |
| `get_domain` | One domain AutoWP registered for you: state, price, expiry, auto-renew, the site on it. |
| `get_domain_search` | One expired domain search: progress, what it has cost so far, and per domain the verdict (ok, review, reject), the score with its parts, the backlink rules it met, the history findings with Wayback Machine links, and its price when it can be bought. |
| `get_filter_defaults` | Default source filters for new automations. |
| `get_market_product` | One market product (id or slug) with its tools, their input schemas and prices. |
| `get_me` | Your account: name, plan limits and usage, wallet balance and billing status. |
| `get_run` | One run step by step: calls, tokens, cost, errors, the source and the written article. |
| `get_setting_options` | Allowed values for settings (image sources, styles, limits). |
| `get_site` | One site: address, status, language, topic and its endpoints. |
| `get_site_dns_connect_link` | For a site on a subdomain of your own domain (www, blog, …): a link that opens the domain's DNS provider (where it supports Domain Connect: Cloudflare, GoDaddy, IONOS, …) on a screen that adds the site's records after the owner approves; give it to the domain owner to open in a browser. |
| `get_site_dns_status` | A hosted site's DNS: on your own domain, the CNAME and TXT records to add at your DNS provider (also for its www/root other name, `alias`, when it has one), the provider that holds the domain, and whether each record has arrived at its nameservers (checks: ok, missing, wrong with what is there now); a subdomain site needs none. |
| `get_site_settings` | A site's content settings (models, images, limits), or the account defaults it uses. |
| `get_site_terms` | Categories and authors of a connected WordPress site, to pick for automations. |
| `get_site_usage` | A hosted site's disk use (MB) and plugin count against its limits (0 = unlimited). |
| `get_site_wordpress_account` | The WordPress administrator username of a hosted site (its own, chosen when the site was created) and its sign-in address. |
| `get_site_wordpress_login_link` | A one-time link (valid two minutes, works once) that signs in to a hosted site's WordPress dashboard as its administrator. |
| `get_site_wordpress_settings` | A hosted site's WordPress settings that can be changed (general) and the settings of every active plugin AutoWP can read, by plugin and group, secrets left out: Rank Math and Yoast in full, other plugins through the settings they register with WordPress (with the labels and choices of their settings screens in `fields`). |
| `get_support_settings` | Whether the AutoWP assistant (an AI bot) answers support tickets and live chats right now, who pays its model cost (platform or your wallet) and the reply-time note. |
| `get_support_ticket` | One support ticket with its messages (after: only messages newer than this message id). |
| `get_wallet` | Wallet balance, spending by category and recent transactions. |
| `get_workflow` | One workflow: its draft graph, the published version's graph, trigger, schedule and any problems the draft has. |
| `get_workflow_guide` | How to build a workflow: the rules (one trigger, edges and their outputs, loops, branches), the {{ }} expression syntax and filters, every node type's settings and outputs, limits and example graphs. |
| `get_workflow_memory` | What a workflow remembers across runs: how many items its dedupe nodes already let through (with the latest keys) and the values its vars.set nodes kept. |
| `get_workflow_node` | One node type's settings (JSON schema), its output fields and its outputs (handles). |
| `list_automations` | Your automations: workflow, site, schedule, status, last and next run. |
| `list_connected_products` | Market products you can give agents: connected ones and your own, with tools. |
| `list_domain_searches` | Your recent expired domain searches with their state and results. |
| `list_domains` | Domains AutoWP registered for you: state (ordered, registering, active, failed, expired), price, expiry, auto-renew and the site on each. |
| `list_errors` | Recent failed runs with the step and message. |
| `list_hosting_plugins` | Plugins a new hosted site can come with (the AutoWP hosting library; one SEO plugin per site at most), the settings the wizard offers for each (options: key, type, choices, default; set them in create_hosted_site blueprint.pluginOptions) and the most plugins a site may have. |
| `list_market_calls` | Your market call history with result, price and time. |
| `list_market_connections` | Your market connections (a product can be connected more than once, e.g. |
| `list_market_products` | The API and MCP market: products with type, tool count and per call prices. |
| `list_my_market_products` | Your own private APIs and MCP servers. |
| `list_packages` | Automation and hosting packages on sale, with your current ones. |
| `list_planners` | Content planners: the ordered parts every post is written in. |
| `list_posts` | Posts AutoWP published, newest first. |
| `list_runs` | Recent workflow runs with status, cost and duration. |
| `list_site_plugin_actions` | Operations a hosted site's plugins offer (e.g. |
| `list_site_wordpress_changes` | The last changes to a hosted site's settings and plugin data made through AutoWP: who, when, before and after, and whether each can still be undone. |
| `list_sites` | Your WordPress sites (hosted and connected), with status and automation count. |
| `list_support_tickets` | Your support tickets and live chats, newest first; filter by status or channel. |
| `list_text_models` | Text models you can pick per provider (anthropic, openai, openrouter). |
| `list_transactions` | Wallet transactions; filter by category or kind. |
| `list_workflow_nodes` | Node types a workflow can use (trigger, data, ai, control) with what they do, and the market's API and MCP tools you can use as nodes (type market.tool:<product>:<tool>, price per call, whether you are connected). |
| `list_workflows` | Workflows you built from nodes (not the ready-made automations): status (draft, active, paused), trigger, published version, last run. |
| `publish_workflow` | Publish a workflow's draft as its next version: it then runs on its trigger (a scheduled one counts against your package's automations running at once). |
| `recheck_site_dns` | Check a hosted site's own-domain DNS records again now (after adding them): the hosting edge re-validates the domain and setup moves on at once when they are in place. |
| `refresh_my_market_product` | Read the tools of one of your own products again. |
| `remove_market_connection` | Remove one market connection; the oldest remaining one becomes the default. |
| `reply_support_ticket` | Write a message on one of your support tickets; it reopens a closed one. |
| `request_human_support` | Ask for a person instead of the bot on a ticket or live chat. |
| `reset_workflow_memory` | Make a workflow forget the items its dedupe nodes let through (they come through again on the next run) and/or the values it kept. |
| `rotate_workflow_webhook` | Give a workflow with a webhook trigger a new webhook address (webhookPath in the answer); the old one stops working. |
| `run_automation_now` | Run a running automation once now (paid from the wallet like any run). |
| `run_site_plugin_action` | Run a plugin operation on a hosted site. |
| `run_workflow` | Run a workflow once now, with an optional input ({{ trigger.<field> }}); draft true runs the draft as a test. |
| `save_planner` | Create or update a content planner (send id to update). |
| `set_automation_status` | Start (running) or pause (paused) an automation. |
| `set_site_wordpress_password` | Set a hosted site's WordPress administrator password (12+ characters). |
| `set_site_wordpress_username` | Change a hosted site's WordPress administrator username (unique on its hosting server). |
| `set_site_www_redirect` | Turn on or off the www ↔ root domain redirect of a hosted site on your own domain: with it, www.example.com also opens a site on example.com (or example.com one on www.example.com) and redirects to its address. |
| `set_workflow_status` | Pause a published workflow or make it active again. |
| `start_domain_search` | Find and check expired domains for a new site: candidates from today's expired domains on sale whose name fits the topic (or your own list in domains), each with its backlink profile (DA, PA, spam scores, referring domains, IP/subnet/hosting concentration, backlink countries, Japanese/Chinese link networks), its Wayback Machine history (adult, gambling, pharma, malware, hacked spam, parked pages, language changes) and a 0-100 SEO/GEO score. |
| `stop_domain_search` | Stop an expired domain search: the domains checked so far stay, nothing more is charged. |
| `suggest_domain_names` | New domain names for a site on a topic: a model proposes names, the registrars check them, and the free ones come back ranked (score 0-100: short, easy to say, the topic's words, a common extension) with their first-year and renewal price in USD. |
| `suggest_site_categories` | Category names for a new site on a topic, written in its language: for create_hosted_site's blueprint or create_site_categories. |
| `undo_site_wordpress_change` | Undo one logged change on a hosted site (list_site_wordpress_changes): previewed first like any change, then applied with its confirmToken. |
| `update_automation` | Change an automation's name, site, parameters, filters or schedule (parameters as in create_automation). |
| `update_default_settings` | Change the account-wide content defaults. |
| `update_my_market_product` | Change one of your own products; a new endpoint, key or document reads the tools again. |
| `update_site_settings` | Change a site's content settings; useDefaults true goes back to the account defaults. |
| `update_site_wordpress_settings` | Change a hosted site's WordPress or plugin settings in two steps: first call without confirmToken returns the difference (before/after) and changes nothing; call again with the same values and its confirmToken to apply. |
| `update_workflow` | Replace a workflow's name, description and draft graph (as in create_workflow). |
| `validate_workflow` | Check a workflow's draft: every problem (node, setting, reason) that would keep it from publishing or running. |

## Links

- [Privacy](https://autowp.cloud/privacy) · [Terms](https://autowp.cloud/terms)
- Support: open a ticket from the AutoWP dashboard (or the `create_support_ticket` tool).

## License

The files in this repository are MIT licensed. AutoWP itself is a hosted service.
