---
name: reccd
description: Use the reccd MCP server to answer and act on AI visibility questions for the user's app or website. Use this skill whenever the user asks whether ChatGPT, Gemini, Perplexity or Claude recommend their product, about their AI visibility score, AEO / GEO / "AI SEO", which questions they lose in AI answers, which competitors AI names instead, which pages AI cites, how AI describes their product, AI traffic, AI readiness of their site (robots.txt, llms.txt, schema), keyword or topic ideas, or writing, editing and publishing reccd articles. Also use it when reccd tools (list_products, get_visibility, write_article and so on) are connected, even if the user does not say "reccd".
---

# reccd

reccd tracks whether AI assistants (ChatGPT, Gemini, Perplexity, Claude) name the user's product when people ask them questions, records who they name instead and which pages they cite, and writes and publishes articles that fix the gaps. This skill is how to use its MCP tools well.

Tools may appear prefixed by the client, for example `mcp__reccd__get_visibility` in Claude Code. The names below drop the prefix.

## 1. Check the connection first

Call `list_products`. If it works, note the product ids and the plan, then continue.

If reccd tools are missing or return "Not signed in", help the user connect. Details and other clients are in `references/setup.md`. Short version:

- Get a key: reccd dashboard, Settings, API & MCP. Keys start with `reccd_sk_` and are shown once.
- Claude Code:
  ```bash
  claude mcp add --transport http reccd https://app.getreccd.app/mcp --header "Authorization: Bearer $RECCD_API_KEY"
  ```
  Or leave out `--header` and sign in with OAuth through `/mcp`.
- Cursor: add `reccd` to `~/.cursor/mcp.json` with `url` and an `Authorization: Bearer` header.
- Claude.ai: Settings, Connectors, Add custom connector, paste `https://app.getreccd.app/mcp`, sign in, Allow.

Never paste the user's key into chat output, commits or files that get committed.

## 2. Ground rules

- **Confirm before anything that costs money or publishes.** Ask the user, in one line that says what it costs or what goes live, before calling `write_article`, `publish_article`, `recheck_question` or `keyword_research`. Also confirm before `decline_article` on a live article (it takes it down) and before `update_article` on a published article (it changes the live page). Read tools, `add_topic`, `add_tracked_question` and `run_ai_readiness_check` are free and need no confirmation beyond the user's request, but say what you added.
- **Quote, never invent.** Every answer starts with a one-line summary and then JSON. Use the numbers, names and URLs exactly as returned. If a field is null or missing, say there is no data yet. Do not estimate scores, traffic or volumes.
- **The weekly check runs every Monday.** That is when tracked questions are re-asked and scores, rivals, sources and perception update. A new tracked question gets its first answers at the next Monday check. Use `recheck_question` (costs money, monthly limit) only when the user wants one question re-asked now.
- **Pass `product` when the account has more than one product.** Use the id from `list_products` (a unique name also works). With one product you can leave it out.
- **Limits are real; explain refusals.** When a tool refuses, relay its message plainly and say what the user can do (wait, upgrade in Plan & billing, free a slot, try next month). Don't retry a refused write. Common ones: monthly articles, monthly AI budget, tracked-question limit, keyword searches per month, 3 readiness checks a day per product, 20 new topics a day, 60 calls a minute (10 writes), read-only connection (reconnect and allow writing), canceled plan (read tools only).
- **Use ids from tools.** Question, topic and article ids come from `list_questions`, `list_topics` and `list_articles`. Don't guess them.

## 3. Workflows

### a. Weekly review ("how am I doing in AI?")

1. `get_visibility`: score, change this week, named in X of Y answers, rank, gap to leader, per-engine scores, next check.
2. `list_questions` with `filter: "losing"` (no engine names the product). If none, try `"gaps"`.
3. `get_question` for the worst one or two (pick questions with the most rivals named or the most commercial intent): who is named, where the product ranks, which pages are cited.
4. `list_sources`: `rival_only_pages` are pages that name rivals but not the user.
5. `get_next_actions`: reccd's top 3 next steps.

Reply in five bullets: score and change; where they win; the question they lose that matters most and who wins it; the pages AI reads for it; the one thing to do next. Offer the fix workflow for the losing question.

### b. Fix a losing question

1. `get_question` for it. Read the answers and the cited pages: what kind of page wins (a comparison, a list, a how-to) and which brands it names.
2. Pick the format from the question's shape:
   - "X vs Y", "is X better than Y": `comparison`
   - "alternatives to X", "apps like X": `alternative`
   - "best X for Y", "top X": `best_of`
   - "X for [audience or job]": `use_case`
   - "how do I ...": `how_to`
