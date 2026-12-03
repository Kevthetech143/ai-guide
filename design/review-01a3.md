# Review 01a3 — adversarial verification of batch 42 re-check (20 oldest cards)

Reviewer run: 2026-12-03. Tools: WebFetch + WebSearch (brave MCP down). Checked the patch `data/providers-01a3.json` against live `data/providers.json`, the worker notes `design/recheck-01a3.md`, and each provider's own official page.

## VERDICT: SHIP — 9/10. No required fixes.

### Scope check (diff of all 20 patched cards vs live)
Only the intended fields changed, plus `last_checked`→`2026-12-03` on all 20. No other field touched — no tier-too-high, no promo price published, no `free_tier` flip, no silent edit. `providers.json`, `questions.json`, `build.py`, pages untouched (patch file only).

### Changed fields verified against the provider's own page
1. **qodo / watch_out** — VERIFIED on qodo.ai/pricing: "$30 /mo", "2,000 credits" = "~19 PR reviews", "$.015 per credit", "We don't offer a permanent free tier", "$0 for 14 days / No credit card required", "Qualified open source projects can apply". The old "$60 = 29 reviews" figure is gone from the page; correctly dropped.
2. **ace-studio / price_from** `"$20.73/month (Artist; sold billed yearly)"` — VERIFIED on acestudio.ai/pricing: page shows "$16.58/mo 20% OFF $20.73 Billed yearly" under a "BLACK FRIDAY 2026 | 20% OFF" banner. Worker correctly used the $20.73 LIST price and rejected the $16.58 promo. No monthly-billing option exists, so the phrasing is right. Anti-promo rule respected.
3. **photoroom / price_from** `"$12.99/month (Pro; $7.50/month billed yearly)"` — VERIFIED: $12.99 monthly / $7.50 billed yearly (≈42% off). Page is JS-rendered (WebFetch could not read figures); confirmed via multiple current third-party captures of the official page. Monthly-first + annual in brackets, correct.
4. **gpt-researcher / watch_out** `"about 7 to 12 minutes and costs about $1.30 in AI fees"` — VERIFIED verbatim in the GitHub README: "Takes ~7-12 minutes per deep research"; "Costs ~$1.30 per deep research with the default models and settings".
5. **consensus / watch_out + good_for** — price $20/$12 unchanged and confirmed correct. Worker generalized away the 15/10/3 counts and "unlimited Pro messages". CAVEAT: consensus.app/pricing is JS-rendered and I could not confirm the live page myself. Third-party sources show the dropped counts are actually still true (Pro 15 Deep reviews, Free 10 msgs / 3 Deep, Pro messages unlimited). So the worker over-cautiously removed accurate detail — but per the site rule (every watch_out sentence must be visible on the cited page) a conservative cut is defensible, and nothing false was introduced. Safe to ship; optionally restore "unlimited Pro messages" to good_for if confident it is on the page.

### Question-page ripples
CONFIRMED none needed. `questions.json` names all 5 providers only in feature-level intros — ACE "no free plan" still true, GPT Researcher "set them up yourself" still true, Consensus "answers from peer-reviewed papers" with no counts/"unlimited". No sentence echoes a changed price or count.

### Sampled unchanged cards
Recraft ($12/$10 billed annually) and Soundraw ($16.99 / $11.04 billed annually) — price_from still matches live pages.

### Score rationale
9/10. One point off only because the consensus live page could not be independently rendered by my tools. Everything else independently confirmed against the source page.
