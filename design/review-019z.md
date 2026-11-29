# Review 019z (2026-11-29), reviewer ag019z-review (Opus 5.5)

## Verdict: FIX, 8/10

All 4 worker changes are correct on the makers' own pages. Two flags need a card change (amazon-q-developer watch_out, meta-ai price_from), and one worker ripple replacement would fail guidecheck (it names Replit on a page Replit drops off). Corrected full patch: /tmp/ag019z/providers-019z.reviewed.json (20 cards = worker's 19 + meta-ai).

## Structure check (script)
- providers-019z.json: 19 cards, same field sets as providers.json, ends "}\n]\n". Only diffs: hailuo price_from; manus price_from; replit free_tier, watch_out; ollama price_from; last_checked "2026-11-29" on all 19. Matches the worker's report.

## Changed cards: all CONFIRMED
- hailuo price_from "$14.99/month": https://hailuoai.video (pricing modal, real Chrome). Monthly: "Standard $14.99 30% OFF $ 10.50 /month $10.50 billed monthly"; Yearly: "Standard $14.99 44% OFF $ 8.40 /month $100.80 billed yearly". Yearly list rate is never shown undiscounted, so no annual figure is right. Free: "One-time free trial credits" (watch_out OK). Note: site header says "From $9.99 /mo"; no $9.99 plan exists in the modal, so ignored.
- manus price_from "$20/month ($17/month billed annually)": https://manus.im/pricing (real Chrome, screenshots). Monthly "Pro $20 / month"; Annually "Pro $17 / month, billed yearly" with no strikethrough. The Black Friday banner ("Up to 33% off ... Ends in 1 day") only strikes Max ("$200 $134", "$1,600 for the first year, then $2,000/year"; monthly "$200 $160 First month only"). $17 is the list annual rate.
- replit free_tier false + watch_out: https://docs.replit.com/billing/plans/starter-plan (curl 200) "As of November 2026 , the Starter plan is no longer available to new builders. If you're eligible, you can try Replit with a 3-day free trial of Replit Core after signup." and "The following features require upgrading to Core: Full build". https://replit.com/pricing lists only "Core $20 $18 / month, billed annually" and "Pro $100 $90"; price_from "$20/month ($18/month billed annually)" unchanged and correct ("Up to 10% off" is the standing yearly toggle, not a sale).
- ollama price_from: https://ollama.com/pricing (curl 200) "Pro $20 / mo. or $200/yr billed annually $16.67 / mo. billed annually". The "$0 Pay as you go" column is per-token usage, not a plan, so $20 Pro stays cheapest paid plan.

## Spot-checks of unchanged cards (all correct)
- codex: https://learn.chatgpt.com/docs/pricing "Free Explore Codex capabilities on quick coding tasks. $0 /month", "Go Use Codex for lightweight coding tasks. $8 /month", "Plus ... $20 /month ... Codex on the web, in the CLI, in the IDE extension". "Codex are included in your ChatGPT Free, Go, Plus, Pro..." price_from and watch_out correct. chatgpt.com/pricing banner "Get 2x usage ... ChatGPT Business by Nov 30" not published.
- luma: https://lumalabs.ai/pricing "Plus $30 /month $300 billed yearly", only Plus/Pro/Ultra/Team, no free plan; clip pricing "credits/5 sec ... credits/10 sec". free_tier false confirmed.
- microsoft-copilot: https://www.microsoft.com/en-us/copilot/solutions/individuals "Microsoft 365 Personal Originally starting from $9.99 now starting from $6.99 ... /first month", "Premium, now $19.99 $13.99 for your first month". Card keeps list $9.99 / $19.99; no promo in card.
- zapier-ai: https://zapier.com/pricing (real Chrome) Pay monthly "Professional Starting from $29.99 /month"; Pay yearly (default) "$19.99 /month"; Free "Free forever $0 /month ... Two-step Zaps". "100 tasks": only the task slider's lowest stop "100" with Free shown; agree weakly sourced but consistent, leave. MCP "free through Jan. 5, 2027" promo not published.
- canva-ai: https://www.canva.com/pricing/ (curl 403, real Chrome) Monthly "US$18 US$ 9 50% off" (50% off first 3 months promo); Yearly "Pro ... US$ 144 /year". Card "$18/month ($12/month billed annually)" and watch_out "$144 if you pay for a year" correct. Free "Limited access to Standard and Premium AI" OK.

Promo check: no promo, sale or first-month price in any of the 20 price_from / watch_out fields.

