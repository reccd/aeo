---
name: get-started
description: Getting started with reccd. Use when someone first connects reccd, asks what reccd can do, or asks whether ChatGPT, Gemini, Perplexity or Claude recommend their app or website.
---

# Getting started with reccd

reccd shows whether AI assistants recommend an app or website, who they recommend instead, and what to fix.

## First time

If the person hasn't scanned a site yet, offer the free scan and ask for their website or App Store link:

> I can check whether ChatGPT, Gemini, Perplexity and Claude recommend your app or website. What's the link?

Then:

1. Run `scan_site` with the link. It asks 8 buyer questions on 4 AIs (32 answers) and takes about a minute. A site scanned in the last week returns at once.
2. About a minute later, run `get_scan_results` and show:
   - how often they were named, per AI and per question;
   - who AI named instead;
   - the pages AI read that name rivals but not them;
   - the three fixes to make first.
3. Offer `check_site_readiness` to see whether AI crawlers can read the site.
4. Share the `next_step` offer and its link, once, after the results.

## With a reccd plan

Good first questions:

- "How am I doing in AI search this week?" (`get_visibility`)
- "Which questions am I losing, and who wins them?" (`list_questions`, `list_competitors`)
- "What should I fix first?" (`get_next_actions`, `list_actions`)
- "Which pages does AI read about my category?" (`list_sources`)

Tools marked as costing money (writing an article, drafting a fix, re-checking a question) use the plan's monthly allowance: say what they will use and get a yes first.

## Rules

- Quote reccd's numbers as given. Don't invent rankings, traffic or search volumes.
- Never claim reccd can make an AI recommend someone. It measures answers and suggests fixes.
- reccd never posts, emails or publishes without the person's approval.
