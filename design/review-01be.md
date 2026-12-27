# Review 01be (ag01be-review, Opus 5.5, 2026-12-27)

Rung: Opus 5.5, as the brief asked: an independent reviewer of a data change that goes live.

VERDICT: FIX 8/10. The patch parses, keeps the schema, and 4 of the 5 changed cards are right. One fix: the Synthesia watch_out was rewritten on a false premise. The "about 12 minutes" fact is still on the page, so the old sentence should stay. Separately, Gumloop CAN be verified: Gumloop's own help docs list the $37 Pro plan, so I recommend adding the card with a new source (ADD 1 below).

## (1) Diff check (providers-01be.json vs providers.json)
- 19 cards, all ids exist, gumloop left out. Every card has the same keys in the same order. The file is byte-equal to json.dumps(indent=2, ensure_ascii=False)+"\n".
- The only field changes are the ones the worker claimed: lindy price_from + watch_out, speechify price_from + watch_out, synthesia watch_out, wisecut price_from, and last_checked "2026-12-27" on all 19. No link, free_tier, good_for or watch_out_source changed.

## (2) Live checks
Method: curl with a browser user agent, page body text only (no meta or JSON-LD). Toggles and JavaScript panels were read in headed Chrome (session ag01ber, profile ~/.config/pw-aiguide-recheck, no sign-in). Session closed afterwards; `pgrep -f pw-aiguide-recheck` printed nothing.

Changed cards:
- lindy OK. https://www.lindy.ai/pricing: Free "$50 in credits for free", "Free credits last 7 days"; Team "$ 49.99 /mo 5,000 credits / mo"; "Every active user in your workspace is billed, from $49.99 a month for 5,000 credits each."; FAQ "Monthly credits refresh at the start of each billing cycle and don't roll over."; "Credits are how Lindy measures work, and bigger jobs use more." Every watch_out sentence is on the page.
- speechify OK (see item 3). https://speechify.com/pricing/ (rendered): "PREMIUM ... $11.58 /month TOTAL $139"; FAQ "Speechify Premium costs about $11.58 a month, billed yearly at $139. ... You see the monthly price at checkout."; Free "10 standard voices"; Premium "400+ natural AI voices in 60+ languages". There is no Monthly/Yearly switch on the page, and no $29 figure in the page body.
- synthesia: needs FIX 1. https://www.synthesia.io/pricing (rendered). After clicking "Monthly", the "Compare plans" table shows, in the Usage limits row, Basic "10 minutes of Studio video / month" and Starter "Up to ~12 minutes of Studio video / month" (visible on screen, 228x44 px). The row's info tip says: "The free allowance includes 10 minutes of Studio video a month. Paid plans add credits on top, and the number shown is the most extra Studio video those credits can make." The worker's claim that the 12-minute figure "is no longer on the page" is wrong. On the Yearly view the same row reads "Up to ~150 minutes of Studio video / year", which may be what the worker saw. The new sentence is true ("Videos carry a Synthesia watermark"; Starter "Download your content / Remove Synthesia logo", "1,250 credits / month"), but no fact changed, and the brief says to rewrite watch_out only when a fact changes. The new text also drops the most useful warning (about 12 minutes a month).
  Prices unchanged: Monthly "$19 $9 first month /month then $19 per month" (New Year promo; the list price is $19); Yearly "$19 $14 /month $168 billed yearly".
- wisecut OK. https://wisecut.ai/pricing (rendered). I clicked "Looking for editing-only or enterprise plans?". With Monthly selected: "Starter US$ 19/month". With Yearly selected: "Starter US$ 189/year". $15.75 is not printed anywhere, so "$19/month ($189/year billed annually; Starter, editing only)" follows the 01bc rule. Unchanged watch_out still holds: Free "Exports and downloads up to 3 min in 480p"; Starter+ "300 credits/month"; "1 credit = 1 processed minute".