## Flags: decisions
1. amazon-q-developer: CHANGE. https://aws.amazon.com/q/developer/ (curl 200, official): "End of support notice On April 30, 2027, AWS will discontinue support for Amazon Q Developer IDE plugins. For capabilities similar to Amazon Q Developer IDE plugins, explore Kiro". This is the biggest fact a new reader needs. The notice is not on the pricing page, and one watch_out has one source, so the sentence replaces the old billing one (the old one is still true on the pricing page; lead may keep it instead if preferred).
   - watch_out: "AWS says it will stop supporting the Amazon Q Developer add-ons for code editors on April 30, 2027, and points people to its newer tool, Kiro, instead."
   - watch_out_source: "https://aws.amazon.com/q/developer/"
   - price_from "$19/month" / free_tier true re-seen on https://aws.amazon.com/q/developer/pricing/ ("Free Tier: Advanced capabilities at zero cost Pro Tier: Expanded limits $19"). Not renamed.
2. meta-ai: VERIFIED, CHANGE price_from. Meta sells a paid tier that gives more Meta AI use:
   - https://www.meta.com/meta-one-plans/ (real Chrome): "Meta One Core Express yourself in new ways. More AI usage. $7.99/month ... More AI usage Generate and edit images Create and transform videos"; "Meta One Premium Expanded AI usage ... $19.99/month". Single plans ($2.99 WhatsApp Plus, $3.99 Instagram/Facebook Plus) list no AI usage.
   - https://about.fb.com/news/2026/09/introducing-meta-one-subscription-service-more-features-ai/ "Core ($7.99/mo): ... generate more images and videos with Meta AI"; "Meta AI will still be free for everyday use".
   - Under "Free must mean no paid tier anywhere": price_from "Free" -> "Free (paid plans from $7.99/month)" (same shape as rork). free_tier true stays. watch_out unchanged, re-verified on https://www.facebook.com/privacy/genai/ (real Chrome) "Information shared on Meta Products including things like posts or photos and their captions, and your interactions with features that are part of AI at Meta". last_checked "2026-11-29".
   - Muse ($20 Power / $100 Maximum, https://www.meta.com/help/subscriptions/1021145227643680/) is a separate agent product, not Meta AI; not used for the price.
3. zapier-ai "100 tasks": leave (see above).
4. aider going quiet: note only, agree.

## Ripples (checked against data/questions.json with build.py's filter rule, patch applied)
- ai-that-writes-code-for-free (filter code + free_tier true): Replit DROPS OFF this page. The worker's intro replacement still names Replit, which guidecheck would fail. Final:
  - intro: "GitHub Copilot has a free plan that writes code from your descriptions and fixes errors for you. Cursor has a free plan too, with limited AI use, and it is one of the easiest ways to start."
  - meta_description: "The best free AI coding tools in plain language: GitHub Copilot, Cursor and more, with free limits and links."
- ai-that-builds-websites (code + easy): Replit stays listed; intro fine. meta_description "...with free plans and official links" is now misleading for Replit. Final: "The best AI website builders in plain language: Lovable, Replit, Cursor and more, with costs and official links."
- completely-free-ai-tools (filter price_from == "Free"): meta-ai DROPS OFF after its price_from change, and both fields name Meta AI first (guidecheck would fail). Google AI Mode, DeepSeek, Gemini Notebook, Stable Diffusion, Whisper, Llama all stay listed. Final:
  - meta_description: "Which AI tools are completely free? Google AI Mode, DeepSeek, Gemini Notebook, Stable Diffusion and more, with official links."
  - intro: "Google AI Mode, DeepSeek, and Gemini Notebook are all listed with a price of Free. So are downloadable tools like Stable Diffusion, Whisper, and Llama that run on your own computer."
- No change needed: ai-for-small-business (Replit drops off; intro names Zapier AI, Cursor, Manus only), best-paid-ai-worth-the-money (Replit joins; intro names Midjourney, Claude Code). Meta AI "is free" sentences on best-free-ai-chatbot, best-ai-for-beginners, ai-for-students, ai-for-older-adults, ai-for-my-phone, ai-for-learning-a-language, ai-i-can-use-in-whatsapp, ai-tools-from-meta stay true (free_tier true; Meta says "Meta AI will still be free for everyday use"). No Amazon Q, Hailuo, Manus or Ollama sentence is made wrong.

## Browser
Session ag019zr (profile ~/.config/pw-aiguide-review) closed; `pgrep -f pw-aiguide-review` printed nothing (exit 1).
