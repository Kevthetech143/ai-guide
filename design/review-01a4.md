# Review 01a4 — independent check of batch 43 re-check (20 oldest cards)

Reviewer: ag01a4-review (Opus 5.5), 2026-12-04. Tools: curl with a browser user agent, plus playwright-cli session `ag01a4r` (profile ~/.config/pw-aiguide-recheck, real Chrome, no sign-in) for JS-only pages and monthly/annual toggles. Session closed; `pgrep -f pw-aiguide-recheck` printed nothing afterwards.

## VERDICT: FIX — 8/10. Two small watch_out fixes, plus two runs_on_your_computer flips for the lead to decide.

### Scope check (all 20 patched cards vs live data/providers.json)
Diffed every field. Only changes: `last_checked` 2026-11-22/23 -> 2026-12-04 on all 20, and ace-step `link` + `watch_out_source` -> https://github.com/ACE-Music/ACE-Step-1.5. No price, free_tier, open_weights, runs_on_your_computer, good_for or watch_out touched. Worker's claim confirmed.

### Prices re-opened on the provider's own page (17 of 20)
- v0 — VERIFIED. v0.app/pricing HTML: `$30` then `<del>$90</del>` `/user/month`. vercel.com/docs/v0/pricing: "Plus : $30/user/month" and "The Premium plan is in the process of being sunsetted and is no longer available to new users." $30 is the real list price (docs list it as the plan price, no promo wording anywhere); the struck $90 is an anchor, not the list price. "7 message/day limit" on Free also seen.
- upscayl — VERIFIED in browser: slider moved to 100 credits shows "Pro Plan $9.99 100 credits / month" (default view is $24.99 / 300 credits). README: "You'll need a Vulkan compatible GPU (Graphics Card) to upscale images. Many iGPUs (integrated graphics) do not work".
- artbreeder — VERIFIED in browser: page defaults to Yearly ("$7.49 x 12"); Monthly toggle shows "starter 100 Credits / month $8.99 ~ 1000 SDXL images". FAQ: "credits reset at the beginning of your billing period".
- komo — VERIFIED in browser: Monthly "Komo Pro $20 /month", Annual "$17 /month when billed annually"; Free "25 credits every day", "Komo Fast + budget models"; Pro "2,000 monthly credits", "Every premium model — GPT-5.6, Claude, Gemini, Grok", "Deep research", "People search".
- retell-ai — VERIFIED: "$0.07-$0.31 / min for AI Voice Agents", "$10 in free credits", "Retell Voice Infra $ 0.055 /min", "TTS Cost $ 0.015 /min", "Retell Platform Voices" listed. All on retellai.com/pricing (own page).
- jetbrains-ai — VERIFIED in browser: billing=monthly "AI Pro ... 10 monthly AI credits $10.00 /per user, per month"; yearly "$100.00 /per user, per year"; AI Free "Only available for commercial IDE versions", "3 monthly AI credits".
- fliki — VERIFIED in browser: Monthly "Standard $28 per user / month · No commitment", "180 credits per month"; Free "3 credits per month", "HD - 720p videos", "Includes Fliki watermark".
- cline — price VERIFIED: cline.bot/cline-pass "ClinePass costs $9.99/month" ("*Standard rate $9.99 per month after promotion period" — $9.99 is the standard rate, so no promo is published). watch_out wording: see F1.
- zed-editor — VERIFIED: "Pro ... $10 per month", "$5 of tokens included", "Zed Pro bills at API list price +10%".
- warp-dev — VERIFIED: Build "$20 /month" monthly, "$18 /month" annual, "$20 of agent usage included each month at API rates", "Add-on agent usage, auto-reload".
- sonix — VERIFIED: "Pay As You Go $10/hr", "AI workspace usage: Not available", "Core $25/mo $275/yr", "+$25/mo per extra seat".
- stable-audio — VERIFIED in browser: Free "50 credits a month / About 12 full-mix generations", Solo "$12/mo", "660 credits/mo", "The credit amount will reset to the monthly allocated amount every month."
- kiro — VERIFIED: "KIRO FREE $0 per month 50 credits Open-weight models and Claude Sonnet 4.5", "KIRO PRO $20 per user / month", "Add-on credits ($0.04/credit)".
- hedra — VERIFIED: "Basic $ 20 per month, billed monthly 2,000 credits a month Slower generations", "Pro $ 50 ... Faster generation"; no Free column.
- kilo-code — VERIFIED: Teams "$15 /user/month", "Kilo Pass (optional) From $19/mo", "Choose free models, local models", "subscribe to Kilo Pass for bonus credits".
- fadr — VERIFIED: "Fadr Plus $10 / mo or $100 / yr", Basic "MP3 Downloads"; Plus "Individual Drum Stems", "WAV Downloads", "Stems Plugin".
- ecrett-music — watch_out source VERIFIED (terms): "any music that is downloaded for free is prohibited from publishing and/or commercial use". Price not re-opened.
- vane — watch_out VERIFIED in README: "support for local LLMs (Ollama) and cloud providers (OpenAI, Claude, Groq)"; repo has Docker files.
Not re-opened by me: semantic-scholar, ace-step price (free/MIT, README checked), ecrett price.

