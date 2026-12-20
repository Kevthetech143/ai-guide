# Re-check 01b8 (2026-12-20), batch 57, 20 oldest cards

All 20 pages read in the rendered page body (playwright-cli, real Chrome, no sign-in). Patch file: data/providers-01b8.json (all 20 cards, last_checked 2026-12-20).

## Changed fields
- typecast | price_from | "Free (Basic $5/month, or $4.50/month billed annually)" -> "Free (Basic $5/month; $4.50/month billed annually)" | https://typecast.ai/pricing (Basic $5 /month; Yearly toggle shows $4.5 /month, "$54 billed yearly"). Format reorder only.
- brave-leo | price_from | "Free (Leo Premium $14.99/month, or $12.50/month billed annually)" -> "Free (Leo Premium $14.99/month; $12.50/month billed annually)" | https://brave.com/premium/ ("Leo AI premium ... Annual payment $12.50/month ... Monthly payment $14.99/month"). Format reorder only.
- lumo | price_from | "Free (Lumo Plus $12.99/month, or $9.99/month billed annually)" -> "Free (Lumo Basic $12.99/month; $9.99/month billed annually)" | https://proton.me/lumo (Monthly toggle: "Lumo Basic $12.99 /month, Billed at $12.99 every month"; Yearly: "$9.99 /month, Billed at $119.88 every 12 months"; Lumo Plus is now $24.99 monthly / $19.99 yearly). Real change: the $12.99 plan is now called Basic, Plus is the next tier.
- lumo | watch_out | "The free plan limits use of the Max model, messages and chat history, and image generations, and allows 1 project. Lumo Plus raises those limits." -> "The free plan limits messages and chat history, skills, projects and scheduled tasks, and image generation. Lumo Basic gives more usage and more image generation." | https://proton.me/lumo ("Free ... Limited messages and chat history / Limited skills, projects, and scheduled tasks / Limited image generation"; Basic: "More usage / More image generation"). The "Max model" and "1 project" facts are no longer on the page.
- submagic | price_from | "Free (Starter $19/month, or $12/month billed yearly)" -> "Free (Starter $19/month; $12/month billed annually)" | https://www.submagic.co/pricing (Starter $19 monthly, $12 /month "Billed $144 a year"). Format reorder only.
- submagic | watch_out_source | "https://www.submagic.co/pricing" -> "https://care.submagic.co/en/article/does-submagic-have-a-free-trial-7opyg3/" | the free-plan watermark ("Videos exported on the free plan carry a Submagic watermark") is only on the care page; the pricing page does not list a free plan. Starter 45 credits/2 min and Pro $39 + "AI Remove bad takes & silences" are on https://www.submagic.co/pricing (not the cited page, lead may prefer to keep pricing URL).
- vidu | price_from | "Free (Standard $10/month, or $8.25/month billed yearly)" -> "Free (Standard $10/month; $8.25/month billed annually)" | https://www.vidu.com/pricing (Monthly Billing: Standard $10; Yearly: $8.25 "Billed yearly as $99"). Format reorder only.
- vidu | watch_out | "...Standard includes 800 credits a month, which the page says covers up to 200 videos." -> "The free plan is limited, for example 10 saved references a month. Standard includes 800 credits a month." | https://www.vidu.com/pricing ("10 references/month", "800 credits monthly"). The "up to 200 videos" sentence is not on the rendered page; cut. Note: page marks credits "Limited-time offer" (not published).
- musicgpt | price_from | "Free (Plus $11.99/month, or $9.99/month billed annually)" -> "Free (Plus $11.99/month; $9.99/month billed annually)" | https://musicgpt.com/pricing (Monthly toggle Plus $11.99; Yearly Plus $9.99 "Billed annually"). Format reorder only.
- msty | watch_out | "...Msty Studio Web and the advanced features need the paid Aurum plan." -> "...The advanced features need the paid Aurum plan." | https://msty.ai/pricing/ (Free: Persona/Crew/Knowledge Stacks "Limited"; Aurum unlocks Turnstiles, Azure and Bedrock, Shadow Personas, Insights, Forge Mode). "Msty Studio Web" is not on the page; cut.

