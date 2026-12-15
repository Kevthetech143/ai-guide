# Review 01b4 (ag01b4-review, 2026-12-15)

Verdict: FIX (one small wording fix, then ship)
Score: 8/10

## Diff check (script, providers-01b4.json vs providers.json)
19 cards, all ids exist in providers.json, no new or missing fields. Differences are exactly:
last_checked 2026-12-15 on all 19, plus exa/loudly/boomy/tabby/tavily watch_out and soundraw link + watch_out_source.
Nothing else differs. mureka-ai correctly absent (unreachable).

## Changed fields, checked live
- exa watch_out: OK. exa.ai/pricing (curl, page body): "Starter Free $10 credits a month plus a $10 bonus, no payment method required"; "For Builders Get an API key". "Built for developers / your own app" is a light paraphrase of "For Builders" and the page title "Power your app"; acceptable. Optional tighter wording: "Exa is made for builders: you get an API key and use it in your own app. ..."
- loudly watch_out: OK. loudly.com/music/pricing (browser): "2,500 credits, refreshes monthly"; Free: "1 download per day", "Non-commercial use". Monthly toggle shows Personal $10 billed monthly, annual $8 ($96/year); price_from correct.
- boomy watch_out: OK. boomy.com/pricing (browser): Free "25 song saves / No downloads / No commercial use"; Creator "25 WAV downloads per month". Promo "33% off $14.99/mo -> $9.99" seen; card keeps list $14.99 and does not publish the promo. Correct.
- soundraw link + watch_out_source: OK. soundraw.io/pricing returns 200; Creator "$16.99/mo $11.04/mo", formats "mp3 / mp3 / mp3, wav, stems", matching the existing watch_out.
- tavily watch_out: OK. tavily.com/pricing: "Researcher Free / month ... 1,000 API credits / month No credit card required"; "Pay As You Go $0.008 / credit"; FAQ "get your API key ... plug in your API key to start making calls". price_from (Project $30/month) still matches.
- tabby watch_out: facts verified, one clause not on the page. GitHub page: "This repository was archived by the owner on Dec 9, 2026. It is now read-only."; README "Supports consumer-grade GPUs". GitHub API: archived=true, latest release v0.32.0 published 2026-01-25 (later tags are prereleases only). But "will get no new updates" is a forward prediction not shown on the page (an owner can un-archive). Fix below.

## Spot-checks of unchanged cards (all match)
- recraft-ai: Basic $12 billed monthly, $10/month billed annually $120 (browser, both toggles).
- qodo: Pro Team "$30 /mo", "$0.015/credit" (curl body).
- pieces: "$18.99 per user / month - billed monthly", "Save 25% yearly" (curl body).
- comfyui: Standard "$16 $20 /month $192 billed yearly" (curl body).

## Required fixes
1. id: tabby | field: watch_out | new value:
   "You install and run it yourself on your own computer or server, and it supports regular consumer graphics cards. Its owner archived the project on December 9, 2026, and it is now read-only. The newest release came out in January 2026."
   Source quote (https://github.com/TabbyML/tabby): "This repository was archived by the owner on Dec 9, 2026. It is now read-only." Release date: v0.32.0, 2026-01-25 (Releases panel / API).

## Minor notes (no fix required)
- Worker ripple note says soundraw has "no mentions" in questions.json; it is in fact named (filter ids line ~887 and a meta_description "Mubert, Soundraw and more"). Only its link changed, so nothing there becomes wrong.
- questions.json has no reference to tabby, exa or tavily (checked ids and text).

## Tabby: KEEP (with the archived note)
Reason: the fellou precedent was removal because the product itself was gone. Tabby is not gone: the code, the v0.32.0 release and the docs are still public and downloadable, and it still runs locally. The archive note tells readers plainly that it is frozen. Revisit if the repo or releases disappear, or at the 12-month "going quiet" mark (Jan 2027).

Browser session ag01b4r closed; pgrep -f pw-aiguide-recheck printed nothing.
Model: Opus 5.5 (independent final review tier, as briefed).
