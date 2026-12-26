# Review 01bd (ag01bd-review, Opus 5.5, 2026-12-26)

Rung: Opus 5.5, as the brief asked: an independent reviewer of a data change that goes live.

VERDICT: FIX 8/10. The patch is clean and the 19 "unchanged" cards I checked hold up. Two fixes:
- perplexity-comet price_from: the worker's new text is true, but it shows the same Perplexity Pro plan differently from the perplexity card. Perplexity's own pricing page prints "$17 /month when billed annually", so both cards should read "$20/month ($17/month billed annually)".
- mubert watch_out (the worker flagged this as a note only): the sentence makes the Spotify and Content ID ban sound like a free-plan limit. The page says it applies to every plan, paid ones included.

## (1) Diff check (providers-01bd.json vs providers.json)
- 20 cards, all ids exist. Every card has the same keys in the same order. The file is byte-equal to json.dumps(indent=2, ensure_ascii=False)+"\n", so it parses and the schema is kept.
- Only these fields changed, which matches the worker's claim:
  - perplexity-comet price_from: "$17/month (Perplexity Pro, billed annually)" -> "$20/month ($200/year billed annually)"
  - last_checked -> "2026-12-26" on all 20 (old dates were 2026-12-12 or 2026-12-13).
- No link, watch_out, watch_out_source, good_for or flag changed.

## (2) Live checks
Method: curl with a browser user agent first. Billing toggles and JavaScript-only views were read in headed Chrome (session ag01bdr, profile ~/.config/pw-aiguide-recheck, no sign-in). Session closed afterwards; `pgrep -f pw-aiguide-recheck` printed nothing.

- perplexity-comet: price is CORRECT in substance but needs the alignment FIX below. https://www.perplexity.ai/hub/pricing (curl and rendered; there is no monthly toggle): Pro "$17 /month when billed annually". https://www.perplexity.ai/help-center/en/articles/12167980-using-the-connector-for-slack: "Our plans start at: Perplexity Pro : $20/month or $200/year". (Note: the bare URL /articles/12167980 that the worker cited returns a 404 "Page Not Found" to curl; the slugged URL returns 200.) The watch_out is still on its cited page, https://www.perplexity.ai/help-center/en/articles/11187416-which-perplexity-subscription-plan-is-right-for-you: table row "Browser Agent (Comet Assistant) Queries | No | Monthly limits (average use) ...", with "No" in the Free column. OK.
- descript OK (see item 3). Free: "60 minutes (1 hr) / month". No holiday banner.
- otter OK. https://otter.ai/pricing: Free "300 monthly transcription minutes", "3 lifetime audio/video file imports". Pro monthly "$16.99 /user/month"; Pro annual "$8.33 /user/month save 51%". A promo price ("$8.49*", "$4.17* ... save 50%") sits beside it; the card rightly keeps the list price.
- lovable OK. https://lovable.dev/pricing: Pro "$25 / month" on Monthly; on the Yearly toggle (rendered): "$25 Originally $25 per month $21". The watch_out is on its cited page, https://docs.lovable.dev/introduction/credits-and-usage: "Free | Included | 5 per day, up to 30 per month". The pricing page FAQ says the same: "The free plan includes a daily grant of 5 build credits (up to 30 a month)".
- invideo OK. https://invideo.io/pricing/ shows a "Christmas sale Up to 75% off" banner. On the Monthly toggle (rendered): Starter "$20 per seat/mo, billed monthly". The Annual view shows only the sale price ("Was $20. $10 per seat/mo, billed annually"), so leaving out an annual bracket is right. The watch_out is on the page: "Heads up: Unused credits don't roll over to the next month." and "We reserve the right to update credit costs at any time".
- colossyan OK. https://www.colossyan.com/pricing: Professional "$59 /mo" with the Yearly switch on; after clicking "Toggle between yearly and monthly billing" (rendered): "$89 /mo". FAQ: "your unused minutes will not roll over". Watermark: the Starter column shows "Watermark removal –" and Professional lists "Watermark removal". OK.
- elicit OK. https://elicit.com/pricing, Industry view: Monthly "Pro ... $75 Per user/month, billed monthly"; Yearly "$49 Save 35% Per user/month, billed as $588 annually"; Free "Limited usage for Research Agent and Research Reports". Academic view, Monthly (rendered): "Plus For deeper research $19 Per user/month, billed monthly". Every watch_out sentence is on the page.
- mubert: the price is OK; the watch_out needs a FIX (item 5). https://mubert.com/render/pricing: Creator "$14 / month", "$11.67 /mo", "Billed $140".
- aider: the GitHub facts are OK; no note is needed (item 6).

