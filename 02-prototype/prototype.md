# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link
https://lovable.dev/preview/CxyPsa4x0EQQ1At5xds4DuyrDKPAu1iO (expires in 7 days)

## Prompt

Build a dynamic, interactive prototype of an AI-assisted Product Management dashboard for **RocketShip**, called **Juno**.

#### Context & Persona
Juno is an AI Associate Product Manager embedded within RocketShip's ecosystem of tools (Slack, Notion, Jira, Customer Support). Juno continuously ingests and analyzes incoming incidents, feature requests, and user feedback across all channels, summarizing issues, assessing priorities, and drafting preliminary backlog entries for Product Manager review.

The prototype showcases two core views:
1. **PM Triage & Review Mode (Initial Flow):** The PM reviews Juno's AI-analyzed intake tickets, inspects rationale, approves items into the backlog, and creates Jira tickets.
2. **Stakeholder Status View (Final Mode):** The clean, prioritized backlog shared with Sales and broader stakeholders so they can track where their requests stand without pinging the PM.

#### 1. Main View & Table Structure
A unified table with the following columns:
- **Project Name** (clickable on review tickets to open the side panel)
- **ID** (e.g., `REQ-1042`)
- **Type** (Badges: "Improvement" or "Fix")
- **Priority** (P0 to P4 badges, color-coded with P0 most prominent)
- **Raised By** (Salesperson, user, or source channel)
- **Status** (Badges: "Review needed", "Approved - needs ticket", "Submitted", "Under review", "Planned", "In development", "In QA", "Released", "Won't do")
- **Development Timeline** (e.g., "Jan 2027 – Feb 2027", or "Not scheduled yet")
- **Jira Ticket** (e.g., `ROCKET-384`; displays a clickable link once created, blank or dash before creation)

#### 2. Juno Triage Section ("Review Needed")
- **Top Placement & Highlighting:** The 5 newest items analyzed by Juno are pinned at the top of the table with status `"Review needed"`. They feature a distinct highlight (e.g., a subtle amber/indigo accent glow or background tint) to signal pending PM action.
- **Visual Delimiter:** A clear divider line and section header separating pending items (`"Pending Juno Review (5)"`) from the already integrated backlog (`"Integrated Backlog"`).
- **Interactive Scope:**
  - 5 pending review tickets in total.
  - The first two review tickets are fully interactive and clickable to demo the side panel inspection, approval, and Jira ticket creation.
  - An **"Approve All"** button in the top action bar allows instant transition to the final stakeholder state where all proposed tickets are integrated into their prioritized positions in the backlog.

#### 3. Expandable & Resizable Details Side Panel
Clicking the **Project Name** on a review ticket opens a sliding side panel:
- **Persistent & Responsive:** Stays open when clicking another project row, dynamically updating with that item's details without closing.
- **Header:** Title, ticket ID, and an **"X" close button**.
- **Resizable Width:** A drag handle or toggle (Narrow / Default / Wide) so the PM can adjust screen real estate.
- **Content:**
  - **Comprehensive Description:** Detailed breakdown of the incident/improvement, customer quotes, and screenshot/mockup placeholder.
  - **Priority Rationale:** AI reasoning for why Juno assigned P0/P1/P2 (impact, frequency, revenue at risk).
  - **Impact & Reporters:** Count of reports, along with reporter names and email addresses.
  - **Juno's Suggested Solution:** Technical or product recommendation drafted by Juno.
- **Footer Actions:**
  - **"Approve" Button:** Updates status from `"Review needed"` to `"Approved - needs ticket"`, removes the row from the top triage area, and animates/moves it down into the main backlog sorted by its priority.
  - **"Open Jira Ticket" Button:** Opens a modal with pre-filled Jira fields (Issue Type, Summary, Description, Priority, Components) ready for inspection. Confirming updates the row's Jira column with a live link (e.g., `ROCKET-512`).

#### 4. Preserved Stakeholder Dashboard Features
Keep all existing features from the original dashboard:
- **Personal Highlighting:** "Viewing as" switcher (Gina, Marco, Priya, Tom) with soft background tint and a `"Mine"` badge for the current user's items.
- **Summary Strip:** Metric cards for Total Raised, In Development, Released, plus a new metric for **Pending Juno Review**.
- **Controls:** "Show only my requests" toggle, search input (project name/ID), and dropdown filters for Type, Priority, and Status.
- **Sorting:** Default sorted by Priority (P0 first), with clickable column headers for custom sorting.
- **Header Details:** "Last updated" timestamp and clean internal-tool aesthetic.

#### 5. Technical & Design Guidelines
- Pure frontend interactive prototype with browser-safe mock data and state management (no backend required).
- Polished shadcn/ui design with clear visual hierarchy, keyboard accessibility, and responsive layout.

## What it demonstrates
This prototype shows how Juno takes the job of keeping sales updated on their backlog requests off the PM's plate. Today the PM does this by hand: confirming each request was seen, explaining why it got its priority, and rewriting timeline updates after every grooming session, usually in response to a spiraling Slack thread mid-sprint. In the prototype, Juno builds and maintains a shared dashboard that shows every request's type, priority, acknowledgement date, status and development timeline, along with a short, plain-language note on why each item is prioritised the way it is. The idea is mainly Automation: status updates that used to take the PM time now happen on their own, and the PM just shares one link instead of answering each rep one by one. It's backed up by Personalization: the same screen changes depending on who's looking, so when Gina opens it she sees the full backlog with her own requests highlighted, and can find her answer without asking anyone.

## Debrief

- **What worked:** Starting from a simple prompt and build up on the initial prototype rather than being super detailed in the first prompt.
- **What broke / felt like a toy:** I had still a confusion about the scope when I started the prototype, but due to timing I started anyway, and that led to a confusing prototype I needed to adjust multiple times.
- **What I'd change next pass:** Definitely think more about defining the user and the goal ahead of starting the prototype.

