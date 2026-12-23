# recheck-01ba (2026-12-23, worker ag01ba, Sonnet 5.5)

## Changed fields
- viggle | price_from | "Free (Pro $9.99/month, or $7.99/month billed annually)" -> "Free (Pro $9.99/month; $7.99/month billed annually)" | https://viggle.ai/pricing "Pro Was $9.99 $7.99 /month" (Monthly/Yearly -20%)
- viggle | watch_out | "...access to all models needs the Pro Plus plan at $19.99/month." -> "...using every model, including Seedance, needs the Pro Plus plan at $19.99/month." (rest of sentence unchanged) | https://viggle.ai/pricing Pro: "All models except Seedance"; Pro Plus: "Access to all models"; table Seedance: Free -, Pro -, Pro Plus Yes. Reason: old wording implied Pro lacked most models; only Seedance is Pro Plus only.
- klangio | price_from | "Free (Pro $19.99/month, or $8.33/month billed annually)" -> "Free (Pro $19.99/month; $8.33/month billed annually)" | https://klang.io/pricing/ "Pro $19.99 / $8.33 /month Billed annually"
- base44 | price_from | "Free (Starter $20/month, or $16/month billed annually)" -> "Free (Starter $20/month; $16/month billed annually)" | https://base44.com/pricing Starter $20 monthly view, $16 "Billed annually"
- chatbox | price_from | "Free (Lite plan $3.99/month, or $3.50/month billed annually)" -> "Free (Lite plan $3.99/month; $3.50/month billed annually)" | https://chatboxai.app/en/pricing Lite $3.99 monthly, $3.50 annually
- lobehub | price_from | "Free (Plus plan $20/month, or $18/month billed yearly)" -> "Free (Plus plan $20/month; $18/month billed yearly)" | https://lobehub.com/pricing Plus "$18 /month $216 / Year"; comparison "$20.0 Month"
- anara | price_from | "Free (Plus plan $10/month, or $8/month billed annually)" -> "Free (Plus plan $10/month; $8/month billed annually)" | https://anara.com/pricing Plus "$10 / month / seat, billed monthly"; Yearly tab "$8 ... billed yearly"
- brave-search | price_from | "Free (ad-free Search Premium $3/month, or $2.50/month billed annually)" -> "Free (ad-free Search Premium $3/month; $2.50/month billed annually)" | https://account.brave.com/?intent=checkout&product=search (checkout linked from https://search.brave.com/help/premium) "Annual $2.50/month ($29.99/year); Monthly $3.00/month"
- devin | price_from | "Free (paid plans from $20/month)" -> "Free (Pro plan $20/month)" | https://devin.ai/pricing "Pro $20 per month" (Max $200, Teams $80)
- github-copilot | price_from | "Free (paid plans from $10/month)" -> "Free (Pro plan $10/month)" | https://github.com/features/copilot/plans "Pro $10 USD per user / month" (Pro+ $39, Max $100)
- all 20 | last_checked | -> "2026-12-23"

watch_out_source: none added or changed (every card already had one; the ones re-seen on their page this run: elevenlabs, suno, runway, cursor, veo, google-flow, pika, kling, devin, github-copilot, viggle, klangio, base44, chatbox, lobehub, anara, brave-search, ecosia, whisper). flux's source (HF FLUX.2-klein-4B page) was only confirmed to exist with Apache-2.0 tag via the HF API, not re-read for the "strong graphics card" sentence; flagged unverified-but-unchanged.

## Verified, no field change (besides last_checked)
- elevenlabs: Free 10k credits/month; Starter $6/month, $5/month yearly ($1 first-month promo seen on page, not published).
- suno: Pro $10 ($8 annual); free "No commercial rights".
- runway: Standard $15 ($12 annual); free 125 one-time credits.
- google-flow, veo: Google AI Plus $4.99/mo (flow.google.com/about and gemini.google/subscriptions both show $4.99 per month; "Prices may vary by market"; 50 daily credits free; 1080p upscaling starts at AI Plus). Cards consistent.
- ecosia: Starter $7.99, Pro $14.99, rendered page shows no annual rate, so none added. Free plan "Create an account", daily limits on file uploads and Think longer mode.
- cursor: cursor.com/pricing redirects to grok.com/pricing; cheapest paid plan is named "Plus" at $8/month; Premium $30 says "Third-party models in Grok Build are billed separately". Card text unchanged.
- kling: Standard list $10/month ($6.99 first-month promo, "Then $8.8/month" shown); recorded list price $10, promo not published.
- pika: Starter $10 monthly, $8 annual; Free plan is credit packs, no commercial license. Note: "Free until Jan 1" Fish Audio promo on paid plans, not published. free_tier stays false (page lists a Free plan with 0 monthly credits, credit packs only; unchanged judgment from earlier batches, lead may reconsider).
- Open-source checks (note only, not downloaded): whisper (openai/whisper): MIT, not archived, last release v20250625 on 2025-06-26 (about 18 months ago), last commit 2026-08-31, repo still up. Release is older than 12 months but commits are not, so not "going quiet" by commit; noted. flux: black-forest-labs/flux (FLUX.1 inference) Apache-2.0, last push 2025-07-31, no GitHub releases; flux2 repo last commit 2026-03-12, Apache-2.0, no releases; Hugging Face org still active (FLUX.1 repos modified 2026-11-19, new model flung-8b 2026-12-04, FLUX.2-klein-4B Apache-2.0 modified 2026-02-24). Not archived, still downloadable. No "going quiet" flag. bfl.ai/pricing shows per-image API prices (usage-based) so flux price_from stays.
- chatbox: Free 10,000 points daily, Work Mode "Trial only", Lite/Pro/Pro+ $3.99/$19.99/$39.99 monthly.
- Winter sale banner on klangio ("30% OFF") and Kling first-month discounts: list prices recorded only.

unchanged: flux, elevenlabs, google-flow, ecosia, suno, runway, cursor, whisper, veo, pika, kling (content), plus format-only changes above.
unreachable: none (ecosia.org returns 403 to curl but renders in real Chrome; verified there).
checked: 20/20

Browser cleanup: session ag01ba closed; `pgrep -f pw-aiguide-recheck` printed nothing.

## Question-page ripples
None. Changed content facts: viggle watch_out only (models/Pro Plus) and plan-name text in price_from for the eight others. Searched data/questions.json (title, meta_description, intro, seo_title, filter.ids) for all 9 changed ids/names. Pages mentioning them: ai-for-short-videos-tiktok-reels, ai-that-puts-a-character-in-a-video, ai-that-is-fun-to-play-with (viggle); one-app-for-many-ai-chatbots (chatbox, lobehub); ai-that-keeps-what-i-type-private, ai-search-that-shows-its-sources, ai-that-summarizes-a-web-page, ai-built-into-my-web-browser (brave); ai-for-finding-scientific-papers (anara); the Copilot coding pages (github-copilot). None state a price, annual rate, plan name or model-access claim that the new text contradicts (viggle's pages say only "free credits that refresh every day", which the page still shows; Copilot/Cursor pages say "free plan", still true). No filter entries affected (no id added or removed).
