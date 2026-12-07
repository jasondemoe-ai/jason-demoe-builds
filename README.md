# Jason DeMoe — Daily-Use Tools & AI Builds

I'm 54 and had never written a line of code until about a year ago, when a one-month unlimited-token trial on surething.io got me hooked on building with AI. Since then I've built the tools my family, my men's group and my sales job run on.

The first was CanBuddy, for my son's can-collection business, which has brought in **over $8,000** so far. He relies on the app, and I ship fixes from his feedback, often the same day.

By day I'm an AV integrator and Client Success Manager (25+ years, Brinoch AV); I also run Sun & Plow (licensed FFA/ag apparel). I've built with ChatGPT, Claude, Grok, Lovable, Vercel, Cloudflare and Netlify, and I'm still finding the setup I'll go all-in on.

## By the numbers
- **CanBuddy:** over $8,000 brought in · 18+ releases of v2 since Nov 22, 2026 · 79 automated tests
- **Huddle:** 153 of 153 texts delivered on Nov 25 · 115 of 118 on Thanksgiving, with the other 3 flagged to check, not double-sent · 34 automated tests
- **Brinoch CRM:** 27 commits in its first 9 days (Nov 26 – Dec 4), almost all from things I hit using it that day

**Source code:** [canbuddy-2](https://github.com/jasondemoe-ai/canbuddy-2) · [huddle](https://github.com/jasondemoe-ai/huddle) (public, with demo data). The CRM and Apparel Calculator repos are private because they hold client and business data.

## CanBuddy 2 (PWA)
Offline-first progressive web app that runs my son's can-collection business (over $8,000 so far).
I rebuilt it from scratch, replacing a v1 built in Lovable, and ship updates based on his feedback. It's gone through 18+ versions so far.

- **House map** drawn on a custom canvas with no map service, and house numbers that never disappear
- **Visit tracking** with color and shape symbols for each result, notes with importance flags, and return dates that show what's due or overdue
- **Route planner** that follows the real streets: give it a time budget and walking or bike, and it learns from actual pace
- **Session timer** and an end-of-outing summary
- **Cash-in log** that tracks the total payout and his share
- Works **fully offline on an iPhone 7** and syncs to Supabase on Wi-Fi; includes undo history and error reporting
- Covered by 79 automated tests

**Code:** https://github.com/jasondemoe-ai/canbuddy-2

*Screenshots use a made-up neighborhood and made-up numbers.*

![CanBuddy map, demo data](canbuddy-map.jpg)
![CanBuddy stats, demo data](canbuddy-stats.jpg)

## Brinoch CRM (Work Tool)
My private sales CRM for Brinoch AV, where we design church and school audio, video and lighting systems. I open it every morning to see whose move it is on each deal and who's gone quiet.
Built with AI in late November 2026 and improved almost daily since: 27 commits in its first 9 days, most of them fixes for something I ran into using it that day.

- **Gmail add-on:** deals are created and updated straight from my inbox by a Google Apps Script add-on that calls the CRM's API. Every email thread on a deal is tracked automatically.
- **"Whose move" tracking:** each deal shows a bold status band telling me whether I owe a reply or I'm waiting on the client, with days since last contact. A newer email takes over from a manual setting.
- **Cold-deal rules:** a deal gets flagged when a client hasn't replied in 7 days or nothing has happened in 14. The pipeline sorts so the deals that need me come first.
- **My real sales stages:** Lead → Discovery / site visit → Design contract out → Design signed → Proposal sent → Negotiating → Won / Lost, plus an On hold stage with revisit dates
- **Deal details:** value and estimated gross profit, hot-deal flags, lead source with stats, a Jetbuilt project link, follow-up tasks with Undo, and a timeline where I log calls, meetings, site visits and texts as client contact
- **Team-help fields:** mark when I need a teammate's help on a deal, shown as a strip at the top of the card
- **Email snippets** I reuse often, inserted into Gmail drafts from the add-on
- A compact pipeline board for laptop screens, and search that finds deals in every stage
- React + TypeScript on Supabase, locked to one owner account, with tests covering the follow-up and date rules

## Huddle (macOS App — upgraded iMessage Sender)
Native SwiftUI Mac app I use every week to text reminders from my own number to the ~160 men in my men's group, sent through Messages.
It replaces my original iMessage Sender. I rebuilt it after studying a real send's delivery results, so each version fixes problems that actually happened.

- **Smarter delivery:** sends iMessage, RCS, or SMS depending on how each person's conversation is set up. In one real send, every failure was an SMS sent into a conversation that had switched to RCS.
- **No double texts:** green texts the Mac marks "Not Delivered" get flagged "Check iPhone" with Retry / It went buttons instead of being resent blindly
- **Auto-retry only when it's safe:** failed iMessages fall back to a text, and anyone who replied after a "failed" text is left out of the retry
- **Send-quality guards:** straightens curly quotes (one curly ’ cuts an SMS from 160 to 70 characters), varies the pacing, and only sends between 8am and 8pm
- **Replies inbox**, "Needs a look" list, saved messages, an honest time-to-finish estimate, and automatic backups
- Fully tested core (phone numbers, SMS length, pacing, delivery and retry rules); reads Messages history without ever writing to it

**Code:** https://github.com/jasondemoe-ai/huddle

*Screenshot uses made-up people and numbers.*

![Huddle, demo data](huddle.jpg)

## Apparel Calculator (macOS App)
Native macOS application I use every day for Sun & Plow apparel work.
Handles the calculations and workflows required for design, pricing, production, and fulfillment of FFA chapter designs and custom apparel.

![Apparel Calculator](apparel-calculator.jpg)

## Other Builds
- Multiple AI-powered PWAs and tools built with Lovable (faith tools, homeschool schedule display with kiosk mode, high-ticket AV sales landing pages).
- AI design, automation, and e-comm workflows for Sun & Plow (120+ designs, photo tagging, Printful/Woo pipelines).
- Church AV system design support, quoting tools, and Google Ads landing pages for premium systems (DM7 + Rio, LED walls, ALS, etc.).

## Building with Grok
- **Dec 6, 2026:** Grok Build reviewed my live CRM. It found that due dates from Gmail landed a day early in Oregon and that tasks duplicated on every save, and it fixed both with tests (102 passing). It's live now.
- **Dec 6, 2026:** Next, Grok Build made my morning view match how I work: overdue follow-ups now show separately from today's, each with its date, and every "Your move" deal has a one-click Open in Gmail. 107 tests passing.
- **Dec 6, 2026:** Grok Build added Grok as a second AI engine in my Gmail add-on, switchable in Settings. On its first real deal thread it ran past Gmail's 30-second limit, so I set Grok's reasoning effort to low. Now it reads all of a deal's email threads in seconds, and it caught that the client's approval was verbal and the signed proposal hadn't arrived yet.

## Why Grok for Builders
I'm not a professional developer: a year ago I'd never coded. Everything here was built with AI coding agents (mostly Claude Code and Lovable so far). Grok Ultra would let me go all-in on one stack, with Grok Build writing the code and the Grok API inside the tools themselves.
With Ultra I'd put Grok Build on the same real backlog and add Grok where it helps the people actually using these tools:

1. **Brinoch CRM + Grok API:** summarize each deal's Gmail thread and suggest the next follow-up right inside the Gmail add-on, so the "whose move" board also says *what* to send.
2. **Huddle + Grok:** draft the weekly reminder, and sort replies into RSVPs, questions and prayer requests in the Replies inbox (our Thanksgiving text got 53).
3. **CanBuddy + Grok:** turn an outing into a short recap and suggest what to do next.
4. **Grok Build as my daily coding agent** across all four repos. I'll post on X what works (and what doesn't) for builders who aren't professional developers.

More detail: [NEXT-WITH-GROK.md](NEXT-WITH-GROK.md)

**X:** [@jasondemoe](https://x.com/jasondemoe)
