# Review 01a2 (2026-12-02), reviewer for ag01a2-worker (Opus 5)

## Verdict: FIX 8/10

Both changed prices are right and both are read off the provider's own page body, not a meta tag.
No promo, sale, Black Friday / Cyber Monday or first-month price survives anywhere in the 20 cards
(scripted scan of providers-01a2.json for promo/sale/discount/% off/first month/was $ returns nothing).
All 20 pages returned 200 and I re-opened every one of them myself. The GitHub health claims are all
accurate. Four fixes, none of them a wrong price: three watch_out sentences that are not on their cited
page (rytr, gpt4all) or that hide a real risk from a non-technical reader (diffusionbee, gpt4all), and
one price_from that breaks the house format (loudly).

## Changed values: both CONFIRMED

- dzine-ai | price_from "$8.99/month ($7/month billed annually)" | CONFIRMED on the page body at
  https://www.dzine.ai/pricing/ : "Beginner $ 8.99 $ 7 /mo $84 billed annually $ 4.49 / first month
  Then $8.99 /mo $ 8.99 /mo Billed monthly". The $7 is the LIST annual rate, not the sale: the toggle
  says "Save 22% with annual" and $84 / 12 = $7.00, which is exactly 22% off $107.88. The banner
  "Black Friday · 40% Off Annual Plans / Use Code:" needs a code and would land near $64/yr, so it is
  a separate promo. Correctly withheld, as is "$4.49 / first month". Watch_out still fully sourced:
  "Beginner: No rollover", "Free and Beginner users cannot purchase Top-up Credits", "New free users
  receive 100 Credits after sign-up", "The previous daily reset to 32 Credits is no longer available."
- boomy | price_from "$14.99/month" | CONFIRMED in real Chrome at https://boomy.com/pricing (the page
  is JS-only; curl returns a 1.5 KB shell, so this must be rendered): "CREATOR 33% off$14.99/mo
  $9.99 /mo". $14.99 is the list price, $9.99 is the 33% promo. Stripping the promo text was the right
  call and matches the kling/hailuo/invideo fix. No annual option exists on the page. Watch_out all on
  page: "FREE $0.00 /mo ... 25 song saves ... No downloads ... No commercial use" and "CREATOR ...
  25 WAV downloads per month".
- last_checked "2026-12-02" on all 20: justified. I independently re-opened all 20 pages today.

## Findings (lead applies these; I did not edit any data file)

1. rytr | watch_out | "so you pay about $90 up front" is NOT on the cited page. Rytr prints only
   "$7.50 /mo billed annually" with no annual total, so the $90 is the worker's arithmetic. The rule
   (and the ltx-studio precedent, where "$144" IS printed) means it has to go. The sentence also misses
   the one fact a buyer needs: Lite buys you nothing but unlimited characters.
   EXACT REPLACEMENT:
   "The $7.50/month Lite price needs yearly billing; month to month it is $9. Lite only lifts the
   writing limit - you still get 25 active relationships and 25 Engage actions a month, the same as
   Free."
   Source https://rytr.me/pricing (real Chrome, Yearly tab): "Lite Unlimited content creation $7.50
   /mo billed annually", "Lite ... $9 /mo ... Everything in Free Unlimited characters per month",
   FAQ "Lite includes everything in Free and removes the monthly character limit.", Free plan
   "25 active relationships / 25 Engage actions per month".

2. gpt4all | watch_out | two problems. "expect to pick and configure your own models" is not on
   https://www.nomic.ai/gpt4all - the page says "full customization" and "support for thousands of
   models", which is not the same claim. And the card hides the fact that matters most to a
   non-technical reader: the app has not shipped a release in 21 months and the maker has moved on to
   construction-industry AI.
   EXACT REPLACEMENT:
   "It is built for developers, teams, and AI power-users, not total beginners. The app has also gone
   quiet - the newest version, 3.10.0, came out in February 2025, so do not expect new features."
   ALSO CHANGE watch_out_source to "https://github.com/nomic-ai/gpt4all/releases"
   Sources: https://www.nomic.ai/gpt4all (the card's own `link`, so a reader still sees it):
   "Designed for developers, teams, and AI power-users, GPT4All runs open-source language models on
   Windows, macOS, and Linux". GitHub API on nomic-ai/gpt4all: latest release v3.10.0 published
   2025-02-25, last push 2025-05-27, not archived, MIT. macOS installer URL still returns 200, so the
   card stays honest about being downloadable.

