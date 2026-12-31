# Recheck batch 66 (01bh), 2026-12-31

Model: Sonnet 5.5 (bounded web research). All pages read in real Chrome (playwright-cli, new profile pw-aiguide-recheck, no sign-in) or curl, rendered body text only. Patch: data/providers-01bh.json (20 cards, last_checked 2026-12-31 on all).

## Changed fields

- cline | price_from | "Free app (you pay for the AI as you use it, or ClinePass $9.99/month)" -> "Free app (open source; Cline's own paid AI plans, including ClinePass, are ending)" | https://cline.bot/ "Cline is joining Replit!"; "As of Dec 16, 2026, new account sign ups are closed. For users of Cline provider and ClinePass, your subscription will not auto-renew next month. Your existing Cline Credits and ClinePass subscriptions are still available to use in the next 30 days, until Jan 15, 2027."
- cline | watch_out | old: "The app is free, but the AI it uses is not: you pay as you go for AI, connect your own paid account from an AI company, or subscribe to ClinePass ($9.99/month). Made for people who write code" -> "The Cline app itself is free and open source, and it can use an AI model that runs on your own computer. Cline's own paid AI service and ClinePass are ending: new sign-ups closed on December 16, 2026, and existing plans only work until January 15, 2027. Cline is joining Replit. Made for people who write code" | https://cline.bot/ "Is the open source still available? Yes. Cline is Apache 2.0 licensed. The source code and documentation remain available on GitHub."; "Cline now checks a developer's hardware, recommends open models that will run well on it, and handles download and setup in one click, with no account or API key required."
- cline | watch_out_source | https://cline.bot/cline-pass -> https://cline.bot/ (the /cline-pass URL now redirects to the home page, which carries the notice; it no longer shows the $9.99 plan)
- fliki | price_from | "$28/month (Standard; $21/month billed annually)" -> "$28/month (Standard)" | https://fliki.ai/pricing FAQ: "The base prices are US$28 a month for Standard and US$88 a month for Premium, with a discount on yearly billing." Reason: the rendered page shows local currency only (DOP 1,699 monthly) and the Yearly view now shows "40% off" (DOP 1,019.40 per month, DOP 12,232.80 billed annually) under a "Christmas Sale! 40% off annual Standard & Premium plans with code FLIKINY40" banner. No USD per-month yearly figure is printed in the page body, and $21 appears only in the page's JSON-LD tag, so the bracket cannot be verified and is dropped (01bc lesson). Lead may restore a yearly figure after the holiday sale ends.
- warp-dev | link | https://www.warp.dev/pricing -> https://www.warp.dev/pricing?product=warp | The default /pricing view is now "Warp Factories" (Start $0 + usage, Scale $250/month per team); the Free/Build/Max/Business plans the card describes are under the "Warp Agent" tab, which is this URL (200).
- warp-dev | watch_out_source | https://www.warp.dev/pricing -> https://www.warp.dev/pricing?product=warp | same reason; Build "$20 of agent usage included each month at API rates" and "Add-on agent usage, auto-reload, and team-wide spend cap" are in that view.
- All 20 | last_checked | -> 2026-12-31

## Verified, no field change (view used, quotes)

