# Recheck 01b3 (2026-12-14), batch 52, 20 oldest cards

Every price below was read in the rendered page body (monthly/yearly toggles clicked where needed), not meta/JSON-LD.

## Changed fields
- speechify | price_from | "$29/month" -> "$29/month ($139/year billed annually)" | https://speechify.com/pricing/ | "$29.00 /month or $139 billed yearly"
- speechify | watch_out | "The free plan's voices sound robotic, and the natural-voice Premium plan costs $29/month." -> "The free plan has only 10 standard voices; the 400+ natural-sounding voices need Premium at $29/month." | https://speechify.com/pricing/ | "Free includes ... 10 standard voices"; "Premium ... 400+ natural AI voices". "Sound robotic" is not on the page, so it was cut.
- wellsaid-labs | link | https://www.wellsaid.io/ | -> https://www.wellsaid.io/ai-voice-pricing | the pricing page (https://wellsaid.io/pricing redirects there)
- wellsaid-labs | watch_out_source | https://www.wellsaid.io/ -> https://www.wellsaid.io/ai-voice-pricing | same page
- wellsaid-labs | watch_out | "Plans are set up with WellSaid's team based on how much voiceover you make, so you have to ask for a demo to get a price." -> "WellSaid has no free plan and no price list. Plans are set up with WellSaid's team, so you have to ask for a demo to get a price, and it is built for teams with ongoing voiceover work, not one-off or personal projects." | https://www.wellsaid.io/ai-voice-pricing | "WellSaid doesn't offer a free plan."; "Every WellSaid plan is custom-scoped to your team ... Talk to sales"; "One-off projects and personal use aren't a fit". Self-serve check: NO self-serve plan exists (sales/demo only); price_from "Custom price (ask sales)" stays correct.
- pictory | watch_out | "There is no ongoing free plan, only a 14-day free trial that exports at 720p." -> "There is no ongoing free plan, only a free trial. The Starter plan includes 2,000 credits a month, about 30 minutes of video." | https://pictory.ai/pricing | "Start free trial"; Monthly view: "Starter $29 per month, billed monthly ... 2,000 credits, Up to 30 mins/mth". "14-day" and "720p" are not on the page, so they were cut. (Page also shows a "40% Off Pro Annual" promo and annual Starter "$25, Was $29": promo not recorded; price_from stays "$29/month".)
- relevance-ai | watch_out | "...includes 2,500 Actions and $20 of vendor credits a month." -> "...includes 2,500 Actions and 10,000 Vendor Credits a month." (rest of sentence unchanged) | https://relevanceai.com/docs/get-started/pricing | "Actions / month 2,500", "Vendor Credits / month 10,000" for Pro; "Pro — $19 / month annual, $29 / month monthly"
- wisecut | price_from | "$19/month (Starter, editing only), or $189/year" -> "$19/month ($189/year billed annually; Starter, editing only)" | https://wisecut.ai/pricing | editing-only panel: "Starter US$ 19/month", Yearly view "US$ 189/year" (format reorder only, same prices)
- dzine-ai | watch_out | "The $8.99/month Beginner plan gives 1,000 credits..., and Beginner users cannot buy extra top-up credits. Free accounts get 100 credits once, with no daily refill." -> same text with "Basic" instead of "Beginner" | https://www.dzine.ai/pricing/ | "BASIC ... 1,000 Credits / mo ... Top-up not available ... $8.99 Billed monthly"; Annual "$7/mo, $84 billed annually"; FAQ "New free users receive 100 Credits after sign-up ... The previous daily reset to 32 Credits is no longer available"; "Unused subscription Credits do not roll over"
- rytr | good_for | "Writing emails and short posts in your own voice on a tight budget." -> "Keeping track of your clients and what you promised them across email, Slack, and your calendar, then drafting follow-ups in your own voice." | https://rytr.me/ | "Rytr remembers every client, conversation, and commitment across Gmail, Outlook, Slack, your calendar, and meeting notes ... then helps you write the message in your voice." The product is no longer a writing-template tool.
- rytr | price_from | "$9/month ($7.50/month billed annually)" -> "$19/month ($15/month billed annually)" | https://rytr.me/pricing | Free / Personal $19 /mo (Yearly view: $15 /mo billed annually) / Pro $49 /mo
- rytr | watch_out | "The $7.50/month Lite price needs yearly billing; month to month it is $9. Lite only lifts the writing limit - you still get 25 active relationships and 25 Engage actions a month, the same as Free." -> "Rytr is now a tool for keeping up with your contacts, not a general writing app. The $15/month price needs yearly billing; month to month Personal is $19. Free is limited to 25 active relationships and 25 Engage actions a month." | https://rytr.me/pricing | "Free 1 connected source, 25 active relationships, 25 Engage actions per month"
- LEAD NOTE rytr: categories is still ["chat"] (I did not touch it). The product is now a relationship/follow-up assistant. Lead decides whether to keep it on the marketing-copy question page (see ripples).

