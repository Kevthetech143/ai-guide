# Review 01b5 (ag01b5-review, 2026-12-16)

VERDICT: FIX 8/10 (3 small fixes, then SHIP)

## Diff check (providers-01b5.json vs providers.json)
- 18 cards, all ids exist in providers.json; no cards added or removed; key sets and key order unchanged.
- JSON valid; file equals json.dumps(indent=2, ensure_ascii=False)+"\n".
- Every change matches recheck-01b5.md exactly. No unintended field changes:
  - last_checked -> 2026-12-16 on all 18.
  - price_from: ace-studio, artbreeder, ecrett-music, fadr, fliki.
  - link: hedra.

## Live spot-checks (headed Chrome, no sign-in, plus curl)
- fliki OK: https://fliki.ai/pricing. Monthly: "Standard ... $28 per user / month · No commitment". Yearly: "$21 per user / month · $252 billed annually". Also "Free forever"; table "Credits 3 180 600", "720p", "Includes Fliki watermark". free_tier true is right.
- ace-studio price OK, wording needs a fix: https://acestudio.ai/pricing/, SUBSCRIBE tab: "Artist | RENT-TO-OWN | $16.58/mo. | 20% OFF | $20.73 | Billed yearly"; "2500 credits/mo". There is no monthly option. The 20% off is a promo and is correctly not published. (There is also a BUY tab: "Artist $398, 20% OFF, $497.5", one-time. This is not needed on the card.)
- hedra OK: https://www.hedra.com/play/pricing returns 200: "Basic $ 20 per month, billed monthly 2,000 credits a month Slower generations"; "Pro $ 50 per month"; no free plan in the table.
- artbreeder OK: Monthly "starter 100 Credits / month $8.99"; Yearly "$7.49 x 12".
- ecrett-music OK: Monthly "INDIVIDUAL $ 7.99 /month"; annual "INDIVIDUAL $ 4.99 /month billed annually".
- fadr OK (fact): https://fadr.com/ "Fadr Plus $10 / mo or $100 / yr".
- photoroom: see below.

## Fixes
1. ace-studio | price_from | "$20.73/month (Artist; yearly plan only)"
   Source: https://acestudio.ai/pricing/ ("$20.73 | Billed yearly"; no monthly option on the Subscribe tab).
   Why: "only sold as a yearly plan, billed once a year" says the same thing twice.

2. fadr | price_from | "$10/month (Fadr Plus; $100/year if you pay yearly)"
   Source: https://fadr.com/ ("Fadr Plus $10 / mo or $100 / yr").
   Why: "$100/year billed yearly" is redundant.

3. photoroom: add it to the patch as verified (move it off the unreachable list).
   - free_tier stays TRUE. Source: https://help.photoroom.com/en/articles/6976012-what-are-photoroom-s-plans (Photoroom's own help center, dated November 8, 2026): "There is a Free plan and four paid plans: Pro, Max, Ultra, and Enterprise." and "The Free plan has limited features, with lower AI credit and export limits. It is for personal, non-commercial use only." The pricing page itself only shows Pro/Max/Ultra with "Start free trial" (7-day trial per help center), so the worker was right that the pricing page alone does not show it.
   - price_from unchanged and confirmed: "$12.99/month (Pro; $7.50/month billed yearly)". Source: https://www.photoroom.com/pricing (Monthly toggle: "Pro ... $12.99 Per month"; Yearly: "$7.50 Per month, billed yearly").
   - watch_out: "Pro includes 8,000 AI credits and 1,000 exports a month; video ads and 4K images are not included in Pro."
     Source: https://www.photoroom.com/pricing ("8,000 AI credits • 1,000 exports ... Not included: Video for ads and product pages ... Not included: 4K images + HD video"). The phrase "Video Generator" is not on the page.
   - last_checked: "2026-12-16".
   - Optional, lead's call: add "The free plan is for personal use only, not for business." The source is the help article above, not the pricing page, so watch_out_source would need to change, or leave this out.

## Plain-language check (8th grade)
- artbreeder, ecrett-music, fliki: clear, bracket form correct.
- ace-studio, fadr: tightened above.
- Not a fix, just a note: hedra price_from "Basic $20/month (billed monthly)" leads with the plan name, unlike the "$X/month (Plan)" pattern. The lead may want "$20/month (Basic)" for consistency. The page offers only monthly billing.

## Not re-checked by me
andi, consensus, fish-audio, jetbrains-ai, kilo-code, kiro, cline, and the GitHub/local cards. The worker's mureka-ai note (possible WAV/all-formats contradiction) is still unverified.

## Ripples
None from fixes 1-2 (wording only). Fix 3 keeps free_tier true, so there is no questions.json ripple.

## Browser
Session ag01b5r closed. `pgrep -f pw-aiguide-recheck` printed nothing.
