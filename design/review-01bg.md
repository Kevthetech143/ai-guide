# Review of batch 65 (01bg), 2026-12-29

Reviewer: ag01bg-review (Opus 5.5, fresh, did not do the work).

Verdict: FIX (two small watch_out additions, both from the worker's own going-quiet notes). Score: 8/10.

Patch diff against providers.json (HEAD 2f41e7b): only last_checked moves to 2026-12-29 on all 20 cards; no other field differs. File equals json.dumps(indent=2, ensure_ascii=False)+"\n". The worker's facts held on every card I re-opened. The deduction is for leaving the two going-quiet facts out of the card as notes only, when the task asked for the wording, and for wording on automatic1111 that points readers to the wrong date (see below).

## Spot-checks (9 of 20, own pages, rendered in real Chrome session ag01bg-review unless noted)

- boomy | OK | https://boomy.com/pricing: "CREATOR 33% off$14.99/mo $9.99 /mo"; Free "25 song saves No downloads No commercial use"; Creator "25 WAV downloads per month". price_from "$14.99/month" is the list price. The $9.99 promo is not published, which is correct (01a2 rule). Note: the same 33% off has been on this page since at least batch 016e, so it is a long-running sale. The rule still says list price, so no change.
- fish-audio | OK | https://fish.audio/plan/: switch "Billed yearly" on: Plus "$5.50 $15 / month First year 50% off · $66 billed yearly". Switch off (monthly): Plus "$7.50 $15 / month First month 50% off". The list price is $15/month, a holiday promo ("Holiday Sale: 50% off all Creator plans") is not published, and no per-month yearly figure is printed without the promo, so no bracket. Correct. watch_out: "Audio made on the free plan is for personal, non-commercial projects only" and "Unused minutes do not roll over to the next month" (the Free card's "Commercial use" line is struck through). Holds.
- photoroom | OK | https://www.photoroom.com/pricing: Monthly view "$12.99"; Yearly view "$12.99 [struck] $7.50 Per month, billed yearly"; Pro "8,000 AI credits • 1,000 exports", "Not included: Video for ads and product pages"; compare table "AI Fashion Models 4K Pro: Not included", Ultra "4K images + HD video". The pricing page has no free plan. Photoroom's own help page (curl 200, dated November 9, 2026) https://help.photoroom.com/en/articles/6976012-what-are-photoroom-s-plans says: "There is a Free plan and four paid plans: Pro, Max, Ultra, and Enterprise. The Free plan has limited features ... It is for personal, non-commercial use only." So free_tier true holds. watch_out is only about Pro, and all of it is on the pricing page, so watch_out_source should stay on the pricing page. No move.
- replicate | OK | https://replicate.com/pricing: flux-dev "$0.025 / output image", flux-1.1-pro "$0.04 / output image". https://replicate.com/docs/topics/billing: "You can run select models on Replicate for free, but after a bit you'll be asked to set up billing." Holds.
- tavily | OK | https://www.tavily.com/pricing: Researcher "Free / month ... 1,000 API credits / month No credit card required"; "Pay As You Go $0.008 / credit"; "Project $30 / month". Body text: "plug in your API key to start making calls". Holds.
- iask-ai | OK | https://iask.ai/pricing and https://iask.ai/pro both land on https://iask.ai/. Home: "iAsk AI is a free question AI search engine". There is no price or Pro plan anywhere in the rendered home page. The card holds.
- goose | OK, no link change | gh api repos/block/goose resolves to aaif-goose/goose (Apache-2.0, v1.64.0 published 2026-12-17, last push 2026-12-29, not archived). The card link is https://goose-docs.ai (200), which is the repo's own listed homepage, not a GitHub URL. So nothing points at block/goose (a grep of data/ found no block/goose link). watch_out_source https://goose-docs.ai/docs/getting-started/providers (200): "you must first download a model", "Requires a ChatGPT Plus/Pro subscription", "active Claude Code subscription". Holds.
- automatic1111 | FIX (watch_out) | https://github.com/AUTOMATIC1111/stable-diffusion-webui: "install python and git", "4GB video card support", "reports of 2GB working" all present. gh api: AGPL-3.0, not archived; releases/latest v1.10.1 "created_at 2024-07-27, published_at 2025-02-09"; the default branch master's last commit is 82a973c "changelog" 2024-07-27. The repo page shows "Jul 27, 2024" as the latest commit. Only the dev branch got small install fixes (last 2026-03-02). The worker's "no new release since February 2025" is misleading: February 2025 is only when the release entry was re-published. The software itself is from July 2024. Reworded below.
- orpheus-tts | FIX (watch_out) | https://github.com/canopyai/Orpheus-TTS: "No releases published"; latest commit "Dec 5, 2025" (e64661f, a PyPI fix; the commit before that was 2025-05-06); Apache-2.0, not archived; "research preview" and "pip install orpheus-speech" present. The worker's proposal is accepted, written as its own sentence so it does not run on from the languages clause.

Price rules checked on all 9: monthly first; per-month yearly figure only where printed (photoroom "$7.50 Per month, billed yearly"); list prices, no promos published (boomy, fish-audio). photoroom keeps "billed yearly" because the field was not touched for a real reason.

## Exact fixes

1. id automatic1111, field watch_out, new full value:
   "You must install Python and git first; the guide lists support for 4GB video cards (some reports of 2GB working). The main version has not been updated since July 2024."
   Source: https://github.com/AUTOMATIC1111/stable-diffusion-webui (watch_out_source unchanged). Quote: the latest commit on the page shows "82a973c · Jul 27, 2024" ("changelog"), and the Releases box shows "1.10.1 Latest". gh api repos/AUTOMATIC1111/stable-diffusion-webui/commits?per_page=1 gives 2024-07-27T12:49:39Z.

2. id orpheus-tts, field watch_out, new full value:
   "There is no app to click: you install it with Python commands and run it as code. The main models are English; other languages are only a research preview. The project has not been updated since December 2025."
   Source: https://github.com/canopyai/Orpheus-TTS (watch_out_source unchanged). Quote: "No releases published"; latest commit "Dec 5, 2025". gh api repos/canopyai/Orpheus-TTS gives pushed_at 2025-12-05T19:01:02Z, and releases/latest gives 404.

All other fields and the other 18 cards: ship as the worker wrote them.

## Question-page ripples

I searched data/questions.json (title, intro, meta_description, filter.ids) for automatic1111 and orpheus-tts.
- automatic1111: no mentions, and not in any filter.ids.
- orpheus-tts: ai-that-copies-a-voice (in filter.ids; intro "Orpheus TTS and F5-TTS run on your own computer and need Python, a programming tool"; meta_description lists Orpheus TTS) and ai-text-to-speech-on-my-computer (intro "Orpheus TTS can add feelings like laughing or sighing"). None of these says the project is active or up to date, so the new sentence makes none of them wrong. No ripples.

## Notes, no change asked

- fish-audio: open_weights true stays. gh reports the fish-speech license as NOASSERTION (Fish Audio's own community/research license), and the latest GitHub release is v1.5.1 from 2025-05-31, though the repo got a push on 2026-12-07. Worth one line on the card some day if the lead wants the license called out.
- boomy: the "33% off" has run for months. If it never ends, the lead may one day decide $9.99 is the real price. For now the rule says list price.
- Browser: session ag01bg-review closed; `pgrep -f pw-aiguide-review` printed nothing (exit 1).
