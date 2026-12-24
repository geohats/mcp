# GEOHATS MCP server: AI visibility (GEO) for Cursor, Claude Code, Claude Desktop and VS Code

GEOHATS runs AI agents that get your business recommended by ChatGPT: they build the backlinks and mentions on the pages AI assistants read, and check every two weeks whether ChatGPT and Claude name you. It also writes a page for a question you lose and publishes it to your site.

The GEOHATS MCP server puts that work inside your coding agent. Connect it to Cursor, Claude Code, Claude Desktop or VS Code and your agent can list the buyer questions where AI assistants answer without naming your brand, pull a brief with the competitor pages cited instead, write the page in your editor, save it through the GEOHATS quality gate and publish it to your CMS (or write the HTML into your repo). The same server exposes the Site optimizer (can GPTBot, ClaudeBot and PerplexityBot read your site, and what to fix) and outreach to the third-party pages AI cites.

Docs page: https://geohats.com/mcp

> **This repository holds documentation and example configuration only.** The server is a hosted part of GEOHATS and is not open source. There is nothing to install or run from this repo: you connect your MCP client to the URL below with a GEOHATS token.

| | |
|---|---|
| Endpoint | `https://geohats.com/api/mcp` |
| Transport | Streamable HTTP (remote, hosted by GEOHATS) |
| Auth | Bearer token per workspace: `Authorization: Bearer gh_mcp_...` (no OAuth yet) |
| Token scopes | `read`, `draft`, `publish` |
| Tools | 23 (12 read, 8 draft, 3 publish) |
| Clients documented | Claude Code, Cursor, Claude Desktop, VS Code |
| AI assistants checked | ChatGPT and Claude, every 14 days and whenever you start a check |
| Price | Included in the $47 a month plan (one website, AI included). |

## Contents