Unchanged paid cards I re-fetched:
- botpress OK. https://botpress.com/pricing (rendered). Annual: "Plus $150/mo billed annually 250 conversations/mo included packs of 100 for $65"; after clicking Monthly: "$189/mo billed monthly". Free plan "$0 100 conversations". The watch_out matches.
- kapwing OK. https://www.kapwing.com/pricing (rendered). Monthly: Pro "$ 24"; Annual: "$ 16". Free: "10 credits", "Unlimited exports with a watermark", "Export videos up to 4 minutes long", "720p video quality".
- copy-ai OK. https://www.copy.ai/prices: Chat "$29/mo Billed monthly"; "$24/mo Billed $288/yr". No free plan card (only a "Try for free" button), so free_tier false still stands.
- pictory OK. https://pictory.ai/pricing: "Starter $25 Was $29 $29 per month, billed annually per month, billed monthly"; "24,000 credits 2,000 credits Up to 360 mins/yr Up to 30 mins/mth"; "Free trial 14 days free"; free-trial "Maximum resolution 720p". The watch_out matches. (The page now prints $25/month billed annually. Adding a bracket would be allowed, but it is not required; I agree with leaving it, as the worker did.)
- relevance-ai OK. https://relevanceai.com/docs/get-started/pricing: "Pro — $19 / month annual, $29 / month monthly"; "30,000 Actions / year (or 2,500 / month) $240 Vendor Credits / year (or $20 / month)"; "The Free plan is retired for both new signups and existing accounts".

