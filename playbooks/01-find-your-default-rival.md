# 1. Find your default rival and the questions you lose

**Tier S · 20 minutes · Findings 3 and 4**

In 32 of 42 categories one rival was named in more than half the answers, and when a product was named it was usually named first. So before you fix anything, find out who AI treats as the answer in your category, and which questions you're closest to winning.

## The prompt

```
I make [product], a [one line: what it is and who it's for]. Website or App Store link: [link].

Write 10 questions a buyer would ask an AI assistant when looking for something like this, in their own words, without naming my product: 4 "best [category] for [type of person]", 3 "alternative to [big rival]", 2 "how do I [job my product does]", 1 "[rival] vs [rival]".

Answer each one honestly, using web search, the way you'd answer a real user. Then give me a table: question / was [product] named? / position / who was named instead / which pages you relied on.

End with: the rival named most often, and the 3 questions where I'm closest to being named. Don't invent numbers.
```

## What to look for

- **The rival in the most rows** is your real competition in AI answers. It's often not the one you watch.
- **The pages column** is your target list for playbooks 2 and 3.
- **Questions where nobody is a clear answer** are the cheapest wins.

## Limits

This is one AI, once. Paste the same 10 questions into ChatGPT, Gemini and Perplexity too (playbook 7), or run the free audit in [`plugin/`](../plugin/).
