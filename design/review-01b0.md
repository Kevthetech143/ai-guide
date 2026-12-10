# Review — batch 49 recheck (ai-guide-01b0) — 2026-12-10

Reviewer: Opus 5.5 (independent, fresh context). Site HEAD c965d6c.

## Verdict: FIX — 8/10

Nine of the ten field changes are correct and well sourced. One is not: the Hailuo annual figure includes a discount stacked on the yearly rate. Fix that one value and the batch can merge.

Diff check: I diffed providers-01b0.json against the live providers.json myself. Exactly the 10 claimed field changes plus `last_checked` differ. Nothing undeclared.

## Issues (id | field | problem | my source | suggested value)

1. **REQUIRED** — hailuo | price_from | `$8.40/month billed annually` is a discounted price. With the Monthly toggle, the live page shows Standard `$14.99` struck through, `30% OFF`, `$10.50 billed monthly`. With Yearly: `$14.99`, `44% OFF`, `$8.40`, `$100.80 billed yearly`. $8.40 = 14.99 x 0.70 x 0.80, so it is the 30% discount stacked on the yearly saving. The page never shows a yearly price without the discount, and the 30% has no end date stated. Under the house rule (regular list price only), the $8.40 can't be published. The page header also says "From $9.99/mo", which matches neither card. | https://hailuoai.video/subscribe (read in headed Chrome, toggles clicked, 2026-12-10) | `"$14.99/month"` (revert to the old value; no regular yearly rate is published)
2. optional, existing problem, not in this diff — manus | watch_out_source | it is `null`, which breaks the rule that every watch_out has a cited source. Prices are confirmed: Pro $20 monthly, $17/month billed yearly. | https://manus.im/pricing | `https://manus.im/pricing`, or a Manus help page about credits
3. optional — ai-for-making-logos intro | The worker's suggested wording adds a new claim: "including putting readable words inside a design" for Firefly/Canva. No source backs it. | — | see Ripples below

No promo leaks elsewhere. I read providers-01b0.json itself:
- ideogram uses $20 / $16 (the only discount text on its page is the standard "Up to 20% off" yearly toggle).
- microsoft-copilot uses $9.99 / $8.33 ($99.99/yr). The live page shows "Originally starting from $99.99 now starting from $69.99 /first year" and "$9.99 ... now $6.99 /first month", with "Limited-time offer". Neither $69.99 nor $6.99 appears anywhere in the card.
- heygen $24 is the standard "2 months free" yearly rate.
- luma $25 is the standard "Save up to 20% with yearly" rate.
- leonardo $10 is the standard "Up to 20% off" Pay Yearly rate.

## Independent spot-check of all 20 ids (all reached)

| id | result | how checked |
|---|---|---|
| ideogram | OK (free_tier, price, watch_out) | WebFetch: FAQ + pricing |
| kimi | OK: Plus $19 monthly / $15 yearly ($180); Free tier $0 | browser |
| mindstudio | OK: no free plan, Individual $20/$16 + usage, "Legacy MindStudio plans", Remy $99 after a 30-day trial | WebFetch |
| wondercraft | OK: 150 credits, 720p; Creator $25, or $21 with "2 months off" yearly | WebFetch |
| hermes-agent | OK: old URL returns 301 to https://hermesagent.com/ (curl); Free = free models only, no hosted tools; Plus $20; MIT | curl + WebFetch |
| rork | OK: 35 credits/mo, max 5/day; $20 = 100 credits + 1h; $200 = 1,000 credits + 10h | WebFetch |
| openclaw | OK: "no OpenClaw subscription", "no paid version", MIT, you bring the model | WebFetch |
| qwant | OK: watch_out matches the help article (not every search; rollout by region/language) | browser |
| reddit-ai-search | OK: 10/week logged out, 50/day logged in, 100/day Premium; 6 languages | browser |
| udio | OK: 100/mo, 10/day, 3 full songs/day; Standard $10 / $8 ($96) | browser |
| manus | OK on price (Pro $20 / $17 yearly); source field is null (issue 2) | browser screenshots |
| replit | OK: "As of November 2026, the Starter plan is no longer available to new builders", 3-day Core trial; Core $20 / $18 | WebFetch |
| ollama | OK: Pro $20 / $200 per year = $16.67; local use "always unlimited" | WebFetch |
| leonardo | OK: Essential $12 monthly / $10 Pay Yearly; free has 150 tokens/day, Private Generations "-" | browser (both toggles) |
| canva-ai | OK: Pro US$18 monthly / US$144 per year | browser (both toggles) |
| heygen | OK: Creator $29, FAQ "$24/month if you pay annually"; free 3 videos/mo with watermark | WebFetch |
| luma | OK: Plus $30 / $25 ($300 yearly); no free plan listed | WebFetch |
| hailuo | **FIX** (issue 1); watch_out ("one-time trial credits") confirmed | browser (both toggles) |
| murf | OK: Studio Creator $29 monthly / $19 yearly ($228); free has "No Downloads", "No Commercial Rights" | browser (both toggles) |
| microsoft-copilot | OK: regular $9.99 / $99.99 used, promo excluded | WebFetch |

Browser session (rv01b0, profile ~/.config/pw-aiguide-review-01b0) was closed. `pgrep -fl "pw-aiguide-review-01b0|rv01b0"` returned nothing.

## Ideogram free_tier: I agree with `false`

The FAQ quotes are real (checked myself): "Not for new accounts." / "Accounts created since November 26, 2026 start without free credits; older free accounts keep a weekly allowance." / "New accounts can buy pay-as-you-go credits from $10".

Someone reading the guide today can't get free image credits, so `true` would mislead them. The grandfathered allowance is already covered in the new watch_out, so no extra note is needed.

Two other sentences in the new watch_out are also backed by the cited FAQ: "On the free plan, images you generate are public" and "On Pay as you go, Plus, Pro, Team and Enterprise, new images stay private until you publish them".

Small note: the FAQ footer says "last reviewed on November 15, 2026", earlier than the Nov 26 cutoff date. This is the vendor's own inconsistency and doesn't block the merge.

## Ripples (checked against the live data/questions.json)

- **free-ai-image-generator intro**: I agree with the worker. Ideogram is out of the post-merge filter list (I recomputed it). Use: "Adobe Firefly, Canva AI, Stable Diffusion, and Flux all make pictures from words for free. For the easiest start, try Canva AI or Adobe Firefly — no setup needed." The meta_description doesn't name Ideogram and needs no change.
- **ai-for-making-logos intro**: I disagree with the worker's wording, because it adds an unsourced text-rendering claim for Firefly/Canva. Use: "Adobe Firefly and Canva AI have free plans that work well for quick logo ideas and mockups." If the lead wants Ideogram kept for its text strength, it would need to move out of the free framing, e.g. add: "Ideogram is unusually good at putting readable words inside a design, but new accounts now have to pay." That second sentence is optional. Ideogram drops out of this page's filter either way (the post-merge filter list now begins with adobe-firefly and canva-ai).
- **ai-for-making-logos meta_description**: I agree with the worker: "The best AI logo makers in plain language: Adobe Firefly and Canva AI, with free plans and official links."
- Other pages that name Ideogram (easiest-ai-image-generator, ai-for-designing-a-flyer-or-poster) make no claim that it's free, so they can stay as they are.
