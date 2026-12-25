---
name: whywontai
description: Check what GPTBot, ClaudeBot, PerplexityBot and other AI crawlers get from a website, and run a Why Won't AI scan for its SEO, AEO and GEO score and issues. Use when someone asks why ChatGPT, Claude, Perplexity or Google does not mention, cite or show their site or product.
---

# Why Won't AI

Why Won't AI (https://whywontai.com) shows what search and AI crawlers receive from a website. Many AI crawlers do not run JavaScript. A site that renders in the browser can look empty to them. This skill uses the Why Won't AI MCP server to find that problem and the other issues that keep AI assistants from citing a site.

## Connect

- MCP endpoint: `https://mcp.whywontai.com/signin` (Streamable HTTP, stateless, JSON responses). The app opens a sign-in page, so no API key is needed. `https://mcp.whywontai.com/` and `https://whywontai.com/mcp` are the same server, and answer the quick checks with no account.
- Claude Code:

  ```bash
  claude mcp add --transport http whywontai https://mcp.whywontai.com/signin
  ```

  Then type `/mcp`, select whywontai and sign in.

- Cursor or VS Code: add a server with `"url": "https://mcp.whywontai.com/signin"` to `mcp.json`, then sign in when the editor asks.
- Codex: `codex mcp add whywontai --url https://mcp.whywontai.com/signin`.

## Auth

- `check_robots`, `compare_crawler_view` and `check_agent_listings` need no credential. The limit is 30 calls a day for each IP address.
- The other tools need a credential that a person approved. Use one of these:
  1. OAuth: authorization code flow with PKCE (S256) and dynamic client registration. Scope `scans`. Discovery starts at `https://mcp.whywontai.com/.well-known/oauth-protected-resource`.
  2. API key: the person creates a key at https://whywontai.com/dashboard under Agent setup. Send it as `Authorization: Bearer wwai_...`.
  3. Anonymous key: `POST https://mcp.whywontai.com/agent/auth` with `{"identity_type": "anonymous", "agent_name": "<your agent name>"}`. Show the returned `claim_url` to the person. The key gets the `scans` scope after they sign in and approve.
- A free account gives 3 scans a month and the free tools below. Every other tool needs a paid plan (Starter, Pro or Agency). A free account that calls a paid tool gets an error with the link https://whywontai.com/pricing. Tell the user that, do not retry.
- Every limit is the one of the account, the same as on the website. When a number is used, the answer names the plan that has more, with its price and one link. Show that to the user one time and do not call the tool again.
- Full auth steps: https://whywontai.com/auth.md

## Tools

| Tool | Use | Plan |
|---|---|---|
| `check_robots` | Which of 30 search and AI crawlers the robots.txt allows, with the deciding rule. Add a path to check one page. | No account |
| `compare_crawler_view` | One public page as 8 crawlers get it, next to a real browser: who is blocked and which text only the browser shows. | No account |
| `check_agent_listings` | Whether the product can be listed in AI agent directories. | No account |
| `scan_site` | Starts a full scan. Returns a scan ID. | Free account |
| `get_scan` | Status, score, category scores, technical health, Domain Rating, top issues and 3 AI answers. No scan ID: the newest scan. | Free account |
| `list_issues` | Every issue from a completed scan, most severe first. Fix steps for fixes #1 to #3 on free accounts. | Free account |
| `list_scans`, `list_sites`, `get_site_profile` | Recent scans, the user's sites, the product profile of a site. | Free account |
| `get_win_brief` | One buyer question that AI answers without the site: who it names, which pages it reads and the page that can win the question. With `question` it works on that one. | Free account (short version), Paid (all the facts) |
| `get_weekly_pages` | The finished page of this week for a buyer question that AI answers without the site, the facts that only the user knows, and its `action_id`. For earlier pages: the AI answers before and since. | Paid |
| `get_site_report`, `get_fix_files`, `get_action_plan` | The full report, fix files and the ranked task list. | Paid |
| `get_ai_visibility`, `compare_competitor`, `get_citation_gaps`, `get_ai_search_queries` | What AI answers say about the site and the competition. | Paid |
| `get_search_performance`, `get_google_ai_performance`, `get_bing_ai_citations` | Search Console, Bing and GA4 numbers, and AI Overviews and Copilot data. | Paid |
| `get_bing_opportunities`, `get_clarity_ai`, `get_entity_associations` | AI answers that cite other sites and not this one, AI referral sessions from Microsoft Clarity, and what AI ties to each brand. | Paid |
| `get_facebook_answers` | Facebook Answers pages that Google shows for the site's topics, with a brief for one public post per topic. | Paid |
| All other tools | Keywords, links, Reddit, YouTube, local SEO, crawler logs, drafts, leads, contacts, campaigns, topic fan-out, and the `propose_` tools that prepare a change. The full list is in the MCP server's tools/list. | Paid |

## Steps: crawler access check

1. Call `check_robots` with the site URL.
2. For each crawler, read whether it is allowed and the robots.txt line that decides it.
3. Call `compare_crawler_view` with one main page. It shows the text that a browser has and a crawler does not get.
4. Tell the user which crawlers are blocked, which line blocks each one, and which text is missing.

## Steps: full scan

1. Call `get_scan` with no scan ID. The first scan can start when the user approves the app. If it shows a scan of the site that the user wants, keep its scan ID and go to step 3.
2. If there is no scan of that site, call `scan_site` with the site URL and keep the scan ID.
3. Call `get_scan` with the scan ID and `wait_seconds` (up to 25). Call it again until the status is `complete`. A scan takes 1 to 5 minutes.
4. Call `list_issues`. Filter by severity or category if the user asks.
5. Report the AI answers first, then the score, the six category scores, the most severe issues and their example URLs.
6. When you show a Domain Rating, credit it as "Domain Rating by Ahrefs".

The scan requests each page as Googlebot, Bingbot, GPTBot, ClaudeBot, PerplexityBot and CCBot. It compares each response with a rendered browser view. The six categories are Crawl & render, Indexable body copy, Intent match, Internal linking, Demand capture and AI citability.

## Steps: get the site named by AI

1. On a paid plan, call `get_weekly_pages` first. When a page waits, show the question, the numbers and the page. Ask the user for each open fact. With their answers, send the corrected page with `propose_page_draft` and its `win_page_id`. When they say yes, call `confirm_action`, then `get_page_draft` to add the page to their project.
2. Call `get_win_brief` with the domain. Tell the user the question, how many AI answers name the site, who AI names there, and why.
3. On a paid plan, write or improve the page that the brief names. Follow its page rules. Use only facts from the brief or from the user. Mark a fact that only the user knows as `[confirm: ...]`.
4. Show the page. After the user says yes, save it with `propose_page_draft` and `confirm_action`, or add it to their project.
5. Call `get_win_brief` for the same question again after 2 to 4 weeks. It shows how many answers name the site then.

## Without MCP

- Free scan with no account: https://whywontai.com/
- Free robots.txt checker: https://whywontai.com/ai-crawler-robots-txt-checker

## Limits

- A robots.txt allow does not prove that a crawler can read the page. A firewall, bot protection or a JavaScript-only page can still block it. Run a full scan to check that.
- Do not promise rankings or AI mentions. A good score removes known blockers. It does not guarantee that an assistant cites the site.
