# Review 01bb (ag01bb-review, Opus 5.5, 2026-12-24)

VERDICT: FIX 8/10. The 20-card patch is accurate: every changed field matches the official page, and the JSON is clean. Two fixes: one card judgment (mage-space free_tier, by the site's own precedent) and one question-page ripple (scenario 500+ -> 800+, which the worker already found). Plus one lead item outside the patch (grok company).

## Diff check (providers-01bb.json vs providers.json)
- 20 cards, all ids exist. Key sets and key order identical on every card. File is byte-equal to json.dumps(indent=2, ensure_ascii=False)+"\n".
- Changes match recheck-01bb.md exactly, nothing else moved:
  - price_from format only (", or" -> ";"): researchrabbit, screenpipe, taskade
  - price_from annual added: scenario
  - good_for: researchrabbit, scenario
  - watch_out: researchrabbit, sd-next, ideogram, luma
  - last_checked -> 2026-12-24 on all 20. No watch_out_source changed.

## Live checks (curl with browser UA; JS pages rendered in headed Chrome, session ag01bbr, profile pw-aiguide-recheck, no sign-in; session closed, `pgrep -f pw-aiguide-recheck` count 0)

Changed cards, all OK:
- researchrabbit OK. https://www.researchrabbit.ai/pricing: "Free $0, Forever! ... Search across 320+ million articles Collaborate by sharing your collections Search from multiple Seeds"; "ResearchRabbit+ $10* per month $12.5* per month Annual plan Monthly plan"; "Start with even more Seeds ... Filter your results ... Full Search Histories ... Projects ... Alerts"; "Sync with Zotero".
- sd-next OK. README: "Run it on a variety of NVIDIA, AMD, Intel, Apple Silicon, or CPU setups"; "*Intel Arc* GPUs using OneAPI"; Windows "use the SD.Next Launcher".
- scenario OK (rendered; curl 429). https://www.scenario.com/pricing FAQ: "Yes, there's a free tier with 50 daily credits so you can explore every model. A credit card is required to sign up, and you won't be charged unless you upgrade." Monthly: "Starter 1,500 monthly credits $15 /mo ... Private generations"; Annual tab: "Starter ... $15/mo $10 /mo" (standard "Annual (Save 33%)", no holiday banner). https://www.scenario.com/: "800+ models from 50+ providers". Pro "$45 /mo ... Train custom models".
- screenpipe OK. https://screenpipe.com/pricing (monthly toggle): "Personal ... $25 / month or $250/yr annually · save $50"; Free "Search your recent activity"; Personal "Search your full work history".
- taskade OK. https://www.taskade.com/pricing: Starter yearly "$6 /mo, billed annually"; Starter switch off: "$12 /mo ... billed monthly". "30% off · CYBER" banner present, correctly not used.
- ideogram OK (details below).
- luma OK. https://lumalabs.ai/pricing: "Gemini Omni 1.2 Flash 3–15 sec videos", "Plus $30 /month $300 billed yearly". No free plan.

Unchanged paid cards, all OK:
- mage-space price OK: https://www.mage.space/membership "Billed monthly in USD · cancel anytime Basic $10 /month ... 500 Monthly Gems"; Pro "$30 /month ... Unlimited Video Generation ... ControlNet". free_tier: see FIX 1.
- udio OK (rendered): "$10 $8/month $96 billed annually ... Standard"; Free "10 credits per day and 100 credits per month ... Limit of 3 full length (2:10s) song generations per day".
- manus OK (rendered, screenshots): Monthly "Pro $20 / month"; Annually "Pro $17 / month, billed yearly"; Free "300 credits / day". watch_out has no source (as worker said).
- replit OK. https://replit.com/pricing "Core $20 $18 / month, billed annually"; https://docs.replit.com/billing/plans/starter-plan "As of November 2026, the Starter plan is no longer available to new builders ... 3-day free trial of Replit Core after signup"; "Full build requires Core or Pro."
- heygen OK. https://www.heygen.com/pricing "Creator $29 / mo"; "the Creator plan costs $29/month (or $24/month if you pay annually)"; Free "3 videos a month, watermarked".

## (3) IDEOGRAM - all three claims verified
- No free credits for new accounts: https://ideogram.ai/features/faq/ "Does Ideogram have free credits? Not for new accounts. Accounts created since November 26, 2026 start without free credits, and older free accounts keep a weekly allowance."
- Credit-pack images are public: same FAQ "In a personal account without a plan, images are public, including ones made with credit packs." and "Private generation comes with Plus, Pro, Max, Team and Enterprise." Pricing table (https://ideogram.ai/pricing, .md copy): "Private generations | Credit packs: Not included | Plus plan: Included".
- Open weights: https://ideogram.ai/models/4.6-dev/ "Download the weights and run them on your own GPU ... Weights license Ideogram 4.6 Non-Commercial"; FAQ there: commercial use allowed "when total annual revenue ... is under US$1 million". Hugging Face API ideogram-ai/Ideogram-4.6-dev: private false, disabled false, license "other", lastModified 2026-12-09. Small correction to worker notes: HF reports gated "auto" (click-to-accept terms, auto-approved), not "not gated". Card fields are unaffected; open_weights true stands.
- Price: pricing .md "On monthly billing, Plus costs $20 per month. On yearly billing, Plus costs $16 per month" - matches "$20/month ($16/month billed annually)".
- free_tier ruling: stays false (it already is false). A new reader gets no free credits and the cheapest way in is a $10 credit pack. No change.

## (4) SCENARIO - all verified (quotes above). free_tier stays true: the card-up-front sign-up does not charge, so a new reader can still use it free; the new good_for tells them about the card.

## (5) MAGE-SPACE ruling - free_tier should be true (FIX 1)
https://www.mage.space/ "Is Mage free? Yes, Mage is free to start. New accounts get 300 free Gems, and Gems run any model on demand"; "Start now, free ... No credit card required." Membership FAQ: "Logged-in free users can use signup or purchased Gems for Gem-priced features." A new reader can make something free with no card. Site precedent: hailuo and lobehub are free_tier true on one-time trial credits; false is used only for time-limited trials (lindy, krisp, pictory) or zero-credit free plans (pika, ideogram). Unverified: how many images 300 Gems buys ($10 = 10,000 Gems, so it is a small gift). Lead judgment call, but the rule points to true.

## (6) GROK company (not in patch, lead item)
- https://x.ai/legal/terms-of-service (Last Updated: October 27, 2026): "These Terms form an agreement between you and SpaceX Super Intelligence LLC ("SpaceXSI," ...) ... SpaceX Super Intelligence LLC is a Nevada company".
- https://x.ai/ page title "SpaceX Super Intelligence", footer "© 2026 SpaceX Super Intelligence LLC". Privacy policy titled "SpaceX Super Intelligence Privacy Policy" (Last Updated: December 11, 2026).
- The name "xAI" no longer appears on these pages (only the x.ai domain). I found no official "formerly xAI" line, so I do not recommend adding one.
- Recommended: grok | company | "SpaceX Super Intelligence". (The cursor-style "(part of SpaceX)" is not needed: SpaceX is already in the name.)

## (7) Ripples (questions.json text and filter.ids)
- Confirmed the worker's one ripple (FIX 2). All other mentions still true: ai-that-keeps-one-art-style (Pro $45, verified), ai-that-turns-a-photo-into-a-video ("Several of them limit clips to about 10 seconds" - still fair), screenpipe, taskade, ideogram, researchrabbit (ids only), sd-next mentions unchanged in meaning.
- If FIX 1 lands: mage-space moves by filter from paid-ai-image-generator into free-ai-image-generator, ai-for-making-logos and ai-for-editing-photos. Mage is named in no question text, so no sentence breaks ("None of them has a free plan" on paid-ai-image-generator names only Midjourney, Photoshop, Topaz, Magnific).

## (8) Schema: parses, schema and key order kept (see diff check).

## FIXES
FIX 1 - card mage-space
- field free_tier: false -> true
- field watch_out -> "New accounts get 300 free Gems to try it, with no credit card needed; after that you buy Gems or a plan. Basic includes 500 Gems a month. Unlimited video generation and ControlNet (pose and layout control) need Pro at $30/month."
- field watch_out_source -> "https://www.mage.space/" (home page holds the 300 Gems line; the membership page holds the plan facts but not "300")
- source: https://www.mage.space/ "Is Mage free? Yes, Mage is free to start. New accounts get 300 free Gems ... No credit card required."; https://www.mage.space/membership "Basic $10 /month ... 500 Monthly Gems"; Pro "$30 /month ... Unlimited Video Generation ... ControlNet".
- Note: watch_out_source can hold one URL only. If the lead wants it to stay on the membership page, drop the first sentence and keep only the free_tier flip.

FIX 2 - questions.json (lead edit, not the patch)
- slug ai-site-with-many-picture-and-video-models | intro | "Scenario gives you 500+ AI models" -> "Scenario gives you 800+ AI models"
- source: https://www.scenario.com/ "800+ models from 50+ providers, in the same workspace as your references and workflows."

LEAD ITEM (outside the patch) - card grok | company | "xAI" -> "SpaceX Super Intelligence" (sources in section 6).
