# Re-check 01bb (batch 60) - 2026-12-24

Worker ag01bb. Data only: providers-01bb.json holds the 20 verified cards as they should read after merge; every card gets last_checked 2026-12-24.

## Changed fields

- researchrabbit | price_from | `Free (paid plans from $12.50/month, or $10/month billed annually)` -> `Free (paid plans from $12.50/month; $10/month billed annually)`
  source: https://www.researchrabbit.ai/pricing - "ResearchRabbit+ $12.5* per month" (Monthly plan tab), "$10* per month" (Annual plan tab)
- researchrabbit | good_for | `Find research papers related to ones you already like. The free plan has unlimited searches across 310+ million articles and unlimited collections you can share.` -> `Find research papers related to ones you already like. The free plan lets you search across 320+ million articles and share your collections.`
  source: https://www.researchrabbit.ai/pricing - Free: "Search across 320+ million articles", "Collaborate by sharing your collections"; the old "unlimited searches/collections" and "310+" no longer appear
- researchrabbit | watch_out | `Free allows up to 50 seed articles. Even more seeds, filters, projects, alerts and Zotero sync need ResearchRabbit+ at $12.50/month ($10/month on the annual plan).` -> `The free plan lets you search from multiple Seeds. Even more Seeds, filters, full search histories, projects, alerts and Zotero sync need ResearchRabbit+ at $12.50/month ($10/month on the annual plan).`
  source: https://www.researchrabbit.ai/pricing - Free: "Search from multiple Seeds"; ResearchRabbit+: "Start with even more Seeds", "Filter your results", "Full Search Histories", "Projects", "Alerts", "Sync with Zotero". The "50 seed articles" figure is no longer on the page, so it was cut
- sd-next | watch_out | `Windows users can use the all-in-one installer and launcher; on other systems you install it from the terminal with git and a launch script. The README lists support for Nvidia, AMD, Intel Arc, Apple M1/M2 and CPU-only setups, so check its install guide for your hardware.` -> `Windows users can use the all-in-one installer and launcher; on other systems you install it from the terminal with git and a launch script. The README lists support for Nvidia, AMD, Intel Arc, Apple Silicon and CPU-only setups, so check its install guide for your hardware.`
  source: https://github.com/vladmandic/sdnext README - "Run it on a variety of NVIDIA, AMD, Intel, Apple Silicon, or CPU setups" (README says Apple Silicon, not M1/M2)
- scenario | price_from | `Free (paid plans from $15/month)` -> `Free (paid plans from $15/month; $10/month billed annually)`
  source: https://www.scenario.com/pricing - Starter "$15 /mo" (Monthly tab), "$10 /mo" (Annual tab); annual added in bracket form
- scenario | good_for | `A workspace for making game, product and brand art with 500+ AI models. The free tier gives 50 credits a day with no credit card; Starter includes 1,500 credits a month and private generations.` -> `A workspace for making game, product and brand art with 800+ AI models. The free tier gives 50 credits a day; a credit card is needed to sign up, but you are not charged unless you upgrade. Starter includes 1,500 credits a month and private generations.`
  source: https://www.scenario.com/pricing FAQ - "Yes, there’s a free tier with 50 daily credits... A credit card is required to sign up, and you won’t be charged unless you upgrade." (old text said no credit card); "800+ models from 50+ providers" at https://www.scenario.com/ (old text said 500+)
- screenpipe | price_from | `Free (paid plans from $25/month, or $250/year billed annually)` -> `Free (paid plans from $25/month; $250/year billed annually)`
  source: https://screenpipe.com/pricing (redirects to /onboarding) - Personal "$25 / month or $250/yr annually"; reordered to monthly-first
- taskade | price_from | `Free (paid plans from $12/month, or $6/month billed annually)` -> `Free (paid plans from $12/month; $6/month billed annually)`
  source: https://www.taskade.com/pricing - Starter "$12 /mo" with yearly switch off, "$6 /mo, billed annually" with it on; reordered to monthly-first (CYBER 30% code is a separate promo, not published)
- ideogram | watch_out | `As of November 26, 2026, Ideogram no longer gives new accounts any free credits - only accounts made before that date keep a weekly allowance. Everything you make on a free account is public; paid plans and pay-as-you-go credits keep new pictures private until you publish them.` -> `As of November 26, 2026, Ideogram no longer gives new accounts any free credits - only accounts made before that date keep a weekly allowance. Everything you make without a paid plan is public, even if you buy credits; the Plus, Pro, Max and Team plans keep new pictures private until you publish them.`
  source: https://ideogram.ai/features/faq/ - "Are images made on a free account public? Yes. In a personal account without a plan, images are public, including ones made with credit packs." and "Private generation comes with Plus, Pro, Max, Team and Enterprise." Old text wrongly said pay-as-you-go credits keep pictures private. First sentence re-confirmed: "Accounts created since November 26, 2026 start without free credits, and older free accounts keep a weekly allowance."
