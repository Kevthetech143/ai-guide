# review 01a5 (2026-12-05) — ag01a5-review (Opus 5.5)

VERDICT: SHIP — score 9/10

Required edits: none.

## How checked
- Diffed providers-01a5.json against providers.json: the only changes are the 8 fields listed in recheck-01a5.md, plus last_checked on all 20. Matches the notes exactly.
- Changed cards: opened each provider's own page (curl; VEED, Lumen5 monthly toggle, Wispr and Paperguide monthly toggle rendered in Chrome via playwright-cli -s=ag01a5r). Every new price is in visible page text, not a meta tag or JSON-LD.
- Browser closed. `close` left the daemon and Chrome running; killed only my own ag01a5r daemon (pid 16115) and its child Chrome (16327). `pgrep -f pw-aiguide-recheck` now prints nothing (exit 1).

## Changed cards — all confirmed
| id | field | verdict | source + quote |
|---|---|---|---|
| topaz-photo | price_from "$39/month ($199/year billed annually)" | OK | https://www.topazlabs.com/topaz-photo — "Personal $39/mo Cancel anytime"; "Personal $199/yr Billed annually." Wording matches the jetbrains-ai precedent ("$100/year billed yearly"). "Annual, billed monthly $25/mo With annual commitment" is a commitment plan, correctly not used as the monthly price. Topaz for Web $19/mo is a different product. |
| openhands | price_from "Free (paid Teams plan from $500/month for 10 users)" | OK | https://www.openhands.dev/pricing — "Open Source Free"; "Teams $500/month 10 users included (+$50/mo per seat)". Teams is the cheapest paid plan. |
| zencoder | price_from "$45/user/month ($40/user/month billed annually)" | OK | https://zencoder.ai/pricing — "Pro Free trial $45 $40 /user/month /user/month, billed annually". Pro is cheapest (Pro Plus $95, Pro Max $195). |
| veed | price_from "Free (paid plans from $25/month, or $12/month billed annually)" | OK | https://www.veed.io/pricing — Monthly: Creator "$25 per user/month"; Yearly: Creator "$12 per user/month, billed yearly". |
| veed | watch_out (Pro $55 -> $45) | OK | same page, Monthly: Pro "$45 per user/month", "1,500 Credits / month"; Creator "500 Credits / month". |
| lumen5 | price_from "Free (paid plans from $29/month, or $19/month billed annually)" | OK | https://lumen5.com/pricing/ — Monthly toggle: "Basic $29/mo"; Yearly: "Basic $19 /mo billed yearly". |
| scira | price_from "Free (paid plans from $15/month)" | OK | https://scira.ai/pricing — "Pro Most popular $15 per month". |

## Doubts settled
- VEED free plan: REAL. The full "See all features" table on https://www.veed.io/pricing has a Free column: "Free | Creator | Pro ... Billed Monthly | $0 | $25/mo, per user | $45/mo, per user". free_tier true is correct (worker had it right, though only on "Start for free"; now verified).
- Scira: dropping the school-email price is fine (house form; $9 needs a verified school email, so it is not the list price). The free 20 credits are still on the card in watch_out and on the page: "Free ... 20 credits / month On basic AI models". Watch_out "up to 14 credits" holds: highest non-Max-only model is "Gemini 4 Hydrogen 14 cr credits".
- Zencoder "including Free": the FAQ line "All plans — including Free — support BYOK" is the only mention; there is no Free plan card, only "7-day Pro trial (5,000 credits) Free trial ends after 7 days or 5,000 credits, whichever comes first." free_tier false and watch_out are correct; the FAQ line looks stale.
- Lumen5 $29/$19: confirmed in rendered text (above). Free plan facts confirmed: "Contains Lumen5 branded outro", "Max 2-minute long videos", "5 videos per month"; Basic "No Lumen5 branding".
- Topaz $199/year wording: acceptable (see table).

## Unchanged cards spot-checked (8)
- wispr-flow: Pro "$15 per person/month" (Monthly), "$12" (Annual); "free ... for 2,000 words per week" — OK.
- paperguide: Plus "$16 Per seat/month" (Monthly), "$8 Per seat/month, billed $96 annually"; Free "1,500 AI credits per month ... Limited Reference Manager Limited AI Searches"; Plus "12,500 AI credits" — OK.
- jammable: "Basic ... first month, then $8.99 a month" ($1.99 is a first-month promo, correctly not published); no free plan — OK.
- onyx: "Business ... $20 per user / month Annual Billing" — OK.
- opencode: "Go $10/month"; 5-hour, weekly and monthly limits; "Free for a limited time" on a free model — OK.
- buzz: v1.4.5 (2026-08-23), MIT; README "Buzz now requires Apple silicon. The last version to support Intel Macs is 1.4.5"; "App is not signed, you will get a warning" — OK.
- f5-tts: 1.2.0 (2026-11-26); README "code is released under MIT License. The pre-trained models are licensed under the CC-BY-NC license" — OK.
- dia2 / piper-tts / ultimate-vocal-remover / spleeter: README "up to 2 minutes of generation in English", CUDA 12.8+; piper v1.9.0 GPL-3.0 "Looking for Maintainers"; UVR v5.6, site "UVR6 comes to Windows on December 11, 2026" (not out yet); spleeter last release v2.3.0 2021-09-03 — all match the notes.

## Plain-English check
The one rewritten watch_out (VEED) is short, plain and 8th-grade. No watch_out carries a promo or first-month price.

## Ripples
Agree with "none". Only price/free sentences naming these providers in questions.json: paid-ai-image-generator meta ("no free plan: ... Topaz Photo") and ai-search-that-shows-its-sources intro ("Scira's at just 20 credits a month") — both still true.

## Optional notes for the lead (not required)
- buzz: the latest GitHub release IS 1.4.5, so "Buzz now needs an Apple silicon Mac" describes future versions; newer Mac builds may be on SourceForge (README: "Download the .dmg from the SourceForge"). Not verified; leave as is unless a later batch confirms.
- Point 1 deduction: VEED free_tier was left "unverified" in the worker's notes when the feature table was one click away.