## Verified, no change (last_checked set to 2026-12-20)
- chatgpt: https://chatgpt.com/pricing shows Free $0 (unlimited text chats, limited uploads/images/voice), Go $8 /month "This plan may include ads", Plus $20; USD, no region note shown.
- claude, claude-code: https://claude.com/pricing Free (limited usage every 5 hours and every week), Pro $17 with annual ($200 up front), $20 monthly; Claude Code "No" on Free, "Yes" on Pro.
- adobe-firefly: https://www.adobe.com/products/firefly/plans.html Free daily generations, Standard US$9.99/mo 2,000 credits; no holiday banner seen.
- capcut-ai: https://www.capcut.com/pricing Pro USD 19.99 /month (monthly shown), 1200 monthly AI credits, 1 TB, all premium templates. Page showed a "HappyWan is LIVE" banner only; not published.
- audimee: https://audimee.com/pricing Monthly toggle Starter $12; free 15 min one-time, MP3, personal use, no harmony maker, Text to Vocals no downloads. End-of-year sale (Starter $8.50 yearly) not published.
- antigravity: https://antigravity.google/pricing Individual $0, baseline quota refreshed weekly; Google AI Pro $19.99, Ultra from $99.99.
- easy-diffusion: site 200; GitHub easydiffusion/easydiffusion v3.0.16 (2026-03-31), last commit 2026-10-15, not archived, license NOASSERTION (custom license); README: 8 GB RAM, 25 GB disk, NVIDIA/AMD/Apple/CPU, license forbids harmful sharing.
- krita-ai-diffusion: Acly/krita-ai-diffusion v2.0.1 (2026-12-13), GPL-3.0, active, not archived; README 6 GB VRAM and cloud option; https://www.interstice.cloud/service "One-time payment 10 EUR / 5 000 tokens".
- open-webui: open-webui/open-webui v0.14.3 (2026-12-18), license NOASSERTION (custom Open WebUI License), active, not archived; quick-start page lists Docker, Python, Kubernetes, Desktop; Enterprise by "Talk to our team".
- morphic: miurla/morphic v1.12.0 (2026-12-19), Apache-2.0, active; chat.morphic.sh loads; README needs Docker and at least one AI provider key.
- basic-pitch: spotify/basic-pitch v0.4.0 (2024-08-16), last commit 2025-11-13 (13 months), Apache-2.0, not archived. NOTE ONLY: going quiet (no release in 16 months, no commit in 13). Demo site basicpitch.spotify.com works, "None of your audio is saved or stored. It all stays on your machine."
- crush: charmbracelet/crush v1.1.0 (2026-12-17), active, not archived, license NOASSERTION (FSL-style). https://hyper.charm.land/ plans Shred Diet $10/month, Classic $20, Energy $50; https://hyper.charm.land/faq "We've retired the monthly free Hypercredit allowance", prepaid "as little as five bucks". NOTE: FAQ says original Shred plan subscribers move to Pay As You Go at end of cycle (plans are being reshuffled); card text still true today.
- msty app itself is closed source (no GitHub check); prices read on msty.ai/pricing/ as above.

unchanged: chatgpt, claude, claude-code, adobe-firefly, capcut-ai, audimee, antigravity, easy-diffusion, krita-ai-diffusion, open-webui, morphic, basic-pitch, crush
unreachable: none
checked: 20/20

## Question-page ripples
None of the changes make a question-page sentence or filter entry wrong. Searched data/questions.json (title, meta_description, intro, how_picked, seo_title and the filter object) for lumo, msty, vidu, typecast, brave-leo, submagic, musicgpt. Hits and why they stay true:
- ai-that-keeps-what-i-type-private, ai-you-can-use-without-an-account | intro | Lumo "a free account lets you keep your chat history" / "try without an account" | still consistent with the card (free plan keeps limited chat history); the no-account fact is not on the pricing page I read, so unverified here but not caused by this patch | no change.
- one-app-for-many-ai-chatbots | intro | "Msty and Open WebUI take a bit more setup" | unaffected by the Msty watch_out cut | no change.
- ai-that-turns-a-photo-into-a-video, ai-that-puts-a-character-in-a-video | intro | Vidu "its free plan is limited" | still true | no change.
- ai-for-editing-videos, ai-that-adds-subtitles-to-videos | intro | "Submagic's free exports carry a watermark" | confirmed on the care.submagic.co article | no change.
- ai-for-short-videos-tiktok-reels, ai-that-reads-text-out-loud, ai-that-writes-a-song-with-lyrics, ai-that-summarizes-a-web-page, ai-built-into-my-web-browser | no price or changed-fact claims for typecast, musicgpt, brave-leo | no change.