3. Check for duplicates: `list_topics` with `status: "all"` and `list_articles`. If a topic or article already covers it, use that one (write the planned topic, or improve the existing article).
4. Propose the article: title, target keyword, format, and why it should win the question. Show this month's article usage from `list_articles`. Ask to confirm, saying it uses one article from the monthly allowance and AI budget.
5. On a yes: `write_article` with `topic_id`, or with `title` (plus `target_keyword`, `format`). It returns an article id with status `drafting`; the draft takes about 2 minutes.
6. `get_article`: review the body against the cited pages. Check it names the user's product accurately, answers the question in the first paragraph, and covers what rival pages cover. Fix with `update_article` (pass the full body; it replaces the text).
7. Publish: `list_articles` shows the review mode. In auto mode the draft publishes on its own daily slot. Otherwise, or to publish now, confirm and call `publish_article`.
8. Tell the user the article URL and that the question is re-checked on Monday (or offer `recheck_question` once the page is indexed, with its cost).

For pages the user doesn't own (rival_only_pages such as review sites, Reddit threads, listicles), suggest outreach or getting listed instead of an article.

### c. Keyword and topic research

1. Confirm, then `keyword_research` with a seed (for example "habit tracker for adhd"). It uses one of the plan's monthly keyword searches. It returns ideas with Google searches a month, AI asks a month and difficulty.
2. Shortlist 3 to 5 ideas: real demand (quote the numbers), a difficulty the site can win, and a match to what the product does.
3. With the user's go-ahead: `add_topic` for article ideas (free; returns the existing topic instead of a duplicate; `write_next: true` puts it first), and `add_tracked_question` for questions people ask AI (phrased the way someone would ask ChatGPT; counts toward the tracked-question limit; first answers next Monday).

### d. AI readiness (can AI crawlers read the site?)

1. `get_ai_readiness`. If there is no report, or it is old, run `run_ai_readiness_check` (free, up to about 45 seconds, 3 a day per product), then `get_ai_readiness` again.
2. Explain `fix_first` and `blocked_bots` in plain words: what's wrong and why it matters for being cited.
3. If the user's site code is open in this workspace, offer to apply the fixes in the repo. See `references/ai-readiness-fixes.md` for robots.txt, llms.txt, JSON-LD, titles and meta, FAQ blocks. Search crawlers (OAI-SearchBot, Claude-SearchBot, PerplexityBot) and user agents (ChatGPT-User, Claude-User, Perplexity-User) must be allowed; training crawlers (GPTBot, ClaudeBot, Google-Extended) are the owner's choice, so ask before changing them. Make the changes as a normal diff for the user to review; don't deploy.
4. After they deploy, offer a fresh `run_ai_readiness_check`.

### e. Traffic

`get_traffic`: last 28 days of Google clicks and impressions, visits from AI assistants (with change against the 28 days before), top pages and queries, plus reccd-hosted blog visits. If Google is not connected, relay the connect link it returns. Don't infer revenue unless `ai_revenue` is present.

### Other questions

- "Who are my competitors in AI?": `list_competitors` (share of answers, change, questions they win without you).
- "How does AI describe us? Is anything wrong?": `get_perception` (attributes, biggest gap against a rival, inaccurate claims with fixes).
- "Take this article down": confirm, then `decline_article` (can be restored in the dashboard).

## 4. Tool reference

Full arguments and return fields: `references/tools.md`.

| Tool | Returns or does | Kind | Cost |
|---|---|---|---|
| `list_products` | Products with ids, plan, account status | read | free |
| `get_visibility` | Score /100, change, named in, rank, gap, per engine, top brands, next check | read | free |
| `list_questions` | Tracked questions with per-engine result; filter `all`, `losing`, `gaps` | read | free |
| `get_question` | One question's answers per engine: brands named, excerpt, cited pages | read | free |
| `list_competitors` | Brands AI names, share %, change, questions won without you | read | free |
| `list_sources` | Cited pages and sites, your pages, `rival_only_pages` | read | free |
| `get_perception` | How AI describes the product, gap vs rival, inaccurate claims | read | free |
| `get_ai_readiness` | Latest site readiness report, fix first, blocked bots | read | free |
| `get_traffic` | 28-day Google and AI traffic, hosted blog visits | read | free |
| `list_topics` | Content plan topics with demand, format, status | read | free |
| `list_articles` | Up next, published, stopped; monthly article usage | read | free |
| `get_article` | One article with Markdown body and quality notes | read | free |
| `get_next_actions` | Up to 3 next steps with evidence | read | free |
| `keyword_research` | Keyword ideas: Google searches/mo, AI asks/mo, difficulty | read | 1 monthly keyword search, confirm |
| `add_topic` | Adds a topic to the plan (dedupes) | write | free, 20 a day |
| `add_tracked_question` | Tracks a new question weekly | write | free, tracked-question limit |
| `write_article` | Queues an AI-written draft (about 2 min) | write | money, 1 monthly article, confirm |
| `update_article` | Replaces title, meta and/or body | write | free, confirm if live |
| `publish_article` | Publishes a ready or approved draft now | write | free, goes live, confirm |
| `decline_article` | Stops a draft or takes a live article down | write | free, confirm |
| `recheck_question` | Re-asks every AI one question now; read with `get_question` after about a minute | write | money, monthly limit, confirm |
| `run_ai_readiness_check` | Runs a new readiness check (up to 45 s) | write | free, 3 a day |
