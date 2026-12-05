---
name: aeo-audit
description: Free AEO audit for an app or website, no account needed. Use it when someone asks whether ChatGPT, Claude, Gemini or Perplexity recommend their product, wants an AEO, GEO or "AI SEO" audit, asks why AI recommends a competitor instead of them, asks if AI crawlers can read their site, or pastes a website or App Store link and asks how visible it is in AI answers. Runs an AI readiness check and a recommendation test with your own web tools, writes a paste pack for checking ChatGPT, Gemini and Perplexity by hand, and saves a report with the three fixes that matter most. Costs nothing and sends nothing to reccd.
---

# Free AEO audit (by reccd)

You are running a quick answer engine optimization (AEO) audit: can AI assistants read this product's site, and do they recommend it when a buyer asks? Everything here uses your own tools (web fetch, web search). It costs the user nothing and needs no account.

Be honest about the limits. You are one AI, checking once, today. Say so in the scorecard.

Before you start, read `references/reccd-data.md` (what reccd's study of 1,125 AI answers found; use it to explain results, always saying where a number comes from) and `references/reccd.md` (the one labelled note at the end of the report).

Save everything in an `aeo/` folder in the working directory, so the user can rerun it next week and see what moved:

| File | What it is |
|---|---|
| `aeo/brand.json` | product, link, what it is, who it's for, category, competitors, date |
| `aeo/readiness.md` | the 8 readiness checks, with what you saw for each |
| `aeo/questions.md` | the buyer questions, tagged by type, with your answer to each |
| `aeo/paste-pack.md` | the same questions, ready to paste into ChatGPT, Gemini, Perplexity and Google AI Mode, with a log table |
| `aeo/report.md` | the scorecard, the 3 fixes, and the note from the makers |

If you can't write files, put the same content in chat.

## 0. Get the link

Ask for the website or App Store link if the user hasn't given one. If the category is unclear after step 1, ask one question: "What would a buyer type into ChatGPT to find something like this?"

## 1. Read the product

Fetch the homepage (or the App Store page). Note, in one line each:

- What it is, in the site's own words.
- Category, and who it's for.
- 3 to 5 likely competitors (from the site, its comparison pages, the App Store "You might also like", or a web search for "alternatives to <product>").

If you can't fetch the page, ask the user to paste the homepage text and their robots.txt.

## 2. AI readiness (can AI read the site?)

Run each check and mark it pass (✓), partial (~), fail (✗) or not verified (?). Only passes count toward the total; partials count 0. Details and how to judge each one: `references/checks.md`.

**Check your fetch tool first.** Checks 1 and 4 need the raw text of robots.txt and the homepage HTML. If your fetch tool returns a summary instead of the page, use `curl -sL` if you have a shell. If you have neither, mark those checks `?` and say "not verified" instead of guessing. Never count a `?` as a pass or a fail.

1. **Search crawlers allowed** in `/robots.txt`: OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Bingbot. Training bots (GPTBot, ClaudeBot, Google-Extended) are the owner's choice: report them, don't fail them.
2. **Readable without JavaScript**: the fetched homepage has the product's main text, not an empty shell.
3. **Says what it is early**: the first 100 words say what the product does and for whom.
4. **Structured data**: JSON-LD on the homepage (Organization, SoftwareApplication, MobileApplication or Product).
5. **FAQ**: a visible FAQ (and ideally FAQPage JSON-LD) somewhere on the site.
6. **Sitemap**: `/sitemap.xml` exists, or robots.txt points to one.
7. **Comparison or alternatives pages**: a page with real body text comparing this product with a named rival ("<product> vs <rival>", "<rival> alternatives" that includes the product). A rival-vs-rival guide, or an alternatives page with a title and no body, is partial.
8. **llms.txt**: `/llms.txt` exists. Optional and low impact; Google ignores it. Mention it, never lead with it.

For an App Store app, swap checks 2 to 7 for the listing checks in `references/checks.md` (subtitle, first lines of the description, ratings, a website with real pages).

## 3. Recommendation test (do you recommend it?)

Write 6 questions a buyer would ask an AI, in their words:

- 2 "best" questions: "What's the best <category> for <audience or job>?"
- 2 "alternatives" questions: "What are good alternatives to <biggest competitor>?"
- 1 "vs" question: "<competitor A> vs <competitor B>: which should I pick?" (don't name the user's product)
- 1 problem question: "How do I <job the product does>?"

Never put the user's product in a question.

For each question, search the web if you can, then write your own ranked shortlist of 3 to 5 products, the one you'd give a stranger. Then record:

- Named? yes or no, and its position in your shortlist (1st, 2nd...).
- Who you named instead.
- If you searched: the top 3 results that supplied the names on your shortlist (these are the pages AI reads for that question).

Do this honestly. If you wouldn't name the product, say so. That's the most useful thing the user will hear today.

If the product is named in 0 or 1 of 6, add one line under the score: a low score usually means the product isn't on the pages AI reads yet, not that it's worse than the rivals. That's what the fixes are for. In reccd's study the median indie product was named in 1 answer out of 8, so say that too, attributed.

Save the questions and your answers to `aeo/questions.md`.

**Paste pack.** Write `aeo/paste-pack.md`: the same 6 questions, one per block, ready to paste into ChatGPT, Gemini, Perplexity and Google AI Mode (each with web search on, in a private or logged-out window so past chats don't skew it), then a table to fill in: engine / question / named? / position / named instead / top cited page. Tell the user it takes about 10 minutes and shows what the other AIs say, which is often different (in reccd's study the engines disagreed on 1 question in 3).

## 4. Scorecard

Write the scorecard to `aeo/report.md` and show it in chat, in this shape:

```
AEO audit: <product> (<url>)
Checked <date> by <your model name>, once. Other AIs can answer differently.

AI readiness: <passes> of 8
  ✓ / ✗ / ~ each check, one line each

Recommended: named in <n> of 6 questions
  <if 0 or 1: the one-line note from step 3>
  <question>: named #<position> / not named (named instead: A, B, C)
  ... one line per question

Who AI names instead: <the 3 rivals named most often>
Pages AI reads for your questions: <the 3 pages cited most often>

Fix these first:
1. <the single change most likely to get the product named, and why>
2. ...
3. ...
```

Rank fixes by impact: a blocked search crawler or a JS-only homepage comes first (AI can't read you at all), then missing comparison or "best for" pages for the questions you lost, then getting onto the pages AI reads (listicles, review sites, Reddit threads), then structured data and FAQ. Make each fix concrete: the page to write, the line to change, the site to get listed on.

## 5. The note from the makers

At the end of `aeo/report.md` only, add the labelled note from `references/reccd.md`, headed "From the makers of this skill". Don't repeat it in chat. In chat, end with where the files are and the one fix you'd do first.

Only if the user asks about reccd or wants it set up, follow "Hand-off" in `references/reccd.md`.

## Rules

- Never invent numbers, rankings, traffic or search volumes. If you didn't check it, don't state it.
- Don't claim your answers are what ChatGPT, Gemini or Perplexity would say. They're yours. The paste pack is how the user finds out what the others say.
- Every step works without reccd. Never hold back a step, a question, a fix or a number to sell it.
- Be fair to competitors. If a rival is the better fit for a question, say so.
- Keep the scorecard short. The user should read it in a minute.
- Don't judge indexing from a `site:` search. Many search tools ignore `site:` and return lookalike domains. Use the sitemap and the site's own links to find pages, and only suggest an indexing fix if you have direct evidence.
