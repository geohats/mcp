# Changelog

Changes to the GEOHATS MCP server at `https://geohats.com/api/mcp`, as documented in this repository. The `version` in `server.json` matches the version the server reports in `initialize` (`serverInfo.version`). The official MCP Registry never lets a published version change, so every update to `server.json` needs a new version number here and there.

## 1.0.0 (2026-11-22, first public listing)

State of the server when this repository was published:

- Remote server, Streamable HTTP, at `https://geohats.com/api/mcp`.
- Auth: bearer token per workspace (`gh_mcp_` + 40 hex characters), scopes `read`, `draft` and `publish`.
- 23 tools: 12 read (`list_websites`, `get_website_context`, `list_gaps`, `get_prompt_brief`, `get_visibility_score`, `list_assets`, `get_page`, `get_queue`, `get_site_audit`, `list_site_fixes`, `list_outreach_opportunities`, `list_outreach_replies`), 8 draft (`create_page_from_html`, `create_page_draft`, `queue_pages`, `generate_questions`, `track_questions`, `scan_site`, `mark_fixes_applied`, `draft_outreach_email`) and 3 publish (`publish_page`, `apply_site_fixes`, `send_outreach_reply`).
- Every tool has an output schema and returns structured content.
- Rate limit: about 120 requests per minute per client; requests can run up to 300 seconds.

## Unreleased

- Nothing yet.
