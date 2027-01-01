# Review of batch 67 (01bi), 2027-01-01

Reviewer: ag01bi-review, Opus 5.5 (independent review of a public price-data patch). Evidence: curl, gh api, the VEED pricing API seen from a real Chrome session (profile ~/.config/pw-aiguide-review, closed after; `pgrep -f pw-aiguide-review` prints nothing, exit 1).

Verdict: FIX. Score: 7/10.

The patch diff against providers.json: only veed, opencode and f5-tts change (plus last_checked on all 20). The worker's GitHub and page facts held on every card I re-opened. Points lost for two reasons. First, the worker put a VEED price into the patch that it had itself flagged as possibly regional, and that price is regional. Second, the spleeter quiet note says "no new release since 2021", which is wrong.

## Fixes (exact)

1. veed: REVERT all three fields. The card must read exactly as it does now in providers.json:
   - price_from: "Free; paid plans from $25/month ($13/month billed annually)"
   - watch_out: "The Creator plan includes 500 credits a month for the AI tools. Pro costs $45/month for 2,500 credits. Paying yearly is cheaper."
   - last_checked: "2026-12-18"
   - Move veed to the unreachable list ("US price not confirmable from a non-US exit").
   - Why: the page gets its prices from `POST https://www.veed.io/api/v2/graphql?operationName=GetAvailableBundle`. From this Mac it returns `"slug":"2-tier-reset-v2-max","market":"DEFAULT","currency":"USD"`, with Creator `{"cost":2000,"cadence":"MONTHLY","market":"DEFAULT"}` and `{"cost":12000,"cadence":"ANNUALLY"}`. VEED's own code has a separate US market: `BillingAccountMarketTypeEnum ... DEFAULT="DEFAULT", US="US", UK="UK", IN="IN", CA="CA", BR="BR", AU="AU", EU="EU", MX="MX", KR="KR"` (veed.io/pricing-ap/_next/static/chunks/pages/_app-*.js). So "$20" is the DEFAULT-market price shown to the Dominican Republic, not the US list price. The market is picked on the server from the IP address. Sending `x-region-override: US`, `cf-ipcountry: US` or `cdn-requestcountrycode: US` still returns market DEFAULT. VEED's help centre (support.veed.io, the Account and subscription articles) prints no dollar figures. Outside reviews (not official, for context only) say the US Creator plan is $25 and that $20 shows up in other regions, e.g. "checked from Hong Kong, Creator was 20 USD". The 2026-12-18 check read $25 and $45. Under the 2026-09-14 lesson, a price we cannot verify gets reverted. Also unverified: whether the US page still has a Free plan (the DEFAULT bundle does). free_tier was not changed, so this has no effect.

