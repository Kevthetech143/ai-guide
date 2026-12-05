# recheck 01a5 (2026-12-05)

Changed fields (all price_from strings; all prices read on the provider's own page, none from meta tags):
- topaz-photo | price_from | "$39/month (Personal, billed monthly), or $199/year" -> "$39/month ($199/year billed annually)" | https://www.topazlabs.com/topaz-photo | Personal: "$39/mo ... Cancel anytime" (Monthly toggle); "$199/yr ... Billed annually." (Annual toggle). Same wording, house form only.
- openhands | price_from | "Free (open source; you bring your own AI key). Teams plan $500/month for 10 users (extra seats $50/month each); Enterprise is custom-priced" -> "Free (paid Teams plan from $500/month for 10 users)" | https://www.openhands.dev/pricing | "Teams $500/month, 10 users included (+$50/mo per seat)"; "Open Source ... Free".
- zencoder | price_from | "$45/user/month (Pro plan, billed monthly; 7-day Pro trial, no free plan)" -> "$45/user/month ($40/user/month billed annually)" | https://zencoder.ai/pricing | Pro "$45 /user/month" (Monthly) and "$40 /user/month, billed annually" (Yearly).
- veed | price_from | "Free to start; Creator $25/month (billed monthly)" -> "Free (paid plans from $25/month, or $12/month billed annually)" | https://www.veed.io/pricing | Monthly toggle: Creator "$25 per user/month"; Yearly toggle: Creator "$12 per user/month, billed yearly".
- veed | watch_out | "...Pro costs $55/month for 1,500 credits..." -> "The Creator plan includes 500 credits a month for the AI tools. Pro costs $45/month for 1,500 credits. Paying yearly is cheaper." | https://www.veed.io/pricing | Monthly toggle: Pro "$45 per user/month", "1,500 Credits / month"; Creator "500 Credits / month". Pro was $55, now $45.
- lumen5 | price_from | "Free (Basic plan $29/month, billed monthly)" -> "Free (paid plans from $29/month, or $19/month billed annually)" | https://lumen5.com/pricing/ | Monthly toggle: Basic "$29 USD per month"; Yearly toggle: Basic "$19 ... per month, billed yearly".
- scira | price_from | "Free (20 credits a month); Pro $15/month ($9/month with a school email)" -> "Free (paid plans from $15/month)" | https://scira.ai/pricing | "Pro $15 per month"; "Free ... 20 credits a month". School-email price dropped per lead's house-form rule (it is still on the page: "$9 a month with a student email").

unchanged (verified, last_checked set to 2026-12-05, no field changes): onyx, opencode, paperguide, ultimate-vocal-remover, spleeter, diffrhythm-2, stemroller, jammable, wispr-flow, kokoro-tts, piper-tts, f5-tts, dia2, buzz
unreachable: none
checked: 20/20

All 20 link and watch_out_source URLs returned 200. No watch_out contained a promo/sale/first-month price. Existing watch_out sentences were re-read against their source: all still hold except the VEED Pro price above.

## Notes for the lead (no data change made)
- Promos seen, list price kept, not published: Jammable "first month $1.99, then $8.99" (Basic), "$9.99 then $24.99" (Pro), "$24.99 then $49.99" (Studio). VEED "Up to 51% Off" is the yearly discount only. No sale prices found on Topaz, Lumen5, Wispr.
- Onyx: banner "Onyx is joining Zoom" (blog https://onyx.app/blog/onyx-joins-zoom, Oct 21 2026): "Onyx remains a standalone, open-source, app-agnostic product ... nothing about how you use Onyx is changing". company field still "DanswerAI, Inc." (LICENSE says "Copyright (c) 2023-present DanswerAI, Inc."); left alone. Onyx pricing page now shows only Business $20 per user/month ("Annual Billing") and Enterprise; free self-host (MIT Community Edition) confirmed in README "Licensing".
- OpenHands: pricing page shows Teams as "Self-hosted", 30-day trial, and "capped at 5,000 sessions per month" (not added to watch_out; no old fact changed). Hosted Cloud still exists (https://docs.openhands.dev/openhands/usage/cloud/openhands-cloud) so good_for "used on the OpenHands website" still holds.
- OpenCode: repo moved sst/opencode -> anomalyco/opencode (MIT, v2.4.5, 2026-12-04). Go $10/month confirmed; also Go Plus $40/month and Go Teams $20/member/month (2-member min). Page: "Free for a limited time" on some free models.
- Zencoder: pricing FAQ says "All plans — including Free — support BYOK" but the plan cards show no Free plan, only a 7-day Pro trial; free_tier left false. Product now branded "Zenflow" on the page.
- Jammable: pricing page shows "Sign up free" (account only); the three plans are all paid, free_tier left false.
- VEED: page says "Start for free" but shows no Free plan card; free_tier left true (unverified beyond that phrase).
- Topaz: a separate "Topaz for Web - Image" plan is $19/mo (web product, not Topaz Photo); price_from kept to Topaz Photo's own plan. Also "Annual, billed monthly" option $25/mo.
- Scira: Pro $15, Max $60; non-Max models cost up to 14 credits (Gemini 4 Hydrogen), so the watch_out "up to 14 credits" still holds.

## GitHub / open-source check (no downloads)
| id | repo | license | newest release | last commit | note |
|---|---|---|---|---|---|
| onyx | onyx-dot-app/onyx | MIT (ee/ folders under Onyx Enterprise License) | v5.2.0, 2026-12-03 | 2026-12-05 | active |
| openhands | OpenHands/OpenHands | MIT | v1.49.0, 2026-12-05 | 2026-12-05 | active |
| opencode | anomalyco/opencode | MIT | v2.4.5, 2026-12-04 | 2026-12-05 | active |
| ultimate-vocal-remover | Anjok07/ultimatevocalremovergui | MIT | v5.6, 2023-09-26 (assets incl. 2024-11 beta installers) | 2026-10-06 | UVR6 NOT out yet: site says "UVR6 comes to Windows on December 11, 2026. Mac follows shortly after, then Linux. Until then, download UVR5." GPU line (GTX 1060 6GB min, 8GB recommended) confirmed in README |
| spleeter | deezer/spleeter | MIT | v2.3.0, 2021-09-03 | 2026-10-28 (README-only) | GOING QUIET (no release in 5+ years; recent commits are doc edits only). Still on GitHub |
| diffrhythm-2 | ASLP-lab/DiffRhythm2 | Apache-2.0 | none (weights on Hugging Face, 200) | 2025-11-09 | GOING QUIET (13 months). HF model + Space (RUNNING) still up; README license badge points at xiaomi-research/diffrhythm2 (same Apache-2.0, pushed 2025-11-06) |
| stemroller | stemrollerapp/stemroller | GitHub shows none detected | 3.1.1, 2026-06-30 | 2026-06-30 | not quiet (5 months). Download buttons on stemroller.com point to Hugging Face stemroller-3.1.1-mac.zip (1.0 GB) and -win-cuda.exe (2.5 GB), both HTTP 200 (HEAD only) |
| kokoro-tts | hexgrad/kokoro, HF hexgrad/Kokoro-82M | Apache-2.0 | none | repo 2025-08-06; HF model 2025-04-10 | GOING QUIET (16 months); HF page 200, 13.7M downloads |
| piper-tts | OHF-Voice/piper1-gpl | GPL-3.0 | v1.9.0, 2026-12-03 | 2026-12-03 | active; README "Looking for Maintainers" confirmed |
| f5-tts | SWivid/F5-TTS | MIT code; README: models CC-BY-NC | 1.2.0, 2026-11-26 | 2026-11-26 | active |
| dia2 | nari-labs/dia2 | Apache-2.0 | none (HF nari-labs/Dia2-2B, modified 2025-12-01) | 2025-11-29 | GOING QUIET (just over 12 months). README: "up to 2 minutes ... in English", CUDA 12.8+ |
| buzz | chidiwilliams/buzz | MIT | v1.4.5, 2026-08-23 | 2026-12-05 | active; README: "Buzz now requires Apple silicon. The last version to support Intel Macs is 1.4.5"; "App is not signed, you will get a warning" |

## Question-page ripples
None. Searched intro, meta_description and title in data/questions.json for Topaz, OpenHands, Zencoder, VEED, Lumen5, Scira (pages: paid-ai-image-generator, ai-that-makes-a-small-photo-bigger, ai-that-turns-a-blog-post-into-a-video, ai-that-adds-subtitles-to-videos, ai-for-editing-videos, ai-search-that-shows-its-sources). None states a price, a Pro price or a free-plan fact that the new card data contradicts (Topaz "no free plan" still true; VEED/Lumen5/Scira free-plan wording not contradicted). OpenHands and Zencoder do not appear on any question page.
