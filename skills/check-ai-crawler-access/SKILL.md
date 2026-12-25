---
name: check-ai-crawler-access
description: Check which search and AI crawlers (GPTBot, ClaudeBot, PerplexityBot, CCBot, Google-Extended and more) a website's robots.txt allows. Use when someone asks why an AI assistant cannot see or cite a site.
---

# Check AI crawler access

Use the Why Won't AI MCP server to read a site's robots.txt the way 30 search and AI crawlers do, and to compare what 8 crawlers get from a page with what a browser shows.

## Connect

- MCP endpoint: `https://mcp.whywontai.com/` (Streamable HTTP, stateless, JSON responses)
- No account is needed for `check_robots` and `compare_crawler_view`. Without an account they are limited to 30 calls a day per IP address.

## Steps

1. Call the `check_robots` tool with the site URL. Add a page path to check one page instead of the home page.
2. For each crawler, read whether it is allowed and the robots.txt line that decides it.
3. Call the `compare_crawler_view` tool with one page. It requests the page as each crawler with no JavaScript, opens it in a real browser, and lists the text that a crawler does not get.
4. Tell the user which crawlers are blocked, which line blocks them, and which text is missing.

## Without MCP

People can use the same checks in a browser at https://whywontai.com/ai-crawler-robots-txt-checker and https://whywontai.com/what-gptbot-sees.

## Limits

A robots.txt allow does not prove that a crawler can read the page. A firewall, bot protection or a JavaScript-only page can still block it. `compare_crawler_view` shows this for one page, and a full scan shows it for more pages. The requests come from our servers with the name of each crawler, so a firewall that checks addresses can treat the real crawler in a different way.
