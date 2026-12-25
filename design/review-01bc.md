# Review 01bc (ag01bc-review, Opus 5.5, 2026-12-25)

Rung: Opus 5.5, as the brief asked: an independent reviewer of a data change that goes live.

VERDICT: FIX 8/10. The worker's five changes are all correct and match the official pages, and the JSON is clean. Two fixes, both on microsoft-copilot, a card the worker marked "unchanged":
- the yearly price in brackets is worked out by us, not shown on the page;
- the watch_out says Premium gives the most use, but a newer Microsoft 365 Pro plan ($99.99/month) now has the highest limits.

Manus and screenpipe are lead items outside the patch (see 6 and 7).

## (1) Diff check (providers-01bc.json vs providers.json)
- 20 cards, all ids exist. Every card has the same keys in the same order. The file is byte-equal to json.dumps(indent=2, ensure_ascii=False)+"\n".
- The changes match what the worker claimed, and nothing else moved:
  - price_from: wondercraft (wording only, ", or" -> ";"), poe (annual added), duckduckgo-ai-chat (annual added)
  - watch_out: rork, qwant
  - last_checked -> 2026-12-25 on all 20. No link, watch_out_source, good_for or flag changed.

## (2) Live checks
Method: curl with a browser user agent first. JavaScript-only pages and billing toggles were read in headed Chrome (session ag01bcr, profile pw-aiguide-recheck, no sign-in). Session closed afterwards; `pgrep -f pw-aiguide-recheck` printed nothing.

Changed cards, all OK:
- wondercraft OK. https://www.wondercraft.ai/pricing: "Free ... 150 free credits Limited access to AI models ... Up to 720p export resolution"; "Creator ... $25 $ 21 /mo 1,000 credits ... 2 months off ... No watermark and full commercial rights". No holiday banner. The ";" form matches the site's "Free (...; ... billed annually)" style used on about 20 other cards.
- poe OK (rendered). https://poe.com/subscription_plans, Billed monthly: "10 thousand points/day | $4.99/month"; Billed yearly: "10 thousand points/day | $49.99/year | ($4.17/month)".
- duckduckgo-ai-chat OK (rendered). https://duckduckgo.com/pro: "FROM $9.99/MONTH OR $99.99/YEAR (SAVE 16%)"; "Subscribers get access to more advanced AI models"; table row "Advanced Duck.ai chat models | Not available" under Free.
- rork OK. https://rork.com/pricing: "Free Design only , 35 design credits a month"; "Starter $20 / month ... 100 credits / month Simulator time 1 hr / month ... Build mode"; "Ultra ... $200 / month ... 1,000 credits / month Simulator time 10 hrs / month". The cuts ("5 a day", "Xcode builds", "free" hours) are right: those words are not on the page. Leaving out the middle Pro plan ($50) is fine.
- qwant OK (rendered; curl 403). The help article says: "The AI answer mainly appears for factual questions ... It doesn't trigger for navigational searches ..., hot news topics, or ambiguous queries" and "AI answers are being rolled out gradually and may not be active in all regions or languages". The new last sentence, "As with any AI summary, check the sources it shows.", is general advice, not a fact about Qwant, so I accept it. The cut "Qwant says ..." lines were rightly removed: they are not on this page.

