# Recheck 01a4 (2026-12-04), 20 oldest cards

## Changes
- ace-step | link | https://github.com/ace-step/ACE-Step-1.5 -> https://github.com/ACE-Music/ACE-Step-1.5 | the old URL answers 301 to the new one (repo moved to the ACE-Music owner, MIT, 200 OK)
- ace-step | watch_out_source | same move, same new URL
- All 20: last_checked -> "2026-12-04"

No price, free_tier, open_weights, runs_on_your_computer, watch_out or good_for changed.

## Verified (price_from / free_tier, from the provider's own page, 2026-12-04)
- retell-ai: retellai.com/pricing, "$0.07-$0.31 / min for AI Voice Agents", Retell Voice Infra $0.055/min, Retell Platform Voices $0.015/min, "$10 in free credits"
- semantic-scholar: home page "A free, AI-powered research tool for scientific literature"; search results show TLDR
- sonix: sonix.ai/pricing Pay As You Go $10/hr, Core $25/mo ($275/yr), extra seat +$25/mo, extra hours $10/hr, "AI workspace usage: Not available" on PAYG; 30-min free trial only (no free plan)
- stable-audio: Free 50 credits/mo (~12 full-mix), Solo $12/mo 660 credits; FAQ "No, your unused credits don't roll over."
- upscayl: upscayl.org/pricing (slider set to 100 credits) Pro $9.99, 100 credits/month; default view shows $24.99 at 300 credits (not the entry price); README says Vulkan GPU needed, many iGPUs do not work
- v0: Free $0 7 message/day; Plus $30/user/month (page also shows a struck-through $90, docs vercel.com/docs/v0/pricing say Plus is $30/user/month); Premium $20 is "being sunsetted" per docs, not on the pricing page
- warp-dev: Build $20/mo ($18 annual), $20 agent usage, add-on usage + auto-reload
- zed-editor: Pro $10/mo, $5 tokens included, beyond that "API list price +10%"
- artbreeder: Monthly toggle Starter $8.99 (100 credits/mo, ~1000 images), Yearly $7.49; FAQ credits reset each billing period
- ecrett-music: Monthly Individual $7.99, annual $4.99; terms: free downloads "prohibited from publishing and/or commercial use"
- fadr: Plus $10/mo or $100/yr; Basic free, MP3 only
- cline: cline.bot/cline-pass $9.99/month; Desktop still labelled Beta on cline.bot/desktop
- komo: Monthly toggle Pro $20/mo (annual $17), Free 25 credits/day, Pro 2,000 credits
- kilo-code: Teams $15/user/month, Kilo Pass Starter $19/mo; free tier
- kiro: Free 50 credits, Pro $20, add-on $0.04/credit
- jetbrains-ai: Monthly toggle AI Pro $10/mo ($100/yr), Free 3 credits, Pro 10 credits, "Only available for commercial IDE versions"
- hedra: Basic $20/mo billed monthly, 2,000 credits, no free plan in table, Pro $50
- fliki: Monthly toggle Standard $28/mo 180 credits (yearly $21), Free 3 credits/mo 720p with watermark

## Open-source / local checks (GitHub API, nothing downloaded)
- upscayl/upscayl: AGPL-3.0, latest release v2.15.0 on 2024-12-25 (about 23 months ago); last code commit 2026-03-27 (about 8 months). GOING QUIET note (no release in 12+ months), still downloadable.
- ItzCrazyKns/Vane: MIT, v1.12.2 on 2026-04-10, repo pushed 2026-12-01. Healthy.
- ACE-Music/ACE-Step-1.5: MIT, v0.1.8 on 2026-05-18, last commit 2026-08-29 (about 3 months). Fine; portable packages for Windows and Mac listed in README.
- cline/cline: Apache-2.0, v4.1.28 on 2026-11-26. Healthy.
- Kilo-Org/kilocode: MIT, v7.8.40 on 2026-11-27. Healthy. Page footer says "Kilo has been acquired by Anaconda".
- zed-industries/zed: v1.31.0 on 2026-12-02. Healthy.

## Notes for the lead (no data changed)
- runs_on_your_computer is false for zed-editor and warp-dev although both are downloadable desktop apps, while kiro, cline, jetbrains-ai are true. Possible inconsistency; your call.
- ace-step watch_out says "can be slow without one" (graphics card). The README says "CUDA GPU recommended (also supports MPS / ROCm / Intel XPU / CPU)"; the "slow" part is inference, not a quote.
- v0 pricing page shows Plus as "$30" with a struck-through "$90"; the list price kept is $30 (docs confirm).
- No promo or sale text found in any existing watch_out.

unchanged: retell-ai, semantic-scholar, sonix, stable-audio, upscayl, v0, vane, warp-dev, zed-editor, artbreeder, cline, ecrett-music, fadr, fliki, hedra, jetbrains-ai, kilo-code, kiro, komo (data fields; only last_checked bumped)
unreachable: none
checked: 20/20

## Question-page ripples
None. No free_tier, price_from, watch_out or good_for changed. (ace-step link change only; the two questions.json mentions of ACE-Step do not quote the URL as far as the name search shows.)
