# Who AI recommends: 1,125 AI answers about 42 indie products

*reccd, December 2026. Data: [`data/`](data/). Method and limits: [`method.md`](method.md). Charts and summary: [getreccd.app/guides/ai-recommendations-study](https://getreccd.app/guides/ai-recommendations-study). Licence: CC BY 4.0.*

People increasingly skip the search box and ask ChatGPT "what's the best habit tracker if I have ADHD?". It names four or five products. If yours isn't one of them, that buyer never hears of you: no click, no visit, nothing in your analytics.

We wanted to know how often good indie products get named. Not big brands: bootstrapped apps and SaaS with real revenue. So we asked ChatGPT, Claude, Gemini and Perplexity the questions their buyers ask, and counted.

| | |
|---|---|
| Products | 42 (19 iOS apps, 23 SaaS), mostly making $5k to $75k a month |
| Buyer questions | 335, about 8 per product, written the way a buyer asks, without naming the product |
| Engines | ChatGPT, Claude, Gemini, Perplexity, each with web search on |
| Answers | 1,125 |
| Citations | 6,437 pages, from 2,631 domains |
| Brands named | 2,370 different ones |
| Date | 4 December 2026, one run per question |

## 1. The median product gets named in 1 answer out of 8

![Most indie products barely show up in AI answers](images/named-distribution.png)

- 10 of the 42 were never named.
- 26 of 42 were named in fewer than a quarter of the answers.
- 8 were named in half or more.

These aren't new or bad products. Most have paying customers and years of work behind them. AI still doesn't think to mention them.

## 2. Revenue doesn't buy a mention

- 31 of the products make $10k a month or more. 19 of those 31 were named in under a quarter of the answers.
- Six products each making over $20k a month were named in 10% of answers or less. Together they make about $230k a month.

AI doesn't see your revenue. It sees what's written about you on the web.

## 3. Most categories have a default answer

In **32 of 42** categories, one rival showed up in more than half of the answers. Some of the defaults:

| Category | Default answer | Named in |
|---|---|---|
| AI slide makers | Gamma | 30 of 31 |
| Link-in-bio | Beacons | 27 of 32 |
| Online forms | Tally, Google Forms | 26 of 32 each |
| Privacy-first analytics | Plausible | 26 of 32 |
| Social scheduling | Buffer | 25 of 29 |
| Scheduling links | Calendly | 24 of 30 |

That's who you're up against in AI answers. It isn't always the rival you watch.

## 4. There's no second place

When a product was named, it was named **first 42% of the time**. AI either treats you as the answer to a question or leaves you out. Being "mentioned somewhere" is rare. The goal is to become the answer to specific questions.

## 5. When AI names you, it cites your own pages 8x as often

![When AI names you, it cites your pages 8x as often](images/own-pages.png)

- In answers that named the product, AI cited one of the product's own pages (site or App Store listing) **42%** of the time.
- In answers that didn't, **5%**.
- The 12 products whose own pages were cited at least once every four answers were named in **50%** of answers. The other 30 were named in **13%**.

This is a correlation, not proof: products AI already likes may get cited more. But it matches everything else here. AI recommends what it can read, and most indie products give it little to read.

## 6. Half of what AI reads is lists and comparisons

![Half of what AI reads is lists and comparisons](images/what-ai-reads.png)

**49.5%** of the 6,437 citations were "best X" lists, "X alternatives" pages, "X vs Y" pages or comparison articles. About 1 in 6 went to the website of a brand named in that answer, often the rival's own "best tools" post. Outside the app stores, the most-cited site was Zapier's blog, with its "best apps for X" roundups (102 citations).

The lists AI quotes are written by somebody, and often it's your competitor.

## 7. Reddit, YouTube and G2 barely showed up

| Source | Share of citations |
|---|---|
| Reddit | 1.4% |
| GitHub | 0.8% |
| G2 and Capterra | 0.6% |
| YouTube | 0.4% |

Claude cited Reddit **zero** times in 747 citations. These are API answers with web search; Google's AI Overviews and the consumer apps may lean on Reddit more. Still: before a month of Reddit posting, write the comparison page.

## 8. The engines disagree on 1 question in 3

On 100 of the 311 questions that three or more engines answered, they disagreed about whether to name the product.

| Engine | Named the product | Brands per answer | Citations per answer |
|---|---|---|---|
| ChatGPT | 19.4% | 7.2 | 5.9 |
| Claude | 27.5% | 5.9 | 4.9 |
| Gemini | 25.5% | 6.4 | 1.9 |
| Perplexity | 23.7% | 3.0 | 10.1 |

Checking one AI tells you what one AI thinks, once.

## 9. "Alternative to [rival]" is where challengers win

![Challengers get named on "alternative to" questions](images/question-types.png)

| Question type | Answers | Named |
|---|---|---|
| "Alternative to [big rival]" | 261 | 32.2% |
| "Best [category] for [person]" | 804 | 21.5% |
| "How do I [job]?" | 56 | 12.5% |

When a buyer asks for an alternative, AI looks past the default. When they ask "how do I…", it answers with whoever wrote the guide, usually the incumbent.

## What the two winners have in common

Two products were named in nearly every answer: **The StoryGraph** (reading tracker, 24 of 24) and **Slopes** (ski and snowboard tracker, 21 of 22). Neither is the biggest name in its category; Goodreads, Strava and Ski Tracks are. What they share:

- **Other people write about them.** AI found The StoryGraph on TechCrunch and in book-app roundups, and Slopes in Ski Mag and on OnTheSnow (finding 6).
- **They're the obvious answer to "alternative to [the big one]"** (finding 9).
- **AI can read them.** Slopes' own App Store page and site were cited in about 3 of every 4 of its answers (finding 5).

## What to do with this

The [playbooks](../playbooks/) turn each finding into a move, ranked by where to start, each with a prompt to paste into your AI. Or run the free audit in [`plugin/`](../plugin/) on your own product first.

## Data

| File | Rows |
|---|---|
| [`data/products.csv`](data/products.csv) | One per product, anonymised: type, broad group, revenue band, answers, times named, times named first, how often the top rival was named, how often the product's own pages were cited |
| [`data/engines.csv`](data/engines.csv) | One per engine |
| [`data/question_types.csv`](data/question_types.csv) | One per question type |
| [`data/citation_types.csv`](data/citation_types.csv) | Share of citations by page type |
| [`data/top_cited_domains.csv`](data/top_cited_domains.csv) | The 40 most-cited domains (the studied products' own sites removed) |