- [Which AI assistants it tracks](#which-ai-assistants-it-tracks)
- [Requirements](#requirements)
- [Get a token](#get-a-token)
- [Connect your editor](#connect-your-editor)
- [Token scopes](#token-scopes)
- [The fast path: from gap to published page](#the-fast-path-from-gap-to-published-page)
- [Tools](#tools)
- [Example prompts](#example-prompts)
- [What a tool returns](#what-a-tool-returns)
- [Rate limits and timeouts](#rate-limits-and-timeouts)
- [Limits](#limits)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Links](#links)
- [Files in this repository](#files-in-this-repository)
- [License](#license)

## Which AI assistants it tracks

GEOHATS asks ChatGPT and Claude the questions your buyers ask, up to 15 of them, and records whether your brand is named and which pages are cited instead. Checks run in GEOHATS every 14 days (or when you start one in the dashboard), in the website's own market and language. The AI is included in the plan, so there are no provider keys to connect.

The MCP server reads those results and acts on them. It does not start a new AI visibility check itself: `scan_site` is the technical site crawl, not an AI answer check.

Not tracked on the current plan: Perplexity, Gemini, Grok, Google AI Overviews, Google AI Mode and Microsoft Copilot.

## Requirements

- A paid GEOHATS account: $47 a month for one website, or $470 a year; each extra website is $37 a month (https://geohats.com/pricing). Full refund within 7 days of the first payment, cancel anytime, no free plan.
- At least one website added in GEOHATS.
- Nothing else for the tools that generate content (`create_page_draft`, `queue_pages`, `generate_questions`, `draft_outreach_email`): the AI is included in the plan, within its monthly fair-use limit.
- For `publish_page` and `apply_site_fixes`: a CMS connected to that website in GEOHATS (see https://geohats.com/integrations).
- An MCP client that can connect to a remote Streamable HTTP server and send a custom header.

## Get a token

1. In the GEOHATS dashboard, open **Setup > Connections > Coding agent** (or go to https://geohats.com/dashboard/mcp).
2. Name the token (for example "My laptop, Cursor"), pick its access level, and click **Create token**.
3. Copy it right away. It is shown once; GEOHATS stores only a SHA-256 hash of it.

A token looks like `gh_mcp_` followed by 40 hex characters. You can revoke it at any time on the same screen. Treat it like a password and keep it out of committed config files.

## Connect your editor

Replace `gh_mcp_...` with your token.

### Claude Code

```bash
claude mcp add --transport http geohats https://geohats.com/api/mcp \
  --header "Authorization: Bearer gh_mcp_..."
```

Check it with `claude mcp list`, or `/mcp` inside a session.

### Cursor

`.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "geohats": {
      "url": "https://geohats.com/api/mcp",
      "headers": { "Authorization": "Bearer gh_mcp_..." }
    }
  }
}
```

To keep the token out of the file, Cursor can read it from an environment variable: set `GEOHATS_MCP_TOKEN` in your shell profile and use `"Authorization": "Bearer ${env:GEOHATS_MCP_TOKEN}"` instead. The [`.mcp.json`](.mcp.json) in this repo uses that form.

### VS Code

Add an HTTP server with the same URL and header. `.vscode/mcp.json`:

```json
{
  "servers": {
    "geohats": {
      "type": "http",
      "url": "https://geohats.com/api/mcp",
      "headers": { "Authorization": "Bearer gh_mcp_..." }
    }
  }
}
```

### Claude Desktop

Settings → Connectors → Add custom connector, use the URL `https://geohats.com/api/mcp`, and set the request header `Authorization: Bearer gh_mcp_...`. If your version has no request header field, connect through `mcp-remote` in `claude_desktop_config.json` instead: command `npx`, args `["mcp-remote", "https://geohats.com/api/mcp", "--header", "Authorization: Bearer gh_mcp_..."]`.

As a full `claude_desktop_config.json` entry:

```json
{
  "mcpServers": {
    "geohats": {
      "command": "npx",
      "args": ["mcp-remote", "https://geohats.com/api/mcp", "--header", "Authorization: Bearer gh_mcp_..."]
    }
  }
}
```

### Other MCP clients

Any client that supports remote Streamable HTTP servers works the same way: URL `https://geohats.com/api/mcp`, header `Authorization: Bearer <your token>`.

## Token scopes

Each token has one of three scopes. Give an agent the lowest one that does the job. A token can act on every website in its workspace.

| Scope | What it allows | Spends runs or AI budget? |
|---|---|---|
| `read` | All read tools: sites, gaps, briefs, score, pages and their HTML, build queue, site audit and fix list, outreach opportunities and replies. | No |
| `draft` | Everything in read, plus saving pages, generating pages, queueing builds, scouting and tracking questions, starting a site crawl, marking fixes applied and drafting outreach emails. | Yes for `create_page_draft`, `queue_pages`, `generate_questions` and `draft_outreach_email`. `create_page_from_html`, `track_questions`, `scan_site` and `mark_fixes_applied` are free. |
| `publish` | Everything in draft, plus `publish_page`, `apply_site_fixes` and `send_outreach_reply`, which change your live site or send email. Each of them also needs `confirm: true` in the call. | Same as draft |

The workspace comes from the token only. Every website, question and page id your agent passes is checked against that workspace.

## The fast path: from gap to published page

This is the workflow the server describes to your agent when it connects:

1. `list_websites` to get a websiteId.
2. `list_gaps` for the buyer questions where the site is not cited yet, and who is cited instead.
3. `get_prompt_brief` for one question: brand, ICP, design tokens, the competitor pages to beat and the recommended page type.
4. Your agent writes the complete HTML page, then calls `create_page_from_html`. GEOHATS runs the same quality gate it uses for its own pages and returns an assetId with pass or fail. No AI call, no cost. If it fails, the agent fixes the listed issues and saves again.
5. `publish_page` with `confirm: true` sends it to your connected CMS and returns the live URL. If your site lives in a repo instead, the agent calls `get_page` and writes the HTML into your project for you to commit and deploy.

The quality gate blocks a page with no internal links, no external source links, no JSON-LD block, neither a table nor an FAQ, banned AI-voice phrases, unmarked placeholder text, or truncated HTML.

For many pages at once, `queue_pages` builds up to 30 on the server, one at a time (about 2 to 4 minutes each, on your AI keys), and `get_queue` reports progress. Retrying is safe: a page of the same type for the same question is updated, not duplicated. Don't publish a large batch live on one day; stagger them and review each one, since you are the publisher of every claim.

## Tools

23 tools. The descriptions below are the ones the server sends to your agent (copied from the server's tool definitions). The scope is the lowest token scope that can call the tool.

### Visibility data and briefs

| Tool | What it does (the description your agent sees) | Scope |
|---|---|---|
| `list_websites` | List the websites in your workspace with their current AI-visibility score. Start here to get a websiteId. | `read` |
| `get_website_context` | Full generation context for one site: brand, ICP, product, internal pages for linking, and design tokens (fonts/colors). Use this to write on-brand pages. | `read` |
| `get_visibility_score` | The site's 0-100 AI-visibility score and trend vs the previous check. | `read` |
| `list_gaps` | Buyer questions where this site is NOT cited by AI and has no page yet - the actionable set, plus which competitors are cited instead. | `read` |
| `get_prompt_brief` | Everything needed to beat competitors on one buyer question: site context, the competitors cited instead, the recommended asset type, and writing guidance. Call this before building a page. | `read` |

### Pages

| Tool | What it does (the description your agent sees) | Scope |
|---|---|---|
| `create_page_from_html` | Save an on-brand page YOU wrote (from get_prompt_brief) as a draft and run it through the quality gate - no LLM call, no AI cost. Provide a COMPLETE HTML document (`<head>` with a `<title>` + JSON-LD, `<body>` with the article, internal links to the site, and cited external sources). Returns the assetId + gate result; if it passes, call publish_page. This is the preferred coding-tool flow. | `draft` |
| `create_page_draft` | Generate ONE on-brand page draft targeting a buyer question and run it through the quality gate. Does NOT publish. Uses the workspace's connected AI keys. Takes ~2-4 minutes - for more than one page use queue_pages instead (background, no request timeout). assetType: article \| comparison \| statistics. | `draft` |
| `queue_pages` | Bulk build: queue up to 30 pages for GEOHATS to generate server-side, one at a time (~2-4 min each, on the workspace's AI keys). Returns immediately with what was queued/skipped; poll get_queue for progress and list_assets for the finished drafts. Questions that already have a page are skipped automatically. Prefer this over looping create_page_draft. | `draft` |
| `get_queue` | Status of background page builds for a site over the last 24h (from queue_pages or the dashboard): running / done / failed per question, with the assetId once built. Poll this after queue_pages. | `read` |
| `list_assets` | Pages/assets for a site and their lifecycle state (draft, approved, published, cited). | `read` |
| `get_page` | Return the COMPLETE HTML of a page GEOHATS generated (assetId from list_assets). Use this when the user hosts their own site (a codebase, not a CMS): pull the HTML and write it into their project/repo yourself, then they deploy it - no CMS connection and no publish scope needed. Read-only. | `read` |
| `publish_page` | Publish a passing draft to the site's connected CMS. Requires a publish-scoped token, confirm:true, and a page that passed the quality gate. This puts content live on the customer's site. | `publish` |

### Buyer questions

| Tool | What it does (the description your agent sees) | Scope |
|---|---|---|
| `generate_questions` | Research NEW buyer questions for a site (deduped against everything already tracked) WITHOUT tracking them. Review the candidates with the user - each tracked question raises every future scan's cost and starts as a loss - then call track_questions with the approved subset. Spends AI budget on the workspace's keys (~30-60s). | `draft` |
| `track_questions` | Insert approved questions (from generate_questions, or hand-written) as actively tracked buyer questions. Free - no AI call; duplicates are skipped server-side. The next scan covers them and losses surface in list_gaps. | `draft` |

### Site optimizer (technical fixes)

| Tool | What it does (the description your agent sees) | Scope |
|---|---|---|
| `get_site_audit` | The site optimizer's latest crawl: AI-ready score (0-100), whether each AI crawler (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Bingbot...) can read the site, and every technical issue grouped by check with how to fix it. Read-only. | `read` |
| `scan_site` | Start a fresh site-optimizer crawl (free, no AI, about a minute). Returns at once - poll get_site_audit. Needs a draft or publish token. | `draft` |
| `list_site_fixes` | Concrete technical-SEO fixes for the site (current -> suggested): page titles, meta descriptions, image alt text, internal links, FAQ/Article/Organization JSON-LD, canonical tags, page edits (edits: insert / replace exact HTML in the page content), robots meta, and robots.txt / llms.txt / sitemap.xml (suggested = the whole file). Apply them in the user's codebase, then call mark_fixes_applied. Read-only. | `read` |
| `mark_fixes_applied` | Record fixes you applied in the user's code or CMS (ids from list_site_fixes). The next scan confirms each one is live. Needs a draft or publish token. | `draft` |
| `apply_site_fixes` | Write open fixes (ids from list_site_fixes) into the site's connected CMS (WordPress via the GEOHATS Connector plugin, Ghost, Shopify, HubSpot, Webflow, webhook). Changes the LIVE site: needs a publish-scoped token and confirm:true. Every change can be undone in the dashboard. | `publish` |

### Outreach

| Tool | What it does (the description your agent sees) | Scope |
|---|---|---|
| `list_outreach_opportunities` | Third-party pages AI assistants cite for questions this site loses, with a fit score, the best angle, the contact found and any drafted email. channel other than 'email' means get listed there (profile/community/video) instead of emailing. Read-only. | `read` |
| `draft_outreach_email` | Find the contact for one opportunity (targetId from list_outreach_opportunities) and draft one email + follow-up for the user to review and approve. Uses the workspace's AI keys (a few cents per email); needs a draft or publish token. This tool does not send: once the user approves, it goes out from the site's connected inbox. | `draft` |
| `list_outreach_replies` | Replies sites sent to this site's outreach emails: what GEOHATS read in each (interested, asks for payment, link swap, declined...), whether it waits for the user, and the drafted answer. Read-only. | `read` |
| `send_outreach_reply` | Send a drafted answer (replyId from list_outreach_replies), optionally with an edited body, from the site's connected inbox. Needs a publish token and confirm: true. Only send what the user approved. | `publish` |

## Example prompts

Once the server is connected, ask in plain language. Your agent picks the tools.

The full loop (from https://geohats.com/mcp):

> Using the geohats tools: find my biggest AI visibility gap (list_gaps), pull its brief (get_prompt_brief), and write a complete HTML page that beats the competitor pages in the brief. Save it with create_page_from_html and fix any quality-gate issues until it passes. Then ship it: if my CMS is connected, publish_page with my OK; otherwise get_page and add the HTML to this project so I can deploy it.

More:

- "List my GEOHATS websites and their AI visibility scores." (`list_websites`)
- "Which buyer questions do AI assistants answer without citing us, and which sites do they cite instead?" (`list_gaps`)
- "Can GPTBot, OAI-SearchBot, ClaudeBot and PerplexityBot read my site? Show the issues to fix first." (`get_site_audit`)
- "Show the title and meta description fixes for my site, apply them in this repo, then mark them applied." (`list_site_fixes`, `mark_fixes_applied`)
- "Pull the pages GEOHATS has written for my site and add the ones that passed the quality gate to this project." (`list_assets`, `get_page`)
- "Suggest new buyer questions for my site, but don't track any until I pick them." (`generate_questions`, then `track_questions`)
- "Which third-party pages does AI cite for questions we lose, and which are worth pitching?" (`list_outreach_opportunities`)

## What a tool returns

Every tool returns structured JSON (validated against an output schema) plus the same JSON as text. For example, `list_gaps` returns this shape (values here are placeholders, not real data):

```json
{
  "gaps": [
    {
      "promptId": 123,
      "question": "<a buyer question your site loses>",
      "questionType": "<question type>",
      "citedInstead": ["<competitor domain>", "<competitor domain>"]
    }
  ],
  "count": 1
}
```

When a website has no finished scan yet, or no gaps, the result says so in a `note` field instead of returning an empty list without explanation.

## Rate limits and timeouts

- About 120 requests per minute per client, counted by client IP (or by token when no IP is available). Over the limit the server answers HTTP 429 with `retry-after: 60`.
- One request can run for up to 300 seconds. `create_page_draft` takes about 2 to 4 minutes, so for more than one page use `queue_pages` (background, no request timeout).
- Per-call limits: `list_gaps` returns up to 100 gaps (25 by default), `queue_pages` takes up to 30 pages, `track_questions` up to 60 questions, `mark_fixes_applied` up to 500 ids, `apply_site_fixes` up to 200 ids. `get_queue` covers the last 24 hours.

## Limits

- **Paid only.** There is no free plan, so a token needs a paid GEOHATS workspace.
- **Bearer token, no OAuth yet.** Clients that only connect to remote servers through OAuth need `mcp-remote` or another header-capable bridge.
- **Hosted and closed source.** You can't self-host the server. This repo is documentation only.
- **The server doesn't run AI visibility checks.** Checks run in GEOHATS on schedule or from the dashboard; the MCP tools read the results.
- **Assistants checked:** ChatGPT and Claude. No Perplexity, Gemini, Grok, Google AI Overviews, Google AI Mode or Microsoft Copilot on the current plan.
- **AI included, with a fair-use limit.** Tools that generate content count toward your plan's monthly limit of checks and pages per website.
- **Page types.** `create_page_draft` and `queue_pages` write articles, comparisons and statistics pages. Reviews need first-hand notes, so build those in the dashboard or write them yourself and save with `create_page_from_html`. Generated pages are written in English.
- **Publishing needs a CMS.** `publish_page` needs a CMS connected to that website. If the CMS keeps the post as a draft (for example a WordPress user without publish rights), the tool reports `draft`, not `published`.
- **Token reach.** A token acts on every website in its workspace and does not expire. Revoke a leaked token immediately.
- **You are the publisher.** Check statistics, prices and claims about competitors before a page goes live.

## Troubleshooting

| What you see | What it means |
|---|---|
| HTTP 401 | The `Authorization` header is missing, or the token is wrong or revoked. It must be `Bearer gh_mcp_...` with a current token. |
| HTTP 429 | Over 120 requests a minute. Wait 60 seconds. |
| "This token is read-only..." | The tool needs a `draft` or `publish` token. Create one in Setup > Connections > Coding agent. |
| "Set confirm:true to publish live..." | `publish_page`, `apply_site_fixes` and `send_outreach_reply` only act when the call includes `confirm: true`. |
| `publish_page` returns `draft` | Your CMS kept the post as a draft, for example a WordPress role without publish rights. |
| No tools listed in the client | Restart the client after adding the server, and check that it sends the header (some clients ignore headers on remote servers; use `mcp-remote`). |

## FAQ

### Is there an MCP server for tracking AI search visibility that works with Cursor or Claude Code?

Yes. GEOHATS runs a remote MCP server at `https://geohats.com/api/mcp` (Streamable HTTP, bearer token) that works with Cursor, Claude Code, Claude Desktop and VS Code. It reads how ChatGPT and Claude answer your buyers' questions, lists the questions where your brand is missing and the pages cited instead, and lets your agent save and publish the page that answers them. A comparison of 18 AI visibility MCP servers, checked on each vendor's own docs, is at https://geohats.com/blog/run-geo-from-cursor-or-claude-code-mcp-servers-for-ai-visibility-2026.

### Can my coding agent publish a page to WordPress?

Yes, if the website has WordPress connected in GEOHATS and the token has the `publish` scope. `publish_page` with `confirm: true` sends a page that passed the quality gate to WordPress, Webflow, Shopify, Framer, Ghost, HubSpot, Wix (beta), GitHub or a webhook, whichever is connected to that website.

### Do I need a CMS?

No. If your site lives in a code repository, your agent can pull a finished page with `get_page` and write it into the project for you to review, commit and deploy. A `read` token is enough for that.

### Does create_page_from_html cost anything?

No. It makes no AI call. Your agent writes the page with its own model; GEOHATS saves it and runs the quality gate. Only `create_page_draft`, `queue_pages`, `generate_questions` and `draft_outreach_email` count toward your plan's monthly limit.

### Can a token change my live site by accident?

Only a `publish` token can call `publish_page`, `apply_site_fixes` or `send_outreach_reply`, and each also requires `confirm: true` in the call. `publish_page` additionally needs a page that passed the quality gate and a connected CMS. `read` and `draft` tokens cannot change your live site.

### Does it support OAuth?

Not yet. Authentication is a bearer token created in the GEOHATS dashboard.

### Is it open source?

No. The server is a hosted, closed-source part of GEOHATS. This repository contains documentation and example configuration only.

### How much does it cost?

The MCP server is included in the GEOHATS plan: $47 a month for one website with the AI included, or $470 a year. Extra websites are $37 a month each. Full refund within 7 days of the first payment, and you can cancel anytime (https://geohats.com/pricing).

## Links

- MCP server docs: https://geohats.com/mcp
- AI visibility MCP servers compared (18 servers): https://geohats.com/blog/run-geo-from-cursor-or-claude-code-mcp-servers-for-ai-visibility-2026
- Pricing: https://geohats.com/pricing
- Publishing integrations: https://geohats.com/integrations
- GEOHATS: https://geohats.com
- Terms: https://geohats.com/terms

Built by [Daniel Borodin](https://geohats.com/about).

## Files in this repository

- `README.md`: this documentation.
- `server.json`: the entry for the official MCP Registry.
- `.mcp.json`: an MCP config for Cursor that reads the token from the `GEOHATS_MCP_TOKEN` environment variable.
- `.cursor-plugin/plugin.json` and `assets/logo.png`: plugin metadata for cursor.directory.
- `CHANGELOG.md`: changes to the server's tools and setup.

## License

The documentation and example configuration files in this repository are released under the MIT License (see [LICENSE](LICENSE)), so you can copy the snippets freely. The GEOHATS MCP server and the GEOHATS service are not open source and are not covered by this license; their use is governed by the GEOHATS Terms at https://geohats.com/terms.
