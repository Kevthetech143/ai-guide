# Recheck 01b5 (2026-12-16)

ace-studio | price_from | "$20.73/month (Artist; sold billed yearly)" -> "$20.73/month (Artist; only sold as a yearly plan, billed once a year)" | https://acestudio.ai/pricing/ ("$20.73 Billed yearly"; holiday banner shows 20% off = $16.58/mo, not published)
artbreeder | price_from | "$8.99/month (Starter), or $7.49/month billed annually" -> "$8.99/month (Starter; $7.49/month billed annually)" | https://www.artbreeder.com/pricing (Monthly view: "starter 100 Credits / month $8.99"; Yearly view: "$7.49 x 12")
ecrett-music | price_from | "$7.99/month (Individual), or $4.99/month billed annually" -> "$7.99/month (Individual; $4.99/month billed annually)" | https://ecrettmusic.com/ (pricing section: Individual 7.99 /month monthly, 4.99 /month billed annually)
fadr | price_from | "$10/month (Fadr Plus), or $100/year" -> "$10/month (Fadr Plus; $100/year billed yearly)" | https://fadr.com/ ("Fadr Plus $10/mo or $100/yr")
fliki | price_from | "Free (Standard plan $28/month, billed monthly)" -> "$28/month (Standard; $21/month billed annually)" | https://fliki.ai/pricing (Monthly view "Standard $28 per user / month"; Yearly "$21 per user / month, $252 billed annually"; free_tier stays true: "Free forever", Free $0)
hedra | link | "https://www.hedra.com/play" -> "https://www.hedra.com/play/pricing" | https://www.hedra.com/play/pricing (200; "Basic $20 per month, billed monthly")

No other field changed. last_checked set to 2026-12-16 on the 18 verified cards.

Verified, nothing else changed: andi (andiai.com says "free, private AI search", service running; terms Nov 21 2026 say AI content may have errors), consensus (Pro $20/mo monthly, $12/mo annual; Free $0), fish-audio (Plus $15/mo; first-year 50% promo not published), jetbrains-ai (AI Pro $10/mo monthly, $100/yr; Free 3 credits), kilo-code (Teams $15, Kilo Pass $19), kiro (Pro $20, 50 free credits, $0.04 add-on), cline (ClinePass $9.99), ace-step, orpheus-tts, automatic1111, fooocus, gpt-researcher (all GitHub, none archived).

## Open-source / local checks (gh api, no downloads)
- automatic1111: AGPL-3.0, not archived, last release v1.10.1 2025-02-09, last push 2026-03-02. GOING QUIET (no release in 22 months; note only).
- fooocus: GPL-3.0, not archived, last release v2.5.5 2024-08-12, last push 2025-12-01. GOING QUIET; README states "Limited Long-Term Support, bug fixes only" (already in card). The "40GB" wording is on troubleshoot.md (System Swap), not the README.
- orpheus-tts: Apache-2.0, not archived, no GitHub releases, last push 2025-12-05. GOING QUIET (just over 12 months).
- gpt-researcher: Apache-2.0, v3.8.1 released 2026-12-16, active; README confirms ~7-12 min and ~$1.30 per deep research.
- ace-step: repo moved to ACE-Music/ACE-Step-1.5 (same as card link), MIT, v0.1.8 2026-05-18, pushed 2026-12-14; Windows and Mac portable packages and MPS/CPU confirmed.
- fish-audio: fishaudio/fish-speech v1.5.1 2025-05-31, pushed 2026-12-07, license shown as NOASSERTION on GitHub.
- cline v4.1.28 (2026-11-26), kilocode v7.9.0 (2026-12-15): active. Cline Desktop is labelled NEW (v0.0.51); the phrase "still in testing" in the cline good_for text is not on the page (unverified, left as is, lead may soften).

## Unreachable (old values and old last_checked kept)
- mureka-ai: /subscribe renders only skeleton plan cards behind a sign-in popup (no prices in body even after wait/scroll); /pricing, /plans, /membership, /vip 404; nav "Subscribe" and "Upgrade" lead to the same sign-in wall. Note: page body now says "Full Commercial Freedom & Unlimited Downloads ... all formats" for subscribers, which may contradict the card's watch_out (MP3 only on Pro); could not verify, lead should be aware.
- photoroom: Pro $12.99/month monthly and $7.50/month yearly confirmed in the page's rendered tree, but https://www.photoroom.com/pricing now lists no free plan (only "Start free trial" on Pro/Max/Ultra), so free_tier=true could not be re-verified; card left untouched. Possible change for lead: free_tier -> false if Photoroom's free plan is gone (unconfirmed).

unchanged: andi, automatic1111, consensus, fish-audio, fooocus, gpt-researcher, orpheus-tts, ace-step, cline, jetbrains-ai, kilo-code, kiro (date bump only)
unreachable: mureka-ai, photoroom
checked: 18/20

## Question-page ripples
None. The only changed fields are price_from wording (ace-studio, artbreeder, ecrett-music, fadr, fliki) and hedra link; no fact changed. Scanned questions.json (intro, meta_description, title, filter.ids) for these providers: slugs at index 56, 61, 62, 65, 68, 73, 86 mention them, and none states a price or plan that the new wording contradicts (61 says Ecrett free plan only downloads previews: still true; 73 says ACE Studio has no free plan: still true; 86 says Fadr free plan splits only the main parts: still true). If the lead later flips photoroom free_tier to false, search questions.json for photoroom then.
