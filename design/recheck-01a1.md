# ai-guide-01a1 recheck (2026-12-01), batch 40: the 20 oldest cards

Patch file: data/providers-01a1.json (20 verified cards as they should read after the merge). All 20 get last_checked "2026-12-01"; wellsaid-labs already had watch_out_source, the other 19 got watch_out_source = their pricing link. No link changed (all return 200 or render in Chrome; scite blocks curl with 403 but renders in real Chrome). Browser session ag01a1 closed; `pgrep -f pw-aiguide-recheck` printed nothing.

## Changed fields
- mubert | price_from | "$14/month" -> "$14/month ($11.67/month billed annually)" | https://mubert.com/render/pricing | Creator "$14 / month", annual "$11.67 /mo ... Billed $140". No sale banner on the page now; the annual bracket is back.
- pictory | price_from | "$29/month ($25/month billed annually)" -> "$29/month" | https://pictory.ai/pricing | Page is in Cyber Monday mode ("50% off all plans"). Monthly view: Starter "$14.50 Was $29 per month, billed monthly". Annual view shows only the promo "$12.50" (its "Was $29" strike price is not the annual list price). The regular $25 annual rate appears only in the page title tag ("From $25 per Month"), which is not verified, so the bracket is reverted. Lead may restore "($25/month billed annually)" once the sale ends and the page shows it.
- pictory | watch_out | "There is no ongoing free plan, only a 14-day trial that exports at 720p, and paying month to month costs $29 instead of $25." -> "There is no ongoing free plan, only a 14-day free trial that exports at 720p." | https://pictory.ai/pricing | "Free trial 14 days free"; export table "Maximum resolution 720p" in the Free trial column. The "$29 instead of $25" half cut for the same reason as above.
- vapi | watch_out | "The $0.05 a minute covers only Vapi's own fee. The AI model, voice, transcriber, and phone line cost extra, so the page's 1,000-minute example adds up to $82 to $129 a month." -> "The $0.05 a minute covers only Vapi's own hosting fee. The AI model, voice, and transcriber are billed on top at cost, so the page's 1,000-minute example adds up to $83 to $129 a month." | https://vapi.ai/pricing | Estimate for 1,000 minutes: Hosting "$50", Transcriber "$10", Intelligence Model "$8 - $45", Voice "$15 - $24", "Transport Fee Vapi Telephony / SIP $0" (so $83 to $129, not $82; and the page shows no phone-line charge); "Pre-paid, $0.05/min Vapi hosting. Models pass-through at cost".

