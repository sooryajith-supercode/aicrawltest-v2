# What Is CCBot (Common Crawl) and Should You Block It?

> CCBot is Common Crawl's crawler, and its open web archive is widely used to train AI models. The robots.txt rule to block it, and what blocking does and doesn't change.

**Published:** December 15, 2026 | **Reading time:** 3 minutes | **Category:** AI Crawlers

**CCBot** is the crawler run by Common Crawl, a non-profit that publishes a free, open archive of web crawl data. Researchers and companies use the archive for many purposes, and it has been a major source of training data for large language models.

## Blocking it

```text
User-agent: CCBot
Disallow: /
```

Common Crawl says CCBot respects robots.txt, including `Crawl-delay`.

## What to expect

- Blocking CCBot stops *future* crawls. Pages captured in past archives remain in those archives.
- Common Crawl is not a search engine, so blocking it has no direct effect on your visibility in ChatGPT, Perplexity or Google's AI features.
- Because the archive is reused by many parties, CCBot is often the most consequential single training crawler to decide about.

> Deciding about training crawlers as a set? Use the template in [how to allow AI crawlers in robots.txt](https://aicrawltest.com/blog/allow-ai-crawlers-robots-txt).

## Sources

- [Common Crawl - CCBot](https://commoncrawl.org/ccbot)

## Related

- [How to Block GPTBot (and When You Shouldn't)](https://aicrawltest.com/blog/how-to-block-gptbot.md)
- [What Is Bytespider? (And How to Block It)](https://aicrawltest.com/blog/what-is-bytespider.md)
- [AI Crawler User-Agent List (2026)](https://aicrawltest.com/blog/ai-crawler-user-agent-list.md)
