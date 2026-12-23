# Review 01ba (ag01ba-review, Opus 5.5, 2026-12-23)

VERDICT: FIX 8/10. The 20-card patch is clean and correct except for one card: cursor. That card needs a new link and new name and company fields, because Cursor was bought by SpaceX and renamed Grok Build. Every other card ships as written.

## Diff check (providers-01ba.json vs providers.json)
- 20 cards. Every id exists in providers.json. Key sets and key order are the same on every card.
- The file is byte-equal to json.dumps(indent=2, ensure_ascii=False)+"\n", so it parses and keeps the schema.
- The changes match recheck-01ba.md exactly. Nothing else moved:
  - price_from, format only (", or" -> ";"): viggle, klangio, base44, chatbox, lobehub, anara, brave-search
  - price_from, plan named: devin "Free (Pro plan $20/month)", github-copilot "Free (Pro plan $10/month)"
  - watch_out: viggle (the Seedance wording)
  - last_checked -> 2026-12-23 on all 20

## Live checks (curl with a browser user agent; JS-only pages rendered in headed Chrome, session ag01bar, profile pw-aiguide-recheck, no sign-in; session closed, `pgrep -f pw-aiguide-recheck` printed nothing)

Changed cards (all OK):
- viggle OK. https://viggle.ai/pricing: "Pro Was $9.99 $7.99 /month" (Monthly/Yearly -20%); Pro "80 credits/month ... All models except Seedance"; Pro Plus "Was $19.99 ... Access to all models"; table "Asset storage 7 days Permanent", "Seedance — — Yes Yes", "Simultaneous generations 1". The new watch_out is true.
- klangio OK. https://klang.io/pricing/ (rendered): "Pro ... $19.99 $8.33 /month Billed annually ... 50 transcriptions/month Transcribe up to 15 minutes ... PDF, MIDI, Guitar Pro & MusicXML"; "Ultimate $29.99 $12.50"; FAQ "$19.99 per month or $99.99 per year"; "demo transcriptions of up to 30 seconds". A "WINTER SALE 30% OFF" banner is showing; the sale price was correctly not used.
- base44 OK. https://base44.com/pricing: Monthly toggle "Starter ... $20 /mo 100 message credits ... Connect a domain"; Annual "$ 16 /mo Billed annually"; Free "25 message credits /mo ... Up to 5 apps".
- chatbox OK. https://chatboxai.app/en/pricing: "Lite $3.50 / Month ... $3.99 / Month"; "Pro $16.70 ... $19.99"; "10,000 Daily reset"; Work Mode "Trial only"; "Unlock more advanced model capabilities with Pro and above".
- lobehub OK. curl gets HTTP 402, so I checked the rendered page: https://lobehub.com/pricing "Plus 10% off $18 /month $216 / Year"; comparison "Plus $20.0 Month"; Free "Standard models One-time trial credits About 50 agent tasks 15 MB file storage"; FAQ "Plus models are more capable, higher-priced models, available on Plus and above".
- anara OK. https://anara.com/pricing: Yearly "Plus $8 / month / seat, billed yearly"; FAQ "Plus is $10, Pro is $20, Max 5x is $100 ... Billed yearly, they are $8, $16"; "20MB or 120 pages per upload"; Max "Deep Search for multi-step, complex research tasks".
- brave-search OK. Checkout https://account.brave.com/?intent=checkout&product=search (rendered): "Annual payment ... $2.50 /month. $29.99 /year Monthly payment $3.00 /month". watch_out_source https://search.brave.com/help/premium: "Brave Search results include paid ads", "Brave Search Premium is exclusively available on the Brave Browser."
- devin OK. https://devin.ai/pricing: "Free $0 Light quota to code with agents"; "Pro $20 per month"; "Purchase extra usage at API pricing"; Max $200, Teams $80.
- github-copilot OK. https://github.com/features/copilot/plans: "Free $0 ... Pro $10 per month ... Pro+ $39 per month ... Max $100 per month"; "Copilot Free users are limited to 2,000 completions". The page shows no annual price, so no bracket is needed.

Unchanged paid cards (all OK):
- elevenlabs OK. https://elevenlabs.io/pricing: "Starter Billed monthly $1 first month Then $6 per month Billed yearly, $60 a year regular price $6, now $5 /mo"; "Free is $0 with 10,000 credits". The $1 promo was correctly not used.
- kling OK. https://kling.ai/app/membership/membership-plan (rendered): "Standard $6.99 / 1st mo $10 30% Off 1st Then $8.8/month"; Basic "$0 Free" shows "-" for watermark removal and commercial use. The $10 list price follows the lead's earlier rule; the ongoing $8.80 is a known flag from batch 019b/019y.
- pika OK. https://pika.art/pricing: "Starter ... $10 /mo Billed monthly"; "Price / mo (annual, –20%) $0 $8 $28"; Free "Try all models with credit packs ... Not included: Commercial license"; "Monthly credits 0 · credit packs only". A "Free until Jan 1 Fish Audio S3 Pro" promo is showing; it was correctly not used.
- suno OK. https://suno.com/pricing: "Pro ... $10 $8 / month Billed $96/year"; Free "No commercial rights".
- runway OK. https://runway.com/pricing: "Standard ... $15 $12 /month"; FAQ "Gen-4.5 uses 12 credits per second of generated video".

## FIX (cursor only)