## Verified, no field changed (only last_checked, plus watch_out_source where missing)
- speechify | https://speechify.com/pricing/ | Free "10 robotic sounding voices"; Premium "$29 /Month or $139 billed yearly" (bracket left off, as before).
- wellsaid-labs | https://www.wellsaid.io/ | "Plans are scoped with our team based on how much voiceover you produce"; "WellSaid doesn't offer a free plan."; "Get a demo".
- opus-clip | https://www.opus.pro/pricing | Free "60 credits per month", "Has watermark", "After 3 days, the clips will no longer be exportable"; Starter "$15 billed monthly", "150 credits", "Starter plan only available in monthly".
- synthesia | https://www.synthesia.io/pricing | Starter monthly "$19", yearly "$14 /month, $168 billed yearly"; a "$9 first month" promo is shown (not published); Basic $0 "10 minutes of Studio video", "Videos carry a Synthesia watermark"; "Up to ~12 minutes of Studio video / month".
- scite | https://scite.ai/pricing | Basic "$12 / month" billed yearly, "$20" when the yearly switch is off; "Start free 7-day trial"; FAQ "automatically enrolled in the subscription plan you selected ... cancel anytime before the trial ends". No free plan.
- lindy | https://www.lindy.ai/pricing | Team "$29.99 /mo, 3,000 credits"; Free "$50 in credits", "Free credits last 7 days"; FAQ "don't roll over". $29.99 is the only price shown (no $49.99).
- typebot | https://typebot.com/pricing | Free "200 chats /months"; Starter "$39 /month", "2,000 chats"; "A chat is counted whenever a user starts a discussion"; "we can only offer monthly plans". GitHub baptisteArno/typebot.io: latest release v3.19.1 (2026-10-20), pushed 2026-11-07, not archived, license FSL-1.1-Apache-2.0 (Functional Source License, turns Apache 2.0 later); still downloadable/self-hostable. open_weights false, runs_on_your_computer true hold.
- narakeet | https://www.narakeet.com/docs/pricing/ | "The 6 USD package gives you 30 minutes ... top-up purchase"; free accounts "Commercial use No"; "You will be charged every time you build the full result".
- wisecut | https://wisecut.ai/pricing | In Monthly view: Starter+ "US$ 29 /mo"; under "editing-only plans": Starter "US$ 19/month" (yearly view "US$ 189/year"), no Autopilot; Free "Exports and downloads up to 3 min in 480p"; Starter+ "300 credits/month", "1 credit = 1 processed minute". A Black Friday banner is on the page; list prices only, none published.
- relevance-ai | https://relevanceai.com/docs/get-started/pricing | "Pro — $19 / month annual, $29 / month monthly"; "2,500 / month" Actions, "$20 / month" Vendor Credits; "The Free plan is retired".
- copy-ai | https://www.copy.ai/prices | Chat "$29/mo Billed monthly"; "$24/mo Billed $288/yr". No free plan shown (a "Try for free" button only).
- getimg-ai | https://getimg.ai/pricing | Entry "$15 monthly" (list; Black Friday "40% off your first payment" shows $9, not published), "$180 yearly"; "8 000 credits"; "Access to selected models"; FAQ "Plan credits do not roll over", "No, the API credits are not included in the subscription plans".
- augment-code | https://www.augmentcode.com/pricing | Standard "$20 /month ... $20 of usage included every month", up to 50 seats flat; FAQ "billed at the provider's public API list price", "a flat 40% fee on LLM usage", "you can top up as you go". Plans are Standard $20 / Business $100.
- gumloop | https://www.gumloop.com/pricing | Pro "$37 / month", "14-day free trial", "20k per month", "Orchestration Fee 8%"; FAQ "Your agents will stop working ... Credit overage is not enabled by default ... $0.005/credit", "you don't bank what you didn't use". No free plan.
- kagi | https://kagi.com/pricing | Trial "100 searches, Free" (a limited trial, not a free plan; free_tier false holds); Starter "300 searches $5 /mo"; Professional $10 unlimited; annual "10% off" (price not shown, no bracket added).
- kits-ai | https://www.kits.ai/pricing | Free $0 "15" conversion minutes; Starter "$10 per month", "2 voice slots".
- listnr | https://listnr.ai/pricing | Free "$0, 1,000 credits to start"; "$19 per month" "$190 annually", "20,000 credits/month", "~2 hours of voice generation".

## Notes
- Promos seen, not published: synthesia $9 first month; getimg-ai $9 first month and 40% off first payment; pictory Cyber Monday 50% off (also hid its annual price); wisecut Black Friday banner.
- No watch_out sentence on the 20 contains a promo price after the edits above. Nothing found shut down.

## Question-page ripples
None. Searched data/questions.json (title, intro, meta_description) for Mubert, Pictory, Vapi (the only cards with changed price_from or watch_out). The sentences found (free-ai-music-maker, ai-background-music-for-my-videos, paid-ai-video-generator, ai-that-turns-a-blog-post-into-a-video, ai-that-answers-my-customers) say only "audible watermark", "no ongoing free plan, only a 14-day trial", "charge extra for the AI model and the voice", which all still hold.

unchanged: speechify, wellsaid-labs, opus-clip, synthesia, scite, lindy, typebot, narakeet, wisecut, relevance-ai, copy-ai, getimg-ai, augment-code, gumloop, kagi, kits-ai, listnr
changed: mubert (price_from), pictory (price_from, watch_out), vapi (watch_out)
unreachable: none
checked: 20/20
