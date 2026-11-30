# Review 01a0 (2026-11-30), reviewer for ag01a0-worker (Opus 5.5)

## Verdict: FIX 8/10

All 9 changed providers are correct on the makers' own pages. Prices list the monthly price first, and no Black Friday or Cyber Monday price is published. Elicit's $75 Pro is the right entry price. One required fix: the n8n watch_out claims self-hosting is "free", but its new watch_out_source (n8n.io/pricing) never says that. The worker noted this and still shipped it. Fixing it also means one question-page ripple the worker's list missed.

## Required edits

1. n8n | watch_out | "You can run the free Community edition on your own computer, but installing and setting it up takes technical skill; the cloud version needs no setup but is a paid plan after a free trial." | https://docs.n8n.io/choose-n8n/ "Want to run n8n for free | Self-hosted (Community edition) | Free with almost the complete feature set"; "Installation ✅ No installation needed ❌ Requires setup (npm, Docker, or server)"; "Technical expertise ✅ None required ❌ Required for installation and configuration"; "Free option ⚠️ Free trial available ✅ Free Community edition with most features"
2. n8n | watch_out_source | "https://docs.n8n.io/choose-n8n/" | same page as above. The prices ($24 and $20) stay in price_from, and link already points to https://n8n.io/pricing/ ("$24 /mo, billed monthly", "20€ /mo, billed annually").
3. ripple: ai-that-automates-work-between-my-apps | intro | replace "n8n builds powerful automations across hundreds of apps but is built for technical users, so the first setup can feel hard;" with "n8n builds powerful automations across hundreds of apps, and you can run it free on your own computer, but that setup takes technical skill;" | https://docs.n8n.io/choose-n8n/ (same quotes). The worker's ripple list missed this page. The old wording says n8n as a whole is for technical users, but n8n's own docs say the cloud version needs "None required" for technical skill.

## Optional (not blocking)
- elicit | watch_out | change the last sentence to "Cheaper Academic plans, such as Plus at $19 a month, are for academic users and nonprofits." | https://support.elicit.com/en/articles/16631472-academic-and-nonprofit-pricing "Elicit provides discounted plans specifically designed for academic users" / "nonprofits are encouraged to utilize the academic plans". This only works if watch_out_source changes, because the pricing page does not say who the plans are for. The worker's current wording is true, so this edit is optional.
- windsurf | watch_out | "Windsurf is now called Devin Desktop" is on https://devin.ai/desktop ("Devin Desktop is the new name for Windsurf"), not on its watch_out_source https://devin.ai/pricing. The card did not change in this batch. Fix it in a later batch.

