# Recheck 01b1 (2026-12-12), 20 oldest cards

All 20 pages were read rendered in real Chrome (playwright session ag01b1). Monthly/annual toggles were clicked where the page defaults to annual.

## Changed fields
- aider | watch_out | "The tool itself is free, but you still pay the AI provider (like Anthropic or OpenAI) for each use, so costs depend on how much you use it." -> "The tool itself is free, but it works by connecting to an AI provider with your own key (like Anthropic or OpenAI), so costs depend on the provider you pick; a few free providers exist, with daily limits." | https://aider.chat/docs/llms.html ("Aider works with a number of free API providers: OpenRouter offers free access to many models, with limitations on daily usage"; home page shows `--api-key anthropic=<key>`). Reason: the old sentence ("you pay ... for each use") was not on the cited FAQ page, so it was cut back to what is shown.
- aider | watch_out_source | https://aider.chat/docs/faq.html -> https://aider.chat/docs/llms.html | FAQ page has no cost statement.
- lovable | watch_out | "The free plan gives you 5 build credits a day (up to 30 a month), and bigger tasks cost more credits; the Pro plan costs $25 a month, or $21 a month if you pay for a year." -> "The free plan gives you 5 build credits a day (up to 30 a month), and bigger tasks cost more credits." | https://docs.lovable.dev/introduction/credits-and-usage ("Free ... 5 per day, up to 30 per month"; "Small, focused edits usually cost less than larger generations"). Pro price is unchanged ($25 / $21 billed annually, seen at https://lovable.dev/pricing) and stays in price_from; the pricing page itself does not show the 5-a-day figure, so one source cannot cover both.
- lovable | watch_out_source | https://lovable.dev/pricing -> https://docs.lovable.dev/introduction/credits-and-usage
- poe | watch_out_source | https://help.poe.com/hc/en-us/articles/19945140063636-Poe-Purchases-FAQs -> https://poe.com/subscription_plans | the FAQ has no $4.99; plans page shows "$4.99/month" (Billed monthly toggle) and "Send and receive far more messages". Annual rate seen: $49.99/year ($4.17/month); price_from left monthly-only.
- n8n | watch_out_source | https://docs.n8n.io/choose-n8n/ -> https://docs.n8n.io/choose-how-to-use-n8n | old URL now redirects here; page says self-hosted "Requires setup (npm, Docker, or server)", "Technical expertise: Required", Cloud has "Start free trial".
- last_checked "2026-11-29"/"2026-11-30" -> "2026-12-12" on all 20 cards.

## Verified, nothing else changed (with evidence)
- meta-ai: price "paid plans from $7.99/month" confirmed on https://www.meta.com/meta-one-plans/ ("Meta One Core ... $7.99/month", Premium $19.99). meta.ai itself shows no prices. Privacy sentence confirmed at facebook.com/privacy/genai ("your interactions with features that are part of AI at Meta"). Note: single-app plans are cheaper ($2.99 WhatsApp Plus) but are not Meta AI plans.
- zapier-ai: Pay monthly $29.99, yearly $19.99, Free 100 tasks, "Two-step Zaps". Note: page shows "Free Zapier MCP usage through Jan. 5, 2027" promo (not published).
- gemma: gemma.ai/get-started renders (Gemma 4, weights on Hugging Face/Kaggle). open_weights true, runs_on_your_computer true confirmed. GitHub google-deepmind/gemma Apache-2.0, release v4.0.1 2026-05-20, last push 2026-12-08. Not going quiet.
- character-ai: "(c.ai) lite starts at $4.99/mo", "Pricing varies by region", free stays; lite "significantly reduces the ads" vs free.
- codex: Free $0 "quick coding tasks", Go $8 "lightweight coding tasks", Plus $20 "web, CLI, IDE extension" at https://learn.chatgpt.com/docs/pricing.
- descript: Hobbyist $24 monthly / $16 annual; Free 60 minutes/month.
- amazon-q-developer: Pro $19/mo per user; end-of-support notice for IDE plugins on April 30, 2027 (Kiro) at aws.amazon.com/q/developer/.
- bolt-new: Pro $25 monthly / $18 yearly; Free 1M tokens/month.
- n8n: Starter $24 monthly / $20 annual (billed annually); free trial; Community Edition self-hosted on GitHub. GitHub n8n-io/n8n release n8n@3.5.6 on 2026-12-10, last push 2026-12-12; license is the n8n "Other" (fair-code) license. Not going quiet. Flags as-is.
- lm-studio: Free $0, Bionic+ $20/month at https://lmstudio.ai/pricing; system-requirements page confirms 16GB recommended / 8GB smaller models. App is now branded "LM Studio Bionic"; changelog shows Bionic 1.2.6 current. Download still offered. Flags as-is.
- duckduckgo-ai-chat: "FROM $9.99/MONTH OR $99.99/YEAR", 7-day trial; advanced models for subscribers.
- windsurf: https://devin.ai/pricing already is the watch_out_source (not devin.ai/desktop); Free $0 "light quota", Pro $20/month; Devin Desktop "is the new name for Windsurf" at devin.ai/desktop.
- otter: Pro $16.99 monthly / $8.33 annual; Free 300 minutes, 3 lifetime imports.
- notebooklm: price "paid plans from $4.99/month" = Google AI Plus $4.99/mo at one.google.com/about/google-ai-plans/; https://notebook.google/plans lists the Plus plan inside Gemini Notebook. Link redirects to notebook.google.com/trynow (renders).
- photoshop-generative-fill: Photoshop US$22.99/mo (annual, billed monthly); Creative Cloud Pro US$69.99/mo regular. Page still shows a promo (US$34.99/mo first 3 months); not published, card keeps regular price. No Black Friday banner seen.
- perplexity-comet: https://www.perplexity.ai/pro shows only "$17 /month when billed annually" (no monthly toggle on the page), so the monthly price is NOT verified; price_from left as is (it already says billed annually). Help center table: Browser Agent (Comet Assistant) queries "No" on Free. Comet page: "Comet is a free AI browser".
- playground-ai: Pro $15/month, $12/month billed annually; Free "5 images every 3 hours", "6 monthly credits".
- aider (flags): open_weights false, runs_on_your_computer true confirmed. GitHub Aider-AI/aider: last release v0.86.0 on 2025-08-09 (about 16 months ago, GOING QUIET by release rule), last commit 2026-05-22 (about 6.5 months), Apache-2.0, not archived. Note only; card text not changed.

unchanged: meta-ai, zapier-ai, gemma, character-ai, codex, descript, amazon-q-developer, bolt-new, lm-studio, duckduckgo-ai-chat, windsurf, otter, notebooklm, photoshop-generative-fill, perplexity-comet, playground-ai (date only)
unreachable: none
checked: 20/20

## Question-page ripples
No changes to free_tier, price_from or good_for. watch_out changed on aider and lovable only (cost wording). Searched intro, meta_description, title, how_picked and filter objects of all 94 questions.
- ai-coding-helper-on-my-computer | intro | mentions Aider as a terminal tool, no cost claim | still true | no change needed. Filter is {"categories":["code"],"runs_on_your_computer":true} (no id list), unaffected.
- ai-that-builds-websites | intro/meta_description | names Lovable, no price/credit claim | still true | no change needed.
Ripples: none.
