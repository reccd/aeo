# reccd for Claude

reccd shows whether ChatGPT, Gemini, Perplexity and Claude recommend your app or website, who they name instead, and which pages they read to decide. Then it ranks the fixes and writes the ones you approve.

This plugin connects Claude to the reccd MCP server and adds three skills.

## Install

In Claude Code:

```
/plugin install reccd --marketplace reccd/aeo
```

Older versions: `/plugin marketplace add reccd/aeo`, then `/plugin install reccd@reccd`.

## What's inside

| Part | What it does |
|---|---|
| `.mcp.json` | Adds the reccd remote MCP server, `https://app.getreccd.app/mcp` (streamable HTTP). You sign in with OAuth 2.1 the first time a reccd tool runs; no API key goes in any file. |
| `skills/get-started` | First steps: the free AI visibility scan (8 buyer questions on 4 AIs), the AI readiness check, and the three fixes to make first. |
| `skills/reccd` | How to use the full reccd toolset on a paid plan: weekly visibility, lost questions, competitors, cited pages, keyword research, and writing and publishing articles you approve. |
| `skills/aeo-audit` | A free AEO audit that needs no reccd account. It uses only Claude's own web fetch and web search tools and sends nothing to reccd. |

## Try it

- "Does ChatGPT recommend my website? Scan example.com with reccd."
- "Can AI crawlers read my site? Run the AI readiness check."
- "Which questions am I losing in AI answers, and who wins them?"
- "What should I fix first to get recommended?"
- "Run a free AEO audit on my App Store app."

## Data and network use

- **reccd MCP tools** send the request you make (for example a website or App Store link, a question or an article edit) to `app.getreccd.app`, which runs on reccd's servers. reccd stores your products, scans, tracked questions and articles in your reccd account. See the privacy policy: https://getreccd.app/privacy
- **Scans** ask ChatGPT, Gemini, Perplexity and Claude your buyers' questions from reccd's servers, through the official OpenAI, Perplexity and Anthropic APIs (Gemini answers come from Gemini itself through DataForSEO). Your Claude conversation is not sent.
- **Nothing is written, published or sent without your approval.** Tools that cost money from your plan's allowance (writing an article, drafting a fix, re-checking a question) and the publish tool ask first.
- **The aeo-audit skill** only fetches the public site you name (homepage, robots.txt, llms.txt, App Store page) and runs web searches through Claude's own tools.
- The plugin runs no local scripts or hooks.

## Account and pricing

The free scan, readiness check and top fixes need only an email sign-in. Weekly tracking, fixes and publishing need a reccd plan: https://getreccd.app/pricing

Support: hello@getreccd.app · Docs: https://app.getreccd.app/developers · Terms: https://getreccd.app/terms
