# reccd free AEO audit

A free AEO (answer engine optimization) audit your coding agent runs on your own app or website: can AI read your site, does it recommend you, who it names instead, which pages it leans on, and the 3 fixes that matter most.

It runs on your own AI with its own web fetch and web search tools. No account, no API key, nothing sent to reccd.

## Install

In Claude Code:

```
/plugin install reccd --marketplace reccd/aeo
```

Older versions: `/plugin marketplace add reccd/aeo`, then `/plugin install reccd@reccd`.

Then ask: **"Run a free AEO audit on example.com"** (or your App Store link).

## What you get

Everything is saved in an `aeo/` folder, so you can rerun it next week and see what moved:

| File | What it is |
|---|---|
| `aeo/report.md` | The scorecard: 8 AI readiness checks, named in N of 6 buyer questions, who AI names instead, the pages it leans on, and the 3 fixes to do first |
| `aeo/paste-pack.md` | The same questions, ready to paste into ChatGPT, Gemini, Perplexity and Google AI Mode, with a table to log what each one says |
| `aeo/questions.md` | The buyer questions and the answers, question by question |
| `aeo/readiness.md` | What each readiness check found |
| `aeo/brand.json` | Your product, category and competitors, for the next run |

The audit is one AI checking once. The paste pack is how you see what the other AIs say: in reccd's study of 1,125 answers, the engines disagreed on 1 question in 3.

## Data and network use

- The skill only fetches the public site you name (homepage, robots.txt, sitemap, llms.txt, App Store page) and runs web searches, through your agent's own tools.
- It sends nothing to reccd. The plugin has no MCP server, no hooks and no scripts.
- The report ends with one short, labelled note about reccd, the company that made this skill. Every step works without it.

## Want it every week, on every engine?

That's what [reccd](https://getreccd.app/pricing?utm_source=github&utm_medium=open-source&utm_campaign=aeo) does: your buyers' questions on ChatGPT, Gemini, Perplexity, Claude and Google AI every week, who's named instead, which pages they read, and the fixes drafted for you to approve.

Support: hello@getreccd.app · Licence: MIT
