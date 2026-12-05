# 7. Re-check every week, on every engine

**Tier B · 30 minutes a week · Finding 8**

The engines disagreed on 1 question in 3 about whether to name a product, and answers move week to week. You only know if a fix worked if you check the same questions again, on every engine.

## By hand

1. Keep the 10 questions from playbook 1 in a file (`aeo/questions.md`).
2. Every Monday, paste them into ChatGPT, Claude, Gemini and Perplexity with web search on.
3. Log one row per answer in `aeo/rerun-log.csv`: date, engine, question, named (yes/no), position, named instead, top cited page.
4. Compare with last week. Did the page you shipped get cited? Did the question you targeted flip?

## The prompt for comparing weeks

```
Here are two weeks of my AI visibility log (CSV below). For each question, tell me what changed: was I named on more or fewer engines, did my position move, and did any page I published get cited. Then tell me the one question to work on next and why. Don't invent anything that isn't in the log.

[paste both weeks]
```

## Or let a tool do it

That's the tedious part, and it's what [reccd](https://getreccd.app?utm_source=github&utm_medium=open-source&utm_campaign=aeo) does: the same questions on ChatGPT, Gemini, Perplexity, Claude and Google AI every week, who's named instead, which pages they read, and a ranked list of fixes.
