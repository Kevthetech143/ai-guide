# Re-check 01b4 (2026-12-15)

last_checked set to 2026-12-15 on all 19 verified cards (not listed below).

## Changed fields
- exa | watch_out | 'This is a developer API, not a search box - you write code to call it. You can start free: $10 of credits every month plus a $10 bonus at sign-up, no payment method required.' -> 'Exa is built for developers: you get an API key and connect it to your own app. The free plan gives $10 of credits every month plus a $10 bonus, no payment method required.' | https://exa.ai/pricing | "Start for free ... $10 credits a month plus a $10 bonus, no payment method required"; "FOR BUILDERS Get an API key"
- loudly | watch_out | 'Personal: 2,500 credits/month; free plan is non-commercial with 1 download per day' -> 'The Personal plan gives you 2,500 credits a month, and the free plan is for non-commercial use only, with 1 download per day.' | https://www.loudly.com/music/pricing | "2,500 credits, refreshes monthly"; Free: "1 download per day", "Non-commercial use"
- boomy | watch_out | 'Free plan: 25 song saves, no downloads, no commercial use; Creator includes 25 WAV downloads per month' -> 'The free plan lets you save 25 songs but has no downloads and no commercial use, while the Creator plan includes 25 WAV downloads per month.' | https://boomy.com/pricing | Free: "25 song saves, No downloads, No commercial use"; Creator: "25 WAV downloads per month"
- soundraw | link | 'https://soundraw.io/#pricing-section' -> 'https://soundraw.io/pricing' | https://soundraw.io/pricing | page shows Creator $16.99/mo ($11.04 annual), MP3 only; Artist Starter mp3; Artist Pro mp3, wav, stems
- soundraw | watch_out_source | 'https://soundraw.io/#pricing-section' -> 'https://soundraw.io/pricing' | https://soundraw.io/pricing | page shows Creator $16.99/mo ($11.04 annual), MP3 only; Artist Starter mp3; Artist Pro mp3, wav, stems
- tabby | watch_out | 'You install and run it yourself on your own computer or server, and it works best with a graphics card (it supports regular consumer GPUs). The newest release came out in January 2026.' -> 'You install and run it yourself on your own computer or server, and it supports regular consumer graphics cards. The project was archived on December 9, 2026, so it is read-only and will get no new updates. The newest release came out in January 2026.' | https://github.com/TabbyML/tabby | "This repository was archived by the owner on Dec 9, 2026. It is now read-only."; README "Supports consumer-grade GPUs"; latest release v0.32.0 (Jan 2026)
- tavily | watch_out | 'API only, no consumer search page; usage-based pricing needs monitoring' -> 'Tavily is built for developers: you get an API key and connect it to your own app. The free plan gives 1,000 credits a month with no credit card, and extra use on Pay As You Go costs $0.008 per credit.' | https://www.tavily.com/pricing | "Researcher Free / month ... 1,000 API credits / month, No credit card required"; "Pay As You Go $0.008 / credit"; FAQ "get an API key"

## Notes (no field change)
- tabby: GitHub repo archived 2026-12-09 (read-only), newest release v0.32.0 (Jan 2026); tabbyml.com is now an agent-improvement consulting page with no Tabby pricing. Still downloadable, license shown as "Other" (custom LICENSE file). LEAD DECISION: keep, or remove as no longer maintained.
- gpt4all: newest release 3.10.0 (2025-02-25), last push 2025-05-27, MIT; going quiet, watch_out already says so. nomic.ai banner "Nomic individual plans from $20/month" is for a different Nomic product, not GPT4All.
- jan: v0.8.8 (2026-10-28), license file Apache 2.0 per README; README RAM guide 8GB/16GB/32GB; unchanged.
- anythingllm: v1.21.0 (2026-12-11), MIT; Basic $50/month confirmed at https://anythingllm.com/cloud.
- comfyui: v0.49.0 (2026-12-15), GPL-3.0; Standard $20/month ($16 annual) confirmed.
- diffusionbee: newest release 2.5.3 (2024-08-14), last push 2024-10-30, AGPL-3.0; going quiet, watch_out already says so; Intel Mac FAQ confirmed at diffusionbee.com.
- goose: repo aaif-goose/goose v1.63.0 (2026-12-10), Apache-2.0; block/goose redirects (301). Link goose-docs.ai fine.
- musicgen: weights license cc-by-nc-4.0 still shown on https://huggingface.co/facebook/musicgen-small; still downloadable; audiocraft repo last push 2026-03-03.
- boomy: PROMO seen, not published: Creator "33% off $14.99/mo -> $9.99/mo" and Pro "25% off $39.99 -> $29.99". List price $14.99 kept.
- replicate: flux-dev $0.025, flux-1.1-pro $0.04 per image unchanged; banner "Kling Image 4.0 70% off" (promo, not published).
- iask-ai: pricing page still redirects to home page; home still calls itself free; no plan prices shown, so existing watch_out stays true.
- loudly: monthly view read via MONTHLY toggle ($10 monthly, $8 annual); price unchanged. recraft: monthly toggle $12, annual $10; unchanged.
- soundraw: link also moved from home "#pricing-section" to /pricing (renders 200, shows plans).
- vocal-remover: curl gets 403 but renders in the browser; prices on /next/pricing unchanged.
- No shut-down service found other than Tabby's archive.

unchanged: gpt4all, jan, anythingllm, comfyui, diffusionbee, goose, musicgen, vocal-remover, qodo, pieces, replicate, iask-ai, recraft-ai (verified, only last_checked bumped)
unreachable: mureka-ai (https://www.mureka.ai/subscribe renders 200 but the plan prices never appear in the page body; /pricing is 404; old values and old date kept)
checked: 19/20

## Question-page ripples
Searched data/questions.json (title, seo_title, meta_description, intro, how_picked, and every filter) for exa, tabby, tavily, soundraw, boomy, loudly.
- exa, tabby, tavily, soundraw: no mentions anywhere.
- boomy and loudly (slugs ai-music-i-can-sell-or-release, ai-that-writes-a-song-with-lyrics, ai-background-music-for-my-videos): only the filter ids and the intro of ai-music-i-can-sell-or-release mention them. The new watch_out sentences keep the same facts (Loudly free plan non-commercial; Boomy free plan no downloads, no commercial use), so no sentence there becomes wrong. No ripple fixes needed.