3. diffusionbee | watch_out | needs a going-quiet note for the same reason. Newest release 2.5.3 is
   from August 2024, last commit October 2024, and the site footer still reads "© 2024 DiffusionBee".
   A beginner reading "the easiest way to run Stable Diffusion on a Mac" has no way to know it is
   28 months stale.
   EXACT REPLACEMENT:
   "Mac only, and Apple silicon is recommended - Intel Macs work but generate images much more slowly.
   The app has also gone quiet - the newest version, 2.5.3, came out in August 2024, so do not expect
   new features."
   ALSO CHANGE watch_out_source to
   "https://github.com/divamgupta/diffusionbee-stable-diffusion-ui/releases"
   Sources: https://diffusionbee.com/ (the card's own `link`): "DiffusionBee needs macOS 13.1 on
   higher. Machines with Apple silicon are recommended." and "Yes, DiffusionBee works with Intel based
   machines. Although it is very slow compared to M1 machines if you don't have a dedicated graphics
   chip." GitHub API on divamgupta/diffusionbee-stable-diffusion-ui: latest release 2.5.3 published
   2024-08-14, last push 2024-10-30, not archived, AGPL-3.0.

4. loudly | price_from | breaks the house format. The standing rule is monthly-first with the annual
   rate in brackets and nothing else, e.g. "$10/month ($8/month billed annually)". The card carries a
   plan name inside the brackets.
   EXACT REPLACEMENT: "$10/month ($8/month billed annually)"
   Source https://www.loudly.com/music/pricing (real Chrome; the page opens on the annual view, so
   both tabs had to be clicked): Monthly tab "Personal $10 / month Billed monthly"; Annual tab
   "ANNUAL (SAVE 20%) ... Personal $8 / month Billed annually ($96/year)".

## Rulings on the two flagged judgment calls

- gpt4all watch_out: REWRITE. See finding 2 for the exact text. The worker was right to flag it; the
  "pick and configure your own models" half is an inference, not page text.
- rytr good_for: KEEP as is. The page still sells writing in its own words - "Create: Writing in your
  voice", "Writing use cases: Emails, posts, and more", "40+ writing use cases" - so
  "Writing emails and short posts in your own voice on a tight budget" is still true and still the
  reason a budget buyer picks Lite. The Engage/relationship half of the product is a feature set that
  starts on the Free plan and is capped on Lite, which is exactly what finding 1 puts in watch_out.
  Rewriting good_for would also risk question-page ripples for no gain.

## Going-quiet question (brief item 6)

Both cards need the note, and only those two. Exact text in findings 2 and 3. The other four local /
open-weights cards are healthy and need nothing: anythingllm (MIT, v1.20.0 2026-11-17, pushed
2026-11-24), comfyui (GPL-3.0, v0.47.0 2026-12-02, pushed 2026-12-02), jan (v0.8.8 2026-10-28, pushed
2026-11-23), goose (the GitHub API 404s on block/goose because the repo moved - the worker's
aaif-goose/goose redirect finding is the right read, and goose-docs.ai returns 200).

## Reading level in changed sentences

No problem. The two changed price_from values are bare prices. My replacement sentences stay at short
declaratives with no jargon. Separate, optional, pre-existing nit for the lead: boomy and loudly
watch_out are semicolon fragments ("Free plan: 25 song saves, no downloads, no commercial use") rather
than plain sentences, which reads like a spec sheet to an 8th-grade reader. Not in scope for this
batch; worth a pass later.

## watch_out sentences checked against watch_out_source

Every sentence on all 20 cards was re-read against its cited page. The only sentences to cut or change
are findings 1, 2 and 3. Everything else is visible on its source, including:

- cartesia: "Pro: $65 per 1M credits" and "With overages off, new requests are blocked once your
  credits run out." plus "Pro $5 /mo ... 100K credits / month".
- krisp: "Free Trial ... $0 ... No credit card required ... Free for 7 days" and "Core $16 /mo/user
  $8 /mo/user". free_tier false is correct - a 7-day trial is not a free tier.
- jasper-ai: "Pro: $59/month billed yearly or $69/month billed monthly (cancel anytime)" and
  "Start Free 7-Day Trial" with no $0 plan anywhere. free_tier false is correct.
- fireflies-ai: the "20 AI credits" in the card is Pro's own number, not the Free plan's - Pro reads
  "$18 $10 per seat / month, billed annually ... Unlimited transcription Unlimited AI summaries
  8,000 mins of storage/seat 20 AI credits". Card is right.