Unchanged paid cards:
- hailuo OK (rendered, reached by clicking "From $9.99/mo" on the home page, because a direct visit goes to the home page). Monthly: "Free | $0.00 /month | 0 credits monthly | One-time free trial credits"; "Standard | $14.99 | 30% OFF | $10.50 /month". Yearly: "Standard | $14.99 | 44% OFF | $8.40 /month | $100.80 billed yearly". The discounts are promos. The list price of $14.99 is right, and no regular annual price is shown, so leaving the annual out is right.
- murf OK (rendered, Studio tab). Billed Monthly: "Creator ... $29 / month ... Unlimited Downloads ... Commercial Rights"; free: "10 mins of Voice Generation | Everything in Business Plan (No Downloads) | No Commercial Rights". Yearly: "$19 / month $228 Billed Annually".
- zapier-ai OK (rendered). Pay monthly: "Professional | Starting from | $29.99 | /month | 750 tasks"; Pay yearly: "$19.99 /month, billed annually"; Free: "100 tasks", "Two-step Zaps". No banner.
- meta-ai OK (rendered). https://www.meta.com/meta-one-plans/: "Meta One Core ... More AI usage. | $7.99/month"; the intro says "plus image and video generation with Meta AI". https://www.facebook.com/privacy/genai/ (expanded section "Where does Meta get training information?"): "Information shared on Meta Products including things like posts or photos and their captions, and your interactions with features that are part of AI at Meta".
- microsoft-copilot: FIX (see 4).

Not re-fetched by me: kimi, mindstudio, hermes-agent, openclaw, reddit-ai-search, n8n, gemma, lm-studio, character-ai, codex (unchanged cards outside the required sample). For these I rely on the worker's notes only.

## (3) DUCKDUCKGO ruling: keep exactly as written
- "$9.99/month ($99.99/year billed annually)".
- Rule: the monthly price comes first. The annual rate goes in brackets as a per-month figure only when the page itself shows one. If the page shows only a yearly total, use that total and do not work out a per-month number ourselves. This follows the 2026-09-14 lesson ("any price you cannot verify on the provider's OWN page is reverted, never guessed").
- Precedent already live and approved in review 01bb: screenpipe "Free (paid plans from $25/month; $250/year billed annually)". Also jetbrains-ai "($100/year billed yearly)".
- The page shows only "$99.99/YEAR", so $8.33/month would be our own number. No change.

## (4) MICROSOFT-COPILOT ruling: do not keep "$8.33/month billed annually"; also fix the watch_out
- The page shows Personal at "Originally starting from $99.99 now starting from $69.99 ... /first year" (the $69.99 is a first-year promo). It shows no $8.33 anywhere, including the raw HTML. By the rule in (3): FIX 1.
- New finding: the same page now lists "Microsoft 365 Pro $99.99 /month Monthly billing only" and says "Microsoft 365 Premium includes extensive usage limits in Copilot ... with the highest usage limits in Microsoft 365 Pro". Pro also shows "Highest usage limits" in the plan table (confirmed in the rendered page). So the card's "Microsoft 365 Premium at $19.99 a month for the most" is now wrong: FIX 2.

## (5) META-AI ruling: keep
- "Free (paid plans from $7.99/month)" is accurate. Meta One Core at $7.99/month is the cheapest plan that adds Meta AI use ("More AI usage", image and video generation "with Meta AI"). The $2.99 to $4.99 single-app plans (Instagram, WhatsApp and Facebook Plus, Edits Plus) are not Meta AI plans.
- The price is sourced on https://www.meta.com/meta-one-plans/ in the page body. The card's watch_out_source (facebook genai) covers the watch_out only, which is correct, because price_from has no source field.
- Optional wording, not required: "Free (Meta One Core, with more Meta AI use, $7.99/month)".

## (6) MANUS (not in patch): trim and add a source
- Prices are now verified. I read them from screenshots of the rendered page, because the digits are an animated counter that does not come through as text. Monthly: "Pro $20 / month"; Annually: "Pro $17 / month, billed yearly". The card's "$20/month ($17/month billed annually)" is correct.
- The claim "long jobs can burn through your plan quickly" is not on https://manus.im/pricing. The page shows only "Try Manus on simple tasks | 300 credits / day" (Free), "4,000 credits / month" (Pro) and "40,000 credits / month" (Max). "Pay as you go when credits run out" appears only under Max.
- Recommended: manus | watch_out -> "Plans run on credits: the free plan gives 300 a day for simple tasks, and Pro gives 4,000 a month. Always double-check its work."
- Recommended: manus | watch_out_source -> "https://manus.im/pricing"
- Keep "double-check its work". The question page ai-that-researches-a-topic-and-writes-a-report has the intro line "its own listing says to double-check its work", and that line would break without it.
- Optional: last_checked -> 2026-12-25 for manus, since its price and watch_out are now verified.

