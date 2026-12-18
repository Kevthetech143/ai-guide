# Review 01b6 (ag01b6-review, 2026-12-18)

VERDICT: FIX 9/10 (2 wording fixes, then SHIP)

## Diff check (providers-01b6.json vs providers.json)
- 19 cards, all ids exist; mureka-ai correctly left out (unreachable). Key sets and key order unchanged per card.
- File equals json.dumps(indent=2, ensure_ascii=False)+"\n".
- Changes match recheck-01b6.md exactly, nothing else moved:
  - price_from: retell-ai, komo, topaz-photo, onyx, veed, lumen5
  - watch_out: sonix, veed
  - last_checked -> 2026-12-18 on all 19.

## Live checks (curl with browser UA + headed Chrome session ag01b6r, no sign-in)
- retell-ai OK. https://www.retellai.com/pricing body: "Pay as you go $0.07-$0.44 min for AI Voice Agents"; "$0.055/min"; "Retell Platform Voices $0.015/min"; "20 Free Concurrent Calls"; "new accounts get $10 in free credits". watch_out still true.
- sonix OK. https://sonix.ai/pricing body: "Pay As You Go ... $10/hr"; "Core ... $25/mo $250/yr Save $50 ... 5 hrs/mo"; "+$25/mo per extra seat"; "Additional hours on any subscription plan are billed at $10/hr"; table "AI Workspace Usage Not available" for Pay as you go.
- veed OK (browser). Monthly: "Creator $25 per user/month ... 500 Credits / month"; "Pro $45 per user/month ... 2,500 Credits / month". Yearly: "Creator $13 per user/month, billed yearly". "Up to 50% Off" is the standing yearly-toggle label, not a holiday promo.
- v0 OK, see ruling 3.
- warp-dev OK (unchanged). https://www.warp.dev/pricing?product=warp body: Build Monthly "$20 /month", Annual "$18 /month", "$20 of agent usage included each month at API rates", "Add-on agent usage, auto-reload".
- topaz-photo price OK, wording fixed below. https://www.topazlabs.com/topaz-photo body: "Personal $39/mo Cancel anytime"; "Annual, Billed Monthly ... Personal $25/mo With annual commitment."; "Personal $199/yr Billed annually."; "Personal and commercial use for orgs under $1M USD annual revenue." (watch_out true).
- onyx OK, wording fixed below. https://onyx.app/pricing body: "Community ... Free MIT licensed, self-hosted"; "Enterprise ... Custom volume-based pricing Talk to Sales"; Enterprise list includes "Managed Cloud or On-Premise". No $20/user price anywhere.
- Unchanged cards I re-checked:
  - zed-editor OK. https://zed.dev/pricing: "Pro ... $10 per month ... $5 of tokens"; "bills at API list price +10%".
  - paperguide OK (browser, Monthly tab): "Free ... 1,500 AI credits per month ... Limited Reference Manager Limited AI Searches"; "Plus ... $16 Per seat/month"; "12,500 AI credits per month"; Yearly "$8 Per seat/month, billed $96 annually".
  - upscayl OK (browser, slider at 100 credits): "Pro Plan $9.99 100 credits / month"; "Free Trial $0 10 credits included".

## Rulings on the worker's three questions
1. topaz-photo price_from: the page has three real options (monthly, 1-year plan paid monthly, 1-year paid upfront). Keep both annual prices but in plainer words; do not compute $199/12.
   -> topaz-photo | price_from | "$39/month ($25/month with a 1-year plan, or $199/year paid upfront)"
2. onyx price_from: worker was right to drop $20/user (not on any Onyx page). "Enterprise plans: custom pricing, no list price" is stiff; plain version:
   -> onyx | price_from | "Free to run yourself (paid plans: custom price, ask Onyx sales)"
   good_for / watch_out: NO change. Onyx Cloud still exists: https://docs.onyx.app/ says "Try Onyx Cloud: Sign up for a free trial of Onyx Cloud, no credit card required." and "Onyx Cloud: Hosted by Onyx. Includes Business and Enterprise features based on your plan."; the GitHub README links "Onyx Cloud" sign-up; the pricing page lists "Managed Cloud or On-Premise". So "in Onyx's cloud or installed on your own server" is still true. watch_out (Community Edition = install it yourself) still true per README ("curl -fsSL https://onyx.app/install_onyx.sh | bash", MIT badge).
3. v0 $30 vs struck $90: $30 is the regular list price, not a sale. Evidence: no sale/limited-time wording on the page; the page's own FAQ says "No, we do not offer discounts at this time."; Wayback snapshots from 2026-10-12 and 2026-12-03 show the identical "$30 $90 /user/month" layout, so it is a standing price, not a holiday promo. Keep "$30/user/month (Plus)". (Unverified guess: $90 is the value of $30 monthly credits plus $2/day daily credits; the page does not say so.)

## Fixes (exact final values)
1. topaz-photo | price_from | "$39/month ($25/month with a 1-year plan, or $199/year paid upfront)"
2. onyx | price_from | "Free to run yourself (paid plans: custom price, ask Onyx sales)"

Everything else in providers-01b6.json ships as written.

## Plain-language check (8th grade)
- komo, veed, lumen5 now in the "Free; ... $X/month ($Y/month billed annually)" bracket form. Clear.
- sonix, veed watch_out: clear. retell-ai: clear.

## Question-page ripples
Confirmed none. I searched every string in questions.json (title, intro, meta_description, filter ids) for retell-ai, sonix, komo, topaz-photo, onyx, veed, lumen5. Hits: paid-ai-image-generator (Topaz "no free plan" still true; filter is free_tier false, unchanged), ai-that-answers-my-customers (Retell "charge extra for the AI model and the voice" still true), ai-that-transcribes-an-audio-file, ai-that-adds-subtitles-to-videos (Sonix "no free plan" true), ai-that-researches-a-topic-and-writes-a-report (Komo deep research "needs a paid plan", not touched by this batch), ai-search-that-shows-its-sources, ai-for-short-videos-tiktok-reels, ai-that-turns-a-blog-post-into-a-video, ai-for-editing-videos. No sentence quotes a changed number; no free_tier changed. Onyx is on no question page. My two fixes are wording only, so no ripple.

## Not re-checked by me
stable-audio, vane, semantic-scholar, komo, lumen5, openhands, opencode, zencoder, scira, mureka-ai (worker's unreachable note stands), and the GitHub release facts except onyx (not archived, pushed 2026-12-18).

## Browser
Session ag01b6r closed ("Browser 'ag01b6r' closed"). `pgrep -f pw-aiguide-recheck` printed nothing (exit 1). Profile size 1.2 GB.