Source facts (all fetched live today):
- https://cursor.com/pricing returns 308 to https://grok.com/pricing.
- https://cursor.com/ (200) footer: "Cursor is now Grok Build." It also lists "Aug 14, 2026 · Company · Cursor is now a part of SpaceX" and still carries "© 2026 Anysphere, Inc." plus a "Download for macOS" button.
- https://cursor.com/blog/joining-spacex: "Cursor has officially been acquired by SpaceX. This completes the acquisition process that started in April."
- https://grok.com/news/cursor-is-now-grok-build (datePublished 2026-11-30): "Today, we're bringing SpaceXSI's and Cursor's AI coding products together under one name: Grok Build. Cursor becomes the Grok Build desktop app ... The core app experience is unchanged: the IDE, your agent sessions, and third-party models all work as they did before." Also: "In August, SpaceX completed its acquisition of Cursor".
- https://grok.com/pricing (200, © 2026 SpaceX Super Intelligence LLC): "Grok Chat, Grok Build, Grok Bot and your X benefits on one plan."; "Free $0 /month ... Limited Grok Build agent requests"; "Plus $8 /month ... Grok Build"; "Premium $30 /month ... Third-party models in Grok Build are billed separately". The page shows no annual toggle.

So this is an acquisition plus a rebrand, not a shutdown. Keep the card; do not remove it. Field by field:
- price_from "$8/month": still true (Plus $8 includes Grok Build). No change.
- free_tier true: still true ("Limited Grok Build agent requests"). No change.
- runs_on_your_computer true: still true ("Cursor becomes the Grok Build desktop app"; "Download for macOS" on cursor.com). No change.
- good_for: still true ("the IDE ... work as they did before"). No change.
- watch_out: every sentence is on grok.com/pricing, or is visible by following the redirect. It can stay as it is.
- link: FIX (the old URL moved).
- name and company: FIX (they are stale).

FIX 1. cursor | link | "https://cursor.com/pricing" -> "https://grok.com/pricing"
  Source: `curl -sI https://cursor.com/pricing` gives "HTTP/2 308", landing on https://grok.com/pricing (200), which shows "Plus $8 /month ... Grok Build".

FIX 2. cursor | name | "Cursor" -> "Cursor (now Grok Build)"
  Source: https://grok.com/news/cursor-is-now-grok-build "Cursor becomes the Grok Build desktop app". I chose "Cursor (now Grok Build)" rather than "Grok Build (formerly Cursor)" on purpose. guidecheck.py `_aliases` counts the short form before " (", so the existing copy that says "Cursor" on 6 question pages stays valid with no questions.json edits. If you want the new brand first, the "Grok Build (formerly Cursor)" form needs the ripple edits listed below.

FIX 3. cursor | company | "Anysphere" -> "Anysphere (part of SpaceX)"
  Source: https://cursor.com/blog/joining-spacex "Cursor has officially been acquired by SpaceX."; the cursor.com footer still reads "© 2026 Anysphere, Inc."

Not FIX, notes for the lead:
- grok card (not in this batch): company "xAI", but grok.com now reads "© 2026 SpaceX Super Intelligence LLC". It should be checked on the grok card's next re-check.
- devin (unverified, I believe): the pricing page now has "Download" on Free and lists "Unlimited inline edits, Unlimited Tab completions", which suggests a desktop editor. runs_on_your_computer is false. Worth a look next batch; this is not a field the worker changed.
- flux: the worker says its watch_out source was not re-read. The text is unchanged, so this is acceptable for this batch.

## Pika free_tier
It should stay false. The page has a "Free" plan at "$0", but "Monthly credits 0 · credit packs only", and the FAQ says "Top up from Credits on any plan, including Free — a top-up is a one-off purchase". A reader cannot make anything without paying for a pack, so under the guide's rule (free_tier means you can actually use it free) the answer is false. The copy is already consistent: ai-that-is-fun-to-play-with says "though you have to buy credits to make them", and paid-ai-video-generator (filter free_tier false) lists Pika. Flipping it to true would wrongly drop Pika from that page and make that intro wrong.

## Ripples (questions.json text and filter.ids)
- Changed cards: I agree with the worker that there are none. No free_tier or categories changed, so no filter membership moved. The Viggle sentences (ai-that-puts-a-character-in-a-video, ai-that-is-fun-to-play-with) say nothing about models or Pro Plus. The Copilot and Devin sentences mention no plan names or prices.
- cursor: it appears in no filter.ids list. It shows up through category filters on best-ai-for-writing-code, ai-that-writes-code-for-free, ai-coding-helper-on-my-computer, ai-that-builds-websites and ai-for-small-business. With FIX 2 as written, all copy stays true and guidecheck-valid: "Cursor has a free plan with limited AI use" is still true. If the lead picks "Grok Build (formerly Cursor)" instead, these intros and meta_descriptions should change "Cursor" to "Grok Build (formerly Cursor)" on first mention: best-ai-for-writing-code (intro x2, meta_description), ai-for-small-business (intro, meta_description), ai-that-builds-websites (intro, meta_description), ai-that-writes-code-for-free (intro, meta_description), ai-coding-helper-on-my-computer (intro, meta_description).
- The pika ripple is shown in the section above; no change is needed.

Rung: Opus 5.5. An independent final review with an open judgment call (the Cursor acquisition and rebrand) fit the top tier.
