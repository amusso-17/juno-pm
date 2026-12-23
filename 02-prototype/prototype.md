# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link
https://lovable.dev/preview/CxyPsa4x0EQQ1At5xds4DuyrDKPAu1iO (expires in 7 days)

## Prompt
Build a prototype of Juno's "Backlog Status" dashboard. Juno is an internal AI tool that helps a Product Manager. Here, Juno automatically builds and keeps up to date a dashboard the sales team can check for themselves, so the PM no longer has to manually update each sales person on their requests.

WHO'S USING IT
The PM is the one Juno is working for. Sales people are the ones who look at the dashboard, but it exists to protect the PM's time.
- When it matters for the PM: mid-sprint, when a Slack thread starts spiraling with "any update on my request?" messages. Instead of digging through the backlog and writing a reply, the PM drops the dashboard link and moves on.
- It also matters right after backlog grooming: priorities and timelines shift, and Juno reflects the changes for sales without the PM writing a single status update.
- On the sales side, the current viewer for this prototype is Gina, a sales rep checking on her own requests.

WHERE YOU'D SEE IT
A web screen you open from a shared link and click through. Walk through what Gina sees:
1. Header: "Backlog Status", a "Viewing as: Gina" switcher (Gina, Marco, Priya, Tom, so the PM can demo it), and "Updated by Juno · 2 hours ago" so everyone knows how fresh it is.
2. A summary strip for Gina: requests she's raised, how many are acknowledged, in development, and released.
3. The main table, showing every backlog request, with Gina's own rows highlighted (soft background tint plus a "Mine" marker) so she spots them instantly. Columns:
   - Project name
   - ID (e.g. REQ-1042)
   - Type: "Improvement" or "Fix" (coloured badge)
   - Priority: 0 to 4, 0 highest and 4 lowest (P0 most prominent, P4 most muted)
   - Raised by
   - Acknowledged: the date the PM's team acknowledged the request, or "Awaiting review"
   - Status: Submitted, Acknowledged, Planned, In development, In QA, Released, Won't do
   - Development timeline: target start and release (e.g. "Jan 2027 – Feb 2027"), or "Not scheduled yet"
4. Clicking a row opens a side panel with a short, plain-language note written by Juno explaining why the request has its priority and what the timeline depends on (e.g. "P2 because it affects 3 accounts; scheduled after the billing fix ships in January").
5. Controls: a "Show only my requests" toggle, filters for type, priority and status, search by project name or ID, and sorting by priority by default (P0 first).

WHAT IT TAKES OFF YOUR PLATE
Before Juno, the PM did all of this by hand, several times a week:
- Replying one by one to sales people asking "did you see my request?" to confirm it was acknowledged.
- Explaining why a request is P3 and not P0, over and over, in DMs and threads.
- Rewriting timeline updates for each rep after every grooming or sprint planning session.
- Hunting through the backlog tool to find a rep's tickets before answering them.
Juno replaces that with one always-current dashboard: acknowledgement, priority reasoning and timeline are visible to sales without the PM writing anything.

PROTOTYPE SCOPE
- Use realistic mock data: 20 to 25 requests across several projects, a mix of improvements and fixes, all five priority levels and all statuses, at least 5 raised by Gina, and a few still "Awaiting review".
- Each row should have a short Juno-written priority explanation.
- No login or backend; the "Updated by Juno" time and the explanations can be mocked.
- Look: clean, professional, easy to scan, like an internal tool, with a subtle Juno touch in the header.

## What it demonstrates
This prototype shows how Juno takes the job of keeping sales updated on their backlog requests off the PM's plate. Today the PM does this by hand: confirming each request was seen, explaining why it got its priority, and rewriting timeline updates after every grooming session, usually in response to a spiraling Slack thread mid-sprint. In the prototype, Juno builds and maintains a shared dashboard that shows every request's type, priority, acknowledgement date, status and development timeline, along with a short, plain-language note on why each item is prioritised the way it is. The idea is mainly Automation: status updates that used to take the PM time now happen on their own, and the PM just shares one link instead of answering each rep one by one. It's backed up by Personalization: the same screen changes depending on who's looking, so when Gina opens it she sees the full backlog with her own requests highlighted, and can find her answer without asking anyone.

## Debrief

- **What worked:** Starting from a simple prompt and build up on the initial prototype rather than being super detailed in the first prompt.
- **What broke / felt like a toy:** I had still a confusion about the scope when I started the prototype, but due to timing I started anyway, and that led to a confusing prototype I needed to adjust multiple times.
- **What I'd change next pass:** Definitely think more about defining the user and the goal ahead of starting the prototype.

