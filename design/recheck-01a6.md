# recheck-01a6 (batch 45)

## Changed fields
- undermind | price_from | "Free (Pro $20/month for academic users, $75/month for industry users)" -> "Free (Pro $20/month, or $16/month billed annually, for academic users; $75/month for industry users)" | https://www.undermind.ai/#pricing (Academic tab: "$16 per month, billed annually", monthly switch: "$20 per month"; Industry tab monthly: "$75 per month"). Annual added per house form. Team plan ($15/person annual, $18.70 monthly, 5 seats) ignored: team plan, not the cheapest single plan.
- typecast | price_from | "Free (Basic $5/month)" -> "Free (Basic $5/month, or $54 billed annually)" | https://typecast.ai/pricing ("$5 /month  $54 billed yearly"). Annual added.
- brave-leo | price_from | "Free (Leo Premium $14.99/month)" -> "Free (Leo Premium $14.99/month, or $12.50/month billed annually)" | https://brave.com/premium/ ("Leo AI premium ... Annual payment $12.50 /month $149.99/year; Monthly payment $14.99 /month").
- brave-leo | watch_out_source | https://brave.com/leo/ -> https://brave.com/premium/ | the /leo/ page has no "higher rate limits" and no price; /premium/ says "Higher rate limits", "Leo is an AI-powered intelligent assistant, built right into the browser", "uses more models". watch_out text unchanged.
- antigravity | price_from | "Free (Individual plan $0/month; paid Google AI plans add higher limits)" -> "Free (higher limits need a paid Google AI Pro or Ultra plan)" | https://antigravity.google/pricing (Individual "$0/month"; Pro/Ultra are Google AI plans, "Get Pro" / "Get Ultra", no Antigravity price shown). No paid tier is sold directly to individuals; Business is via Google Cloud (Standard/Plus from $30/seat/month, Gemini Enterprise). Verdict: the odd "$0/month" wording dropped.

All other 16 cards: last_checked set to 2026-12-06, no other field changed. watch_out unchanged on all 20 (every sentence rechecked; none had a promo/sale price).

## Per-card notes (verified on the provider's own page)
- liner: Free $0; Pro $17.99 monthly / $14.99 billed annually (https://liner.com/pricing). Free: "Answers with ads", "1 file upload/day"; FAQ: "limited credits which may run out quickly with just a few tasks" (same page).
- pixelcut: Free; Pro $10 / $8 yearly; 600 credits; "Limited Background Removal / Upscale" (https://www.pixelcut.ai/pricing).
- draw-things: Plus "$8.99/mo", free account for cloud compute, custom LoRA uploads (https://drawthings.ai/). Latest GitHub release v26.1128.0 (2026-11-28), GPL-3.0.
- msty: Free $0; Aurum $149 USD per user/year "Billed yearly"; Aurum Lifetime $349 (https://msty.ai/pricing/). Annual and lifetime only, already said plainly.
- lumo: Plus $12.99 monthly / $9.99 yearly ("Billed at $119.88 every 12 months"); free limits as in watch_out (https://proton.me/lumo).
- audimee: Starter $12/mo (monthly toggle, checked in browser); free "15 min, one-time", MP3, no harmony maker, not saved (https://audimee.com/pricing). Promo seen, NOT published: Black Friday banner, yearly Starter "Was $12, $8.50/mo, $102 first year".
- submagic: Starter $19 monthly / $12 yearly ($144/yr), Pro $39, 45 credits, 2 min, "AI Remove bad takes & silences" on Pro (https://www.submagic.co/pricing). The pricing page does NOT mention the free plan or watermark; those are on the official help article https://care.submagic.co/en/article/how-much-does-it-cost-to-use-submagic-1xm83pa/ ("The free plan gives you 15 credits once when you sign up", "exported videos carry a Submagic watermark"). The first watch_out sentence is therefore not on the cited pricing page: lead decides (keep, or switch source). Not changed.
- vidu: Free $0; Standard $10 monthly, $8.25 billed yearly ($99); 800 credits; "10 references/month" free; "Generate up to 200 videos" (https://www.vidu.com/pricing, checked in browser). Promo seen, not published: "Limited-time offer" credit rate.
- handy: free and open source, donate link (https://handy.computer/). GitHub cjpais/Handy v0.10.2 (2026-11-24), MIT, active.
- open-webui: free; Enterprise via "Contact Enterprise Sales" (https://docs.openwebui.com/enterprise; no quote wording, left as is); desktop app, pip, Docker on quick-start. GitHub v0.13.5 (2026-11-25), custom license (NOASSERTION), active.
- morphic: https://chat.morphic.sh/ loads, no pricing shown; GitHub miurla/morphic v1.11.0 (2026-11-28), Apache-2.0; README: Docker + at least one AI provider key.
- vibe: GitHub thewh1teagle/vibe v3.4.0 (2026-12-01), MIT; README: Claude API summaries, Ollama.
- swarmui: v0.9.8-Beta (2026-02-06 release, but commits through 2026-12-05), MIT; README: "any models used have their own licenses".
- easy-diffusion: v3.0.16 (2026-03-31), last push 2026-11-05; README: 8 GB RAM, 25 GB disk, NVIDIA/AMD/Apple or CPU, license forbids harmful sharing. https://easydiffusion.github.io/ returns 200. Not going quiet.
- krita-ai-diffusion: v1.53.0 (2026-08-22), GPL-3.0, pushed 2026-12-06; README "at least 6 GB VRAM"; token packs from EUR 10 one-time confirmed at https://www.interstice.cloud/service ("One-time payment 10 EUR 5 000 tokens"; 28 EUR 15 000). Currency kept as euros.
- yue: yue2-v0.1.6 (2026-09-09), last push 2026-11-01, code Apache-2.0, weights CC BY-NC 4.0 plus commercial licence for companies; README "Linux, NVIDIA GPU ... 24 GB VRAM". Not going quiet.

Going quiet (no release or commit in 12+ months): none.
Local-app flags confirmed: open_weights / runs_on_your_computer unchanged for all 20 (yue open weights true).

unchanged (data fields besides last_checked): vibe, handy, liner, pixelcut, draw-things, swarmui, easy-diffusion, krita-ai-diffusion, yue, msty, open-webui, lumo, morphic, audimee, submagic, vidu
unreachable: none
checked: 20/20

## Question-page ripples
Searched data/questions.json (title, intro, meta_description) for Undermind, Typecast, Brave/Leo, Antigravity. None of the four price_from changes makes any sentence wrong (the matching sentences name no prices; Leo only-with-Brave sentence in ai-that-summarizes-a-web-page still true). No ripples.