- luma | watch_out | `Clips are short (about 5 to 10 seconds each), and the paid Plus plan costs $30 a month, so you likely need to pay before you can create anything.` -> `Clips are short (about 5 to 15 seconds each), and the paid Plus plan costs $30 a month, so you likely need to pay before you can create anything.`
  source: https://lumalabs.ai/pricing - Gemini Omni 1.2 Flash "3-15 sec videos", Ray3.2 "5 sec / 10 sec" (old text said about 5 to 10 seconds); Plus "$30/month" re-confirmed

- all 20 cards | last_checked | old date -> 2026-12-24 (each page was opened and read in a rendered browser, or via the maker's GitHub for repo facts)

## Verified, price and flags unchanged (details)

- google-ai-mode: Free; link google.com/aimode loads AI Mode in the browser (curl is redirected to the Google home page, browser lands on google.com/search?udm=50). Help page https://support.google.com/websearch/answer/16011537 still says without history on "you can still access AI Mode but can't pick up where you left off" and "AI responses may include mistakes".
- deepseek: chat.deepseek.com loads a sign-in page with Google/Apple login (no paywall); privacy policy (updated Feb 10, 2026) says "we directly collect, process and store your Personal Data in People's Republic of China". Open weights: deepseek-ai/DeepSeek-V4.1-Flash-1214 on Hugging Face, MIT, updated 2026-12-14. Active.
- wan-2-2: Wan-Video/Wan2.2 Apache-2.0, not archived, no GitHub releases, last commit 2026-09-21 (3 months, not going quiet). README still says 80GB for main commands and 24GB (RTX 4090) for 5B. Hosted site https://create.wan.video/pricing: Free $0; Pro list $10/month (crossed-out price; page showed a 50% off sale of $5 yearly / $6.5 monthly, not published); Premium list $40/month. $10 confirmed.
- stockimg-ai: Starter $12 monthly / $10 yearly, 300 credits; Ultra $48 unlimited. No free plan shown.
- mage-space: Basic $10/month (billed monthly only, no annual shown), 500 Gems; Pro $30 with unlimited video and ControlNet. NOTE for lead: the page and homepage say "Get 300 free Gems" / "Sign up free" / "Free to Start" and the Gems page calls it pay-as-you-go; it is a signup Gem gift, not a named free plan, so free_tier stays false. Lead may want to decide.
- wangp: wangp.ai still lists Wan 2.2, LTX 2.5, Qwen Image, Flux 3 Klein, ACE-Step; "Select models start at 6 GB of VRAM"; "WanGP is free to run locally under its Community License". The sentence about not selling WanGP or offering it as a paid hosted service is from the repo LICENSE.txt summary ("You may not sell WanGP itself... or offer paid API / SaaS / hosted / OEM access"), not the wangp.ai page itself. Repo Wan2GP: license "Other" (WanGP Community License 2.0), not archived, pushed 2026-12-21, latest release manager-v0.1.25 on 2026-12-19. open_weights false looks right: it is an app, not a model.
- sd-next: vladmandic/sdnext Apache-2.0, not archived, pushed 2026-12-24, no GitHub releases (update through git/changelog). open_weights false looks correct (it is an app, Apache-2.0; models keep their own licenses): no change.
- manus: Free $0 with 300 credits/day; Pro $20/month, $17/month billed yearly (read in rendered page body via screenshots of Monthly and Annually tabs); Max $200. watch_out has no source URL and its two claims (credits burn, double-check) are not stated on the pricing page; left as is, no source added.
- replit: Core $20 monthly / $18 billed annually; Pro $100. https://docs.replit.com/billing/plans/starter-plan: "As of November 2026, the Starter plan is no longer available to new builders... 3-day free trial of Replit Core"; "Full build requires Core or Pro".
- ollama: https://ollama.com/pricing now shows Pay as you go $0, Pro $20 monthly / $16.67 per month ($200 billed annually), Max $100/month; "Running models locally... No subscription". Repo ollama/ollama MIT, not archived, latest release v0.40.25 on 2026-12-19. Pro name and price unchanged. The watch_out sentences about typing commands and memory are not on the pricing page (unchanged, left).
- ideogram open weights: CONFIRMED. https://ideogram.ai/models/4.6-dev/ "Download the weights and run them on your own GPU... Fits on one 24 GB GPU... Free for businesses under $1M a year"; Hugging Face ideogram-ai/Ideogram-4.6-dev, not gated, license "ideogram-4-6-non-commercial"; pricing page also lists a self-hosted commercial license. Plans: Plus $20 monthly / $16 yearly; Pro $60/$48; Max $125/$99; separate Pay as you go from $10 in credits (a credit pack, not a plan). free_tier false and runs_on_your_computer false kept (main product is hosted).
- leonardo: Essential $12 monthly / $10 yearly; Free $0, 150 fast tokens/day, public creations; Essential+ private.
- canva-ai: Pro $18/month, $144/year ($12/month); Free has "Limited AI allowance". New AI Pass add-on noted, not published.
- heygen: Creator $29/mo, $24/mo billed yearly ($288); Free 3 videos a month, watermarked.
- udio: Free $0 (10 credits/day, 100/month, 3 full-length songs a day); Standard $10 / $8 per month yearly ($96); Pro $30 / $24.
- luma: Plus $30/month monthly, $25/month yearly ($300); no free plan shown; Pro $90, Ultra $300.
- screenpipe: repo screenpipe/screenpipe license NOASSERTION (custom), not archived, pushed 2026-12-24, latest release app-v2.7.226 on 2026-12-22. Free: "Search your recent activity"; Personal: "Search your full work history". open_weights false, runs on your computer true kept.

## Notes

- grok company name (extra item): grok.com has no footer company name; its Terms link goes to https://x.ai/legal/terms-of-service (last updated October 27, 2026), which says "These Terms form an agreement between you and SpaceX Super Intelligence LLC (\"SpaceXSI\")... SpaceX Super Intelligence LLC is a Nevada company, with its principal place of business at 800 W Cesar Chavez St., Austin, TX 78701". The Privacy Policy (https://x.ai/legal/privacy-policy, updated December 11, 2026) is titled "SpaceX Super Intelligence Privacy Policy" and also says SpaceXSI "is a separate company from X Corp." So card grok company "xAI" now differs from the legal name given by the maker. Not changed (not one of the 20); lead decides.
- Going quiet (no release or commit in 12+ months): none. Newest activity: ollama 2026-12-19 release, sdnext 2026-12-24 push, WanGP 2026-12-21 push, screenpipe 2026-12-22 release, Wan2.2 last commit 2026-09-21 (no releases), DeepSeek weights 2026-12-14.
- Promos seen, not published: Taskade CYBER 30% off first year (ends Dec 31), Wan site 50% off, Canva AI Pass add-on.
- curl was blocked (403/429) on leonardo.ai/pricing, canva.com/pricing, chat.deepseek.com and scenario.com, but all rendered in real Chrome (playwright-cli); links stay as they are. screenpipe.com/pricing redirects to screenpipe.com/onboarding, which shows the pricing content; kept as is.
- Not verified: Manus and Ollama watch_out phrases noted above; Replit docs page is the cited source (not the pricing page).

unchanged: google-ai-mode, deepseek, stockimg-ai, mage-space, wan-2-2, wangp, manus, replit, ollama, leonardo, canva-ai, heygen, udio (card fields all unchanged except last_checked)
unreachable: none
checked: 20/20

## Question-page ripples

Searched intro, meta_description, title, how_picked, seo_title and every filter (ids and categories) in data/questions.json for researchrabbit, scenario, screenpipe, taskade, ideogram, luma, sd-next. Filter ids still all exist; free_tier, categories, skill_level and runs_on_your_computer did not change on any card, so no filter result changes.

slug | field | the sentence | why | suggested replacement
--- | --- | --- | --- | ---
ai-site-with-many-picture-and-video-models | intro | "Scenario gives you 500+ AI models for game, product and brand art with a free tier" | Scenario's own home page now says "800+ models from 50+ providers" (good_for changed to 800+) | "Scenario gives you 800+ AI models for game, product and brand art with a free tier"
ai-site-with-many-picture-and-video-models | meta_description | (no count of models) | no change needed | none
ai-that-keeps-one-art-style | intro | "Scenario is a workspace for game, product and brand art where you can train your own custom models, but training needs its Pro plan at $45 a month." | still true (Pro $45/mo, "Train custom models") | none
ai-that-turns-a-photo-into-a-video | intro | "Several of them limit clips to about 10 seconds" | Luma card now says 5 to 15 seconds; the sentence says several, not all, so still fair | none required (optional: "to about 10 to 15 seconds")
ai-that-remembers-what-i-worked-on | intro | screenpipe "free plan that covers recent work only" | still true; only price_from wording changed | none
ai-that-automates-work-between-my-apps, ai-for-building-my-own-ai-helper | intro | Taskade mentions carry no price | only price_from order changed | none
easiest-ai-image-generator, ai-for-designing-a-flyer-or-poster | intro | Ideogram mentions carry no free-plan or privacy claim | only watch_out changed | none
ai-for-finding-scientific-papers | filter.ids / intro | researchrabbit is in filter ids only; intro does not mention it | no sentence to fix | none
ai-video-maker-on-my-computer | intro | "SD.Next ... free apps" | still true | none
