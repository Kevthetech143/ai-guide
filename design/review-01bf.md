# Review of batch 64 (01bf), 2026-12-28

Reviewer: ag01bf-review (Opus 5.5, fresh, did not do the work).

Verdict: SHIP (with 1 small addition)
Score: 9/10

## What I checked (12 of 20, rendered page body, curl text and real Chrome session ag01bf-review)

- krisp https://krisp.ai/pricing/: only the yearly view renders ("$8 per user / month, billed yearly", "$0 for 7 days", "No credit card required"). Clicking the Monthly button in real Chrome does nothing (the worker is right, the toggle is broken; $16 sits only in a data-monthly HTML attribute, which does not count). But Krisp's own blog prints it in the page body, updated 2026-12-24: https://krisp.ai/blog/best-ai-meeting-assistant/ "A 7-day free trial unlocks every premium feature without a credit card. Core costs $8 per user per month when billed annually, or $16 when billed monthly." Same on https://krisp.ai/blog/meeting-productivity-tools/ (modified 2026-12-16) "Core starts at $8/user/mo billed annually, or $16/user/mo billed monthly". So the card is verifiable and right as it stands.
- jasper-ai: Monthly view "Pro $ 69 month/ seat", Yearly "$ 59 month/ seat", FAQ "Pro: $59/month billed yearly or $69/month billed monthly". Pro is the cheapest paid plan. OK.
- rytr: Monthly view "Personal ... $19 /mo", clicked Yearly: "$15 /mo billed annually"; Free "25 active relationships 25 Engage actions per month". Personal is the cheapest paid plan. OK.
- fireflies-ai: "$18 per seat / month, billed monthly $10 per seat / month, billed annually", "Unlimited transcription ... 8,000 mins of storage/seat 20 AI credits". OK.
- fathom-ai: "Premium $ 20 $ 16 $ 20 /month / per user", "Team $ 19 $15 $19 /month / per user (2 user min)". OK.
- exa: "Starter Free $10 credits a month plus a $10 bonus, no payment method required", "Developer Pay as you go ... Search from $4 per 1k requests". OK.
- lalal-ai: switched to monthly in Chrome: "Lite $9.99 /mo billed monthly"; regular annual in the compare table "Lite $7.5 /mo $90 billed annually"; FAQ "Pro is the better choice if you need more Fast Queue minutes, access to the VST plugin, local processing in the desktop app"; "90 minutes/mo 250 minutes/mo". The 30% "Jingle All the Stems" holiday price ($5.25/mo) is a promo and correctly not published. OK.
- comfyui https://comfy.org/pricing: "STANDARD ... $16 $20 /month $192 billed yearly", "5 free runs on Comfy Cloud". OK.
- tabby (gh api): archived=true, latest v0.32.0 2026-01-25; README "Supports consumer-grade GPUs". Card already says archived Dec 9, 2026. OK.
- gpt4all (gh api): v3.10.0 2025-02-25, not archived, last push 2025-05-27. Going-quiet note stands. OK.
- diffusionbee (gh api): 2.5.3 2024-08-14, not archived, last push 2024-10-30. Going-quiet note stands. OK.
- jan (gh api): v0.8.8 2026-10-28, pushed 2026-12-28, active. OK.

Patch file: 19 ids, valid JSON in the required format (json.dumps indent=2 + newline), every field equal to providers.json except last_checked -> 2026-12-28. No ripples needed, since no facts changed.

## Fixes

1. krisp | last_checked | "2026-12-14" -> "2026-12-28", and add the krisp card to data/providers-01bf.json (all other fields unchanged: price_from stays "$16/month ($8/month billed annually)", watch_out and watch_out_source stay). Sources: https://krisp.ai/pricing/ "$8 per user / month, billed yearly" + "$0 for 7 days"; https://krisp.ai/blog/best-ai-meeting-assistant/ "Core costs $8 per user per month when billed annually, or $16 when billed monthly." Update recheck-01bf.md: checked 20/20, unreachable none.

No other fixes. No card's facts are now wrong.

## Notes (not blocking, for the lead)

- krisp watch_out says "$16 month to month", but that figure is not printed on the cited pricing page body (only in the broken toggle's hidden data). If you want the cited page to show every fact, the lead could switch watch_out_source to https://krisp.ai/blog/best-ai-meeting-assistant/ (it prints the trial, per-user, $8 and $16). Leaving the pricing page is also fine, since it is Krisp's own price page.
- diffusionbee and gpt4all: the first watch_out sentence is on the card's link page, not the watch_out_source page (diffusionbee.com: "Machines with Apple silicon are recommended ... it is very slow compared to M1 machines"; nomic.ai/gpt4all: "Designed for developers, teams, and AI power-users"), and the second sentence is on the GitHub releases page. This was the same before this batch; both facts are true on official pages. No change needed.
- Browser session ag01bf-review closed; `pgrep -f pw-aiguide-review` printed nothing.