Not re-fetched by me (I relied on the worker's evidence): narakeet, getimg-ai, augment-code, kagi, kits-ai, listnr, wellsaid-labs, scite, vapi, typebot.

## (3) SPEECHIFY: keep the worker's text
- Speechify shows no month-to-month price anywhere on the page ("You see the monthly price at checkout"), and there is no billing switch. The page prints both "$11.58 /month" and "TOTAL $139" / "billed yearly at $139".
- Ruling: price_from "$11.58/month billed annually ($139/year)" is right. It puts the monthly figure first, as the site does, and that figure is printed by the page itself (the 01bc rule). It says plainly that this is the annual billing, and the bracket gives the yearly total the page prints. The old "$29/month" must go: it is not on the page, so it is unverified (2026-09-14 lesson). Do not compute a month-to-month price from "about 60% less". build.py's offer_from_price will read 11.58, which is a figure the page prints. On the card, price_line shows: "Free tier available; paid plans from $11.58/month billed annually ($139/year)". That reads clearly.
- watch_out "The free plan has only 10 standard voices; the 400+ natural-sounding voices need Premium at $139 a year, and the page shows the month-to-month price only at checkout." Every part is on the page. OK.

## (4) LINDY: $49.99 is the cheapest paid plan
The page lists three plans: Free ($0), Team ("$ 49.99 /mo", the bottom of a credit slider that runs from 5,000 credits at $49.99 up to 1,750,000 at $9,999.50) and Enterprise (Custom). Nothing is cheaper than $49.99 except Free. The FAQ says "starting at 5,000 for $49.99 a month". It is billed per user: "Every active user in your workspace is billed, from $49.99 a month for 5,000 credits each." So "$49.99/user/month" is right. There is no annual price, so no bracket. (A stray line, "Computer use on Pro and Max", names plans that are not on the page; ignore it.)

## (5) GUMLOOP: verifiable; add it with a new source (ADD 1)
- https://www.gumloop.com/pricing now shows only "Enterprise Custom Pricing Book a demo"; FAQ "How much does Enterprise cost? We work with our Enterprise teams on custom plans". It also says "Credits are indexed at $0.005 each."
- But Gumloop's own docs list the self-serve plan: https://docs.gumloop.com/core-concepts/credits, section "Plans and included credits": "Standard Pro $37 / month 20,000 credits / month : 7,400 credits at the $0.005 list price, plus 12,600 bonus credits"; "Credits don't roll over month to month, except on Enterprise plans."; "Orchestration Fee: 8% of the rest of the run"; "Credit overage lets you keep running after you use your monthly credits. Under current usage pricing, the standard overage rate is $0.005 per credit"; overage is switched on by hand ("Select Enable Credit Overage"); "Eligible first-time subscribers can start a 14-day Pro trial ... The trial requires a payment method". The docs show no free plan, so free_tier false stays.
- This is the provider's own page, read in the page body, so it meets the verification rule. The price stays $37/month. The watch_out should say that the pricing page itself no longer shows the plan, and its source should move to the docs page.

## (6) Question-page ripples
I searched all 94 questions (every string field, including filter.ids and title) for lindy, speechify, synthesia, wisecut, gumloop and for the old figures ($29.99, "$29 a month", 12 minutes, $15.75).
- ONE ripple: ai-that-reads-text-out-loud | intro (speechify is in filter.ids[0]). Current: "Speechify reads articles, documents, and books aloud, but its free plan has only 10 standard voices and the natural-voice plan costs $29 a month." Replace with: "Speechify reads articles, documents, and books aloud, but its free plan has only 10 standard voices and the natural-voice plan costs $139 a year." This names no new provider. Source: https://speechify.com/pricing/ "billed yearly at $139".
- None for the others. lindy (intro of ai-that-does-tasks-for-me, which filters by category; filter.ids and intro of ai-that-manages-my-calendar) gives no price. synthesia (ai-talking-avatar-video-maker, ai-voices-in-many-languages) gives no minutes or price. With FIX 1 its watch_out is unchanged anyway. wisecut (ai-that-adds-subtitles-to-videos, ai-for-editing-videos, ai-for-short-videos-tiktok-reels): "Wisecut's free plan only exports at 480p" is still true. gumloop (ai-that-automates-work-between-my-apps, ai-that-runs-jobs-on-a-schedule): "Gumloop has no free plan" is still true (the docs offer only a 14-day Pro trial that needs a card), and ADD 1 leaves it intact.

## (7) JSON
It parses: 19 cards, key order matches providers.json, and the formatting is byte-exact. The schema is kept.

## FIXES

FIX 1. card id: synthesia | field: watch_out
Replace "Free videos carry a Synthesia watermark, and downloading them and removing the logo needs the Starter plan. Starter's 1,250 credits a month are shared by every feature, so how far they go depends on what you make." with the original, unchanged text:
"The Starter plan adds only about 12 minutes of video a month on top of the free 10, and free videos carry a Synthesia watermark, so steady publishing means a bigger plan."
Source (watch_out_source unchanged): https://www.synthesia.io/pricing. Monthly view, Compare plans, Usage limits row: "10 minutes of Studio video / month" (Basic) and "Up to ~12 minutes of Studio video / month" (Starter). Row tip: "The free allowance includes 10 minutes of Studio video a month. Paid plans add credits on top". Plan card: "Videos carry a Synthesia watermark". Keep last_checked "2026-12-27".

ADD 1 (lead's choice, card not in the patch). card id: gumloop
- price_from: keep "$37/month"
- free_tier: keep false
- link: keep "https://www.gumloop.com/pricing"
- watch_out: "Gumloop's pricing page now shows only a custom-priced Enterprise plan; its help docs list Pro at $37/month for 20,000 credits that do not carry over, plus an 8% fee on top of usage. If you run out, your agents stop unless you turn on extra credits at $0.005 each."
- watch_out_source: "https://docs.gumloop.com/core-concepts/credits"
- last_checked: "2026-12-27"
Source quotes (https://docs.gumloop.com/core-concepts/credits): "Standard Pro $37 / month 20,000 credits / month"; "Credits don't roll over month to month, except on Enterprise plans."; "Orchestration Fee: 8% of the rest of the run"; "Credit overage lets you keep running after you use your monthly credits ... the standard overage rate is $0.005 per credit"; "Select Enable Credit Overage". Pricing page (https://www.gumloop.com/pricing): "Enterprise Custom Pricing Book a demo".
If the lead prefers not to take a price from the docs page, the fallback is to leave the card untouched (old date 2026-12-13), not to set "Check site". The plan still exists, and the docs price is first-party.

RIPPLE 1 (questions.json, lead edits). ai-that-reads-text-out-loud | intro: "...and the natural-voice plan costs $29 a month." -> "...and the natural-voice plan costs $139 a year."

With FIX 1 and RIPPLE 1 applied: SHIP.
