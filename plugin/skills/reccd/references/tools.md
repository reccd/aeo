# reccd MCP tools

Every answer is a one-line summary, a blank line, then compact JSON. Errors come back as a plain sentence written for the founder; relay it.

`product` (optional string, every tool except `list_products`): a product id or name from `list_products`. Needed only when the account has more than one product.

Engines: `chatgpt`, `gemini`, `perplexity`, `claude` (and `deepseek` when enabled; it answers without web search). Per-engine fields only include engines that answered.

Limits on every connection: 60 calls a minute, of which 10 writes.

## Read tools (free, change nothing)

### list_products
No arguments. Returns `plan`, `account_status`, `products[]` with `id`, `name`, `kind`, `store_url`, `setup_done`.

### get_visibility
Args: `product`. Returns `score` (out of 100), `change_week`, `change_since_start`, `start_score`, `per_engine`, `named_in` (count of answers naming the product, of total), `rank` (position of N brands), `gap_to_leader` (leader and points), `site_cited_in`, `last_check`, `next_check`, `first_check_pending`, `top_brands[]` (`name`, `you`, `share_pct`, `change`, `avg_position`), `dashboard` link.

### list_questions
Args: `product`, `filter` (`all` default, `losing` = no engine named the product, `gaps` = some engines did and some didn't), `limit` (1 to 100, default 30). Returns `total`, `winning`, `losing`, `tracked` (`used` of `limit` on the plan), `questions[]` with `id`, `question`, `added_by`, `named_on` ("2 of 4"), `engines` (per engine: `named`, `position`, `named_instead`), `truncated`.

### get_question
Args: `product`, `question_id` (from `list_questions`) or `question` (exact text or a distinctive part). Returns `id`, `question`, `week`, `answers[]` per engine: `engine`, `engine_label`, `named_you`, `your_position`, `brands[]` (name, position, you), `answer` (excerpt up to about 1,200 characters), `citations[]` (url, title, up to 8). After `recheck_question`, this shows the new answers once they arrive.

### list_competitors
Args: `product`, `limit` (default 15, max 50). Returns `week`, `completed_answers`, `competitors[]` with `name`, `you`, `pinned`, `place`, `share_pct`, `change`, `answers`, `won_without_you`, `questions_won_without_you` (up to 5), `domain`.

### list_sources
Args: `product`, `limit` (per list, default 15). Returns `total_citations`, `your_site_pct`, `competitor_sites_pct`, `by_type[]`, `top_sites[]`, `top_pages[]`, `rival_only_pages[]`, `your_pages[]`. Pages carry `url`, `title`, `site`, `type`, `citations`, `names_you`, `rivals_named`.

### get_perception
Args: `product`. Returns `state`, `as_of`, `answers_used`, `attributes[]` (`attribute`, `share_pct`, `tone`, `words`, `quote`), `biggest_gap` (attribute, rival, rival_pct, your_pct), `rivals_compared`, `inaccuracies[]` (`about`, `severity`, `ai_says`, `our_data`, `fix`, `engines`, `answers`, `date`), `unverifiable[]`.

### get_ai_readiness
Args: `product`. Returns `checked`, `ok`, `origin`, `score`, `checked_at`, `fix_first[]` (title, fix), `groups[]` (AI access, can AI read it, discoverability, answer-ready; each check has `title`, `status`, `finding`, `fix`), `blocked_bots[]` (`bot`, `owner`, `purpose`, `access`), `llms_txt`, `sitemap_pages`, `runs_left_today`. With no report yet: `checked: false`.

### get_traffic
Args: `product`. Returns `google` (`state`, `window`, `clicks` and `impressions` with `value` and `change_pct`, `avg_position`, `ai_visits`, `ai_key_events`, `ai_revenue`, `ai_by_source[]`, `top_pages[]`, `top_queries[]`, `last_sync`) and `hosted_blog` (visits, AI visits, by source, top pages) when the reccd-hosted blog is live. When Google isn't connected: `google.state` and a `connect` link.

### list_topics
Args: `product`, `status` (`planned` default, `all`, `drafting`, `ready`, `published`, `declined`, `skipped`), `limit` (default 30). Returns `planned` count and `topics[]` in writing order: `id`, `title`, `format`, `target_keyword`, `google_volume`, `ai_volume`, `difficulty`, `status`.

### list_articles
Args: `product`, `status` (`all` default, `up_next`, `published`, `stopped`), `limit` (per list, default 25). Returns `usage` (`used`, `limit`, `resets_on`), `publishing` (`destination`, `review` mode, `site_live`), `up_next[]` (id, title, status, publish_at, publish_error), `published[]` (id, title, url, published_at, google_position), `stopped[]`.

### get_article
Args: `product`, `article_id`. Returns `id`, `title`, `meta_description`, `status` (drafting, ready, approved, published, declined, failed), `format`, `target_keyword`, `url`, `publish_at`, `published_at`, `updated_at`, `quality_notes`, `error`, `body_markdown` (cut at 60,000 characters, `body_truncated` says so), `edit` link.

### get_next_actions
Args: `product`. Returns up to 3 `actions[]` (`title`, `evidence`, `impact`, `problem`, `link`) and `next_check`.

### keyword_research
Args: `seed` (a phrase), `product`. Returns keyword ideas with Google searches a month, AI asks a month and difficulty. Uses one of the plan's monthly keyword searches, so confirm first. Check the live tool schema for exact field names.

## Write tools (need a write-enabled connection and an active plan)

### add_topic
Free. Args: `product`, `title` (8 to 110 chars), `target_keyword` (defaults to the title), `format` (`comparison`, `alternative`, `best_of`, `use_case`, `how_to`; guessed when left out), `write_next` (true = top of the plan, written next by autopilot). Returns `topic_id`, `title`, `target_keyword`, `format`, `status`, `created` (false when an existing topic with that title or keyword was returned). At most 20 new topics a day.

### add_tracked_question
Free, counts toward the plan's tracked-question limit. Args: `product`, `question` (8 to 200 chars, phrased as a person would ask an AI). Returns `question`, `added` (false when already tracked). First answers arrive with the next Monday check.

### write_article
Costs money. Args: `product`, either `topic_id` (from `list_topics`) or `title` (a new topic, added to the top of the plan), plus optional `target_keyword` and `format`. Uses one article of the monthly limit and AI spend from the monthly budget; refused when either is used up. Returns `article_id`, `topic_id`, `title`, `status: "drafting"`, `view` link. The draft takes about 2 minutes. Depending on the product's review setting it then publishes on its daily slot or waits for `publish_article`.

### update_article
Args: `product`, `article_id`, and at least one of `title` (max 110), `meta_description` (max 300), `body` (full Markdown, replaces the old body). A published article updates on the hosted blog within 5 minutes, or in place on Webflow, WordPress or Framer.

### publish_article
Args: `product`, `article_id`. Publishes a `ready` or `approved` draft now to the product's blog (reccd-hosted, Webflow, WordPress or Framer). Refused, with the reason, when there's nothing to publish or no destination.

### decline_article
Args: `product`, `article_id`. Stops a draft from publishing, or takes a live article on the reccd-hosted blog down within 5 minutes. Restorable in the dashboard (Articles, Stopped).

### recheck_question
Costs money, monthly limit. Args: `question_id` (from `list_questions`), `product`. Re-asks every AI engine one tracked question now. Read the new answers with `get_question` after about a minute. Check the live tool schema for exact field names.

### run_ai_readiness_check
Free. Args: `product`. Reads the product's website the way AI crawlers do (up to about 45 seconds) and stores a new report. Returns `host`, `score`, `checked_at`; read details with `get_ai_readiness`. At most 3 runs a day per product.