## Open-source / self-host checks
- typebot (runs_on_your_computer: true, open_weights: false) | flag still holds. GitHub https://github.com/baptisteArno/typebot.io : newest release v3.19.1 (2026-10-20), last push 2026-12-14, not archived, license Functional Source License 1.1 with Apache 2.0 future license (FSL-1.1-Apache-2.0; source-available, not classic open source). Not going quiet. The pricing page itself does not mention self-hosting; flag rests on the GitHub repo. No field changed.
- All other 19: open_weights false and runs_on_your_computer false still hold (hosted services; lalal.ai has desktop apps but Pro local processing uses its own app, flag left false as before).

## Notes (no field change)
- wisecut: live, free signup ("Start for free", app.wisecut.ai/register), free plan 480p, exports up to 3 min. Confirmed.
- scite: Basic $12/month billed yearly (checkbox page default); unchecking "Billed yearly" shows $20. Matches card.
- krisp: Core $8 annual / $16 monthly; only a 7-day free trial. Matches.
- reclaim-ai: Starter $10 yearly / $12 monthly; Lite free forever. Matches.
- jasper-ai: Pro $59 yearly / $69 monthly per seat; free trial only. Matches.
- fathom-ai: Premium $16 annual / $20 monthly; Team $15 annual / $19 monthly, 2-user minimum. Matches.
- fireflies-ai: Pro $18 monthly / $10 annual; 8,000 min storage/seat, 20 AI credits. Matches.
- ltx-studio: Lite $15 monthly / $12 yearly, 8,000 credits; Free 800 credits one time. Matches.
- cartesia: Pro $5/mo, 100K credits; overages Pro $65 per 1M, blocked when overages off. Matches.
- lalal-ai: Lite $9.99 monthly / $7.50 annual; Pro-only VST and local processing. Matches.
- flow-music: Starter $8 monthly / $6 yearly (FAQ), page opens on yearly. Matches.
- vapi: $50 hosting for 1,000 min ($0.05/min), estimate "$82 - $129 /mo". Matches. (Page now also lists a $29/month Core success package; not the cheapest way to use Vapi, no change.)
- synthesia: Starter $19 monthly / $14 yearly; free watermark; ~150 min/yr on Starter. Matches.
- No holiday banner prices recorded, except the Pictory promo noted above (not published).

unchanged: scite, vapi, typebot, ltx-studio, cartesia, fireflies-ai, krisp, reclaim-ai, jasper-ai, fathom-ai, lalal-ai, flow-music, synthesia (last_checked only)
unreachable: none
checked: 20/20

## Question-page ripples
- ai-that-turns-a-blog-post-into-a-video | intro | "Pictory has no ongoing free plan, only a 14-day trial." | the page no longer states 14 days | "Pictory has no ongoing free plan, only a free trial."
- ai-that-reads-text-out-loud | intro | "Speechify reads articles, documents, and books aloud, but its free voices sound robotic and the natural-voice plan costs $29 a month." | "sound robotic" is not on Speechify's page | "Speechify reads articles, documents, and books aloud, but its free plan has only 10 standard voices and the natural-voice plan costs $29 a month."
- ai-for-writing-marketing-copy | intro | "Rytr is a budget pick for writing emails and short posts in your own voice, and ChatSonic is Writesonic's marketing chat assistant." | Rytr is now a client-relationship and follow-up assistant, not a budget writing tool | "ChatSonic is Writesonic's marketing chat assistant." (drop the Rytr sentence)
- ai-for-writing-marketing-copy | filter.ids[2] | "rytr" | Rytr no longer fits "an AI that writes marketing copy" | remove "rytr" from filter.ids (leaves copy-ai, jasper-ai, chatsonic); lead's call, the card is still valid on the site
- ai-for-writing-marketing-copy | meta_description | "AI that writes marketing copy and emails: Copy.ai, Jasper, Rytr and ChatSonic, ..." | names Rytr as a copy writer | "AI that writes marketing copy and emails: Copy.ai, Jasper and ChatSonic, with plain-English notes and links."
- No ripple: wellsaid-labs (ai-voiceover-for-my-videos intro makes no price or free-plan claim about it), relevance-ai (ai-agents intro "starts at $19 a month on a yearly plan" still true), wisecut and dzine-ai (no sentence affected; wisecut filter ids and "free plan only exports at 480p" still true), paid-ai-video-generator (Pictory still paid-only, free_tier false).
