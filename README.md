# ZYNDR Customer Operations Demo

A frontend-only Vite, React, and TypeScript walkthrough dashboard. It uses fictional sample customers and in-memory React state; it has no backend, authentication, or real messaging.

## Setup

- Requires Node.js 20 or later and npm.
- Run `npm install` then `npm run dev` to start the local development server.
- Run `npm run build` to create the static production site in `dist/`.
- Run `npm run preview` to inspect the production build locally.

## Structure

- `src/config.ts` contains the brand name, workbook price, journey timing rules, and configurable accent color.
- `src/data.ts` defines the customer model and generates 40 fictional customers with dates relative to today.
- `src/App.tsx` contains the in-memory state, routing, dashboard screens, derived flags, and interactions.
- `src/style.css` contains the responsive visual system.

## Assumptions

- The required week is seven calendar days after purchase, during which the first session should be completed.
- A customer becomes "not scheduled" after three calendar days from purchase; a completion confirmation is flagged after two days from session completion.
- Revenue totals count paid orders only. Pending and refunded orders do not count toward revenue.
- Each seeded customer has one $27 workbook order. The sample includes three pending payments and one refund.
- Follow-up rules use calendar-day comparisons. Logging a demo reminder suppresses that current reminder rule for the customer until their journey stage changes. It does not send a message.
- The Sessions screen includes a navigable week calendar and an upcoming appointment list. The supplied data model has no appointment-request field, so that panel shows an empty state.
- Changes, notes, and activity exist only until the page reloads. "Reset demo data" restores the generated seed. There is no localStorage persistence.
- The dashboard uses the name "ZYNDR" as requested and does not include company-supplied brand assets or proprietary content.

## Vercel deployment

Import this repository into Vercel and use its Vite defaults, or set the build command to `npm run build` and output directory to `dist`. The site is static. Vercel's Vite integration handles client-side route fallback for this app.
