# Who AI recommends, and how to become one of them

We asked ChatGPT, Claude, Gemini and Perplexity **335 buying questions** about **42 bootstrapped products** (19 iOS apps, 23 SaaS). We got **1,125 answers** and recorded who got named, in what position, and which of **6,437 pages** each AI read to decide.

This repo is everything that came out of it, free and MIT licensed:

| | What it is |
|---|---|
| [`plugin/`](plugin/) | A free **AEO audit** your coding agent runs on your own product: can AI read your site, does it recommend you, who it names instead, and the 3 fixes that matter most, plus a paste pack for checking ChatGPT, Gemini and Perplexity yourself. It runs on your own AI, needs no account and sends nothing to us. |
| [`study/`](study/) | The study: 9 findings, the method, and the anonymised data as CSV. |
| [`playbooks/`](playbooks/) | 7 moves ranked by where to start, each with a prompt to paste into Claude or ChatGPT, plus an "AEO operator" prompt that runs the whole thing with you. |

![Most indie products barely show up in AI answers](study/images/named-distribution.png)

## The study in 30 seconds

- **The median product was named in 1 answer out of 8.** 10 of 42 were never named.
- **Revenue doesn't buy a mention.** 19 of the 31 products making $10k+ a month were named in under a quarter of answers.
- **Most categories have a default answer.** In 32 of 42, one rival appeared in more than half the answers.
- **There's no second place.** When a product was named, it was named first 42% of the time.
- **When AI names you, it cites your own pages 8x as often**: 42% of those answers, against 5% of the ones that leave you out.
- **Half of what AI reads is lists and comparisons.** 49.5% of citations were "best X", alternatives, vs and comparison pages. Reddit was 1.4%, YouTube 0.4%. Claude cited Reddit zero times in 747 citations.
- **The engines disagree on 1 question in 3.** ChatGPT named these products least (19%), Claude most (27.5%).
- **"Alternative to [rival]" is where challengers win**: named in 32% of those answers, against 21.5% for "best X" questions and 12.5% for "how do I" questions.

Full write-up, charts and caveats: [`study/`](study/README.md).

## Run the free audit on your product

**Claude Code** (one line, Claude Code 2.1.275 or later)

```
/plugin install reccd --marketplace reccd/aeo
```

Older versions:

```
/plugin marketplace add reccd/aeo
/plugin install reccd@reccd
```

Then ask: **"Run a free AEO audit on example.com"** (or your App Store link).

From your terminal instead:

```bash
claude plugin marketplace add reccd/aeo
claude plugin install reccd@reccd
```

**Other agents** (Cursor, Codex, Claude.ai with web search): point your agent at [`plugin/skills/aeo-audit/SKILL.md`](plugin/skills/aeo-audit/SKILL.md) and ask it to follow it.

You get a one-minute scorecard: 8 AI readiness checks (robots.txt for the ChatGPT, Claude and Perplexity crawlers, JavaScript rendering, structured data, FAQ, sitemap, comparison pages, llms.txt), 6 buyer questions answered honestly with web search, who gets named instead of you, the pages AI leans on, and the 3 fixes to do first. Plus a paste pack: the same questions ready for ChatGPT, Gemini, Perplexity and Google AI Mode, so you can see what the other AIs say in about 10 minutes. Everything is saved in `aeo/` so you can rerun it next week.

## What it costs

Nothing. The audit runs on your own AI and tokens, the paste pack is for you to run by hand, and the playbooks are prompts for any AI. No account, no API key, and nothing is sent to reccd.

The report ends with one short note, labelled as an ad, about [reccd](https://getreccd.app/pricing?utm_source=github&utm_medium=open-source&utm_campaign=aeo): the paid version that asks ChatGPT, Gemini, Perplexity, Claude and Google AI your buyers' questions every week and drafts the fixes. Every step here works without it.

## Let your agent run the whole playbook

Paste this into Claude Code with this repo's link, and it works through the study and playbooks on your product with you:

```
You're my AEO operator. Read https://github.com/reccd/aeo end to end (the study and the playbooks), then run the playbook on my product with me. Don't summarize it.

1. Ask me for my website or App Store link, what I sell, who buys it, and the rival I lose to most. Wait for my answers.
2. Install the plugin if it isn't installed:
   /plugin marketplace add reccd/aeo
   /plugin install reccd@reccd
3. Run: run a free AEO audit on [my site]. Show me the scorecard before going on, then help me fill in the paste pack for the other AIs.
4. Work through playbooks/ in order: my default rival and the questions I lose, the alternatives page, the lists AI reads, my own pages, AI crawlers, how-to guides, the weekly re-check. At the end of each, tell me what you found and what you'd do next.

Rules:
- Use only real data from my audit. If something is missing, say so and tell me how to get it. Never invent answers, numbers, sources or results.
- Quote the exact question, AI answer or URL behind every claim you make.
- Show me findings before changing anything. Never publish, push, send or email anything without my explicit yes.
- Save everything under aeo/ in this folder so we can rerun it next week.
```

## The playbooks

Ranked by where we'd spend the first week. Each one links the finding behind it.

| Tier | Playbook | Time |
|---|---|---|
| S | [1. Find your default rival and the questions you lose](playbooks/01-find-your-default-rival.md) | 20 min |
| S | [2. Write the "[rival] alternatives" page](playbooks/02-alternatives-page.md) | an afternoon |
| S | [3. Get onto the lists AI already reads](playbooks/03-get-onto-the-lists.md) | an hour, then email |
| A | [4. Make your own pages quotable](playbooks/04-quotable-pages.md) | an hour |
| A | [5. Make sure AI search can read you](playbooks/05-ai-crawlers.md) | 5 min |
| B | [6. Answer the "how do I" questions](playbooks/06-how-to-guides.md) | a day |
| B | [7. Re-check every week, on every engine](playbooks/07-weekly-recheck.md) | 30 min a week |

## Using the data

The study text and data (`study/`) are licensed CC BY 4.0: use them in your own posts, decks and client reports, with a link back. The code and skills are MIT.

Cite as: *reccd, "Who AI recommends: 1,125 AI answers about 42 indie products", December 2026, https://getreccd.app/guides/ai-recommendations-study*

## Limits, plainly

- One run per question, on 4 December 2026, through the official APIs with web search on. The consumer apps answer a little differently, and answers move week to week.
- 42 products is a sample of bootstrapped apps and SaaS, not the whole market. Big brands would look different.
- The patterns are correlations. Products AI already likes may get cited more, not only the other way round.
- Products that scored low are anonymised on purpose. The two winners named in the study are named because they did well.

## About reccd

[reccd](https://getreccd.app?utm_source=github&utm_medium=open-source&utm_campaign=aeo) checks whether ChatGPT, Gemini, Perplexity, Claude and Google AI recommend your app or website every week, shows who they name instead and which pages they read, ranks the fixes and drafts the ones you approve. This study was run with it.

Questions, corrections or a product you think we got wrong: open an issue or email hello@getreccd.app.
