# recheck-01bd (2026-12-26, worker ag01bd, Sonnet 5.5)

## Changed fields
- perplexity-comet | price_from | "$17/month (Perplexity Pro, billed annually)" -> "$20/month ($200/year billed annually)" | https://www.perplexity.ai/help-center/en/articles/12167980 | "Perplexity Pro: $20/month or $200/year" (page prints no per-month annual figure, so yearly total used). Comet free-plan limit still confirmed at https://www.perplexity.ai/help-center/en/articles/11187416-which-perplexity-subscription-plan-is-right-for-you (table row "Browser Agent (Comet Assistant) Queries": Free = "No", Pro = "Monthly limits"). watch_out and watch_out_source unchanged.
- All 20 cards: last_checked -> "2026-12-26".

unchanged (facts re-verified, only last_checked bumped): windsurf, lovable, otter, descript, notebooklm, photoshop-generative-fill, amazon-q-developer, aider, bolt-new, playground-ai, huggingchat, chatsonic, pi-ai, invideo, opus-clip, colossyan, aiva, mubert, elicit
unreachable: none
checked: 20/20

## Evidence for the known-watch items
- windsurf: https://devin.ai/pricing shows Free $0, Pro $20/month, Max $200, Teams $80; FAQ "Free plan includes a light quota to code with agents". https://devin.ai/desktop: "Devin Desktop is the new name for Windsurf." Link 200.
- otter: rendered page body (real Chrome) prints Pro "$8.33 /user/month" on Annual tab and "$16.99 /user/month" on Monthly tab; Free "300 monthly transcription minutes", "3 lifetime audio/video file imports". A banner shows "2027 Head Start Sale: 40% off Pro annual" (promo, not published).
- descript: pricing page prints Hobbyist "$16" and "$24" per person / month, "Saving up to 35%", Free "60 minutes (1 hr) / month". CAVEAT: the Monthly/Annual toggle did not visibly change the numbers in my automated read, so which figure is monthly vs annual rests on the existing card plus "$24 monthly / $16 annual = about 33% off" (unverified by toggle).
- notebooklm: https://notebook.google/ says "NotebookLM is now Gemini Notebook as of July 2026"; $4.99/mo for Google AI Plus is printed at https://one.google.com/about/google-ai-plans/ (the notebook.google/plans page lists Notebook inside Plus/Pro/Ultra but prints no price).
- photoshop-generative-fill: https://www.adobe.com/products/photoshop.html (browser; curl gets 403) prints "US$22.99/mo ... Annual, billed monthly"; Creative Cloud Pro "US$69.99/mo" (a first-3-months US$34.99 promo is shown; not published); 7-day free trial only.
- amazon-q-developer: https://aws.amazon.com/q/developer/pricing/ "Pro Tier: Expanded limits $19/mo. per user", perpetual Free Tier; https://aws.amazon.com/q/developer/ "On April 30, 2027, AWS will discontinue support for Amazon Q Developer IDE plugins ... explore Kiro". No rename.
- aider (GitHub Aider-AI/aider): Apache-2.0, not archived, latest release v0.86.0 on 2025-08-09 (about 16 months ago), last commit 2026-05-22 (about 7 months ago). NOTE ONLY: release cadence going quiet (no release in 12+ months); commits not yet 12 months old. Card text unchanged.
- huggingchat (huggingface/chat-ui): Apache-2.0, not archived, pushed 2026-12-24, latest release v0.10.0 on 2026-05-11. https://huggingface.co/docs/inference-providers/en/pricing: Free users "None" monthly credits, PRO "$2.00"; https://huggingface.co/pricing prints PRO "$9".
- pi-ai: https://pi.ai/ loads in a browser (curl 403) and chats; prints "Log in to save your chat history past 60 days." and "Pi may make mistakes, so double-check important info."
- invideo: https://invideo.io/pricing/ Starter "$20" per seat/month ("Was $20. $10 per seat/mo, billed annually" shown under a CHRISTMAS SALE banner, so no annual bracket published); "Unused credits don't roll over to the next month."
- opus-clip: Starter "$15 billed monthly ... 150 credits", "Starter plan only available in monthly"; Free 60 credits, watermark, "After 3 days, the clips will no longer be exportable".
- colossyan: Professional "$59 /mo" on Yearly toggle, "$89 /mo" on monthly toggle (rendered); Starter free, FAQ "unused minutes will not roll over".
- aiva: Standard "EUR 15 / month" monthly, "EUR 11 / month" billed annually; Pro EUR 49 monthly / EUR 33 annually; copyright and monetization lines match watch_out.
- mubert: Creator "$11.67 / $14 ... Billed $140"; free has audible watermark and attribution. Note only: the FAQ says Spotify/Content ID bans apply to ALL Render plans, not just free; current wording is loose but not false.
- bolt-new: Pro "$25" monthly / "$18" yearly (Total $216 vs $300); Free 300K daily and 1M monthly tokens.
- lovable: Pro "$25 / month", Yearly toggle shows "$21" ("Originally $25 per month"); free "5 build credits (up to 30 a month)".
- playground-ai: Pro "$15" / "$12 /mo" annual, "$144 will be charged in total annually"; Free "5 images every 3 hours", "6 monthly credits".
- chatsonic: Essentials "$99" per month monthly, "$79 per month, billed annually"; 7-day free trial.
- elicit: Industry Pro "$75 per user/month, billed monthly" / "$49 ... billed as $588 annually"; Free plan; Academic filter shows Plus "$19".

## Other notes
- Link status: all card links return 200; lovable.dev returns 403 to curl but renders in real Chrome.
- OUT-OF-BATCH FLAG: the perplexity card's price_from "$20/month ($17/month billed annually)" and watch_out "$17 a month when you pay for a year" - the help-center page 12167980 only prints "$20/month or $200/year" and no $17 per-month figure. Per the 01bc lesson the lead should consider "$20/month ($200/year billed annually)" there too (I did not check the Perplexity pricing page itself; unverified either way).
- Browser: session ag01bd closed; `pgrep -f pw-aiguide-recheck` printed nothing.

## Question-page ripples
None. Only perplexity-comet price_from changed. questions.json pages naming Comet (ai-that-browses-websites-for-me, ai-that-summarizes-a-web-page, ai-built-into-my-web-browser; filter ids included) mention "a paid plan" and browsing-history privacy, never a dollar figure, so nothing becomes wrong.
