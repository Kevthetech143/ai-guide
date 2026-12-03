# Recheck 01a3 (batch 42, 20 oldest cards), 2026-12-03

Rung: Sonnet 5.5, fit for a read-and-compare job. Tools: WebFetch, playwright-cli (real Chrome, new profile pw-aiguide-recheck), gh api (read-only metadata, nothing downloaded).

## Changes
- qodo | watch_out | "$30/month buys 2,000 credits (about 14 reviews a month); about 29 reviews costs $60/month. 14-day free trial, no card needed; free only for open-source projects" -> "$30/month buys 2,000 credits (about 19 reviews a month); extra reviews cost $0.015 per credit, up to a limit you set. 14-day free trial, no card needed; no permanent free plan, but qualified open-source projects can apply for free access" | https://www.qodo.ai/pricing/ : "~19 PR reviews 2,000 credits"; "$.015 per credit"; "We don't offer a permanent free tier"; "Qualified open source projects can apply". The old "$60 = 29 reviews" figure is not on the page any more (the page shows "$30 $60 $240" pack figures with no review counts), so it was dropped.
- consensus | watch_out | "$20/month is the monthly price ($12/month if you pay for a year). Pro includes 15 Deep reviews a month; the Free plan gets 10 Pro messages and up to 3 Deep reviews a month." -> "$20/month is the monthly price ($12/month if you pay for a year). The Free plan has limited use; Pro gives you more use and more of the higher-effort analysis." | https://consensus.app/pricing/ : Free "Limited usage"; Pro "Everything in Free, with expanded usage"; Monthly toggle $20/mo, Annual toggle $12/mo ($144 annually). The 15 / 10 / 3 counts are no longer on the page.
- consensus | good_for | "...with unlimited Pro messages." -> "...with more usage on the paid plans." | same page: no "unlimited" claim; Pro = "expanded usage".
- ace-studio | price_from | "$20.73/month (Artist list price, billed yearly; the page currently shows a 20% holiday discount)" -> "$20.73/month (Artist; sold billed yearly)" | https://acestudio.ai/pricing/ : "$16.58/mo. 20% OFF $20.73 Billed yearly" (SUBSCRIBE tab shows the same, no monthly-billing option). Promo mention removed; list price kept.
- photoroom | price_from | "$12.99/month (Pro, billed monthly)" -> "$12.99/month (Pro; $7.50/month billed yearly)" | https://www.photoroom.com/pricing : Pro "$12.99 $7.50 Per month, billed yearly". Monthly-first with the annual rate in brackets.
- gpt-researcher | watch_out | "...each deep research run takes about 5 minutes." -> "...each deep research run takes about 7 to 12 minutes and costs about $1.30 in AI fees." | https://github.com/assafelovic/gpt-researcher README: "Takes ~7-12 minutes per deep research"; "Costs ~$1.30 per deep research with the default models".
- all 20 | last_checked | -> 2026-12-03

unchanged (facts re-verified, only date moved): mureka-ai, musicgen, pieces, replicate, soundraw, tabby, tavily, vocal-remover, andi, automatic1111, fish-audio, fooocus, iask-ai, orpheus-tts, recraft-ai
unreachable: none (vocalremover.org returns 403 to curl but renders in real Chrome; link OK)
checked: 20/20

