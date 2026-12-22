# Review 01b9 (ag01b9-review, Opus 5.5, 2026-12-22)

VERDICT: SHIP 9/10 (no FIX needed in the 19-card patch; one recommended ADD: perplexity can now be verified, see section "Perplexity")

## Diff check (providers-01b9.json vs providers.json)
- 19 cards, all ids exist, key order unchanged on every card.
- File equals json.dumps(indent=2, ensure_ascii=False)+"\n" (parses, schema kept).
- Changes match recheck-01b9.md exactly, nothing else moved:
  - pixlr: price_from (format only)
  - domoai: price_from (adds annual bracket)
  - magnific: watch_out
  - last_checked -> 2026-12-22 on all 19.
- perplexity correctly absent (worker could not verify $20).

## Live checks (curl with browser UA, all 200 except Midjourney docs 403 on curl; rendered body read in headed Chrome session ag01b9r, profile pw-aiguide-recheck, no sign-in)

Changed cards:
- pixlr: https://pixlr.com/pricing/ body: "Plus / I just need the basics! / $2.49 per month / Save 20% / $1.99 per month"; "Ad-Free"; "80 monthly AI Credits"; "~80 AI images (fast) / ~16 AI images (pro)"; Ultra "From $24.99 per month ... Unlimited free "fast" image generations*" / "* Subject to fair use". New price_from and existing watch_out correct.
- domoai: https://www.domoai.app/pricing. Christmas sale active ("MORE THAN 40% OFF ... Offer ends in 14 days"). Monthly toggle: "Basic $11.05 $13 per month, billed monthly / $11.05 first month · then $13/mo"; Standard "then $42/mo". Yearly toggle: "Basic $7.65 $13 per month, billed annually / $91.80 first year · then $108/yr" ($108/12 = $9). "600 Monthly credits ... (~150 images or ~85 videos)"; Standard "Unlimited Relax generations on supported models"; FAQ "The Basic Plan does not include Relax mode." Sale prices correctly not used. "$13/month (Basic; $9/month billed annually)" correct; watch_out correct.
- magnific: https://www.magnific.com/pricing. Monthly toggle: "Premium ... $20 /month billed monthly / 20K credits per month"; "Plus ... $45 /month ... 45K credits per month"; "Pro ... 112.5K credits / 300K credits ... $110 /month ... 112.5K credits per month"; table "112,500/month". Annual: "$14.50", "$33.75", "$82.50 /month Billed annually". All three cards show "Relax mode / Free generations on 30+ models". "Prices exclude VAT and local taxes." New watch_out is true on the cited page. Note only: the FAQ says Relax mode is "included in Plus, Business, and Pro plans" while the Premium card also lists it; the card wording "Every plan lists Relax mode" is literally what the plan cards show, so it stands. The cut "though it can be slower" was optional (a tooltip says "speed varies with demand"), cut is acceptable. Kling Image 4.0 "Until Dec 25" promo correctly not recorded.

Unchanged paid cards:
- gemini OK. https://gemini.google/subscriptions/ "United States ... Free $0 ... Google AI Plus ... $4.99 per month"; table "Usage limits / Limited".
- grok OK. https://grok.com/pricing "Free $0 /month ... Limited Chat requests"; "Plus $8 /month"; "Premium $30 /month".
- mistral OK. https://mistral.ai/pricing/ (USD) "Free ... Limited messages and web searches."; "Pro ... $14.99 /mo".
- midjourney OK. Docs article (browser): "Monthly Price $10 $30 $60 $120 / Annual Price $96 ($8 / month)"; "Stealth Mode, which keeps your images and videos private, is only available on the Pro and Mega Plans." Note only: the page lists only paid tiers but does not literally say "no free plan" (pre-existing wording, not a ripple of this batch).
- d-id OK. https://www.d-id.com/pricing/studio/ Monthly: "Lite ... $5.9/month", "Pro ... $29/month"; Annual: "$4.7/month / $56 billed annually". Page shows one decimal, so "$5.9"/"$4.7" correctly kept per brief. "D-ID watermark" on Lite; "Commercial use license" on Pro; Trial "$0 / 14-day trial / 3 minutes for Videos".
- clipdrop OK. https://clipdrop.co/pricing (rendered) "Pro 15 US$ per month"; Free "20/24h" on background removal, upscaler x2, cleanup, relight, "Text Remover 50/24h"; text to image, uncrop, replace background blank on Free; Pro "High Resolution", "Image Upscaler x16".

## Perplexity
YES, the $20 monthly price is visible on an official Perplexity page body (rendered in browser):
- URL: https://www.perplexity.ai/help-center/en/articles/12167980-using-the-connector-for-slack
- Quote: "Our plans start at: Perplexity Pro: $20/month or $200/year / Perplexity Max: $200/month or $2,000/year"
- https://www.perplexity.ai/hub/pricing (no monthly toggle) shows "$17 /month when billed annually" for Pro and Free "Good for limited daily usage".
So the existing card is fully correct: price_from "$20/month ($17/month billed annually)", watch_out and watch_out_source unchanged.
Recommended ADD (lead's choice): include perplexity in the merge with only last_checked "2026-12-22"; no other field changes. (Minor note: $200/year is $16.67/month; the pricing page rounds to $17, which the card uses.)

## Question-page ripples
Confirmed none. Searched all 94 questions (every field incl. filter.ids) for pixlr, domo, magnific, freepik:
- pixlr: 0 hits.
- domoai: filter.ids of ai-that-turns-a-photo-into-a-video and ai-that-puts-a-character-in-a-video; intro "its Basic plan includes character-to-video, but it has no free plan and starts at $13 a month" still true (Basic: "Character to Video: 5s & 10s").
- magnific: paid-ai-image-generator intro ("bundles image, video, music, and voice tools ... None of them has a free plan") and ai-site-with-many-picture-and-video-models (filter.ids + intro "no free plan") still true. No page mentions Relax mode or credit counts.
No changed card changes free_tier or a filterable field.

## Not re-checked by me
autogpt, stability-matrix, dyad, ltx-2, local-deep-research, magenta-realtime, bolt-diy, llama, qwen, stable-diffusion (GitHub/model-page notes). Worker's notes stand, unverified by me.

## Browser
Session ag01b9r: `close` reported "not open", so I killed only my own ag01b9r daemon (pid 13933) and its Chrome child (13957). `pgrep -f pw-aiguide-recheck` then printed nothing (exit 1).
