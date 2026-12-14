# Why Won't AI Mention My Product

[whywontai.com](https://whywontai.com/) shows what search and AI crawlers actually receive from a website.

A free scan requests up to 10 of your pages as GPTBot, ClaudeBot, PerplexityBot and CCBot, each one separately. It scores six SEO, AEO and GEO categories: crawl and render, indexable body copy, intent match, internal linking, demand capture and AI citability. You see the score and the top 3 issues without an account. A free account gives the full report.

- Free scan: https://whywontai.com/
- Free AI crawler robots.txt checker (17 crawlers): https://whywontai.com/ai-crawler-robots-txt-checker
- Guides: https://whywontai.com/guides
- Pricing: https://whywontai.com/pricing

## Remote MCP server

URL: `https://mcp.whywontai.com/` (Streamable HTTP). Reference: https://whywontai.com/mcp-server

60 tools in three tiers. A free account gets the scan and its report. Every other tool needs a paid plan (Starter, Pro or Agency). A free account that calls a paid tool gets an error with the upgrade link.

### No account

| Tool | What it does |
|---|---|
| `check_robots` | Which of 18 search and AI crawlers a site's robots.txt allows, with the rule that decides each one. Limited checks a day. |
| `check_agent_listings` | Whether a product can be listed in the MCP Registry, Claude Connectors Directory, ChatGPT apps, skills.sh and Manus, with blockers and next steps. |

### Free account

| Tool | What it does |
|---|---|
| `scan_site` | Starts a full AI visibility scan of a site (3 scans a month on the free account). |
| `get_scan` | Score, category scores, technical health, Domain Rating, rendering mode and top issues. |
| `list_issues` | Every issue from a scan, most severe first. Fix steps for fixes #1 to #3 on the free account, all fixes on paid plans. |
| `list_scans` | Your recent scans. |
| `list_sites` | Your sites with the latest score. |
| `get_site_profile` | What the product on a site is, its brand terms and competitors. |
| `get_plan_pass_quote` | Prices of prepaid plan passes. Takes no payment. |

### Paid plans

| Area | Tools |
|---|---|
| Fixes and content | `get_site_report`, `get_fix_files`, `get_action_plan`, `list_page_drafts`, `get_page_draft`, `get_agent_handoff`, `get_autopilot_changes`, `check_pages`, `get_page_for_review` |
| AI answers | `get_ai_visibility`, `compare_competitor`, `get_ai_search_queries`, `get_citation_gaps`, `get_claim_sources`, `get_chatgpt_insights`, `get_entity_associations`, `extract_buyer_prompts` |
| Search data | `get_search_performance`, `get_google_ai_performance`, `get_bing_ai_citations`, `get_bing_opportunities`, `get_clarity_ai`, `get_buyer_searches`, `get_brand_split`, `get_page_two`, `get_long_questions`, `get_search_opportunities`, `get_index_status`, `get_google_update_impact` |
| Keywords and links | `keyword_gap`, `get_keyword_ideas`, `keyword_pattern`, `get_internal_links`, `get_lost_links` |
| Community and video | `get_reddit_threads`, `find_reddit_threads`, `get_facebook_answers`, `get_youtube_videos` |
| Crawlers and agents | `get_cloudflare_bot_hits`, `analyze_crawler_log`, `get_agent_search`, `get_docs_for_agents` |
| Local SEO | `run_local_check`, `get_local_grid`, `run_local_grid`, `local_scorecard`, `draft_profile_post`, `log_profile_change` |
| Profiles | `save_site_profile`, `get_profile_consistency`, `save_citation_status` |

Tools that take a site use its domain, for example `example.com`.

## Run a full AI search audit

The `ai-search-audit` skill runs one audit with the tools above: crawler access, the site scan, what AI answers say, wrong facts and their sources, the keyword gap with the competition, and a ranked fix list. It applies fixes in your code on a branch only when you say yes. In Claude Code, after you install the plugin, ask: "run an AI search audit for example.com".

## Install as a plugin or extension

The repo ships the five skills in `skills/` and the remote MCP server as one package.

- Claude Code: `/plugin marketplace add mitchkj25/why-wont-ai`, then `/plugin install whywontai@whywontai`
- Gemini CLI: `gemini extensions install https://github.com/mitchkj25/why-wont-ai`
- Antigravity: `agy plugin install https://github.com/mitchkj25/why-wont-ai`
- Kiro: Powers panel, **Add Custom Power**, **Import power from GitHub**, then paste `https://github.com/mitchkj25/why-wont-ai`
- Skills only (skills.sh): `npx skills add mitchkj25/why-wont-ai`
- Cursor: the plugin manifest is in `.cursor-plugin/plugin.json`

The MCP server signs in with OAuth in clients that support it. `check_robots` and `check_agent_listings` work without sign-in.

### Claude Code

```bash
claude mcp add --transport http whywontai https://mcp.whywontai.com/ \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Leave out the header to use `check_robots` only. To get a key, create a free account, open your dashboard and choose **MCP & API**.

Setup for other clients:

- Claude Code: https://whywontai.com/integrations/claude-code
- Cursor: https://whywontai.com/integrations/cursor
- VS Code: https://whywontai.com/integrations/vs-code

## Support and privacy

- Support: mitchell@whywontai.com or https://whywontai.com/contact
- Privacy Policy: https://whywontai.com/privacy
- Terms: https://whywontai.com/terms

## Agent skill

Install the Why Won't AI skill in Claude Code, Cursor, Codex and other agents:

```bash
npx skills add mitchkj25/why-wont-ai --skill whywontai
npx skills add mitchkj25/why-wont-ai --skill agent-directory-listing
```

The skills are in [skills/](skills/).