- fathom-ai: "Premium $ 20 $ 16 $ 20 /month / per user" and "Team $ 19 $15 $19 /month / per user
  (2 user min)". The page's title tag says "Plans from $15/mo"; the card correctly ignores it.
- reclaim-ai: "Lite For calendar basics. Free Free forever", "Starter ... $12 per seat/month" and
  "$10 per seat/month" on the yearly view.
- ltx-studio: "Lite ... $15 $12 /month Billed yearly $144 8,000 credits/month" and "Free $0 Forever
  ... 800 credits (one time)". The "Save 50% for Cyber Monday" and "$15 / 1st month" views are both
  live and both correctly unpublished.
- lalal-ai: "fixed number of Fast Queue minutes per month: 90 for Lite and 250 for Pro.", "The VST
  plugin is available on the Pro plan only.", "Local Processing with Lyra" listed only under Pro.
  The 40% promo is scoped to "PRO AND MINUTE PACKS" with "First-year price. Renews at the standard
  rate." - Lite's $7.5/$90 is untouched list price.
- flow-music: "Starter ($8/mo billed monthly, or $6/mo billed yearly)" in the FAQ, plus "Daily top-up
  credits / 2 concurrent generations" on Free.
- exa: "Search from $4 per 1k requests" and "Starter Free $10 credits a month plus a $10 bonus, no
  payment method required". "This is a developer API, not a search box - you write code to call it" is
  a plain-English rendering of "For Builders / Get an API key / Access to all endpoints" rather than a
  quote; I am clearing it as fair, but flagging that it is the loosest paraphrase in the batch.
- comfyui: "STANDARD $16 $20 /month $192 billed yearly" and "5 free runs on Comfy Cloud".
- anythingllm: "Self-host with Docker for free" and "Basic ... $50 /monthly".
- jan: README line 159 "macOS: 13.6+ (8GB RAM for 3B models, 16GB for 7B, 32GB for 13B)" and line 93
  "Connect to GPT models via OpenAI, Claude models via Anthropic".
- goose: https://goose-docs.ai/docs/getting-started/providers - "Uses Claude Code via ACP ... active
  Claude Code subscription", "active ChatGPT Plus/Pro subscription or OpenAI API credits", "Ollama
  Local model runner ... you must first download and run a model". open_weights false is right.

## Missed changes: none beyond the four findings

No price moved, no free plan appeared or vanished, no plan was renamed, no link is dead, and no annual
bracket is missing or wrongly present. Checked specifically: boomy has no annual plan (correctly no
bracket); cartesia Pro has no annual rate (correctly no bracket); exa is API-priced and correctly left
plain; dzine gained the bracket it was missing, which was the worker's own catch.

spot-checked unchanged: ltx-studio, lalal-ai, loudly, krisp, jasper-ai, fireflies-ai, reclaim-ai,
cartesia, exa, rytr, fathom-ai, flow-music, comfyui, anythingllm, jan, goose, diffusionbee, gpt4all
(18 of the 18 unchanged cards - every page re-opened today; boomy and dzine-ai were the two changed
cards and were re-opened too, so 20/20)

## Nothing wrong with

cartesia, fathom-ai, fireflies-ai, jasper-ai, krisp, ltx-studio, reclaim-ai, anythingllm, comfyui,
exa, flow-music, goose, jan, lalal-ai, dzine-ai, boomy. Structure is clean: providers-01a2.json is
valid JSON, 20 unique ids all present in providers.json, same key set and key order as providers.json
per card, file ends "}\n]\n", and the only diffs against live are dzine-ai price_from, boomy price_from
and last_checked on all 20.

## Question-page ripples

Agreed with the worker: none. Boomy is the only one of the 20 named in questions.json (slug
ai-music-i-can-sell-or-release, intro and meta_description) and those sentences name no price. My four
findings touch rytr, gpt4all, diffusionbee and loudly watch_out / price_from only; none of those four
is named in questions.json, so nothing new ripples.

## Browser

Session ag01a2rev, profile ~/.config/pw-aiguide-recheck, no sign-in anywhere. Used for boomy (JS-only),
loudly (annual-first, needed the Monthly tab), rytr (needed the Yearly tab) and lalal-ai (needed the
Monthly tab). Everything else was curl. `pw -s=ag01a2rev close` reported "Browser 'ag01a2rev' closed"
and `pgrep -f pw-aiguide-recheck` then printed nothing (exit 1). I did not touch the four other
sessions that were open (fbw, gultra, ops, ss).
