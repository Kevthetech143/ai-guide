# Recheck 01a8 (batch 47), 2026-12-08, worker Sonnet 5.5

checked: 19/20 (fellou unreachable)

## Changed fields
- perplexity | price_from | "$17/month (billed annually)" -> "$20/month ($17/month billed annually)" | https://www.perplexity.ai/hub/blog/ai-costs (Perplexity's own page: "Pro: $20 a month, or $17 billed annually"). Annual $17 seen on https://www.perplexity.ai/pro and /hub/pricing ("$17 /month when billed annually"). The monthly $20 is NOT shown on the pricing pages themselves, only on the blog page. Pro page shows a "LIMITED TIME" badge next to "+$40 bonus Computer credits" (promo on the credits, not the price); watch_out unchanged.
- viggle | price_from | "Free (Pro $9.99/month)" -> "Free (Pro $9.99/month, or $7.99/month billed annually)" | https://viggle.ai/pricing (Monthly: "Pro $9.99 /month"; Yearly -20%: "$9.99 $7.99 /month")
- viggle | watch_out | "...access to all models needs the Live plan at $19.99/month." -> "...access to all models needs the Pro Plus plan at $19.99/month." | https://viggle.ai/pricing (Pro: "All models except Seedance"; "Pro Plus $19.99 ... Access to all models"; no "Live" plan listed now)
- klangio | watch_out_source | https://klang.io/transcription-studio/ -> https://klang.io/pricing/ | the old page shows no pricing; new page shows "50 transcriptions/month", "Transcribe up to 15 minutes", "Download PDF, MIDI, Guitar Pro & MusicXML", Ultimate "$29.99 / $12.50 /month Billed annually", plugin
- grok | link | https://x.ai/grok -> https://grok.com/product/grok | x.ai/grok redirects there in the browser (curl gets a Cloudflare 403)
- grok | watch_out_source | https://x.ai/pricing -> https://grok.com/pricing | x.ai/pricing redirects there; page shows "Free $0 Limited", "Plus $8 /month", "Premium $30 /month", "Included with your X subscription"
- last_checked -> 2026-12-08 on all 19 verified cards.

unchanged (price/free/open/local verified): klangio ($19.99 / $8.33 annual), google-flow (Google AI Plus $4.99/mo on one.google.com US page; flow.google.com/about shows 50 daily credits, 18+, "Prices may vary by market"), base44 (Free 25 credits; Starter $20 monthly / $16 annual), chatbox (Lite $3.99 / $3.50; Pro $19.99; free 10,000 points daily reset; Work Mode "Trial only"), lobehub (Plus $20 monthly via toggle / $18 annual), anara (Plus $10 / $8), brave-search (brave.com/premium shows Search Premium $3.00/month, $2.50/month annual, $29.99/year; help page: Brave browser only), ecosia (monthly-only, Starter $7.99, Pro $14.99), gemini ($4.99 Plus, US page), grok ($8 = Plus, "Included with your X subscription"; Premium $30), mistral (Pro $14.99/mo), qwen (qwen.ai "free to use"), midjourney (Basic $10 / $8 annual; Stealth only on Pro/Mega), stable-diffusion, flux, elevenlabs ($6 / $5 annual).

## Notes
- Promos seen, not published: elevenlabs "first month $1, ends December 15" (Starter list stays $6; Creator $11 first month then $22); Base44 "SAVE 20%" annual only; Brave VPN 50% off (unrelated product); Perplexity "LIMITED TIME" bonus credits.
- Open/local checks (no downloads):
  - chatbox: chatboxai/chatbox GPL-3.0, v1.24.4 released 2026-11-12, last push 2026-12-06.
  - lobehub: lobehub/lobehub v2.3.7 released 2026-12-03, last push 2026-12-08 (license shows NOASSERTION in the GitHub API).
  - llama: dev.meta.ai/llama still offers Llama 4 downloads (Meta, Hugging Face, Kaggle). GOING QUIET: no new Meta Llama model on Hugging Face since April 2025; Meta's developer site now leads with "Muse" models.
  - mistral: Hugging Face mistralai newest model 2026-11-18 (Mistral-Multimodal-Embed-1B); Mistral-Large-4 2026-10-15; open weights still released.
  - qwen: Qwen/Qwen4-35B-A3B published 2026-12-03, Apache-2.0, ungated.
  - stable-diffusion: SD 3.5 released Oct 2024 under Stability AI Community License (free commercial under $1M revenue), still downloadable from Hugging Face (gated, auto). GOING QUIET for the SD line (newest repo sd3.5 pushed 2025-01-08); Stability's newest Hugging Face uploads are NPU variants (2026-11-09).
  - flux: newest open weights flung-8b (2026-12-04, cc-by-nc-4.0), flux-3-image-klein (2026-10-13, license "other"); FLUX.2-klein-4B Apache-2.0, 9B non-commercial per its model card. Current watch_out_source (FLUX.2-klein-4B) still loads and states ~13GB VRAM.
- Gemini: Google AI Plus is sold in the US at $4.99/mo (one.google.com/about/google-ai-plans, US selected). Student offer on that page not published.
- Disk: 15 GB free. Browser session ag01a8 closed; `pgrep -f pw-aiguide-recheck` printed nothing.

## Fellou: UNREACHABLE, likely shut down or replaced (lead decides)
- https://fellou.ai/, /pricing, /download and /blog/fellou-v2-launch/ all return 301 to https://eazo.ai/ (site footer: "© 2026 ASI X Inc."). eazo.ai says: "With Eazo, anyone can use AI to turn ideas into apps, games, and interactive experiences" and has no browser download or Fellou pricing. No official shutdown notice found.
- Third-party (not official): Arkose Labs blog https://www.arkoselabs.com/blog/standalone-agentic-browser-didnt-win says "Fellou is no longer available". Other 2026 listicles still list Fellou (stale?).
- I left fellou out of the patch (old date 2026-11-26 kept). No GitHub repo found for the Fellou browser.

unreachable: fellou

## Question-page ripples
No sentence in questions.json (intro, meta_description, title) states a price or plan name that the changes make wrong (searched Perplexity, Viggle, Grok, Klangio, plus "$17", "$19.99", "$9.99", "Live plan": nothing).

If the lead removes Fellou, these sentences name it (they would need edits, replacement may only name providers already on the page):
- ai-that-browses-websites-for-me | intro | "Fellou and Perplexity Comet are web browsers with an AI assistant built in ..." and meta_description "AI that uses the web for you: Fellou, Perplexity Comet and Hermes Agent ..."
- ai-built-into-my-web-browser | intro | "Perplexity Comet and Fellou are whole web browsers ..." and meta_description "AI built into a web browser: Brave Leo, Perplexity Comet and Fellou ..."
