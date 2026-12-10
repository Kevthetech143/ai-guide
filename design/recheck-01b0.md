# Recheck batch 49 (ai-guide-01b0) — 2026-12-10

20 oldest provider cards re-verified against each provider's own official pricing/download page (rendered body text, not meta/JSON-LD tags).

## Changes (verbatim)

- **ideogram** | `free_tier` | `true -> false` | https://ideogram.ai/features/faq/ | "Accounts created since November 26, 2026 start without free credits; older free accounts keep a weekly allowance." New signups get zero free credits; only pre-existing accounts keep any allowance. Judgment call, flagged for lead review (not a trivial field flip).
- **ideogram** | `price_from` | `"$20/month ($15/month billed annually)" -> "$20/month ($16/month billed annually)"` | https://ideogram.ai/pricing | "On yearly billing, Plus costs $16 per month, $192 billed annually."
- **ideogram** | `watch_out` | old sign-in-gating wording -> new wording about the Nov 26, 2026 free-credit cutoff | https://ideogram.ai/features/faq/ | the Google/Apple/Microsoft sign-in-gated-credits claim was not found anywhere on the live FAQ; replaced with the verified cutoff-date fact, same voice.
- **hermes-agent** | `link` | `https://hermes-agent.nousresearch.com/ -> https://hermesagent.com/` | https://hermes-agent.nousresearch.com/ | old URL now 301-redirects to the new canonical site.
- **hermes-agent** | `watch_out_source` | `https://hermes-agent.nousresearch.com/ -> https://hermesagent.com/` | same redirect as above.
- **leonardo** | `price_from` | `"$12/month" -> "$12/month ($10/month billed annually)"` | https://leonardo.ai/pricing/ | Essential plan: "$12/month" (Pay Monthly) vs "$10/month" (Pay Yearly, "Up to 20% off"). Old value was missing the annual figure (house format requires it).
- **heygen** | `price_from` | `"$29/month" -> "$29/month ($24/month billed annually)"` | https://www.heygen.com/pricing | FAQ: "the Creator plan costs $29/month (or $24/month if you pay annually)"; confirmed again via the live Yearly toggle showing "$24 / mo".
- **luma** | `price_from` | `"$30/month" -> "$30/month ($25/month billed annually)"` | https://lumalabs.ai/pricing | Yearly toggle shows "$25/month" with "$300 billed yearly" beneath it.
- **hailuo** | `price_from` | `"$14.99/month" -> "$14.99/month ($8.40/month billed annually)"` | https://hailuoai.video/subscribe | Standard plan: "$14.99 /month" with "$100.80 billed yearly" shown directly beneath ($100.80 / 12 = $8.40/month).
- **microsoft-copilot** | `price_from` | `"$9.99/month" -> "$9.99/month ($8.33/month billed annually)"` | https://www.microsoft.com/en-us/copilot/solutions/individuals | regular (non-promo) annual price for Microsoft 365 Personal: "Originally starting from $99.99 ... /first year" = $99.99/year = $8.33/month. A live 30%-off first-month/first-year promo was also seen on this page ($6.99/mo, $69.99/yr) — not used; regular list price only, per the holiday-promo rule.

All 20 cards got `last_checked` set to `2026-12-10`.

unchanged: kimi, mindstudio, wondercraft, rork, openclaw, qwant, reddit-ai-search, udio, manus, replit, ollama, canva-ai, murf

unreachable: (none — all 20 of 20 reached and verified)

checked: 20/20

## Observations (note only, no field change)

- **hermes-agent**: GitHub repo NousResearch/hermes-agent — newest release v1.0.0 "The Olympus Release" published 2026-12-08, repo last pushed 2026-12-10 (today), MIT license confirmed. Not going quiet — opposite, very active.
- **openclaw**: GitHub repo openclaw/openclaw — MIT license confirmed, newest release 2026.12.7 (Dec 9, 2026) plus a same-day 2026.12.9-beta.2 pre-release. Not going quiet — near-daily release cadence.
- **ollama**: open_weights and runs_on_your_computer both reconfirmed true on the official site/download page; Ollama Pro price ($20/mo, $16.67/mo annual) reconfirmed.
- **leonardo**: `watch_out` ("keeping pictures private needs a paid plan") is a slight oversimplification — Leonardo's own FAQ says free users can manually privatize individual generations with a per-image toggle, even though the plan-comparison table lists "Public" as the free-tier default. Left unchanged since the plan table's default claim isn't false, just not fully nuanced. Lead's call if more precision is wanted.
- **qwant**: current `watch_out_source` only backs part of the watch_out sentence; a more precise source for the "AI can be wrong, check sources" clause exists at https://help.qwant.com/hc/en-us/articles/47119908690705-The-sources-and-data-used-by-Qwant-s-AI. Left unchanged (not wrong), optional upgrade.
- **microsoft-copilot**: live 30%-off first-month/year promo seen site-wide (Personal $6.99/mo or $69.99/yr promo, Premium $13.99/mo or $139.99/yr promo). Regular list prices ($9.99/mo, $99.99/yr, $19.99/mo Premium) used; promo not published, per holiday-promo rule.
- No services found shut down in this batch.

## Question-page ripples

Only cards whose `free_tier`, `price_from`, `watch_out`, or `good_for` changed were searched (ideogram, leonardo, heygen, luma, hailuo, microsoft-copilot) across `data/questions.json` intro, meta_description, title, seo_title, how_picked, and every `filter.ids` list.

- `free-ai-image-generator` | intro | "Adobe Firefly, Canva AI, Stable Diffusion, Flux, and Ideogram all make pictures from words for free." | Ideogram's `free_tier` is now `false` (new signups get no free credits since 2026-11-26), so it no longer belongs in a free-image-generator list | Suggested: "Adobe Firefly, Canva AI, Stable Diffusion, and Flux all make pictures from words for free." (drops Ideogram; all three remaining providers are already named on the page)
- `ai-for-making-logos` | intro | "Ideogram is unusually good at putting readable words inside a design, which is exactly what a logo needs. Adobe Firefly and Canva AI also have free plans that work well for quick logo ideas and mockups." | This page's filter is `{"categories": ["image"], "free_tier": true, "skill_level": "easy"}` — Ideogram no longer satisfies `free_tier: true` so it will drop out of the filtered list, yet the intro's entire opening claim is built around Ideogram by name. This is a bigger structural problem than a word swap — lead's call on how to rework the page's lead example | Suggested (minimal, not a full rewrite): lead with Adobe Firefly or Canva AI instead of Ideogram, e.g. "Adobe Firefly and Canva AI have free plans that work well for quick logo ideas and mockups, including putting readable words inside a design." (both providers already named on the page)
- `ai-for-making-logos` | meta_description | "The best AI logo makers in plain language: Ideogram, Adobe Firefly and Canva AI, with free plans and official links." | Same issue — claims Ideogram has a free plan, no longer true for new signups | Suggested: "The best AI logo makers in plain language: Adobe Firefly and Canva AI, with free plans and official links." (drops Ideogram from the "free plans" claim; both remaining providers already named on the page)

No ripples found for heygen, luma, hailuo, or microsoft-copilot — their changes only added an annual-billing figure to `price_from`, and no question page quotes a specific dollar amount for any of them.

## Disk / process hygiene
Free disk at tick start: 8.5 GB (unchanged at task start, not lower). No downloads performed. All 4 playwright-cli throwaway sessions (`pw-aiguide-recheck-a/b/c/d`) closed and confirmed not running (`pgrep -f pw-aiguide-recheck-<x>` returned nothing for all four).
