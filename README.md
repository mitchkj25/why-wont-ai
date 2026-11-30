# Why Won't AI Mention My Product

[whywontai.com](https://whywontai.com/) shows what search and AI crawlers actually receive from a website.

A free scan requests up to 10 of your pages as GPTBot, ClaudeBot, PerplexityBot and CCBot, each one separately. It scores six SEO, AEO and GEO categories: crawl and render, indexable body copy, intent match, internal linking, demand capture and AI citability. You see the score and the top 3 issues without an account. A free account gives the full report.

- Free scan: https://whywontai.com/
- Free AI crawler robots.txt checker (17 crawlers): https://whywontai.com/ai-crawler-robots-txt-checker
- Guides: https://whywontai.com/guides
- Pricing: https://whywontai.com/pricing

## Remote MCP server

URL: `https://mcp.whywontai.com/` (Streamable HTTP). Reference: https://whywontai.com/mcp-server

| Tool | Key | What it does |
|---|---|---|
| `check_robots` | No key | Which of 18 search and AI crawlers a site's robots.txt allows, with the rule that decides each one. Limited checks a day without a key. |
| `check_agent_listings` | No key | Whether a product can be listed in the MCP Registry, Claude Connectors Directory, ChatGPT apps, skills.sh and Manus, with blockers and next steps. |
| `scan_site` | API key | Starts a full AI visibility scan of a site on your plan. |
| `get_scan` | API key | Score, category scores, technical health, Domain Rating, rendering mode and top issues. |
| `list_issues` | API key | Every issue from a scan, most severe first, with example URLs. |
| `list_scans` | API key | Your recent scans. |
| `get_site_report` | API key | The full report of a site as one Markdown file, including the AI prompt checks. |
| `get_fix_files` | API key | llms.txt, robots.txt and a checklist of code changes for the newest scan (paid plans). |
| `list_page_drafts`, `get_page_draft` | API key | Drafted articles and comparison pages, ready to add to the site (paid plans). |
| `get_claim_sources` | API key | Each wrong claim AI makes about the product and the page that states it (paid plans). |
| `get_profile_consistency` | API key | G2, Capterra, Product Hunt, LinkedIn and other profiles compared with the live site (paid plans). |
| `extract_buyer_prompts` | API key | Buyer questions from a sales call, support tickets or a Reddit thread (paid plans). |
| `keyword_gap` | API key | Buying searches that 1 to 5 competitors rank for and the site does not (paid plans). |
| `get_buyer_searches`, `get_page_two`, `get_long_questions`, `get_brand_split` | API key | Search Console views: buying searches, page 2 queries, long questions, branded vs non-branded (paid plans). |
| `get_index_status`, `get_lost_links`, `get_internal_links`, `get_bing_ai_citations` | API key | Index status, dead pages with links, internal link plan, Bing AI citations (paid plans). |
| `get_docs_for_agents` | API key | What coding agents get from the product's docs (paid plans). |
| `get_plan_pass_quote` | API key | Prices of prepaid plan passes. Takes no payment. |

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
