# Review 01b7 (ag01b7-review, Opus 5.5, 2026-12-19)

VERDICT: FIX 9/10 (2 one-field fixes, then SHIP)

## Diff check (providers-01b7.json vs providers.json)
- 20 cards, all ids exist, key sets and key order unchanged per card.
- File equals json.dumps(indent=2, ensure_ascii=False)+"\n".
- Changes match recheck-01b7.md exactly, nothing else moved:
  - mureka-ai: watch_out
  - ultimate-vocal-remover: good_for, watch_out
  - wispr-flow: price_from (format), good_for, watch_out, watch_out_source
  - liner: price_from (format), watch_out
  - undermind: price_from, watch_out
  - pixelcut: price_from (format)
  - draw-things: watch_out_source
  - last_checked -> 2026-12-19 on all 20.

## Live checks (curl with browser UA + headed Chrome session ag01b7r, profile pw-aiguide-recheck, no sign-in)
- mureka-ai: https://www.mureka.ai/subscribe 200. Rendered body: "Compare Plans / Find the plan that works best for you / Feature / SAVE 20% with Yearly billing", 0 "$" in the body. Sign-in popup on the same page: "Sign in to Mureka / Get free song creations every day / Continue with Google". FAQ: "Premier ... unlocks 12-stem splitting ... MIDI/WAV exports". /pricing, /subscription, /subscription-info all 404. The home page HTML has a hidden SEO block ("Basic Music & Speech plan is $8 per month (billed annually at $96) ... Pro plan costs $24 per month") but it is NOT in the rendered body (0 hits in browser innerText) and uses old plan names, so it does not count. Prices are sign-in gated: confirmed.
- ultimate-vocal-remover: https://ultimatevocalremover.com/ 200: "v6.0.3 · NOW AVAILABLE FOR WINDOWS AND MAC", "UVR6 is here for Windows and Mac! Linux comes next.", "Until then, UVR5 has you covered on Linux.", Donate link. GitHub API: not archived, pushed 2026-12-18, release v6.0.3 published 2026-12-18 with Windows setup.exe (standard, RTX50, AMD, DirectML) and MacOS arm64 + x86_64 dmgs. README: "runs entirely on your own computer"; "Pick the installer that matches your graphics card"; "Also the one to pick if your computer has no supported graphics card. UVR then runs on the processor."; "macOS stops UVR6 the first time you open it, because it isn't signed with Apple yet."; "Linux: Coming after the Mac version."; "The Ultimate Vocal Remover code is MIT-licensed" (GitHub license field says NOASSERTION; README says MIT).
- wispr-flow: https://wisprflow.ai/pricing 200. Monthly "Pro ... $15 per person/month"; Annual "$12 per person/month, billed annually"; "Wispr Flow Dictation Mac, Windows, Linux, iPhone, iPad, and Android"; "Support 100+ languages"; "Weekly dictation allowance", table "Word limit Limited words per week / No limits". "2,000" appears nowhere on the page (cut is right).
- liner: https://liner.com/pricing (browser): Free "100 credits/week", "1 file upload/day (up to 25MB/file)", "Answers with ads"; Pro "$17.99" monthly, "$14.99 /month, billed annually". Note: the worker said "may run out quickly" was not on the page; it IS in the FAQ ("a free account offers limited credits which may run out quickly with just a few tasks"). The new sentence is still true and more concrete, so it ships.
- undermind: https://www.undermind.ai/#pricing (browser, all four toggle states): Academic Monthly "$20 per month"; Academic Annual "$16 per month, billed annually"; Industry Monthly "$75 per month"; Industry Annual "$60 per month, billed annually"; "Standard rate limits on chats and searches"; "10x higher usage limits". Team "$15 per person per month, billed annually / 5 seats at $15" is a 5-seat minimum, so Pro stays the cheapest plan one person can buy.
- pixelcut: https://www.pixelcut.ai/pricing (browser): Monthly "Pro $10 per month"; Yearly "$8 per month, billed yearly"; Free "Limited Background Removal / Limited Upscale". OK.
- draw-things: https://drawthings.ai/pricing/ 200: "$8.99/mo Draw Things+ ... Increased Cloud Compute limits"; "FREE ACCOUNT Community ... Use Cloud Compute for free". New watch_out_source OK.
- Unchanged cards I re-checked:
  - jammable OK. https://www.jammable.com/pricing: "Basic ... $1.99 $8.99 first month, then $8.99 a month" ($1.99 is a first-month promo; $8.99 is the list price); "What can I do without a plan? ... Making covers, downloading them, text to speech and duets all need a plan." Still no free plan. Terms 200: "you have all the necessary rights, consents and permissions to upload Your Content".
  - buzz OK. README: "Buzz now requires Apple silicon. The last version to support Intel Macs is 1.4.5."; "App is not signed, you will get a warning"; latest release v1.4.5 (2026-08-23). Card matches.
  - kokoro-tts OK. hexgrad/kokoro Apache-2.0, not archived, last push 2025-08-06 (going quiet, note only, as the worker said).