## (7) SCREENPIPE (not in patch): change the source
- https://screenpipe.com/pricing returns "HTTP/2 307, location: /onboarding". 307 means a temporary redirect. The site's own "Pricing" menu links point to https://screenpipe.com/onboarding.
- That page shows: "Free ... Search your recent activity"; "Personal ... $25 / month or $250/yr annually · save $50 ... Search your full work history". The card's facts all still hold.
- Recommended: screenpipe | watch_out_source -> "https://screenpipe.com/onboarding". Keep link "https://screenpipe.com/", which is the home page and was never /pricing. Low urgency, because /pricing still lands on the right page today.

## (8) Ripples (questions.json text and filter.ids)
I searched every slug's title, meta_description, intro and filter.ids for wondercraft, poe, duckduckgo-ai-chat, rork, qwant, microsoft-copilot, meta-ai, manus and screenpipe.
- The worker's ripple result is confirmed: nothing breaks. The DuckDuckGo "does not track you" and "switch between several AI models" lines, Poe's "try many AI models", and Qwant's "sometimes shows a short answer with source links" all still match. Filter ids still exist (duckduckgo-ai-chat and qwant on ai-that-keeps-what-i-type-private; qwant on ai-that-summarizes-a-web-page and ai-search-that-shows-its-sources; poe and duckduckgo-ai-chat on one-app-for-many-ai-chatbots).
- microsoft-copilot (FIX 1 and 2): no question text gives a Copilot price or names Premium or Pro. The mentions ("Microsoft Copilot can do it right inside Outlook", free phone apps, meal plans) stay true. The "GitHub Copilot" mentions are a different card. No ripple.
- manus (item 6): ai-that-researches-a-topic-and-writes-a-report says "its own listing says to double-check its work". My recommended text keeps that. ai-for-small-business names Manus with no price. No ripple.
- screenpipe (item 7): the ai-that-remembers-what-i-worked-on intro ("free plan that covers recent work only") still matches. No ripple.

## (9) Schema
The patch parses, has 20 cards with the same key order, and uses the exact formatter. OK.

## FIXES
FIX 1 - card microsoft-copilot
- field price_from: "$9.99/month ($8.33/month billed annually)" -> "$9.99/month ($99.99/year billed annually)"
- source: https://www.microsoft.com/en-us/copilot/solutions/individuals. Monthly: "Microsoft 365 Personal Originally starting from $9.99 now starting from $6.99 ... /first month". Yearly: "Microsoft 365 Personal Originally starting from $99.99 now starting from $69.99 ... /first year". No per-month annual figure appears anywhere on the page.

FIX 2 - card microsoft-copilot
- field watch_out -> "The free version has usage limits; paid Microsoft 365 plans give you more Copilot use, starting at $9.99 a month (Personal). Microsoft 365 Premium ($19.99 a month) gives extensive use, and Microsoft 365 Pro ($99.99 a month) has the highest limits."
- source: same URL. "Microsoft 365 Premium includes extensive usage limits in Copilot for advanced features, image creation, and chat; with the highest usage limits in Microsoft 365 Pro."; "Microsoft 365 Pro | $99.99 | /month | Monthly billing only."; "Microsoft 365 Premium Originally starting from $19.99"; Personal: "Advanced Copilot chat with higher usage than free".
- watch_out_source stays as is (same URL).

LEAD ITEMS (outside the patch, recommended):
- manus | watch_out -> "Plans run on credits: the free plan gives 300 a day for simple tasks, and Pro gives 4,000 a month. Always double-check its work." and watch_out_source -> "https://manus.im/pricing" (quotes in 6).
- screenpipe | watch_out_source -> "https://screenpipe.com/onboarding" (quotes in 7).
