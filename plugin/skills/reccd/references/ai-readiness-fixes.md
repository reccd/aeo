# Applying AI readiness fixes in the user's repo

Use this when `get_ai_readiness` reports problems and the user's site code is open in the workspace. Fix only what the report flags, in the framework the site already uses, and leave the changes as a diff for the user to review and deploy. Don't invent product facts for schema, llms.txt or FAQs: take them from the site's own copy, or ask.

First find where each thing lives: a static `public/robots.txt` or a generated one (Next.js `app/robots.ts`, Astro, Nuxt, a CMS setting), the shared layout or head component, and the page templates.

## robots.txt (AI access group)

The check splits AI crawlers by purpose. What matters for being found and cited:

- **Search crawlers**, must be allowed: `OAI-SearchBot` (ChatGPT search), `Claude-SearchBot`, `PerplexityBot`, `Bingbot` (Bing and Copilot).
- **User agents** that fetch a page when someone asks about it, should be allowed: `ChatGPT-User`, `Claude-User`, `Perplexity-User`.
- **Training crawlers**, the owner's choice: `GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`. Blocking them opts out of model training and does not stop AI search from citing the site. Ask the user before changing these.

A typical fix removes a broad `Disallow: /` that catches these bots, or adds explicit groups:

```
User-agent: OAI-SearchBot
User-agent: ChatGPT-User
User-agent: Claude-SearchBot
User-agent: Claude-User
User-agent: PerplexityBot
User-agent: Perplexity-User
Allow: /

Sitemap: https://example.com/sitemap.xml
```

Keep any existing `Disallow` lines for private paths (admin, api, account) inside those groups. If the report shows a "Bot protection" failure (Cloudflare or another firewall challenging bots), that is a hosting setting, not code: tell the user where to allow verified AI crawlers.

## Content without JavaScript

If pages render their text only in the browser, AI crawlers see an empty page. Suggest server rendering or static generation for marketing pages, blog and docs (for example moving a client-only page to a server component or a prerendered route). This can be a bigger change: describe it and ask before refactoring.

## Sitemap and indexable pages

- A `/sitemap.xml` that lists every public page with full https URLs, linked from robots.txt.
- Remove stray `noindex` and wrong `canonical` tags on pages that should be found.
- Redirect `http://` to `https://` (host setting, usually).

## llms.txt (optional)

`/llms.txt` at the site root, plain Markdown:

```markdown
# Product name

> One paragraph: what the product is, who it's for, what it does differently. Use the site's own words.

## Key pages
- [Pricing](https://example.com/pricing): plans and what each includes
- [Features](https://example.com/features): what it does
- [Docs](https://example.com/docs): how to use it
```

## Structured data (JSON-LD)

- Homepage: `Organization` (name, url, logo, sameAs social links) and `WebSite`.
- The product: `SoftwareApplication` (name, applicationCategory, operatingSystem, offers with real prices) for apps and SaaS, or `Product` for goods.
- Blog posts and guides: `Article` or `BlogPosting` (headline, datePublished, dateModified, author).
- FAQ blocks: `FAQPage`, matching the visible questions and answers exactly.

Put it in the page head as `<script type="application/ld+json">`. Only use values that are true on the site; leave out ratings unless they're real and shown. Suggest validating with Google's Rich Results Test.

## Titles, meta descriptions, headings

- Every page: a unique `<title>` of 10 to 70 characters that says what the page is, and a meta description of 50 to 170 characters.
- Exactly one `<h1>` per page that states its topic.

## Answer-ready content

- Phrase key H2s as the questions buyers ask ("How much does X cost?", "Is X good for teams?") and answer directly under each.
- Open each guide with a 40 to 80 word answer to its title question before the detail.
- Add a short FAQ to the homepage or pricing page with real buyer questions, plus `FAQPage` schema. Draft answers from existing copy; mark anything you had to assume so the user can check it.

## After the fixes

Summarise the diff by report check (what changed, which file). Once the user has deployed, offer `run_ai_readiness_check` (free, 3 a day) to confirm the score moved.