Not re-fetched by me (I relied on the worker's evidence for these): windsurf, notebooklm, photoshop-generative-fill, amazon-q-developer, bolt-new, playground-ai, huggingchat, chatsonic, pi-ai, opus-clip, aiva.

## (3) DESCRIPT: settled, and the card is correct
https://www.descript.com/pricing (rendered in Chrome). The two prices sit in a clipped box that slides up and down. The page opens with "Annual" selected (that label is bold), and the box shows "$16"; the "$24" sits hidden below it. After clicking "Monthly" (that label turns bold), the box shows "$24" and "$16" slides out above. The banner reads "Saving up to 35% over monthly plan". So Hobbyist is $24/month billed monthly and $16/month billed annually. The card's price_from "$24/month ($16/month billed annually)" and its watch_out ("$24 a month, or $16 a month if you pay for a year") are both right. No change.

## (4) PERPLEXITY card (not in this patch): keep it as is
The card's price_from "$20/month ($17/month billed annually)" and watch_out "... the cheapest paid plan (Pro) costs $17 a month when you pay for a year." are correct. Quote from its watch_out_source, https://www.perplexity.ai/hub/pricing: "$17 /month when billed annually". The 01bc lesson allows a per-month annual figure when the page itself prints it, and this page does. The $20 monthly price comes from https://www.perplexity.ai/help-center/en/articles/12167980-using-the-connector-for-slack: "Perplexity Pro : $20/month or $200/year". Review 01b9 reached the same ruling. Do NOT change the perplexity card to "$200/year". Instead, align perplexity-comet to it (FIX 1).

## (5) MUBERT: FIX needed
The worker is right. The current watch_out joins the free-plan limits and the streaming ban into one sentence, so a reader would think paying removes the ban. The page says otherwise:
- FAQ: "Can I publish generated tracks to Spotify or other music streaming services? No. Songs and background tracks generated in Render cannot be released as standalone music on Spotify, Apple Music or other streaming services, resold through stock libraries or registered in Content ID."
- Compare table: "Standalone release to streaming services | Not included | Not included | Not included | Not included" and "Content ID registration | Not included | Not included | Not included | Not included" (Free, Creator, Pro and Ultra, all four columns).
- The free-plan facts still hold: "Audible watermark | Included | Not included | Not included | Not included"; "Attribution required | Included | Not included | Not included | Not included".

## (6) AIDER: no watch_out note needed
https://github.com/Aider-AI/aider (gh api): not archived, license Apache-2.0, last push and last commit 2026-05-22 ("Merge pull request #5173 ..."). The newest GitHub *Release* is v0.86.0 (2025-08-09). But tag v0.86.2 is dated 2026-02-12, and PyPI (https://pypi.org/project/aider-chat/) lists aider-chat 0.86.2, uploaded 2026-02-12T00:42:52. That is the version people get with pip. So the last release was about 10.5 months ago and the last commit about 7 months ago. Neither has passed the 12-month "going quiet" line, and the worker's note ("no release in 12+ months") is wrong. Re-check in the batch after 2027-02-12. If there is still no release or commit by then, a note like "Updates have slowed: the last release was in February 2026." would be fair.

## (7) Question-page ripples
None, including after the two fixes below. I searched all 94 questions (every field, including filter.ids):
- perplexity-comet appears in the filter.ids of ai-that-browses-websites-for-me, ai-that-summarizes-a-web-page and ai-built-into-my-web-browser. None of them gives a dollar figure; they say only "needs a paid plan".
- mubert appears in the filter.ids of ai-background-music-for-my-videos; its intro says "Mubert's adds an audible watermark and asks for credit", which is still true. mubert also appears in the text of free-ai-music-maker ("Mubert makes background music for videos, podcasts, and apps"), which is still true. ai-music-i-can-sell-or-release does not list Mubert, so nothing there claims Mubert tracks can be released.

## (8) JSON
It parses. The keys and their order match providers.json on all 20 cards, and the formatting is byte-exact.

## FIXES

FIX 1. card id: perplexity-comet | field: price_from
Replace "$20/month ($200/year billed annually)" with:
"$20/month ($17/month billed annually)"
Source: https://www.perplexity.ai/hub/pricing, quote "$17 /month when billed annually" (Pro). Monthly price: https://www.perplexity.ai/help-center/en/articles/12167980-using-the-connector-for-slack, quote "Perplexity Pro : $20/month or $200/year". This matches the perplexity card for the same Pro plan. watch_out and watch_out_source are unchanged.

FIX 2. card id: mubert | field: watch_out
Replace "The free plan adds an audible watermark and requires attribution, and tracks can't be released on Spotify or registered with Content ID." with:
"The free plan adds an audible watermark and requires attribution. On every plan, even the paid ones, you can't release tracks as songs on Spotify or other streaming services, or register them with Content ID."
Source (watch_out_source unchanged): https://mubert.com/render/pricing. FAQ quote: "Songs and background tracks generated in Render cannot be released as standalone music on Spotify, Apple Music or other streaming services, resold through stock libraries or registered in Content ID." Compare table quote: "Standalone release to streaming services | Not included | Not included | Not included | Not included".

With both fixes applied: SHIP.
