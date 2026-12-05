# How to judge each check

## Websites

### 1. Search crawlers allowed (robots.txt)
Fetch `https://<domain>/robots.txt`. A crawler obeys the groups that name its token (case-insensitive); if none name it, it obeys the `User-agent: *` group; if there is none, everything is allowed. An empty `Disallow:` allows everything.

- **Search crawlers** (decide whether the site can be found and cited): OAI-SearchBot (ChatGPT search), Claude-SearchBot (Claude search), PerplexityBot (Perplexity), Bingbot (Bing and Copilot).
- **User agents** (fetch a page when someone asks about it): ChatGPT-User, Claude-User, Perplexity-User.
- **Training crawlers** (model training only): GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot. Blocking these is a legitimate choice and does not stop the site being cited. Report, don't fail.

Pass: every search crawler and user agent can reach `/`. Partial: the homepage is open but key sections (`/blog`, `/pricing`, `/docs`) are blocked. Fail: any search crawler is blocked from `/`, or robots.txt returns a 5xx error (crawlers then treat the whole site as blocked).

Fix: allow the search crawlers and user agents explicitly, for example:
```
User-agent: OAI-SearchBot
User-agent: ChatGPT-User
User-agent: Claude-SearchBot
User-agent: Claude-User
User-agent: PerplexityBot
User-agent: Perplexity-User
Allow: /
```

### 2. Readable without JavaScript
Look at what your fetch returned. Pass: the headline, the product description and the main sections are in the HTML. Fail: a near-empty page, a "please enable JavaScript" message, or only a framework root `<div>`. AI crawlers mostly don't run JavaScript.

Fix: server-render or pre-render the marketing pages.

### 3. Says what it is early
Read the first 100 words of visible text. Pass: a buyer would know what the product does and who it's for. Fail: slogans only ("Work, reimagined").

Fix: one plain sentence under the headline: "<Product> is a <category> for <audience> that <job>."

### 4. Structured data
Look for `<script type="application/ld+json">`. Pass: an Organization plus a SoftwareApplication, MobileApplication or Product with a name, description and URL. Partial: Organization only. Fail: none.

### 5. FAQ
Pass: a visible FAQ answering buyer questions (pricing, who it's for, how it compares), ideally with FAQPage JSON-LD. Fail: none.

### 6. Sitemap
Fetch `/sitemap.xml`, or find `Sitemap:` in robots.txt. Pass: it exists and lists the main pages.

### 7. Comparison or alternatives pages
Find them through the sitemap, the footer and the blog or guides index. Don't rely on `site:` searches: many search tools ignore them. Fetch each candidate and check that it has body text, not only a title (pages built by JavaScript or empty CMS templates often serve crawlers a title and nothing else).

Pass: at least one page with real text that compares this product with a named rival ("<product> vs <rival>", or "<rival> alternatives" that includes the product). Partial: only rival-vs-rival guides, or comparison pages with no body text. Fail: none. These pages answer the exact questions people ask AI, so they're often the biggest win.

### 8. llms.txt
Fetch `/llms.txt`. Report pass or fail, but keep it low on the fix list: it's a proposal, not a standard, and Google ignores it.

## App Store apps

Replace checks 2 to 7 with these, then keep 8 if the app has a website.

- **Subtitle says the job**: "Habit tracker for ADHD" beats "Do more".
- **Description, first 3 lines**: say what it does, for whom, and why it's different. AI reads these first.
- **Ratings**: note the count and average. A handful of ratings makes AI less likely to recommend it.
- **A website with real pages**: an app with only a listing gives AI little to read. Pass: a site with a homepage that describes the app, plus at least one guide, comparison or FAQ page.
- **Named on the pages AI reads**: search "best <category> app" and check whether the app appears on the top listicles and review sites.
- **Category and keywords**: the listing's category matches what buyers ask for.