## Changed cards (all CONFIRMED, read in real Chrome or curl)
- invideo price_from "$20/month": https://invideo.io/pricing/ Monthly: "$20 per seat/mo, billed monthly". Annual shows only "Was $20. $10 per seat/mo, billed annually" under the "Black Friday sale Up to 60% off" banner, so leaving out an annual figure is correct. Watch_out is on the page FAQ: "Unused credits do not roll over to the next month."
- colossyan price_from "$89/month ($59/month billed annually)": page script `monthly: { 1: { price: 89` and yearly "Professional Yearly -34% ... $59 /mo". The free plan has no watermark removal ("Watermark removal –"). FAQ: "your unused minutes will not roll over." BLACKFRIDAY40 is not published.
- aiva price_from "€15/month (€11/month billed annually)": monthly toggle "Standard Monthly €15 / month+ VAT Billed Monthly"; yearly "Standard Annually €11 / month + VAT". Copyright watch_out matches ("Copyright owned by AIVA" on Free and Standard, "Copyright owned by YOU" on Pro).
- elicit price_from "$75/month ($49/month billed annually)": Industry Monthly "Pro ... $75 Per user/month, billed monthly"; Yearly "$49 Save 35% Per user/month, billed as $588 annually". The Industry view has no Plus plan. Academic view: Monthly "Plus $19 Per user/month, billed monthly", Yearly "$11 ... billed as $132 annually". Decision: the help center says Academic plans are "specifically designed for academic users", with nonprofits also invited. They are not for everyone, so $75 Pro is the right price_from for a normal buyer. The worker's watch_out sentences are all on the pricing page.
- botpress price_from "$189/month ($150/month billed annually)": Monthly "Plus ... $189/mo billed monthly 250 conversations/mo included packs of 100 for $65 ($0.65/convo)"; annual "Plus $150/mo billed annually". Plus is the cheapest paid plan (Team is $750/mo). Watch_out is correct.
- kapwing price_from "$24/month ($16/month billed annually)": Monthly button "Pro ... $ 24"; Annual "$ 16" ("Save 33%" is the standing yearly toggle, not a sale). Watch_out: "Unlimited exports with a watermark", "Export videos up to 4 minutes long", "720p", "10 credits".
- poe watch_out: https://help.poe.com/hc/en-us/articles/19945140063636-Poe-Purchases-FAQs (Chrome) "Send far more messages than free users." and "starting at $4.99/month". Correct.
- notebooklm price_from "Free (paid plans from $4.99/month)": https://notebook.google/plans "Gemini Notebook in Google AI Plus / Pro / Ultra" plus the free "Try Gemini Notebook ... Standard limits". https://one.google.com/about/google-ai-plans/ "Google AI Plus $4.99/mo" with no promo next to it. The completely-free-ai-tools ripple is correct and needed (filter {"price_from": "Free"}).
- n8n watch_out_source: the prices are correct ("$24 /mo, billed monthly"). The "for free" part is not on the page; see required edits 1 and 2.

## Spot-checks of unchanged cards
- perplexity-comet: https://www.perplexity.ai/pro (Chrome) shows only "$17 /month when billed annually", with no Monthly/Annual toggle on the page. Help center has no Pro monthly price. So the annual-first price_from cannot be made monthly-first from the maker's own pages; leave it (the monthly price is unverified). "+$40 bonus Computer credits LIMITED TIME" is not published. Watch_out: help-center table "Browser Agent (Comet Assistant) Queries No" for Free. Correct.
- photoshop-generative-fill: (Chrome) "Photoshop ... US$22.99/mo Annual, billed monthly"; "Creative Cloud Pro ... Regularly at US$69.99/mo"; "Generative credits for AI features in Photoshop". The 57% off ($29.99, ends Dec 6) is not published. Correct. No cheaper plan with Photoshop is shown on this page; whether one exists elsewhere is unverified.
- windsurf: https://devin.ai/pricing "Free $0 Light quota to code with agents", "Pro $20 per month". Price is correct; for the rename source issue, see Optional.
- pi-ai: https://pi.ai/ (Chrome) "Sign up for free", "Log in to save your chat history past 60 days.", "Pi may make mistakes, so double-check important info." No price shown. Correct.
- lovable: https://lovable.dev/pricing "Pro ... $25 / month"; FAQ "daily grant of 5 build credits (up to 30 a month)". Correct. I did not toggle to the $21 yearly price ("2 months free" works out to about $20.83).

## Ripple list
- Worker's completely-free-ai-tools intro and meta_description replacements are correct and needed. They no longer name Gemini Notebook.
- Worker's botpress intro edit (ai-for-building-my-own-ai-helper) is optional; "$150 a month on a yearly plan" is still true.
- Missed: ai-that-automates-work-between-my-apps (n8n). It is only needed together with the n8n fix; see required edit 3.
- I searched questions.json for every changed provider (InVideo, Colossyan, AIVA, Elicit, Botpress, Kapwing, Poe, Gemini Notebook, n8n). No other price or free-plan wording conflicts.

## Structure check (script)
- providers-01a0.json is valid JSON with 20 cards and the same ids as providers.json. File ends "}\n]\n". The only key difference is n8n gaining watch_out_source (226 of 229 live cards already have it). All other diffs match recheck-01a0.md.

## Browser
- Session ag01a0r (profile ~/.config/pw-aiguide-review) was closed. A leftover daemon (my own, PID 69672) was stopped. `pgrep -f pw-aiguide-review` then printed nothing.
