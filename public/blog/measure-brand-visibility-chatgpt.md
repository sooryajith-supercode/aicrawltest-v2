# How to Measure Brand Visibility in ChatGPT

> A repeatable method for measuring how often ChatGPT mentions, cites and recommends your brand: prompt sets, clean sessions, scoring, and the signals that back it up.

**Published:** December 24, 2026 | **Reading time:** 5 minutes | **Category:** AI Search Visibility

OpenAI doesn't offer a Search Console-style report showing how often ChatGPT mentions your brand. To measure it, you ask ChatGPT the questions your buyers ask, many times and in a consistent way, and score the answers. Clicks and crawler logs then confirm the trend.

> **Note on scope:** AI Crawl Test checks whether ChatGPT's crawlers can reach and read your site. It does not query ChatGPT for brand mentions. This guide describes a manual method you can run yourself or with a monitoring tool.

## What to measure

- **Mention rate**: the share of answers that name your brand.
- **Citation rate**: the share of answers that link to your domain as a source. Only answers that use web search show sources.
- **Recommendation rate**: the share of answers where you are recommended or listed first, not just mentioned.
- **Accuracy**: the share of mentions where key facts such as products, pricing model and locations are correct.
- **Share of voice**: your mentions as a share of all brand mentions in the same answers, including competitors'.

## Step 1: Write a fixed prompt set

Start with 25 to 50 questions taken from sales calls, site search, support tickets and keyword research. Cover the whole buying journey, and keep most prompts *unbranded*, because that is where visibility is earned:

- **Category**: “What are the best [category] tools for [industry]?”
- **Problem**: “How can a [role] reduce [problem]?”
- **Comparison**: “[Your brand] vs [competitor] for enterprise teams”
- **Brand**: “What does [your brand] do?” and “Is [your brand] a good fit for [use case]?”

Freeze the wording. Changing a prompt breaks comparison with earlier runs, so add new prompts as a separate group.

## Step 2: Control what you can

ChatGPT's answers vary with phrasing, model, location and account history. Reduce the noise you can control:

- Use a temporary chat or a logged-out session, so memory and past conversations don't steer the answer.
- Run each prompt 3 to 5 times and record every answer. One answer is an anecdote, not a measurement.
- Note the date, the model shown and your location for each run.
- Record whether the answer searched the web (it shows sources) or answered from the model's own knowledge. The two behave differently.

Search answers can change within days of your pages changing. Answers from the model's knowledge change only when OpenAI releases a new model. Track them separately, because they need different fixes.

## Step 3: Score every answer the same way

A spreadsheet is enough. Use one row per answer:

```text
date, prompt_id, run, model, searched_web, brand_mentioned, brand_cited, position, recommended, facts_correct, competitors_named
```

Then calculate each metric across all rows. For example, if 40 prompts × 4 runs gives 160 answers and your brand appears in 52 of them, your mention rate is 32.5%. Check accuracy against a short reference list of facts about your company, and have a person check the framing of a sample of answers.

## Step 4: Back it up with other signals

- **Referral traffic.** Visits from chatgpt.com show which pages ChatGPT users click through to. See [how to track ChatGPT traffic in GA4](https://aicrawltest.com/blog/track-chatgpt-traffic-ga4).
- **Crawler logs.** Requests from [OAI-SearchBot](https://aicrawltest.com/blog/what-is-oai-searchbot) show that your pages are being indexed for ChatGPT search. Requests from [ChatGPT-User](https://aicrawltest.com/blog/what-is-chatgpt-user) show ChatGPT fetching a page during a conversation.
- **Self-reported attribution.** Add “ChatGPT or another AI assistant” to “How did you hear about us?” fields.

## Common mistakes

- **Testing only branded prompts.** ChatGPT will usually describe a brand when asked by name. What matters is whether it names you unprompted.
- **Treating API results as ChatGPT results.** Models called through the API, with or without web search, can answer differently from the ChatGPT app your buyers use.
- **Reporting one run.** Report trends over several weeks, with the sample size alongside each number.

## If your numbers are low

Rule out technical causes first. If OAI-SearchBot is blocked in robots.txt or by your firewall, your pages can't be used as sources in ChatGPT search. Then work through [why a site doesn't show up in ChatGPT](https://aicrawltest.com/blog/why-website-not-showing-in-chatgpt) and [how to show up in ChatGPT search](https://aicrawltest.com/blog/how-to-show-up-in-chatgpt-search). If ChatGPT names you but gets facts wrong, see [fixing incorrect information](https://aicrawltest.com/blog/chatgpt-wrong-information-about-company).

> Check whether ChatGPT's crawlers can reach your site with the [AI crawler checker](https://aicrawltest.com/ai-crawler-checker), or run a full [AI visibility assessment](https://aicrawltest.com/#assess). For measuring across Gemini, Perplexity and Copilot too, see [how to measure brand visibility across AI search](https://aicrawltest.com/blog/measure-brand-visibility-ai-search).

## Sources

- [OpenAI - Overview of OpenAI crawlers](https://developers.openai.com/api/docs/bots)

## Related

- [How to Measure AI Search Visibility for Your Brand](https://aicrawltest.com/blog/measure-brand-visibility-ai-search.md)
- [How to Track ChatGPT and AI Referral Traffic in GA4](https://aicrawltest.com/blog/track-chatgpt-traffic-ga4.md)
- [How to Show Up in ChatGPT Search](https://aicrawltest.com/blog/how-to-show-up-in-chatgpt-search.md)
