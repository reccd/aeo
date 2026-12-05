# Method and limits

## Products

42 bootstrapped products: 19 iOS apps and 23 SaaS tools, run by solo founders or small teams. Most publish their revenue (mostly on TrustMRR); the 37 that do make over $1M a month between them, roughly $5k to $75k each. They were chosen for real revenue and a category buyers ask AI about, not for how visible they were. We didn't know any scores before running the study.

One product was dropped because the scan read the wrong page (its staff app instead of its main product), and five more because too few answers came back. That leaves 42.

## Questions

For each product, reccd read its website or App Store listing and wrote about 8 questions a buyer would ask an AI assistant, in their own words and **without naming the product**:

- "best [category] for [type of person]" questions,
- "alternative to [big rival]" questions,
- "how do I [job the product does]" questions,
- occasionally "[rival] vs [rival]".

335 questions in all. Question types were classified afterwards from the wording (see `question_types.csv`); 4 "vs" questions are too few to read anything into.

## Answers

Each question went to ChatGPT, Perplexity and Claude through their official APIs with web search on, and to Gemini through answers collected from Gemini itself. One run per question per engine, on 4 December 2026. Claude was unavailable for part of the run, so some questions have 3 engines instead of 4: 1,125 answers in total (ChatGPT 335, Gemini 333, Perplexity 304, Claude 153).

For every answer we recorded:

- every product or brand named, and its position in the answer;
- whether the studied product was named (matched on its name; every product named 0 times was double-checked by searching the raw answer text for its name);
- every page the engine cited (6,437 citations).

## Measures

- **Named %**: answers that named the product ÷ answers collected.
- **Named first**: answers where the product was the first brand named.
- **Top rival**: the brand, other than the product, named in the most answers for that product's questions.
- **Own page cited**: answers that cited the product's own site, a subdomain of it, or its App Store page.
- **Lists and comparisons**: citations whose URL contains "best", "top-N", "alternative", "vs" or "compar". A URL-based rule, so it misses some list pages and catches a few that aren't. Treat 49.5% as approximate.

## Limits

- **API answers aren't the consumer apps.** The ChatGPT or Perplexity app you use can answer a little differently: different defaults, memory, location. Google AI Overviews and AI Mode aren't in this study.
- **One run per question.** AI answers vary run to run and week to week. With 1,125 answers the overall patterns are stable; a single product's score is noisier.
- **A sample, not the market.** 42 bootstrapped apps and SaaS. Big brands would look different.
- **Correlation, not causation.** Finding 5 in particular: products AI already favours may get cited more, as well as the other way round.
- **Questions written by an AI.** They're realistic but not taken from real search logs.

## Privacy

Products that scored low aren't named anywhere, and the data has no product, founder or rival names: products are P01 to P42 in a scrambled order, with a broad group and a revenue band. The two winners discussed in the write-up are named because they did well. If you're one of the 42 and want your own results, email hello@getreccd.app.
