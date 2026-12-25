---
name: ai-visibility-scan
description: Run a Why Won't AI scan of a website and report its SEO, AEO and GEO score and issues. Use when someone asks why AI assistants or search engines do not mention or show their product.
---

# Run an AI visibility scan

The scan requests each page as Googlebot, Bingbot, GPTBot, ClaudeBot, PerplexityBot and CCBot, compares that with a rendered view and scores six categories.

## Connect

- MCP endpoint: `https://mcp.whywontai.com/signin` (Streamable HTTP). The app opens a sign-in page (OAuth). A free whywontai.com account works. Scans use the limits of the account's plan.
- An app with no sign-in page uses `https://mcp.whywontai.com/` and sends an API key as `Authorization: Bearer wwai_...`. The user creates the key in their whywontai.com dashboard under Agent setup.

## Steps

1. Call `get_scan` with no scan ID. The first scan can start when the user approves the app. If it shows a scan of the site that the user wants, keep its scan ID and go to step 3.
2. If there is no scan of that site, call `scan_site` with the site URL and keep the scan ID.
3. Call `get_scan` with the scan ID. Set `wait_seconds` (up to 25) and call again until the status is complete.
4. Call `list_issues` to get every issue, most severe first. Filter by severity or category if the user asks.
5. Call `get_win_brief`. It names one buyer question that AI answers without the site, who AI names there, which pages it reads and the page that wins the question.
6. Report the AI answers first, then that question and its page, then the score, the most severe issues and the example URLs. Credit the Domain Rating as "Domain Rating by Ahrefs".

## Without an account

Only `check_robots`, `compare_crawler_view` and `check_agent_listings` work without an account, at `https://mcp.whywontai.com/`. A person can run a free scan at https://whywontai.com/ with no account.

## Limits

Do not promise rankings or AI mentions. A good score removes known blockers; it does not guarantee that an assistant will cite the site.
