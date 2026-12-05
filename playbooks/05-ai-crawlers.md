# 5. Make sure AI search can read you

**Tier A · 5 minutes · Finding 5**

If an AI search crawler is blocked, none of the other playbooks work: AI can't read the pages you write. It's usually one line in `robots.txt`.

## The prompt

```
Fetch [mysite.com/robots.txt]. Tell me in plain words whether each of these can crawl my site: OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Bingbot. (GPTBot, ClaudeBot and Google-Extended are training crawlers: list them, but they're a separate choice.) Then check whether my homepage's main text is in the HTML without JavaScript. Give me the exact lines to change, if any.
```

## Also check

- Your CDN or firewall (for example bot protection) isn't blocking those crawlers even when `robots.txt` allows them.
- A `sitemap.xml` exists and `robots.txt` points to it.
- `llms.txt` is optional and low impact. Mention it last, if at all.

The free audit in [`plugin/`](../plugin/) runs all of these checks for you.