No promo, sale or first-month price found inside any of the 20 watch_out sentences.

## Required fixes

F1 | cline | watch_out | "The app is free, but the AI it uses is not: you pay as you go for AI, connect your own paid account from an AI company, or subscribe to ClinePass ($9.99/month). Made for people who write code" | https://cline.bot/cline-pass — "Cline provider gives access to a wider list of models, with pay-as-you-go API rate." / "Cline remains open source, and bring-your-own-key workflows still work." / "ClinePass costs $9.99/month." (Reason: the cited page never names OpenAI or Anthropic; those names are only on cline.bot/pricing, which does not show ClinePass. Alternative if the lead prefers keeping the names: keep the old text but that breaks the one-page rule.)

F2 | ace-step | watch_out | "Setup is technical: you install it with Python, or use the ready-made download for Windows or Mac. A graphics card is recommended, but it can also run on a Mac's own chip or on the main processor." | https://github.com/ACE-Music/ACE-Step-1.5 — "Requirements: Python 3.11-3.12, CUDA GPU recommended (also supports MPS / ROCm / Intel XPU / CPU)" and "Windows users: A portable package with pre-installed dependencies is available." / "MacOS users: A portable package with pre-installed dependencies is available." (Reason: "runs best with a strong graphics card and can be slow without one" is not on the README; the README instead says it "runs locally with less than 4GB of VRAM", which undercuts "strong".)

## runs_on_your_computer ruling (lead decides; not in the worker's patch)

Site definition (build.py LEGEND_HTML and the /local/ page): "Runs on your computer — it runs on your own device. Some, like coding helpers, still send what you type to an online AI." Existing precedent: cursor, github-copilot, claude-code, codex, kiro, cline, jetbrains-ai are all true.

- zed-editor -> true. zed.dev/pricing: "Download Now" (free desktop code editor). Same shape as cursor.
- warp-dev -> true. warp.dev/pricing: "Download Warp Terminal", "Use the Warp Agent from any terminal on macOS or Linux".
- kiro -> stays true (kiro.dev/pricing "Download now").
- cline -> stays true (VS Code extension / CLI / desktop app run locally).
- jetbrains-ai -> stays true (runs inside installed JetBrains IDEs).

Ripple if flipped: zed-editor and warp-dev would join /best/ai-that-runs-on-my-own-computer/ and /best/ai-coding-helper-on-my-computer/. Neither intro claims the list is exhaustive or offline-only ("Some, like coding helpers, still send what you type to an online AI" is in how_picked), so no sentence becomes wrong.

## Question-page ripples for F1/F2
None. Only watch_out text changes; no price, free_tier or good_for change.

## Notes
- Upscayl going-quiet note confirmed by worker data (last release v2.15.0, 2024-12-25); still downloadable. Note only.
- Kiro page carries an upgrade perk ("rest of the month free, plus 500 trial credits"); not on the card, correctly left out.
