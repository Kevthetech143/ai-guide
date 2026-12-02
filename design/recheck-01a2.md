# recheck 01a2 (2026-12-02), batch 41, 20 oldest cards

## Changed fields
- dzine-ai | price_from | "$8.99/month" -> "$8.99/month ($7/month billed annually)" | https://www.dzine.ai/pricing/ | Beginner "$8.99 /mo Billed monthly" and "$7 /mo $84 billed annually". Page also shows a Black Friday banner ("40% Off Annual Plans") and "$4.49 / first month": promo, NOT published.
- boomy | price_from | "$14.99/month (Creator list price; the page currently shows a 33% discount)" -> "$14.99/month" | https://boomy.com/pricing (rendered in Chrome) | "CREATOR 33% off $14.99/mo $9.99 /mo". Plain list price, no promo text. No annual option is shown on the page.
- last_checked "2026-12-02" on all 20 (every card verified on its own page).

## Verified, no field change
- cartesia: Free $0 (20K credits); Pro $5/mo 100K credits; overages $65 per 1M credits, "With overages off, new requests are blocked once your credits run out." watch_out holds.
- fathom-ai: Free forever; Premium $20/mo, $16 annual; Team $19 / $15 annual, "(2 user min)". Holds.
- fireflies-ai: Free; Pro $18 monthly, $10 annual, 8,000 mins storage/seat, 20 AI credits. Holds.
- jasper-ai: no free plan, only "Start Free 7-Day Trial"; Pro $69/month, $59 yearly, per seat. free_tier false confirmed.
- krisp: only "Free Trial ... Free for 7 days"; Core $16/mo, $8 annual, per user. free_tier false confirmed. ("Save 50%" annual toggle is the normal annual discount, not published.)
- ltx-studio: Free 800 credits one time; Lite $15 monthly, $12 yearly ($144), 8,000 credits. Page shows "Save 50% for Cyber Monday" and a "$15 / 1st month" view: promo, not published. List prices unchanged.
- reclaim-ai: Free Lite; Starter $12 monthly, $10 yearly, per seat. Holds.
- rytr: Free; Lite $9/mo monthly, $7.50/mo billed annually (yearly view in Chrome). Holds. NOTE: the page now sells Rytr mainly as a relationship/follow-through assistant ("Engage"), with writing ("Create", 40+ writing use cases) as the second half; good_for left unchanged (still true, but the lead may want to look).
- lalal-ai: Lite $9.99 monthly, $7.5 annual; Pro $19.99 monthly. Page banner "LAST CALL: 40% OFF PRO ... ends December 4" (Pro shows $9 first-year): promo, not published. VST plugin "available on the Pro plan only". Holds.
- flow-music: Starter $8 monthly, $6 yearly; Free with daily top-up, 2 concurrent. Holds.
- exa: "Search from $4 per 1k requests"; Free: "$10 credits a month plus a $10 bonus, no payment method required". Holds.
- loudly: Personal $10 monthly, $8 annual; Free "1 download per day", "Non-commercial use"; credits 2,500. Holds.
- anythingllm: desktop free; Cloud Basic $50/mo (Pro $99). Holds.
- comfyui: Cloud $20 monthly, $16 yearly; free 5 runs. Holds. "Comfy Desktop itself is free."
- diffusionbee: free, offline, Mac, "Machines with Apple silicon are recommended", Intel "very slow". Holds.
- goose: watch_out supported on https://goose-docs.ai/docs/getting-started/providers ("Uses Claude Code via ACP ... active Claude Code subscription"; "active ChatGPT Plus/Pro subscription"; local runners listed). Link goose-docs.ai returns 200.
- gpt4all: page https://www.nomic.ai/gpt4all 200, downloads (macOS installer 200). The page is now wrapped in Nomic's construction-industry site ("Nomic Individual Plans start at $20/month" banner is for the Nomic platform, not GPT4All). GPT4All text: "Designed for developers, teams, and AI power-users". watch_out's "rather than total beginners ... expect to pick and configure your own models" goes a little past the page text (reviewer may want to trim); left as is.
- jan: jan.ai 200; "v0.8.8 is now live"; README "8GB RAM for 3B models, 16GB for 7B, 32GB for 13B", OpenAI/Anthropic cloud models. Holds.

## Open-source / local health (GitHub, nothing downloaded)
- anythingllm: Mintplex-Labs/anything-llm, MIT, newest v1.20.0 (2026-11-17), last push 2026-11-24. Active.
- comfyui: Comfy-Org/ComfyUI, GPL-3.0, v0.47.0 (2026-12-02), pushed 2026-12-02. Active.
- jan: janhq/jan, Apache 2.0 (README; API shows no SPDX), v0.8.8 (2026-10-28), pushed 2026-11-23. Active.
- goose: aaif-goose/goose (block/goose redirects), Apache-2.0, v1.61.1 (2026-11-26), pushed 2026-12-02. Active. open_weights false is correct (it is an agent, not a model).
- diffusionbee: divamgupta/diffusionbee-stable-diffusion-ui, AGPL-3.0, newest release 2.5.3 (2024-08-14), last push 2024-10-30. GOING QUIET (about 28 months since release, 25 since any commit). Still downloadable (diffusionbee.com/download 200; 2.5.3 .dmg assets listed). Note only.
- gpt4all: nomic-ai/gpt4all, MIT, newest v3.10.0 (2025-02-25), last push 2025-05-27. GOING QUIET (21 months since release, 6 months since last commit). Still downloadable (installer URL 200, 17.6 MB). Note only.

## Question-page ripples
None. questions.json mentions only Boomy (slug ai-music-i-can-sell-or-release, intro and meta_description) and its sentences name no price, and Boomy's free_tier, watch_out and good_for did not change. Dzine is not named in questions.json.

unchanged: cartesia, fathom-ai, fireflies-ai, jasper-ai, krisp, ltx-studio, reclaim-ai, rytr, anythingllm, comfyui, diffusionbee, exa, flow-music, goose, gpt4all, jan, lalal-ai, loudly (only last_checked moved)
unreachable: none
checked: 20/20