## Rulings
1. mureka-ai. New watch_out is true and sourced: all three sentences are on https://www.mureka.ai/subscribe (popup + FAQ). Cutting the old 4/day, 500 songs, MP3-only and $30 facts was right; none is visible. last_checked 2026-12-19 is fine under the 12-18 rule (site up, prices gated).
   price_from should NOT stay "$10/month (Pro; $8/month billed yearly at $96)": it has been unverified for 4 checks, the card now says "You must sign in to see prices" right under a dollar price, and build.py turns any "$" in price_from into a JSON-LD Offer price (10), i.e. we publish an unverified price as structured data. The 2026-09-14 rule (unverifiable price is not published) wins. Same pattern as onyx. With no "$", build.py emits no Offer, price_line prints it as written, and the completely-free-ai-tools filter (price_from == "Free") is unaffected.
   -> mureka-ai | price_from | "Free (paid plans: sign in to see prices)"
   (This overrides the lead's 12-18 "keep old price values" line; lead's call.)
2. undermind. The worker's string is accurate (all four numbers seen) but long, with nested brackets. The industry prices ($75, $60) are already in watch_out, so price_from only needs the cheapest plan in bracket form plus the industry pointer:
   -> undermind | price_from | "Free (Pro $20/month; $16/month billed annually; industry users $75/month)"
3. ultimate-vocal-remover. Confirmed: UVR6 v6.0.3 shipped 2026-12-18 for Windows and Mac (both Mac chips), Linux not yet; unsigned-app note is verbatim in the README. good_for and watch_out ship as written. Other fields: runs_on_your_computer true (correct), skill_level easy (still fair: normal installers; the Mac first-open step is covered in watch_out; changing it would also ripple into the ai-that-takes-vocals-out-of-a-song skill_level filter), link https://ultimatevocalremover.com/ 200 (correct), price_from "Free (donations welcome)" (correct), open_weights true (unchanged). No change needed. Optional, not required: the site says "Until then, UVR5 has you covered on Linux", so the lead may prefer good_for "...for Windows and Mac (Linux users can use the older UVR5 for now) that splits..."; current text is not wrong.

## Fixes (exact final values)
1. mureka-ai | price_from | "Free (paid plans: sign in to see prices)"
2. undermind | price_from | "Free (Pro $20/month; $16/month billed annually; industry users $75/month)"

Everything else in providers-01b7.json ships as written.

## Plain-language check (8th grade)
- wispr-flow, liner, pixelcut now in "Free (Pro $X/month; $Y/month billed annually)" form. Clear.
- UVR watch_out, mureka watch_out, liner watch_out, wispr watch_out: short, plain, no jargon. OK.

## Question-page ripples
Confirmed none. I searched every question (title, intro, meta_description and all filter keys incl. ids) for all 7 changed cards (mureka-ai, ultimate-vocal-remover, wispr-flow, liner, undermind, pixelcut, draw-things), by id and name. Hits: ai-music-generator-on-my-computer, ai-that-takes-vocals-out-of-a-song, ai-that-splits-a-song-into-instruments (UVR: "free apps that run on your own computer", true); ai-that-removes-photo-backgrounds, ai-that-makes-a-small-photo-bigger, ai-that-removes-objects-from-photos (Pixelcut "free plans with limits", true); ai-that-writes-a-song-with-lyrics, ai-background-music-for-my-videos (Mureka, no price/limit claim); ai-for-finding-scientific-papers (Undermind, ids only); ai-that-researches-a-topic-and-writes-a-report, ai-search-that-shows-its-sources (Liner, no price/credit claim); ai-image-generator-on-my-computer, ai-that-keeps-one-art-style (Draw Things "free app for iPhone, iPad and Mac", true). Wispr Flow is on no page. Only one page filters on price_from (completely-free-ai-tools, exact "Free"); none of these cards is or becomes exactly "Free". My two fixes keep free_tier and the leading "Free", so no ripple.

## Not re-checked by me
spleeter, diffrhythm-2, stemroller, piper-tts, f5-tts, dia2, yue, vibe, handy, swarmui (worker's GitHub notes stand, unverified by me).

## Browser
Session ag01b7r closed ("Browser 'ag01b7r' closed"). `pgrep -f pw-aiguide-recheck` printed nothing (exit 1).
