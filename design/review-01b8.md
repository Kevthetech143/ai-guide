# Review 01b8 (ag01b8-review, Opus 5.5, 2026-12-20)

VERDICT: FIX 9/10 (one card, submagic, 2 fields; everything else ships)

## Diff check (providers-01b8.json vs providers.json)
- 20 cards, all ids exist, key order unchanged per card.
- File equals json.dumps(indent=2, ensure_ascii=False)+"\n".
- Changes match recheck-01b8.md exactly, nothing else moved:
  - typecast, brave-leo, musicgpt: price_from (format only)
  - lumo: price_from (Plus -> Basic), watch_out
  - submagic: price_from (format), watch_out_source
  - vidu: price_from (format), watch_out
  - msty: watch_out
  - last_checked -> 2026-12-20 on all 20.

## Live checks (curl with browser UA, all 200; rendered body read in headed Chrome session ag01b8r, profile pw-aiguide-recheck, no sign-in)
- lumo: https://proton.me/lumo. Yearly (default): "Lumo Basic / For everyday chats / $12.99 $9.99 /month ... Billed at $119.88 every 12 months"; Lumo Plus "$24.99 $19.99". Monthly toggle: "Lumo Basic ... $12.99 /month ... Billed at $12.99 every month"; Plus "$24.99"; Ultra "$49.99". Free: "Limited messages and chat history / Limited skills, projects, and scheduled tasks / Limited image generation"; Basic: "More usage / More image generation / More skills, projects, and scheduled tasks". "23% OFF" is the yearly-billing label, not a promo. Price and watch_out correct.
- typecast: https://typecast.ai/pricing Monthly "Basic ... $5 /month"; Yearly (select option) "$4.5 /month / $54 billed yearly". OK.
- brave-leo: https://brave.com/premium/ "Leo AI premium ... Annual payment $12.50/month $149.99/year / Monthly payment $14.99/month". OK.
- submagic: https://www.submagic.co/pricing Monthly toggle "Starter ... $19 /month ... 45 credits / month / 15 captioned videos ... 2 min video duration ... No watermark"; "Pro ... $39 /month ... AI Remove bad takes & silences"; Yearly "$12 /month ... Billed $144 a year". Price OK. Watermark sentence: see ruling 2.
- vidu: https://www.vidu.com/pricing Monthly Billing "Standard ... $10 /month ... 800credits monthly / Limited-time offer"; Yearly "$8.25 /month $10 Billed yearly as $99"; Free "10 references/month". The only "200" on the page is "Off-peak quota: 200 videos per day" (Ultimate); "up to 200 videos" is gone. Cut is right.
- musicgpt: https://musicgpt.com/pricing Monthly "Plus $11.99 ... Create 100 songs /month"; "Pro $21.99 ... Unlock all: Remix, Edit"; Yearly "Plus $9.99 / month Billed annually"; table "Monthly credits 500 credits / 5K credits", "Download cost 50 credits / Unlimited free". Card fully matches.
- msty: https://msty.ai/pricing/ "Aurum Annual $149 USD per user / year", "Aurum Lifetime $349"; matrix: Persona Chats, Crew Conversations, Knowledge Stacks "Limited"; Turnstiles, Shadow Personas, Insights, Forge Mode "—" on Free. "Studio Web" appears nowhere in the body (checked: false). Cut is right.
- Unchanged cards re-checked:
  - chatgpt OK. https://chatgpt.com/pricing "Free $0 ... Unlimited text chats ... Limited messages with uploads / Limited image creation / Limited voice chats"; "Go ... $8 / month ... This plan may include ads"; Plus $20. USD, no region note.
  - claude OK. https://claude.com/pricing "Free ... Limited usage every 5 hours and every week"; "Pro ... $17 Per month with annual subscription discount ($200 billed up front). $20 if billed monthly."; Claude Code "No" on Free, "Yes" on Pro (claude-code card also OK).
  - crush OK. See ruling 3.

