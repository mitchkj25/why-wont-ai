# Why Won't AI Mention My Product

[whywontai.com](https://whywontai.com/) shows what search and AI crawlers actually receive from a website.

A free scan requests up to 10 of your pages as GPTBot, ClaudeBot, PerplexityBot and CCBot, each one separately. It scores six SEO, AEO and GEO categories: crawl and render, indexable body copy, intent match, internal linking, demand capture and AI citability. You see the score and the top 3 issues without an account. A free account gives the full report.

- Free scan: https://whywontai.com/
- Free robots.txt tester (30 search and AI crawlers): https://whywontai.com/ai-crawler-robots-txt-checker
- Free comparison of a browser and 8 AI and search crawlers: https://whywontai.com/what-gptbot-sees
- Free Googlebot simulator: https://whywontai.com/googlebot-simulator
- Free llms.txt validator (version 2.1): https://whywontai.com/llms-txt-validator
- Guides: https://whywontai.com/guides
- Pricing: https://whywontai.com/pricing

## Remote MCP server

URL: `https://mcp.whywontai.com/signin` (Streamable HTTP). The app opens a sign-in page, and a free account works. You need no API key. Reference: https://whywontai.com/mcp-server

105 tools in three tiers. A free account gets the scan and its report. Every other tool needs a paid plan (Starter, Pro or Agency). The limits are the ones of your account, the same as on the website. When a number is used, the tool names the plan that has more.

In an app that supports MCP Apps (Claude, ChatGPT, the Antigravity App, Cursor, VS Code), most answers also show as a card in the chat. In an app with no cards, ask for your scan as a file.

### No account

These work without a sign-in at `https://mcp.whywontai.com/`, the same server.

| Tool | What it does |
|---|---|
| `check_robots` | Which of 30 search and AI crawlers a site's robots.txt allows, with the rule that decides each one. Limited checks a day. |
| `compare_crawler_view` | One page as 8 crawlers get it, next to a real browser: who is blocked, how much of the text each one gets, and the text that only a browser shows. Limited checks a day. |
| `check_agent_listings` | Whether a product can be listed in the MCP Registry, Claude Connectors Directory, ChatGPT apps, skills.sh and Manus, with blockers and next steps. |
| `list_all_tools`, `run_read_tool`, `run_change_tool` | Find and run a tool that was added after you connected. The tool that runs keeps its own plan and limit. |

### Free account

| Tool | What it does |
|---|---|
| `scan_site` | Starts a full AI visibility scan of a site (3 scans a month on the free account). |
| `get_scan` | Score, category scores, technical health, Domain Rating, rendering mode, top issues and what an AI engine answers to 3 buyer questions. With no scan ID it shows your newest scan. After a second scan it shows what changed. |
| `list_issues` | Every issue from a scan, most severe first. Fix steps for fixes #1 to #3 on the free account, all fixes on paid plans. |
| `list_scans` | Your recent scans. |
| `list_sites` | Your sites with the latest score, and what your account has left this month. |
| `get_site_profile` | What the product on a site is, its brand terms and competitors, and the facts that you gave about the business (prices, places, guarantees). |
| `get_win_brief` | One buyer question that AI answers without your site: who AI names there, which pages it reads, and the page that can win the question. The free account gets the short version from the 3 AI answers of its scan. A paid plan gets all the facts for the page. |
| `get_today` | The free account gets the week of a site from its scans: the score, what changed since the scan before, and the next fix. A paid plan gets the changes since yesterday. |
| `get_plan_pass_quote` | Prices of prepaid plan passes. Takes no payment. |

### Paid plans

| Area | Tools |
|---|---|
| Page of the week | `get_weekly_pages`: one finished page a week for a buyer question that AI answers without your site. `confirm_action` approves it, and `get_page_draft` gives the steps to add it to your project. To change a part of it, `propose_page_draft` takes only the changes. For earlier pages it shows the AI answers before and since. |
| Today and sites | `get_today` (daily view), `get_portfolio`, `get_action_plan`, `get_site_report`, `get_client_report`, `propose_report_schedule` (Pro and Agency) |
| Fixes and content | `get_fix_files`, `list_scan_pages`, `list_page_drafts`, `get_page_draft`, `get_agent_handoff`, `get_autopilot_changes`, `get_autopilot_status`, `check_pages`, `get_page_for_review`, `get_seo_tests`, `propose_seo_test` |
| AI answers | `get_ai_visibility`, `compare_competitor`, `get_ai_search_queries`, `get_citation_gaps`, `get_claim_sources`, `get_chatgpt_insights`, `get_entity_associations`, `get_win_reasons`, `get_topic_fanout`, `get_competitor_tags`, `get_brand_autocomplete`, `extract_buyer_prompts` |
| Search data | `query_search_data` (any question: group, compare and filter, also past 16 months), `get_search_performance`, `get_search_daily`, `get_search_alerts`, `get_content_decay`, `get_striking_distance`, `get_google_ai_performance`, `get_bing_ai_citations`, `get_bing_opportunities`, `get_clarity_ai`, `get_buyer_searches`, `get_brand_split`, `get_page_two`, `get_long_questions`, `get_search_opportunities`, `get_index_status`, `get_google_update_impact` |
| Keywords and links | `keyword_gap`, `get_keyword_ideas`, `keyword_pattern`, `get_internal_links`, `get_lost_links`, `get_competitor_backlinks` |
| Community and video | `get_reddit_threads`, `find_reddit_threads`, `get_facebook_answers`, `get_youtube_videos` |
| Crawlers and agents | `get_cloudflare_bot_hits`, `analyze_crawler_log`, `get_agent_search`, `get_docs_for_agents` |
| Local SEO | `run_local_check`, `get_local_grid`, `run_local_grid`, `local_scorecard`, `draft_profile_post`, `log_profile_change` |
| Profiles and listings | `save_site_profile` (it also saves or removes a fact about the business, after you say yes), `get_profile_consistency`, `get_directory_listings`, `save_citation_status` |
| Leads and outreach | `get_saved_leads`, `save_lead_answers`, `get_contacts`, `get_campaigns`, `get_outreach_today`, `get_buying_signals`, `run_buying_signals` |
| Changes, after you say yes | `propose_fix_pr`, `propose_page_draft`, `propose_page_update` (new text for a page that is live in WordPress or Shopify, with the text before and after, and undo), `propose_redirects`, `propose_prompt_check`, `propose_prompt_import`, `propose_competitor`, `propose_topic_fanout`, `propose_lead_search`, `propose_campaign`, `propose_contact_change`, `propose_ai_column`, `confirm_action` |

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

After the install, sign in one time: type `/mcp` in Claude Code, `/mcp auth whywontai` in Gemini CLI, or open the MCP section of Cursor Settings. Antigravity and Kiro ask you.

### Claude Code

```bash
claude mcp add --transport http whywontai https://mcp.whywontai.com/signin
```

Then type `/mcp`, select whywontai and sign in.

### Codex

```bash
codex mcp add whywontai --url https://mcp.whywontai.com/signin
```

### A script, or an app with no sign-in page

Use `https://mcp.whywontai.com/` and send `Authorization: Bearer wwai_...`. Create the key in your dashboard under **Agent setup**.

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