- ecrett-music https://ecrettmusic.com/ : Monthly view Individual "7.99 /month"; Annual view "4.99 /month billed annually", Business 14.99 annual; Free "Download preview music for free". Terms https://ecrettmusic.com/terms: "any music that is downloaded for free is prohibited from publishing and/or commercial use". /pricing is 404, pricing sits on the home page; link fine.
- fadr https://fadr.com/ : Fadr Basic Free, "MP3 Downloads"; Fadr Plus "$10/mo or $100/yr", adds individual drum stems, WAV downloads, Stems Plugin. A "New Year's Sale 65% Off · $35 for the first year" banner seen, not published (list $10/mo, $100/yr).
- kilo-code https://kilo.ai/pricing : Free "Usage is billed separately"; Teams "$15 /user/month"; Kilo Pass "$19/mo" (Monthly), "Up to 50% bonus credits". Header now reads "Kilo by Anaconda" (company field already Anaconda, Inc.). gh Kilo-Org/kilocode: MIT, not archived, release jetbrains/v7.2.1 published 2026-12-28, pushed 2026-12-31. Active.
- kiro https://kiro.dev/pricing/ : Free "$0 ... 50 credits"; Pro "$20 per user / month, 1,000 credits"; add-on "$0.04/credit"; Free tier models "Claude Sonnet 4.5 and Claude Haiku 4.5, plus open-weight models".
- jetbrains-ai https://www.jetbrains.com/store/ai/ : Monthly view AI Pro "$10.00 /per user, per month", 10 credits; Yearly view "$100.00 /per user, per year"; AI Free "3 monthly AI credits", "Only available for commercial IDE versions". Link https://www.jetbrains.com/ai-ides/ redirects (200) to https://www.jetbrains.com/air/ides/ ("Air in IDEs"); left as is.
- hedra https://www.hedra.com/play/pricing : Basic "$20 per month, billed monthly", 2,000 credits, "Slower generations"; Pro "$50 per month", "Faster generation". No free plan listed.
- ace-step https://github.com/ACE-Music/ACE-Step-1.5 : README "Requirements: Python 3.11-3.12, CUDA GPU recommended (also supports MPS / ROCm / Intel XPU / CPU)"; Windows and macOS portable packages. gh: MIT, not archived, latest release v0.1.8 published 2026-05-18, last main commit 2026-12-14. Active. Note: README top now promotes a newer "ACE Music v1 Flash" (github.com/ACE-Music/ACE-Music-V1-Flash); lead may want a card for it later (not added).
- stable-audio https://stableaudio.com/pricing : Free "$0/mo, 50 credits a month"; Solo "$12/mo, 660 credits per month"; "Unused credits don't roll over".
- v0 https://v0.app/pricing : Free "$0 /month ... 7 message/day limit"; Plus "$30 /user/month" (a struck-through "$90" sits next to the $30 in the page's Plus card, meaning not stated on the page); v0's own docs https://v0.app/docs/pricing list "Plus: $30/user/month", "Business: $100/user/month", "Premium: $20/month ... in the process of being sunsetted and is no longer available to new users". $30 kept.
- zed-editor https://zed.dev/pricing : Personal "$0 forever"; Pro "$10 per month ... $5 of tokens included"; FAQ "billed for additional token usage at API list price +10%". gh zed-industries/zed: not archived, v1.33.0 published 2026-12-16, pushed 2026-12-29 (license files GPL and Apache). Active.
- vane https://github.com/ItzCrazyKns/Vane : MIT, not archived; README "Using Docker is highly recommended", "local LLMs (Ollama) and cloud providers (OpenAI, Claude, Groq)". Latest release v1.12.2 published 2026-04-10; last master commit 2026-12-01. Not quiet.
- semantic-scholar https://www.semanticscholar.org/ : "A free, AI-powered research tool for scientific literature", "Search 243,608,913 papers". Banner: "Starting Jan 1, there will be new updated terms of use and privacy notice." (not a card change).
- retell-ai https://www.retellai.com/pricing : "Pay as you go $0.07-$0.44 min for AI Voice Agents"; "Retell Voice Infra $0.055/min"; "Retell Platform Voices $0.015/min"; "20 Free Concurrent Calls". Kept in the page's own words.
- sonix https://sonix.ai/pricing : Monthly view Pay as you go "$10/hr", Core "$25/mo", 5 hrs/mo, "+$25/mo per extra seat", "Additional hours on any subscription plan are billed at $10/hr"; Annual view Core "$250/yr". "30 min free trial" (not a free plan; free_tier stays false). "AI workspace usage: Not available" on Pay as you go.
- upscayl https://upscayl.org/pricing : Subscription tab, slider at 100 credits, Monthly view Pro Plan "$9.99 100 credits / month"; Annual view "$89.99 ... for 12 months"; One-Time Purchase "$9.99 50 Credits"; Free Trial "$0, 10 credits". README: "You'll need a Vulkan compatible GPU ... Many iGPUs (integrated graphics) do not work". gh upscayl/upscayl: AGPL-3.0, not archived, latest release v2.15.0 published 2024-12-25, last main commit 2026-03-27 (about 9 months). GOING-QUIET NOTE ONLY (no card change): proposed addition to watch_out if the lead wants it: "The free desktop app has not had a new release since December 2024."
- topaz-photo https://www.topazlabs.com/topaz-photo : Monthly view Personal "$39/mo"; "Annual, Billed Monthly" view "$25/mo, With annual commitment."; Annual view "$199/yr, Billed annually."; "Limited commercial use*  *Personal and commercial use for orgs under $1M USD annual revenue." Subscription only, no one-time purchase offered.
- onyx https://onyx.app/pricing : Community "Free, MIT licensed, self-hosted"; Enterprise "Custom volume-based pricing". Banner "Onyx is joining Zoom" (https://onyx.app/blog/onyx-joins-zoom, 2026-10-21): "Onyx remains a standalone, open-source, app-agnostic product." gh onyx-dot-app/onyx: README MIT, not archived, v6.0.4 published 2026-12-29, pushed 2026-12-31. Active. Company field says DanswerAI, Inc.; lead may want to review after the Zoom deal (not changed).

## Notes for the lead (no card edit made)

- SERVICE ENDING (decision for lead): Cline. Official quote above ("Cline is joining Replit!", "new account sign ups are closed", paid plans end Jan 15, 2027). The open-source app stays (Apache 2.0, gh cline/cline: not archived, v4.1.30 published 2026-12-16, pushed 2026-12-30). Card kept and reworded rather than removed.
- Holiday promos seen, not published: fadr New Year's Sale; fliki Christmas Sale (40% yearly).
- Cloudflare/JS: none of the 20 needed a workaround beyond real Chrome toggles.

unchanged: ecrett-music, fadr, kilo-code, kiro, jetbrains-ai, hedra, ace-step, stable-audio, v0, zed-editor, vane, semantic-scholar, retell-ai, sonix, upscayl, topaz-photo, onyx (only last_checked moves)
unreachable: none
checked: 20/20

## Question-page ripples

Searched data/questions.json (94 pages): title, intro, meta_description, seo_title, how_picked and every filter.ids list for cline, clinepass, fliki.

- cline (price_from and watch_out changed): no hits in any text or filter.ids list. No ripple.
- fliki (price_from changed, bracket dropped): appears in 2 pages, neither sentence states a price, annual rate or free-plan detail, so nothing becomes wrong:
  - ai-that-turns-a-blog-post-into-a-video | intro | "Fliki and Lumen5 also turn a blog post into a video" | no price claim | no change needed
  - ai-voiceover-for-my-videos | intro | "Narakeet and Fliki can build a narrated video from your script" | no price claim | no change needed
  - (filter.ids entries "fliki" on both pages: fine, still a valid card)
- warp-dev (link and watch_out_source only; free_tier, price_from, watch_out, good_for unchanged): no ripple check needed.

Ripples: none.