## Verification notes (what was seen, where)
- mureka-ai: Monthly toggle Pro $10, Premier $30; yearly Pro $8 ($96), Premier $24 ($288). Free "4 songs, daily"; Pro "500 songs, monthly", audio download "MP3" on Pro and "MP3, WAV" on Premier, stems on Premier. Watch_out holds.
- musicgen: HF page "Code is released under MIT, model weights are released under CC-BY-NC 4.0"; weights downloadable. GitHub facebookresearch/audiocraft: MIT, no tagged releases, last push 2026-03-03 (9 months; not yet 12).
- pieces: Pro $18.99 monthly, "Save 25% yearly"; "No. When you open the app you'll be prompted to select a plan"; 7-day trial, card required on Pro; "Capture across your apps and websites".
- replicate: flux-dev $0.025, flux-1.1-pro $0.04 per image; billing doc "You can run select models on Replicate for free, but after a bit you'll be asked to set up billing."
- soundraw: Creator $16.99 / $11.04, Starter $29.99 / $19.49, Pro $35.99 / $23.39; Creator mp3, Starter mp3, Artist Pro mp3+wav+stems. No Free plan row on the pricing page (all "Paid Plans"); free_tier left true as before, lead may want to check (unverified whether free generating/listening counts).
- tabby: GitHub TabbyML/tabby, Apache-2.0 outside the ee/ folder (ee/ has its own license), newest stable release v0.32.0 on 2026-01-25 (latest pre-release next-alpha 2026-02-09), last commit 2026-06-30. Release is ~10 months old, commits ~5 months: watch, not yet "going quiet". No paid pricing page found (tabbyml.com/pricing 404; homepage only "Contact us"). Link repoint, price Free, self-host watch_out all hold.
- tavily: Researcher free 1,000 credits; Pay As You Go $0.008/credit; Project $30/month 4,000 credits.
- vocal-remover: Free 10 min/day, 8-min files; Month US$12.95 = 300 min/day, 25 min files; Year US$99 = 500 min/day. Confirmed.
- andi: consumer search loads with no sign-in, ad-free text on page. Terms (https://andiai.com/legal/terms-of-service) 9.1 "AI-generated content may have errors". CAUTION: the same terms say "Some features require payment" / "Paid Plans" and "rates posted on andisearch.com/pricing", but that URL shows no prices, so I could not verify any consumer paid plan. price_from "Free" kept; lead may want to decide.
- automatic1111: AGPL-3.0, newest release v1.10.1 on 2025-02-09 (confirmed), last push 2026-03-02 (9 months). README: "4GB video card support (also reports of 2GB working)", "you still must install python and git". Watch: quiet, not yet 12 months since a commit.
- fish-audio: Free $0 (8,000 credits); Plus list $15/month; Pro $100/month. Page has a Black Friday banner ("50% off your first year on annual plans", Plus shown $5.5, offer expires in ~1.8 days): promo not published. Annual list price for Plus is unclear while the promo shows, so price_from left "$15/month (Plus)". FAQ: free plan personal, non-commercial only; credits reset monthly, unused do not roll over. Fish Speech repo: license NOASSERTION (research license), v3.0.0-beta 2026-10-13, last push 2026-11-14. Active.
- fooocus: GPL-3.0, newest release v2.5.5 on 2024-08-12 (confirmed), last push 2025-12-01 (about 12 months): GOING QUIET (note only). README: "Limited Long-Term Support (LTS) with Bug Fixes Only", "4GB Nvidia GPU memory and 8GB system memory", "40GB free space".
- gpt-researcher: Apache-2.0, v3.8.0 on 2026-11-09, last push 2026-11-28. Active. Python 3.12+ and OpenAI + Tavily keys per README.
- iask-ai: pricing URL redirects to home; home calls itself "a free question AI search engine"; nav has no pricing. Watch_out holds.
- orpheus-tts: Apache-2.0, no tagged releases (confirmed), last push 2025-12-05 (about 12 months): GOING QUIET (note only). Models still on Hugging Face (canopylabs/orpheus-3b-0.1-ft). README: English main models, multilingual "research release", `pip install orpheus-speech`.
- photoroom: Pro 8,000 credits / 1,000 exports; Video, 4K not in Pro. Free plan: pricing page shows only "Start free trial", but Photoroom help center says a Free plan exists (limited, personal use); sources disagree, free_tier left true.
- recraft-ai: monthly toggle Basic $12, Pro $20; annual Basic $10 ($120), Pro $16; Free "3 generations per style per day", "All images are public", "No commercial use"; Basic 1,000 credits. Annual -20% is the standing price (no BF text on page).
- Promos seen and NOT published: fish-audio BF 50% first year; ace-studio BLACK FRIDAY 20% off / holiday discount. recraft: no promo seen.

## Question-page ripples
Searched data/questions.json (intro, meta_description, title) for Qodo, Consensus, ACE Studio, Photoroom, GPT Researcher. No sentence is made wrong by the changed facts:
- ai-for-finding-scientific-papers | intro | "Consensus answers from peer-reviewed papers, and Elicit builds evidence tables..." | still true (no mention of "unlimited" or counts) | none needed
- ai-that-sings-in-another-voice | intro | "Jammable and ACE Studio have no free plan..." | still true (no free plan on ACE page) | none needed
- ai-that-researches-a-topic-and-writes-a-report | intro | "GPT Researcher and Local Deep Research write cited reports, but you set them up yourself." | still true | none needed
- Qodo and Photoroom price lines: no price/credit sentences found on any page.
