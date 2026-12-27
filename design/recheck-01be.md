# Recheck 01be (batch 63), 2026-12-27

Worker ag01be, Sonnet 5.5. Pages read in the rendered body (curl text, plus real Chrome for Botpress, Narakeet, Kapwing, Scite, Wisecut, Gumloop toggles). Patch: data/providers-01be.json (19 cards, last_checked 2026-12-27).

## Changes
- lindy | price_from | "$29.99/user/month" -> "$49.99/user/month" | https://www.lindy.ai/pricing | "Every active user in your workspace is billed, from $49.99 a month for 5,000 credits each."
- lindy | watch_out | "...then paid use starts at $29.99 per user per month. Credits do not roll over..." -> "The $50 of free credits lasts only 7 days, then paid use starts at $49.99 per user per month for 5,000 credits. Credits do not roll over, and bigger jobs use more of them." | https://www.lindy.ai/pricing | "Free credits last 7 days"; "Monthly credits ... don't roll over"
- speechify | price_from | "$29/month ($11.58/month billed annually)" -> "$11.58/month billed annually ($139/year)" | https://speechify.com/pricing/ | "Speechify Premium costs about $11.58 a month, billed yearly at $139 ... You see the monthly price at checkout." The $29 month-to-month price is not printed anywhere on the page, so it is dropped (unverified).
- speechify | watch_out | "...need Premium at $29/month." -> "The free plan has only 10 standard voices; the 400+ natural-sounding voices need Premium at $139 a year, and the page shows the month-to-month price only at checkout." | https://speechify.com/pricing/ | "10 standard voices"; "400+ natural AI voices"
- synthesia | watch_out | "The Starter plan adds only about 12 minutes of video a month on top of the free 10..." -> "Free videos carry a Synthesia watermark, and downloading them and removing the logo needs the Starter plan. Starter's 1,250 credits a month are shared by every feature, so how far they go depends on what you make." | https://www.synthesia.io/pricing | "Videos carry a Synthesia watermark"; Starter: "Download your content / Remove Synthesia logo", "1,250 credits / month". The "12 minutes" figure is no longer on the page (plans are now credit based).
- wisecut | price_from | "$19/month ($15.75/month billed annually; Starter, editing only)" -> "$19/month ($189/year billed annually; Starter, editing only)" | https://wisecut.ai/pricing | Editing-only plans panel: "Starter US$ 19/month" and, on Yearly, "Starter US$ 189/year". $15.75 a month is not printed, so it is replaced by the printed yearly total.

## Verified, no change needed
Notes: Botpress Plus $189/mo monthly toggle, $150/mo annual (checked both). Kapwing Pro $24 monthly / $16 annual (both toggles). Scite Basic $20 monthly (toggle) / $12 yearly. Narakeet $6 for 30 min. Pictory Starter $29 monthly (the page also prints $25/month billed annually next to "Was $29"; not added, since the card never carried it). Synthesia Starter $19 list ($9 first month promo ignored; $14/mo "billed yearly" $168 printed). Wellsaid still "Custom price", no free plan, "Get a demo". Vapi $0.05/min hosting, $5 free credits, example $82-$129. Relevance AI free plan retired, Pro $19 annual / $29 monthly.

Typebot (open source, checked on GitHub): baptisteArno/typebot.io, not archived, latest release v3.21.2 published 2026-12-26, pushed 2026-12-27, license FSL-1.1-Apache-2.0 (source-available "Functional Source License", not a classic open-source license; converts to Apache 2.0 later). Not going quiet. No card change; the card has runs_on_your_computer true, which the GitHub repo supports.

unchanged: botpress, narakeet, kapwing, copy-ai, getimg-ai, augment-code, kagi, kits-ai, listnr, wellsaid-labs, pictory, scite, vapi, typebot, relevance-ai (last_checked bumped to 2026-12-27)
unreachable: gumloop (page loads, but could not verify; see below)
checked: 19/20

## Gumloop (needs the lead's decision)
https://www.gumloop.com/pricing now renders only an "Enterprise / Custom Pricing / Book a demo" column ("Included Credits: Custom", "Orchestration Fee: Custom"). No Free or Pro $37 plan is shown, so the card's price_from "$37/month" and its watch_out ($37 Pro, 20,000 credits, 8% fee, $0.005 a credit) cannot be verified on the page. Docs page https://docs.gumloop.com/core-concepts/credits says "1 credit = $0.005" and "Orchestration Fee ... 8% of the three above", and that "Grandfathered plans can use legacy billing", but names no plan prices. Card left untouched, old last_checked (2026-12-13) kept. Suggest the lead decide whether to show "see site" or keep the old figure.

## Question-page ripples
- ai-that-reads-text-out-loud | intro | "Speechify reads articles, documents, and books aloud, but its free plan has only 10 standard voices and the natural-voice plan costs $29 a month." | $29 a month is no longer verified; the page shows $139 a year (about $11.58 a month) | "...and the natural-voice plan costs $139 a year."
- No other ripples: lindy (ai-that-does-tasks-for-me, ai-that-manages-my-calendar), synthesia (ai-talking-avatar-video-maker, ai-voices-in-many-languages) and wisecut (ai-that-adds-subtitles-to-videos, ai-for-editing-videos, ai-for-short-videos-tiktok-reels) are named but with no price or watch_out claim that changed; Wisecut's "free plan only exports at 480p" is still true. Filter ids for these still point at existing cards.
