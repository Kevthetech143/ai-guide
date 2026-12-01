# Review 01a1 (2026-12-01), reviewer for ag01a1-worker (Opus 5.5)

## Verdict: FIX 7/10

Mubert and Pictory are correct. The JSON structure is clean. Two required fixes:

1. Lindy's price is wrong. Real Chrome and curl both show Team at $49.99 a month for 5,000 credits. $29.99 appears only in hidden schema/meta tags. The worker's note "$29.99 is the only price shown (no $49.99)" is not what the live page shows.
2. Vapi's new "$83" is wrong. The page prints "Estimated Total $ 82 – $ 129 /mo". The worker added up the rounded line items. The exact per-minute rates add up to $81.80, which rounds to $82.

## Required edits

1. lindy | price_from | "$49.99/user/month" | https://www.lindy.ai/pricing (real Chrome) "Team ... $ 49.99 /mo 5,000 credits / mo"; "Every active user in your workspace is billed, from $49.99 a month for 5,000 credits each." The credits dropdown starts at "5,000 credits $49.99". The page has no annual option.
2. lindy | watch_out | "The $50 of free credits lasts only 7 days, then paid use starts at $49.99 per user per month. Credits do not roll over, and bigger jobs use more of them." | same page: "$50 in credits for free", "Free credits last 7 days", FAQ "credits refresh at the start of each billing cycle and don't roll over", "bigger jobs use more".
3. vapi | watch_out | "The $0.05 a minute covers only Vapi's own hosting fee. The AI model, voice, and transcriber are billed on top at cost, so the page's 1,000-minute example adds up to $82 to $129 a month." | https://vapi.ai/pricing "Estimated Total $ 82 – $ 129 /mo"; rates "Deepgram $0.0095 - $0.0099/min", "OpenAI $0.0077 - $0.0452/min", "ElevenLabs $0.0146 - $0.0238/min", Hosting "$50" (50 + 9.5 + 7.7 + 14.6 = 81.8); "Pre-paid, $0.05/min Vapi hosting. Models pass-through at cost". Removing the phone line is correct: "Vapi Telephony / SIP $0".

## Changed cards
- mubert price_from "$14/month ($11.67/month billed annually)": CONFIRMED (curl) "Creator Non-commercial $ 11 . 67 /mo $ 14 / month Billed $140"; plan data "save 2 months, billed annually" (the standard yearly discount, not a sale). The "Black Friday" text is only in unused translation strings. The watch_out still holds: "Audible watermark Included" and "Attribution required Included" on the free Ambassador plan, plus "Tracks cannot be registered in any Content ID systems". Note: the Spotify and Content ID limits in the page disclaimer apply to every plan, not only the free one. The current wording is not false, so no edit.
- pictory price_from "$29/month" and watch_out: CONFIRMED (curl) "Cyber Monday Sale: 50% off all plans"; "Starter Cyber Monday Offer $12 .50 Was $29 $14 .50 Was $29 per month, billed annually per month, billed monthly"; "Free trial 14 days free"; "Maximum resolution Free trial: 720p". Leaving out the annual figure during a sale matches the 01a0 invideo decision. Optional, after the sale: the page's own title and meta description say "From $25 per Month", and the $12.50 sale price is exactly 50% of $25. So "($25/month billed annually)" can come back once the page shows it again.
- vapi: see required edit 3. Everything else in the new wording is on the page.

## Spot-checks of unchanged cards (7)
- lindy: WRONG, see required edits 1 and 2.
- synthesia "$19/month ($14/month billed yearly)": "Starter $19 $9 first month /month then $19 per month"; yearly "$19 $14 /month $168 billed yearly". The $9 promo is not published. Watch_out matches: "10 minutes of Studio video / month", "Up to ~12 minutes", "Videos carry a Synthesia watermark". Caveat (unverified): a "Save up to 50% on yearly plans" Cyber Week banner is live. $14 is the same yearly price the card had on 11-18, so I treat it as the list price.
- kagi "$5/month": "Starter 300 searches $5 /mo"; "Trial 100 searches Free"; "Annually - 10% off". Correct.
- augment-code "$20/month": "STANDARD $20 /month flat ... $20 of usage included every month"; "billed at the provider's public API list price", "a flat 40% fee on LLM usage", "top up as you go". Correct.
- wisecut "$19/month (Starter, editing only), or $189/year": in Chrome, after clicking "editing-only": monthly "Starter US$ 19/month", yearly "Starter US$ 189/year" (this is the plan, not the 1,440-credit US$189 pack). Free plan "Exports and downloads up to 3 min in 480p"; "1 credit = 1 processed minute". Correct.
- getimg-ai "$15/month": Chrome Monthly "$15 $9 /month for the first month, then $15 monthly"; Yearly "$108 for the first year, then $180 yearly". So $15/month both ways, and no bracket is needed. $9 is the Black Friday promo and is not published. FAQ "Plan credits do not roll over"; "Access to selected models". Correct.
- mubert / pictory / vapi pages were also read in full (above).

## watch_out_source
- All 20 cards already had watch_out_source in providers.json. The patch does not change any of them. The worker's note "the other 19 got watch_out_source" is wrong, but this only affects the note, not the data. Every watch_out sentence I checked (11 cards) is on its source. The exceptions are the Lindy price and the Vapi $83 (edits 1-3).

## Structure check (script)
- providers-01a1.json is valid JSON with 20 unique ids, all present in providers.json. Key order and key set are the same as in providers.json. The file ends "}\n]\n". Every card has last_checked "2026-12-01". The only other diffs are mubert price_from, pictory price_from and watch_out, and vapi watch_out.

## Question-page ripples
- Mubert (free-ai-music-maker, ai-background-music-for-my-videos), Pictory (paid-ai-video-generator, ai-that-turns-a-blog-post-into-a-video) and Vapi (ai-that-answers-my-customers) all still hold.
- Lindy (ai-that-does-tasks-for-me, ai-that-manages-my-calendar) names no price, so the Lindy fix needs no ripple.

## Browser
- Session ag01a1rv (profile ~/.config/pw-aiguide-review). `close` reported the browser was not open, but its daemon and Chrome were still running (my own, PIDs 25222 and 25367). I stopped them. After that, `pgrep -f pw-aiguide-review` printed nothing.
