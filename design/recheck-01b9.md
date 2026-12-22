# Recheck 01b9 (batch 58), 2026-12-22

## Changes
- pixlr | price_from | "Free (Plus $2.49/month, or $1.99/month billed yearly)" -> "Free (Plus $2.49/month; $1.99/month billed yearly)" | https://pixlr.com/pricing/ ("Plus $2.49 per month", yearly toggle $1.99) | format only
- domoai | price_from | "$13/month (Basic)" -> "$13/month (Basic; $9/month billed annually)" | https://www.domoai.app/pricing (monthly toggle: "$13/mo" billed monthly; yearly toggle: "$108/yr" = $9/month; sale price $7.65 not recorded, Christmas sale ends in 14 days)
- magnific | watch_out | "Monthly Premium includes 20,000 credits a month. Plus at $45/month ($33.75/month billed annually) gives 45,000 credits a month and adds Relax mode, which makes pictures and videos on selected models without using credits, though it can be slower. Prices exclude VAT and local taxes." -> "Monthly Premium includes 20,000 credits a month. Plus at $45/month ($33.75/month billed annually) gives 45,000 credits a month, and Pro at $110/month ($82.50/month billed annually) gives 112,500. Every plan lists Relax mode, which makes pictures and videos on selected models without using credits. Prices exclude VAT and local taxes." | https://www.magnific.com/pricing (Premium card now shows "Relax mode: Free generations on 30+ models"; Pro "112.5K credits per month"; "though it can be slower" not on page, cut)
- last_checked -> 2026-12-22 on all 19 verified cards.

## Verified, no fact change
autogpt (Pro $50/mo, 7-day trial; repo release autogpt-platform-beta-v0.12.6, 2026-12-21), stability-matrix (Supporter $5/mo 4,000 credits; v2.17.0 2026-11-24, AGPL-3.0), dyad (Free 20 msgs/day, Pro $20, Max $79; v1.26.0 2026-12-14), clipdrop (Free limits, Pro $15 seen in rendered page), d-id (Lite $5.9 monthly / $4.7 annual as page shows; Pro $29 monthly, commercial license; trial 3 min), ltx-2 (LTX-2.5 recommended, ~66 GiB, Apache-2.0 code; ltx.io/studio/pricing Lite $15 monthly/$12 yearly; v1.6.3 2026-11-24), local-deep-research (MIT, v2.1.0 2026-12-20), magenta-realtime (Apache-2.0; v3.0.0 2026-12-08; page numbers match), bolt-diy (MIT, v1.0.3 2026-11-15, README "no new features are planned"), gemini (AI Plus $4.99), grok (Plus $8, Premium $30), mistral (Pro $14.99), llama, qwen, midjourney (Basic $10 / $8 annual), stable-diffusion.

Notes only:
- llama: going quiet. meta-llama/llama-models last release v0.2.0 2025-04-05, last push 2026-02-11. dev.meta.ai/llama lists Llama 4 as newest Llama; the page does not mention Meta consumer apps (card good_for says "or through Meta's own apps"); lead may soften.
- magenta-realtime: repo now also ships Magenta RealTime 3 (MRT3, accompaniment model, https://magenta.withgoogle.com/mrt3); card still describes MRT2 only (accurate). Lead may consider.
- qwen: QwenLM/Qwen3 last push 2026-01-09 (about 11.5 months), but Hugging Face shows Qwen/Qwen4-35B-A3B published 2026-12-03, so not quiet. Its watch_out has no source and the hardware claim was not on the page I saw; left unchanged, no watch_out_source added.
- stable-diffusion: SD 3.5 article dated Oct 2024; weights still on Hugging Face (modified 2026-12-10). No GitHub release.
- domoai: Christmas sale banner ignored (list price kept). Magnific: Kling Image 4.0 free Relax promo until Dec 25 not recorded.

unchanged: autogpt, stability-matrix, dyad, clipdrop, d-id, ltx-2, local-deep-research, magenta-realtime, bolt-diy, gemini, grok, mistral, llama, qwen, midjourney, stable-diffusion
unreachable: perplexity (kept old last_checked 2026-12-08, not in patch. Own pricing page shows only "$17/month when billed annually" for Pro, which matches; the $20 monthly price is not visible on any Perplexity page body I could read, so unverified. A web search summary claimed $20, not accepted.)
checked: 19/20

## Question-page ripples
None. pixlr is on no question page. domoai appears in ai-that-turns-a-photo-into-a-video and ai-that-puts-a-character-in-a-video (intro says "starts at $13 a month", still true). magnific appears in paid-ai-image-generator and ai-site-with-many-picture-and-video-models (sentences say bundles/no free plan, still true). Filter id lists scanned, no entry made wrong.
