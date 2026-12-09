# Recheck 01a9 (2026-12-09) - Sonnet 5.5

## Changes (id, field, old -> new, source)
- researchrabbit | price_from | "Free (ResearchRabbit+ $12.50/month)" -> "Free (paid plans from $12.50/month, or $10/month billed annually)" | https://www.researchrabbit.ai/pricing ("$10* per month" annual tab, $12.5 monthly tab)
- stockimg-ai | price_from | "$12/month (Starter)" -> "$12/month ($10/month billed annually)" | https://stockimg.ai/pricing (Starter "$12 /mo monthly billing"; Yearly toggle "$10 /mo yearly billing")
- mage-space | price_from | "$10/month (Basic)" -> "$10/month" | https://www.mage.space/membership (Basic $10, "Billed monthly in USD"; no annual price shown)
- scenario | price_from | "Free (Starter $15/month)" -> "Free (paid plans from $15/month)" | https://www.scenario.com/pricing ("1,500 monthly credits $15"; "50 free daily credits"). Annual dollar amounts not shown, so none added.
- screenpipe | price_from | "Free (Basic $25/month for full history)" -> "Free (paid plans from $25/month, or $250/year billed annually)" | https://screenpipe.com/pricing (plan is now "Personal", "$25 / month", "or $250/yr annually - save $50")
- screenpipe | watch_out | "...searching your full history needs Basic at $25/month." -> "It records your screen and audio, so think about what is on screen. The free plan searches recent activity only; searching your full work history needs the Personal plan at $25/month." | same page ("Search your recent activity"; "Search your full work history")
- taskade | price_from | "Free (Starter $6/month, billed yearly only; Pro $20/month, or $10/month billed yearly)" -> "Free (paid plans from $12/month, or $6/month billed annually)" | https://www.taskade.com/pricing (Starter monthly toggle: "$12 /mo billed monthly"; yearly "$6, billed annually"). Starter is NOT yearly-only any more.
- taskade | watch_out | old -> "The free plan covers 2 people, 3 live apps and 1 AI agent. Starter ($12/month, or $6/month billed annually) gives unlimited live apps and 3 agents; unlimited agents need the Pro plan at $20/month ($10/month billed annually)." | same page (Live apps "3 / unlimited"; AI Agents "1 / 3 / unlimited"; Pro $20 monthly, $10 annual). Dropped "automations" (page shows run counts, not unlimited).
- cursor | watch_out | old -> "Cursor is now sold as Grok Build, and its pricing page sends you to Grok's site. The free plan has limited requests, and on the $30 Premium plan and above, other companies' models are billed separately." | https://grok.com/pricing ("Limited Chat requests"; "Third-party models in Grok Build are billed separately" on Premium/Super/Ultra). Old claim "Plus only works with Grok models" is not on the page, removed.
- cursor | watch_out_source | https://cursor.com/pricing -> https://grok.com/pricing | cursor.com/pricing returns HTTP 308 to https://grok.com/pricing (curl-verified).
- pika | watch_out | old -> "The free plan works through credit packs and has no commercial license. The cheapest paid plan (Starter) costs $10 a month, or $8 a month if you pay for a year." | https://pika.art/pricing (Free: "Try all models with credit packs", "Not included: Commercial license"; Starter $10, yearly $8 "Billed annually"). Old "no monthly credits" not stated on page.
- devin | price_from | "$20/month" -> "Free (paid plans from $20/month)" | https://devin.ai/pricing (Free $0/month, Pro $20/month)
- github-copilot | price_from | "$10/month" -> "Free (paid plans from $10/month)" | https://github.com/features/copilot/plans (Free $0, Pro "$10 per month"; no annual price shown)
- google-ai-mode | price_from | "Free" -> "Free (more features and limits with a paid Google AI plan)" | https://support.google.com/websearch/answer/16011537 ("Limits may change based on ... your Google AI subscription plan"; features for "Google AI Pro and Ultra subscribers"). UNSURE how much is paid-only: lead may prefer plain "Free".
- google-ai-mode | watch_out | old -> "It is built into Google Search. Without Search history turned on you can still use it, but you cannot pick up where you left off, and its answers may include mistakes." | same page ("Without this setting enabled, you can still access AI Mode but can't pick up where you left off"; "AI responses may include mistakes"). Removed "without signing in" (not seen on page).
- deepseek | price_from | "Free" -> "Free chat (the API is pay-per-use)" | https://api-docs.deepseek.com/quick_start/pricing (per-1M-token prices)