## Rulings
1. lumo: CONFIRMED. Basic is the cheapest paid plan, $12.99 monthly / $9.99 billed annually, on https://proton.me/lumo body (both toggles). Plus is now the $24.99 tier. New watch_out is verbatim-true on the cited page. Ships as written.
2. submagic: neither URL carries all three watch_out sentences.
   - care.submagic.co free-trial article: has "Videos exported on the free plan carry a Submagic watermark" but NOT the $19 Starter, 45 credits, 2 minutes, or Pro $39 silence-removal facts.
   - submagic.co/pricing: has sentences 2 and 3 verbatim, and lists "No watermark" as a paid-plan feature, but does not say the free plan carries one.
   Keep the pricing URL (2 of 3 facts verbatim, and it is the official pricing page) and reword sentence 1 to what that page shows:
   -> submagic | watch_out_source | "https://www.submagic.co/pricing"
   -> submagic | watch_out | "Only paid plans remove the Submagic watermark. The $19/month Starter plan includes 45 credits (about 15 videos) a month and videos up to 2 minutes long. Automatic removal of silences and bad takes needs Pro ($39/month)."
   (Lead's alternative if he prefers the explicit free-plan wording: keep the care URL but then sentences 2 and 3 must be cut. I recommend the fix above.)
   Note only: Submagic's own help pages disagree on free credits ("15 credits a month" in the free-trial article vs "15 credits once when you sign up, not every month" in https://care.submagic.co/en/article/how-much-does-it-cost-to-use-submagic-1xm83pa/). The card states neither number, so no change.
3. crush: NO CHANGE. The card already reflects the retired free allowance: watch_out says "its free monthly allowance has ended, so you pay with a plan or prepaid credits starting at $5". https://hyper.charm.land/ plans: "Shred Diet $10 per month", Classic $20, Energy $50, Nitro $100, Animal $200, plus "Pay As You Go ... Start with five bucks." So price_from "Free app (optional Hyper model service: plans from $10/month, or prepaid credits from $5)" is exactly right. The FAQ line "I'm on the original Shred plan ... you'll be switched to Pay As You Go" applies only to legacy subscribers at the end of their cycle; new plans still start at $10. Nothing to change.
4. vidu + msty cuts: CORRECT. "up to 200 videos" and "Msty Studio Web" are not on the cited pages. Note only for vidu: the page tags credits "Limited-time offer"; 800 is the only number shown for Standard (no struck-through amount), so "800 credits a month" stays. Optional for msty, not required: the page says Free is "for personal, non-commercial use", a useful watch_out fact if the lead wants it later.

## Fixes (exact final values)
1. submagic | watch_out_source | "https://www.submagic.co/pricing"
2. submagic | watch_out | "Only paid plans remove the Submagic watermark. The $19/month Starter plan includes 45 credits (about 15 videos) a month and videos up to 2 minutes long. Automatic removal of silences and bad takes needs Pro ($39/month)."

Everything else in providers-01b8.json ships as written.

## Plain-language check (8th grade)
- All six reformatted price_from strings are in "Free (Plan $X/month; $Y/month billed annually)" form. Clear.
- lumo, vidu, msty watch_outs and the submagic fix: short, plain, no jargon.

## Question-page ripples
Confirmed none. Searched all 94 questions in data/questions.json (title, seo_title, meta_description, intro, how_picked, and every filter key incl. ids) for lumo, typecast, brave-leo/Brave, submagic, vidu, musicgpt, msty by id and name. Hits: ai-that-keeps-what-i-type-private and ai-you-can-use-without-an-account (Lumo, no plan name or limit claim); ai-that-reads-text-out-loud (Typecast, no price); ai-that-summarizes-a-web-page, ai-built-into-my-web-browser (Brave Leo, "only comes with the Brave browser", still true); ai-for-short-videos-tiktok-reels, ai-that-adds-subtitles-to-videos, ai-for-editing-videos (Submagic "free exports carry a watermark", still true and consistent with the fix); ai-that-turns-a-photo-into-a-video, ai-that-puts-a-character-in-a-video (Vidu "free plan is limited", true); ai-that-writes-a-song-with-lyrics (MusicGPT, no price); one-app-for-many-ai-chatbots (Msty "a bit more setup", true). No page mentions "Lumo Plus", "Studio Web" or "200 videos" (0 hits). Only non-id filters are categories / free_tier / skill_level / runs_on_your_computer / open_weights / price_from == "Free"; no changed card changes any of those (all keep free_tier true and a "Free (" price, not exactly "Free").

## Not re-checked by me
easy-diffusion, krita-ai-diffusion, open-webui, morphic, basic-pitch (GitHub notes), adobe-firefly, capcut-ai, audimee, antigravity, claude-code beyond the shared claude.com/pricing table. Worker's notes stand, unverified by me.

## Browser
Session ag01b8r closed ("Browser 'ag01b8r' closed"). `pgrep -f pw-aiguide-recheck` printed nothing (exit 1).