2. spleeter: watch_out (the worker's proposal is reworded, because its "no new release since 2021" is wrong). Full new value:
   "It is a Python command-line tool with no app window, so it suits people comfortable installing software. Its code has not changed since April 2025, so do not expect new features."
   watch_out_source stays https://github.com/deezer/spleeter
   - Evidence: `gh api repos/deezer/spleeter/commits?sha=master`:
     - The two newest commits only edit README.md: 6f2c8a2 (2026-10-28, README.md +8) and 614bdf7 (2026-06-18, README.md +2/-2).
     - The last commit to change any other file is 64daa5a (2025-04-02, pyproject.toml, authors line).
     - The last real code work was 2786e37 "Python 3.11 support" (2025-01-23).
   - So the main branch's last commit is recent, but it has had no code change in 20+ months. The rule says "no main-branch code change in 12+ months", so this counts as going quiet. I applied lesson 01bg the same way: look at the branch, not the release list.
   - Why "2021" is wrong: GitHub Releases stops at v2.3.0 (2021-09-03), but Deezer's own PyPI package has 2.4.0 (2023-07-10) and 2.4.2 (2025-04-03). So "no new release since 2021" is false.

3. diffrhythm-2: watch_out, proposal ACCEPTED. Full new value:
   "Running it yourself takes command-line steps and Python, so it suits technical users. You can try it free in your web browser on its Hugging Face demo page. The project has not been updated since November 2025."
   Source https://github.com/ASLP-lab/DiffRhythm2. gh: main's last commit is 7804f82 (2025-11-09, README). The last code commit is 13a7b09 (2025-11-06, inference.py). No releases, not archived. That is 13+ months.

4. dia2: watch_out, proposal ACCEPTED. Full new value:
   "It only supports English and up to 2 minutes of audio at a time. Voices change from one try to the next unless you give it a voice sample. Setup needs a command line, and the guide is written for computers with an NVIDIA graphics card. The project has not been updated since November 2025."
   Source https://github.com/nari-labs/dia2. gh: main's last commit is 8687268 (2025-11-29, dia2/core/layers.py, a code change). No releases, not archived. That is 13 months.

5. kokoro-tts: watch_out, proposal REWORDED so it matches the cited page. The worker's sentence gives the GitHub library date (August 2025), but the card's link and watch_out_source are the Hugging Face model page. Full new value:
   "It is a model, not an app, so you need some Python skills or a tool built on top of it. Check the model page for which languages and voices it covers. The model has not been updated since April 2025."
   Source https://huggingface.co/hexgrad/Kokoro-82M. HF API: `lastModified 2025-04-10T18:12:48Z`, and the newest commits are all 2025-04-10 "Update README.md". The page itself says "As of April 2025". The Python library is separate: hexgrad/kokoro main's last commit is dfb907a (2025-08-06). Either way it is more than 12 months.

## Accepted as the worker wrote them

- opencode watch_out: ACCEPT the cut and the new sentence. Do not move the source. https://opencode.ai/docs/console/go/ carries every fact in the new text: "Go $10/month", "The 5-hour limit is 20% of your monthly allowance", "The weekly limit is 50% of your monthly allowance", "Switching models draws from the same allowance" (worker's quote), and "Tip If you reach the usage limit, you can continue using the free models."
  - The only "limited time" wording on that page is a privacy-table footnote: "Iceman Contributor Free: Free for a limited time in exchange for permission to use your prompts". That does not support "some of the free models are listed as available for a limited time".
  - The limited-time list is on /docs/zen/ instead. That page does not carry the Go limits, so switching the source would break the rest of the sentence.
- f5-tts watch_out: ACCEPT the cut. The README (gh api repos/SWivid/F5-TTS/readme) has no "permission", "consent" or "misuse" wording. It has only the license line: "Our code is released under MIT License. The pre-trained models are licensed under the CC-BY-NC license". The remaining sentences hold: MIT (gh license MIT) and "conda create -n f5-tts python=3.11". The ai-that-copies-a-voice page keeps its own caution in its intro ("Only copy voices you have permission to use."), so readers still see it.

## Spot-checks (unchanged cards), all hold

- jammable: USD $8.99 confirmed on Jammable's own pages, read from this Mac with curl:
  - https://www.jammable.com/compare/best-ai-cover-generators : "unlimited covers on every plan from $8.99 a month".
  - https://www.jammable.com/compare/musicfy-alternative : "$1.99 first month, then $8.99 ... Checked against each tool's own pages on 2026-10-24. Monthly prices in USD", and "Jammable has no free covers".
  - Weak point (note only): these pages are from October 2026 and still name a "Creator" plan, while the pricing page now says Pro and Studio. The Basic $8.99 figure is not affected.
- zencoder free_tier false: holds. https://zencoder.ai/pricing body: "Pro Free trial $45 $40 /user/month ... 7-day Pro trial (5,000 credits) Free trial ends after 7 days or 5,000 credits, whichever comes first", "30,000 monthly credits", "On-demand credit top-ups". There is no Free plan card. The FAQ line "All plans — including Free — support BYOK" is an oddity, as the worker noted. Not enough to flip the field.
- piper-tts: holds. gh OHF-Voice/piper1-gpl: GPL-3.0, not archived, v1.9.3 (2026-12-28), last commit 2026-12-31. README: "pip install piper-tts", "Command-line interface", "The Open Home Foundation is looking for maintainers for Piper!" rhasspy/piper is archived=true.

## Ripples (data/questions.json: text and filter.ids)

No question page needs a change.
- veed is reverted, so it has no ripple.
- The new going-quiet sentences do not contradict any page:
  - ai-that-splits-a-song-into-instruments (spleeter, intro and filter.ids): "Spleeter is free too but has no app window, so it suits people comfortable installing software". Still true.
  - ai-text-to-speech-on-my-computer (kokoro, dia2, intro): "Kokoro and Piper turn written text into spoken words ... Dia2 turns a two-person script into spoken dialogue". Still true.
  - ai-that-reads-text-out-loud (kokoro, intro and filter.ids): "Kokoro and Piper run on your own computer but need technical setup". Still true.
  - diffrhythm-2: no hit.
- opencode: no hit.
- f5-tts: ai-that-copies-a-voice intro and filter.ids are still valid. The page keeps its own permission caution.

## Final counts after fixes

checked 19/20 (veed moves to unreachable, old date kept). Changed: opencode (watch_out), f5-tts (watch_out), spleeter, diffrhythm-2, dia2, kokoro-tts (watch_out, quiet notes). Unreachable: veed.