## Verified, no change
- suno ($10 / $8 annual; free "No commercial rights"), runway ($15 / $12 annual; free 125 one-time credits; credits per second), veo (Flow page: Google AI Plus "$4.99/mo*", "* Prices may vary by market", free "50 daily Google Flow credits"; US sale not separately confirmed), kling (list Standard $10/month; promo "$6.99 first month, then $8.8/month" and "30% off first month" seen on page, NOT published; free tier + watermark removal on paid), whisper, wan-2-2, sd-next, wangp.
- cursor price_from "$8/month": confirmed as Plus at $8 on grok.com/pricing (free $0, Plus $8, Premium $30, Super $100, Ultra $200).

## Open / local checks (GitHub, nothing downloaded)
- wan-2-2: Wan-Video/Wan2.2, Apache-2.0, last push 2026-09-21, no GitHub releases, still public. README: 80GB and 24GB (RTX 4090) lines confirmed. Not quiet. Hosted wan.video (-> create.wan.video/pricing) $10/month confirmed.
- sd-next: vladmandic/sdnext, Apache-2.0, pushed 2026-12-09, latest tag 2026-12-01. README confirms Windows launcher .exe (sdnext-launcher), git clone + webui.sh, Nvidia/AMD/Intel/Apple M1-M2/CPU. Note: card says open_weights false, fine (software, not weights).
- wangp: deepbeepmeep/WanGP (old Wan2GP redirects), license "NOASSERTION" on GitHub (custom WanGP Community License 2.0), pushed 2026-12-07, release manager-v0.1.22 on 2026-12-01. wangp.ai confirms "as little as 6 GB", no sale/hosted without permission.
- screenpipe: screenpipe/screenpipe (link screenpipe.com fine, no change needed), license NOASSERTION, pushed 2026-12-09, release app-v2.7.207 on 2026-12-05.
- whisper: openai/whisper, MIT, last release v20250625 (2025-06-26, about 17 months ago) but last push 2026-08-31 (about 3 months). Going quiet on RELEASES only; flag as note. README has VRAM table (~1GB and up) + ffmpeg + pip install.
- deepseek: deepseek-ai org active (many repos pushed Nov-Dec 2026, MIT). DeepSeek-V3/R1 repos last release 2025-06 (V3.2-Exp pushed 2025-11-18). Privacy policy confirms data stored "in People's Republic of China".
- cursor: acquired by SpaceX (via xAI), app renamed Grok Build; cursor.com home still serves 200. Web search source (unverified by me beyond the redirect): rename on 2026-11-30. The lead should decide about card name/link; I kept id, name and link (link cursor.com/pricing redirects to grok.com/pricing, so it still renders). runs_on_your_computer true and open_weights false left as is.
- github-copilot: runs_on_your_computer true left (editor plug-in); not otherwise checked beyond the plans page.

## Unreachable
none

## Going-quiet notes
whisper (releases only, last release 2025-06-26); none others.

## Promos seen (not published)
taskade "CYBER: 30% off the first year of a yearly plan, ends December 31"; kling "$6.99 first month / 30% off"; screenpipe "Academic discount: 50% off first month"; kling "62% off generation for a limited time". No watch_out contains a promo price.

## Question-page ripples
- completely-free-ai-tools | intro | "Google AI Mode and DeepSeek are both listed with a price of Free." | now listed as "Free (more features and limits with a paid Google AI plan)" and "Free chat (the API is pay-per-use)", so neither is purely free | "Google AI Mode and DeepSeek both have a free version you can use without paying." (also meta_description is fine as written). Lead: consider whether these two still belong on a "completely free" page.
- best-ai-for-writing-code | intro | "Cursor has a free plan with limited AI use for trying it out." | still true (free plan has limited requests); only note that Cursor is now Grok Build | no change needed.
- ai-that-writes-code-for-free | intro | "Cursor has a free plan too, with limited AI use" | still true | no change needed.
- Other pages naming changed ids (ai-that-automates-work-between-my-apps, ai-for-building-my-own-ai-helper, ai-that-keeps-one-art-style, ai-site-with-many-picture-and-video-models, ai-that-is-fun-to-play-with, ai-search-engine, ai-tools-from-google etc.) contain no sentence made wrong by the new facts. "Scenario ... Pro plan at $45 a month" still correct. Pika "you have to buy credits" still consistent.
- filter.ids containing checked ids (no card removed, nothing breaks): ai-that-removes-photo-backgrounds (stockimg-ai), ai-that-turns-a-photo-into-a-video (pika), ai-for-designing-a-flyer-or-poster (stockimg-ai), ai-for-finding-scientific-papers (researchrabbit), ai-that-automates-work-between-my-apps (taskade), ai-tools-from-google (google-ai-mode), ai-for-building-my-own-ai-helper (taskade), ai-that-remembers-what-i-worked-on (screenpipe), ai-that-keeps-one-art-style (scenario), ai-site-with-many-picture-and-video-models (scenario), ai-that-is-fun-to-play-with (pika).

checked: 20/20
