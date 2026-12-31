# Phase 3 - Search Console title and snippet optimisation (2026-12-24)

Source: Search Console export, web search, last 3 months (2026-09-23 to 2026-12-23).

## Finding: homepage lost its query match on Oct 16

Until 2026-10-16 the homepage title was "Free AI Crawl Test & Crawlability Checker - AI Crawler Readiness"
and the H1 was "Test your site's crawlability". The redesign (d6a2ba1) changed both to
"AI Visibility Assessment for Enterprise Websites". About five days later daily impressions fell
from ~30-70 to ~2-5 and stayed there.

The highest-impression queries are still generic crawl queries the old title matched:
crawl test (179), crawlability test (155), crawltest (109), crawling test (88),
test website crawlability (74), website crawlability checker (66), crawlability checker (51).

**Change:** homepage title "Free AI Crawl Test & Crawlability Checker | By Supercode", H1
"Free AI crawl test & crawlability checker", with "AI visibility assessment for enterprise websites"
kept as the supporting line and in the description.

## Page-1 pages with impressions and no clicks: snippet rewrites

| Page | Impr. | Pos. | Change |
|---|---|---|---|
| /blog/chatgpt-wrong-information-about-company | 102 | 8.8 | Title/description match "ChatGPT makes up facts about my company" |
| /blog/nosnippet-ai-overviews | 28 | 8.2 | Question-style SEO title, direct "Yes" answer in description |
| /blog/what-is-ccbot | 28 | 9.6 | Description promises the robots.txt rule |
| /blog/technical-seo-ai-search-accessibility | 23 | 6.3 | "10 factors" title (the article has 10 numbered sections) |
| /blog/ai-crawlers-in-server-logs | 41 | 11.9 | Shorter SEO title, names bots in description |
| /blog/what-is-bytespider | 35 | 13.9 | "And how to block it" |

## Titles realigned to the queries pages already show for

| Page | Query (impr., pos.) | New SEO title |
|---|---|---|
| /blog/do-ai-crawlers-render-javascript | can ai crawlers execute javascript (100, 22) | Can AI Crawlers Execute or Render JavaScript? |
| /blog/measure-brand-visibility-ai-search | how to measure ai (search) visibility (32+29+24+13, ~57) | How to Measure AI Search Visibility (5 Steps) |
| /blog/what-is-oai-searchbot | oai-searchbot (53, 52) | OAI-SearchBot: OpenAI's ChatGPT Search Crawler |
| /blog/what-is-claudebot | claudebot (48, 58) | What Is ClaudeBot? robots.txt Rules for Anthropic |
| /blog/how-to-block-gptbot | gptbot robots.txt (31, 43), block gptbot (10, 39) | GPTBot robots.txt: How to Block GPTBot |
| /blog/llms-txt-wordpress | llms.txt wordpress (18, 53) | How to Add llms.txt to WordPress (3 Ways) |
| /blog/geo-vs-aeo-vs-ai-seo | 66 impr., pos. 28 | GEO vs AEO vs AI SEO: What's the Difference? |
| /ai-crawler-checker | ai crawlability checker (53), ai crawl checker (44) | Free AI Crawler Checker & AI Crawlability Test |
| /aeo-checker | aeo test (21, 16) | Free AEO Checker & AEO Test for Websites |

A new post, /blog/measure-brand-visibility-chatgpt, targets "how to measure brand visibility in chatgpt" (55 impr., pos. 51).

## Not acted on

- Navigational queries for other tools (seomoz crawl test, crawler test com, testingcrawled).
- Pages at position 40+ for short head terms (claudebot, google ai mode optimization): title changes help little;
  they need links and depth, which is a separate piece of work.

## Re-check

Compare the 28 days after this deploy with the 28 days before, per page, in Search Console. Expect the homepage
to take 1-3 weeks to recover impressions for the crawl-test queries.
