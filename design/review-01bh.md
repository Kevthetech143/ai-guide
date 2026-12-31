# Review of batch 66 (01bh), 2026-12-31

Reviewer: ag01bh-review (Opus 5.5, fresh, did not do the work).

Verdict: FIX (one small watch_out addition on upscayl, from the worker's own going-quiet note). Score: 8.5/10.

Patch check: data/providers-01bh.json has exactly the 20 named cards, equals json.dumps(indent=2, ensure_ascii=False)+"\n", last_checked 2026-12-31 on all. Diff against providers.json (HEAD 5683f49): only cline (price_from, watch_out, watch_out_source), fliki (price_from), warp-dev (link, watch_out_source) and last_checked differ. All changed fields hold on the providers' own pages. Deduction: the upscayl going-quiet fact was left as a note when the 01bg precedent (automatic1111, orpheus-tts) put it on the card.

## Changed fields, re-verified

- cline | OK | https://cline.bot/ (curl 200; https://cline.bot/cline-pass now redirects to https://cline.bot/, so the old source no longer shows $9.99). Every watch_out sentence is on the page:
  - "Cline is joining Replit"
  - "As of Dec 16, 2026, new account sign ups are closed. For users of Cline provider and ClinePass, your subscription will not auto-renew next month. Your existing Cline Credits and ClinePass subscriptions are still available to use in the next 30 days, until Jan 15, 2027."
  - "Is the open source still available? Yes. Cline is Apache 2.0 licensed."
  - "Cline now checks a developer's hardware, recommends open models that will run well on it, and handles download and setup in one click, with no account or API key required." (backs "can use an AI model that runs on your own computer")
  Voice is plain and short-sentenced; fine for 8th grade. Note for the lead: after Jan 15, 2027 the "existing plans only work until" clause goes stale and should be trimmed on the next check.
- fliki | OK | Geo-pricing confirmed. This Mac's internet address is in the Dominican Republic (ipinfo.io/country prints "DO"), which is why the worker saw pesos. Real Chrome (session ag01bh-review) shows "Standard DOP 1,699 per month" and "Yearly ⚡️40% off". The page FAQ says: "Prices are shown and charged in your local currency in most countries. The base prices are US$28 a month for Standard and US$88 a month for Premium, with a discount on yearly billing." A US view (WebFetch, US servers) shows Standard "$28" per user / month and the same "Yearly 40% off" toggle under the "Christmas Sale! 40% off annual Standard & Premium plans with code FLIKINY40" banner, and no regular USD per-month yearly figure in the page text. The old $21 matches neither (40% off would be $16.80, a sale price). The bracket cannot be verified on Fliki's own page right now, so dropping it is correct (01bc and 2026-09-14 lessons). Correction to the worker's note: the "$21" in the page source is not a JSON-LD price; it is a Next.js code-chunk reference. JSON-LD only carries 0, 28 and 88 USD. Lead can restore an annual bracket after the sale ends, if a US view prints it.
- warp-dev | OK | Real Chrome: https://www.warp.dev/pricing opens on the "Warp Factories" heading (Start $0 + usage, Scale $250/month per team). https://www.warp.dev/pricing?product=warp opens on "Warp Agent": Build Monthly button shows "$20 /month", Annual shows "$18"; table "Build $20/mo"; "$20 of agent usage included each month at API rates"; "Add-on agent usage, auto-reload, and team-wide spend cap". price_from and watch_out unchanged and still right. New link is correct.

## Decisions on the notes

- upscayl | FIX (watch_out). gh api repos/upscayl/upscayl: AGPL-3.0, not archived. releases/latest v2.15.0 created 2024-12-25 and published 2024-12-25 (not a re-published entry). Main branch last commit 2026-03-27 "Fix link display for macOS installation instructions" (a docs fix); the last code changes on main are 2025-09-24 (language additions). pushed_at 2026-12-28 is side branches only. So the app has had no new release for two years. Vulkan wording still in README: "You'll need a Vulkan compatible GPU (Graphics Card) to upscale images. Many iGPUs (integrated graphics) do not work". Add the sentence (exact value below).
- onyx | company field stays "DanswerAI, Inc.". The only official naming source found is the repo LICENSE: "Copyright (c) 2023-present DanswerAI, Inc." The site footer says only "© 2026 Onyx"; the privacy policy (https://onyx.app/legal/privacy-policy, 200) names no company. The Zoom letter (https://onyx.app/blog/onyx-joins-zoom, Oct 21, 2026) says "Onyx remains a standalone, open-source, app-agnostic product." No official source names a new owner entity. No change.
- ace-step | note only, agree. A card for the newer project is a lead call, not a recheck fix.
- v0 | no change, agree. https://v0.app/pricing HTML: "$30" then "<del>$90</del>/user/month", with no promo text anywhere on the page. The v0 docs (https://v0.app/docs/pricing) list "Plus : $30/user/month" as the plan price. The struck $90 has been there since batch 019g, when the lead chose to keep "$30/user/month (Plus)". Still right.

## Spot-checks of unchanged cards (curl 200, page body text)

- kiro | OK | https://kiro.dev/pricing/: "KIRO FREE $0 per month 50 credits Claude Sonnet 4.5 and Claude Haiku 4.5, plus open-weight models"; "KIRO PRO $20 per user / month 1,000 credits ... Add-on credits ($0.04/credit)".
- jetbrains-ai | OK (worker's quotes) | https://www.jetbrains.com/store/ai/ returns 200 but the prices load by script, so curl shows none. I did not re-open it in the browser. The worker's toggled readings ($10.00 per month, $100.00 per year, "3 monthly AI credits", "Only available for commercial IDE versions") match the card. Only last_checked moves, so the risk is low.
- retell-ai | OK | https://www.retellai.com/pricing: "Pay as you go $0.07-$0.44 min for AI Voice Agents"; "$0.055/min"; "20 Free Concurrent Calls". The $0.015/min voice figure is consistent with the worker's quote ("Retell Platform Voices $0.015/min"). My text grep hit a different $0.015 first, so this one is the worker's reading, not mine.
- topaz-photo | OK | https://www.topazlabs.com/topaz-photo: "Topaz Photo $39/mo Cancel anytime"; "Annual, Billed Monthly ... Personal $25/mo With annual commitment."; "$199/yr Billed annually."; "Personal and commercial use for orgs under $1M USD annual revenue." Subscription only.

## Exact fixes

1. id upscayl, field watch_out, new full value:
   "The free desktop app needs a graphics card that supports Vulkan; many built-in (integrated) laptop graphics chips do not work. The desktop app has not had a new release since December 2024."
   Source: https://github.com/upscayl/upscayl (watch_out_source unchanged). Quote: Releases box "v2.15.0 Latest" dated Dec 25, 2024. gh api repos/upscayl/upscayl/releases/latest gives created_at 2024-12-25T13:07:09Z, published_at 2024-12-25T13:44:34Z. Main last commit 2026-03-27 is a docs link fix.

All other fields and the other 19 cards: ship as the worker wrote them.

## Question-page ripples

I searched data/questions.json (title, intro, meta_description, seo_title, how_picked, and every filter.ids list) for upscayl, cline, fliki and warp-dev.
- upscayl: ai-that-makes-a-small-photo-bigger (filter.ids; intro "Upscayl is a free desktop app for upscaling, but many laptop graphics chips do not work with it."; meta_description names Upscayl). Nothing there says the app is active or newly updated, so the new sentence makes none of it wrong. No ripple.
- cline: no hits in any text or filter.ids. No ripple.
- fliki: ai-that-turns-a-blog-post-into-a-video and ai-voiceover-for-my-videos (intro and filter.ids). Neither states a price. No ripple.
- warp-dev: no hits. No ripple.

Ripples: none.

## Browser

Session ag01bh-review (new profile ~/.config/pw-aiguide-review) closed. `pgrep -f pw-aiguide-review` printed nothing.
