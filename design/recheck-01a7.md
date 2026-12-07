# recheck 01a7 (batch 46)

## Changes
- magnific | price_from | "$20/month (Premium; $14.50/month billed annually)" -> "$20/month ($14.50/month billed annually)" | https://www.magnific.com/pricing | monthly view: "Premium $20 /month billed monthly"; annual view: "$14 .50 /month Billed annually". House form only; same figures.
- d-id | price_from | "$5.9/month (Lite; $4.7/month billed annually)" -> "$5.9/month ($4.7/month billed annually)" | https://www.d-id.com/pricing/studio/ | Monthly toggle: "Lite $5.9/month"; Annual: "$4.7/month, $56 billed annually". House form only; same figures.
- All 20: last_checked -> 2026-12-07.

No other field changed. No watch_out contained a promo or sale price.

unchanged (facts re-verified on own pages): basic-pitch, crush, musicgpt, autogpt, stability-matrix, dyad, clipdrop, pixlr, domoai, chatgpt, claude, claude-code, adobe-firefly, capcut-ai, ltx-2, local-deep-research, magenta-realtime, bolt-diy (all 20 had last_checked bumped; only magnific and d-id changed text)

## Verified figures (source quote)
- musicgpt: monthly toggle Plus $11.99, Pro $21.99; yearly Plus $9.99; Free 500 credits, download 50 credits, Plus 5K credits/100 songs. musicgpt.com/pricing
- autogpt: "7 days free, then $50/mo on Pro"; "Card required"; spending cap per Expert. agpt.co/pricing
- stability-matrix: Basic Free; Supporter $5/mo 4,000 credits/mo. lykos.ai/membership
- dyad: Free; Pro "$20 /month"; Free agent "20 messages/day". dyad.sh/pro
- clipdrop: Pro "15 US$ per month"; free 20/24h, text remover 50/24h. clipdrop.co/pricing
- pixlr: Plus $2.49 ($1.99 yearly), 80 credits, ~80 fast / ~16 pro images; Ultra from $24.99, unlimited fast subject to fair use; Plus "Ad-Free".
- domoai: Basic $13 monthly ($9 billed annually), 600 credits, ~150 images / ~85 videos; Standard $42 monthly with Unlimited Relax. Monthly-first order confirmed. No free plan shown. Left as "$13/month (Basic)".
- chatgpt: rendered page shows $0 / $8 / $20; Go "may include ads"; Free "Unlimited text chats". Go still sold. (Could not prove the visitor region is US; page shows US-style $ prices.)
- claude: Pro "$17 per month with annual subscription discount ($200 billed up front). $20 if billed monthly." Free: limited usage every 5 hours and every week; Claude Code: Free "No".
- claude-code: same page; Claude Code "No" on Free, "Yes" on Pro.
- adobe-firefly: Standard "US$9.99/mo, 2,000 monthly generative credits" (no promo on Standard); free "Limited free daily generations". NOTE: page still shows banner "It's Cyber Monday. Save up to 60%... Ends Dec 6" on Pro/Pro Plus; ignored, list prices only. firefly.html returns 403 to curl but renders in browser (title "Adobe Firefly - Free Generative AI for Creatives").
- capcut-ai: monthly view Pro "USD 19.99 /month", 1200 monthly AI credits, 1 TB storage; yearly view shows $179.99/year only, so no per-month annual figure added.
- ltx-2: ltx.studio/pricing Lite "$15 /month" (yearly $12/month); GitHub README "roughly 66 GiB", accept model terms on Hugging Face, models under LTX community license.
- crush: hyper.charm.land shows Shred "$10 per month"; FAQ "prepaid Hypercredits starting at five bucks", "We've retired the monthly free Hypercredit allowance".
- magenta-realtime: mrt2 page "~2.5GB for base, 450MB for small"; "Base requires M3 Pro / M2 Max or higher".
- bolt-diy: README "no new features are planned"; WebContainers "specific commercial licensing terms"; latest release assets include Bolt.Local-1.0.3-arm64.dmg only for Mac.

## Local/open checks (GitHub API, nothing downloaded)
- basic-pitch: spotify/basic-pitch Apache-2.0; latest release v0.4.0 (2024-08-16); last push 2025-11-13. GOING QUIET (no release in 12+ months, last push ~13 months). Page still online, downloadable.
- crush: charmbracelet/crush FSL-1.1-MIT; v0.105.0 (2026-12-03). Active.
- autogpt: Significant-Gravitas/AutoGPT; autogpt-platform-beta-v0.12.2 (2026-12-02). Active.
- stability-matrix: LykosAI/StabilityMatrix AGPL-3.0; v2.17.0 (2026-11-24). Active.
- dyad: dyad-sh/dyad; v1.24.0 (2026-11-23). Active.
- ltx-2: Lightricks/LTX-2 Apache-2.0 code; v1.6.3 (2026-11-24). Active.
- local-deep-research: MIT; v2.0.6 (2026-12-05). Active.
- magenta-realtime: magenta/magenta-realtime Apache-2.0; v2.0.3 (2026-07-30); last push 2026-10-02. Active.
- bolt-diy: MIT; v1.0.3 (2026-11-15). Maintenance only per README (already in watch_out).
- claude-code: anthropics/claude-code v2.1.337 (2026-12-04). Active.

unreachable: none
checked: 20/20

Browser: session ag01a7 closed; pgrep -f pw-aiguide-recheck printed nothing.

## Question-page ripples
None. The only two changed fields are price_from formatting on magnific and d-id (same dollar figures). Pages mentioning them (paid-ai-video-generator, ai-talking-avatar-video-maker, paid-ai-image-generator, ai-site-with-many-picture-and-video-models) make no price claim for them, and free_tier is unchanged.
