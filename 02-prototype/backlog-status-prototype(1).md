# Backlog Status — Read-Only Sales Backlog Prototype

A single-page, read-only dashboard that shows where product requests stand: priority, owner, status, and development timeline. Salespeople see the whole shared backlog, plus a personal view of the requests they raised.

> **Tip for GitHub:** rename this file to `README.md` when you add it to your repo so GitHub renders it on the repo home page.

---

## Contents

- [Why this prototype exists](#why-this-prototype-exists)
- [What it does](#what-it-does)
- [Business rules](#business-rules)
- [Demo data](#demo-data)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Running it locally](#running-it-locally)
- [Testing](#testing)
- [Design system](#design-system)
- [Accessibility](#accessibility)
- [Known limitations](#known-limitations)
- [Next steps](#next-steps)

---

## Why this prototype exists

Sales teams ask "what happened to the thing I requested?" and get answers from Slack threads and memory. This prototype tests the simplest possible answer: one shared page, no editing, no login, no backend — just a clear status board that anyone can open.

It is deliberately a **prototype**, not a product:

- All data is mock data held in a browser-safe module.
- There is no database, no authentication, and no write path.
- "Viewing as" is a demo control that stands in for a real signed-in user.

## What it does

| Area | Behaviour |
| --- | --- |
| Header | Brand mark, workspace label, and a **Viewing as** picker with four demo people (Gina, Marco, Priya, Tom). |
| Page heading | Title, a `Read only` badge, a short description, and a "Last updated" timestamp. |
| Personal summary | Three stats for the selected person: **Requests raised**, **In development**, **Released**. |
| Request table | All 24 requests in seven columns: project name, request ID, type, priority, raised by, status, development timeline. |
| Personal highlighting | Rows the selected person raised get a tinted background, a `Mine` marker next to the project name, and a matching legend swatch in the table footer. |
| Search | Matches project name or request ID, case-insensitive, with surrounding spaces ignored. Clear button appears while text is present. |
| Filters | Type (Improvement / Fix), priority (P0–P4), status (seven values). A clear-all button appears when any filter is active. |
| "Show only my requests" | Toggle that narrows the table to the selected person's rows. |
| Sorting | Every column header sorts; clicking the same header again flips the direction. The active column shows an up/down arrow and an `aria-sort` value. |
| Empty state | When no request matches, the table is replaced by a message and a **Clear filters** button. |
| Result counts | A live region above the table ("N requests") and a footer line ("Showing X of 24 requests"). |

## Business rules

These are the rules the prototype asserts, each covered by a test in `src/lib/backlog.test.ts`:

1. **The backlog holds 24 requests**, covering every priority level (P0–P4) and every status value.
2. **Everyone's requests are visible by default**, sorted with P0 first and P4 last.
3. **Priority is numeric and ascending**: P0 is highest, P4 is lowest.
4. **Personal filtering follows the selected viewer**: Gina has 7 requests (2 in development, 2 released); switching to Marco gives 6.
5. **Filters combine** — type, priority and status narrow the list together (Fix + P0 + In QA leaves exactly `REQ-1048`).
6. **Search is case-insensitive and trims whitespace**, matching project names and request IDs.
7. **Descending sort reverses the order** (P4 first).
8. **Ties fall back to request ID** so the order is always stable.
9. **A request with no start or release date shows "Not scheduled yet"**; otherwise the timeline shows target months, e.g. `Jan 2027 – Feb 2027`, or a single month when start and release match.
10. **The screen is read-only** — there is no create, edit, or delete path anywhere in the UI.

## Demo data

**People:** Gina, Marco, Priya, Tom
**Types:** Improvement, Fix
**Priorities:** P0 (highest) → P4 (lowest)
**Statuses:** Submitted, Under review, Planned, In development, In QA, Released, Won't do
**Projects:** Customer Portal (7), Analytics (5), Billing & Payments (4), CRM Integrations (4), Mobile App (4)

| ID | Project | Title | Type | Priority | Raised by | Status | Start | Release |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-1042 | Customer Portal | Resolve login timeout for enterprise accounts | Fix | P0 | Gina | In development | 2026-12 | 2026-12 |
| REQ-1048 | Billing & Payments | Fix duplicate charges on subscription renewal | Fix | P0 | Marco | In QA | 2026-11 | 2026-12 |
| REQ-1051 | Analytics | Correct revenue totals in exported reports | Fix | P0 | Priya | Released | 2026-11 | 2026-11 |
| REQ-1037 | Customer Portal | Add single sign-on with Microsoft Entra | Improvement | P1 | Gina | Planned | 2027-01 | 2027-02 |
| REQ-1040 | CRM Integrations | Two-way contact sync with Salesforce | Improvement | P1 | Tom | In development | 2026-12 | 2027-01 |
| REQ-1045 | Billing & Payments | Support annual invoicing for enterprise plans | Improvement | P1 | Priya | Under review | — | — |
| REQ-1053 | Customer Portal | Fix password reset links expiring early | Fix | P1 | Marco | Released | 2026-11 | 2026-12 |
| REQ-1056 | Mobile App | Stop app crashes when uploading attachments | Fix | P1 | Gina | In development | 2026-12 | 2027-01 |
| REQ-1029 | Analytics | Add custom date ranges to sales dashboards | Improvement | P2 | Gina | Released | 2026-10 | 2026-11 |
| REQ-1034 | CRM Integrations | Connect HubSpot deal stages | Improvement | P2 | Marco | Planned | 2027-01 | 2027-02 |
| REQ-1039 | Mobile App | Add push notifications for account activity | Improvement | P2 | Priya | In QA | 2026-11 | 2026-12 |
| REQ-1044 | Customer Portal | Fix missing results in account search | Fix | P2 | Tom | Under review | — | — |
| REQ-1049 | Analytics | Schedule weekly reports by email | Improvement | P2 | Gina | Planned | 2027-02 | 2027-03 |
| REQ-1054 | Billing & Payments | Show payment history on account pages | Improvement | P2 | Tom | Submitted | — | — |
| REQ-1059 | CRM Integrations | Fix timezone mismatch in activity sync | Fix | P2 | Priya | In development | 2026-12 | 2027-01 |
| REQ-1026 | Customer Portal | Allow custom branding on account pages | Improvement | P3 | Marco | Under review | — | — |
| REQ-1031 | Analytics | Add a comparison view for sales regions | Improvement | P3 | Tom | Planned | 2027-03 | 2027-04 |
| REQ-1046 | Mobile App | Fix overlapping labels on smaller screens | Fix | P3 | Gina | Released | 2026-11 | 2026-11 |
| REQ-1050 | Billing & Payments | Download invoices in bulk | Improvement | P3 | Priya | Submitted | — | — |
| REQ-1057 | CRM Integrations | Support legacy CRM import format | Improvement | P3 | Marco | Won't do | — | — |
| REQ-1024 | Customer Portal | Add more profile avatar options | Improvement | P4 | Tom | Won't do | — | — |
| REQ-1036 | Analytics | Remember the last selected report tab | Improvement | P4 | Gina | Submitted | — | — |
| REQ-1052 | Mobile App | Fix inconsistent spacing in settings | Fix | P4 | Priya | Under review | — | — |
| REQ-1060 | Customer Portal | Add keyboard navigation to account lists | Improvement | P4 | Marco | Submitted | — | — |

## Tech stack

- **Framework:** TanStack Start v1 (React 19, Vite 7, file-based routing in `src/routes`)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4 via `src/styles.css`, with semantic design tokens defined in `@theme` and `:root`
- **Components:** shadcn/ui primitives on Radix UI (`Select`, `Switch`, `Button`, `Input`)
- **Icons:** lucide-react
- **Testing:** Vitest + Testing Library, jsdom environment
- **Fonts:** DM Sans (UI), IBM Plex Mono (IDs and numbers), loaded from Google Fonts in `src/routes/__root.tsx`
- **Backend:** none — the prototype has no database or auth

## Project structure

```text
src/
  lib/
    backlog.ts          # Request records + filtering, sorting, summary, timeline rules
    backlog.test.ts     # Tests for every business rule above
  routes/
    __root.tsx          # HTML shell, head metadata, fonts, 404 and error screens
    index.tsx           # The backlog dashboard screen
  styles.css            # Design tokens + dashboard layout and component styles
  components/ui/        # shadcn/ui primitives
  test/                 # Vitest setup and a routing smoke test
```

The split is intentional: `backlog.ts` holds data and rules with no UI or backend dependency, so the logic stays testable and the screen stays a thin render layer.

## Running it locally

Requires Node.js 20+ and npm (or bun).

```bash
npm install      # or: bun install
npm run dev      # start the dev server (http://localhost:8080)
npm run build    # production build
npm run preview  # serve the built app
npm run test     # run the rule tests
npm run lint     # ESLint
```

## Testing

`src/lib/backlog.test.ts` covers the business rules directly against `backlog.ts`: record counts and coverage of priorities/statuses, default ordering, per-person summary numbers, viewer switching, combined filters, search behaviour, descending sort, and timeline formatting.

```bash
npm run test
```

The tests assert concrete values (e.g. Gina's summary is `{ total: 7, development: 2, released: 2 }`), so a change to the data or the rules fails loudly.

## Design system

Colours and reusable treatments live in `src/styles.css` rather than in components, so table states and controls stay consistent:

- **Palette:** a muted green-teal primary (`oklch(0.46 0.095 166)`) on a near-white background, with semantic `--danger`, `--warning`, `--info`, and `--violet` tokens for status and type accents.
- **Status colours:** each status maps to a token pair (strong colour + soft background) so Submitted, Planned, In development, In QA, Released and Won't do read differently at a glance.
- **Priority colours:** P0 reads as urgent, P4 as quiet, through the same token system.
- **Personal highlight:** a `--mine` tint used by the row background, the `Mine` marker, and the footer legend swatch.
- **Avatars:** per-person tints (Marco, Priya, Tom) with Gina on the default accent.
- **Radii:** 4 / 6 / 8 px, defined as `--radius-sm|md|lg`.

## Accessibility

- Every table column header is a real button with an `aria-label` ("Sort by …"), `aria-pressed` for the active column, and `aria-sort` on the `<th>`.
- Search, filter dropdowns, and the viewer picker each carry an accessible name.
- Request counts are announced through `aria-live="polite"` regions.
- The summary and the request table are labelled landmark sections.
- Decorative icons and avatar initials are hidden from screen readers.
- The layout was checked at desktop and mobile widths; the table scrolls horizontally inside its frame on narrow screens.

## Known limitations

- **Mock data only.** Adding or changing a request means editing `src/lib/backlog.ts`.
- **"Viewing as" is a demo control**, not authentication — anyone can switch to another person.
- **No detail view.** A request cannot be clicked open; there is no comment history, attachments, or audit trail.
- **Fixed "Last updated" timestamp** — it does not reflect real data changes.
- **No persistence of filters or sort order** across reloads.
- **Won't do items stay in the list** rather than being archived.

## Next steps

1. Replace the viewer picker with real sign-in and tie "mine" to the signed-in account.
2. Move the backlog into a database table and add a write path for product managers (status changes, priority changes, scheduling).
3. Add a request detail view with history and the original ask.
4. Add saved views or per-person subscriptions ("tell me when one of mine ships").
5. Add a product-area rollup so managers can see load per team, not just per person.

---

*Prototype built as a read-only dashboard for a sales workspace. All names, projects, and requests are fictional.*
