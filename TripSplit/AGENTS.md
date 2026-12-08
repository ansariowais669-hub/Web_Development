# AGENTS.md — TripSplit

## Product
TripSplit is a collaborative, multi-stop Indian trip planner with integrated expense tracking, live balances, debt simplification and final trip analytics.

## Fixed technology stack
- Next.js App Router
- React
- TypeScript (strict mode)
- Tailwind CSS
- shadcn/ui
- Lucide React
- MongoDB Atlas
- Mongoose
- Clerk authentication
- TanStack Query
- Zustand
- React Hook Form
- Zod
- Recharts
- dnd-kit
- date-fns
- Vitest
- Playwright
- Vercel deployment

## Product scope — do not change
The existing landing page must be preserved, including its content, layout and navigation links.

The six main application sections are:
1. Itinerary
2. Members
3. Expenses
4. Balances
5. Settlement
6. Analytics

There is NO:
- Dashboard section
- Explore section
- Map functionality
- Invitation link system
- AI travel suggestion system
- External route planning system

## India-only itinerary
- Source, destination and intermediate stops must be selected from a curated Indian city directory.
- Support searchable city selection.
- Do not permit arbitrary free-text city entries.
- Support unlimited intermediate stops.
- Support add, edit, remove and reorder.
- Support inserting stops between existing stops.
- Every consecutive pair of stops has an independent travel leg.
- Each stop supports planned arrival, departure, duration and notes.
- Each stop supports a persistent visited checkbox.
- Support contextual expense creation from stops and travel legs.
- No map libraries or map APIs.

## Design system
Primary midnight: #17183F
Secondary midnight: #242653
Warm light background: #F7F5F0
Accent orange: #F28C45
Muted border: #E8E7F0
Positive: #27836A
Dark background: #111225
Dark surface: #20213E

Use a clean, minimal, premium-looking interface.
No generic AI-generated gradients.
No excessive shadows.
Use consistent typography, spacing, borders and component styles.
Support light and dark themes.
Mobile-first responsive design.
Use Lucide icons.

## Members
- Admin and member roles.
- Manually add members; no invitation system.
- Record join timestamp.
- Record leave timestamp.
- Maintain membership history.
- Support existing authenticated users for real collaboration.
- Clearly distinguish demo-only participant records from authenticated users.

## Expense engine
- Expenses stored as integer paise.
- Equal and exact splits.
- Deterministic remainder allocation.
- Every participant allocation must sum exactly to the expense total.
- Fixed expenses with manually selected participants.
- Late joiners excluded from earlier expenses by default.
- Early leavers excluded from later expenses by default.
- Admin can explicitly override eligibility.
- Support multi-day expense coverage periods.
- Save immutable historical participant allocation snapshots.
- Support payer different from split participants.
- Support editing and deleting expenses with proper balance recalculation.

## Balances
Calculate:
- Total paid.
- Total consumed.
- Net balance.
- Outstanding debt and credit.

Net balance = paid - consumed.

## Settlement
- Implement deterministic greedy debt simplification.
- Minimize the number of transactions produced by the greedy algorithm.
- Record payment status.
- Recalculate remaining outstanding balances.
- Never count settlement transfers as expenses.

## Analytics
- Total trip expenditure.
- Per-person consumption.
- Category-wise pie chart.
- Day-wise spending trend.
- Paid versus consumed chart.
- Settlement summary.
- Analytics must use actual database data.

## Backend architecture
- Use Next.js Route Handlers.
- Use Mongoose.
- Use Zod validation.
- Keep business logic in separate service and calculation modules.
- Enforce authorization on every protected endpoint.
- Never expose MongoDB credentials or Clerk secret keys.
- Use cached MongoDB connections.
- Use optimistic concurrency for itinerary updates.
- Use TanStack Query polling for collaborative synchronization.

## Code quality
- No unnecessary dependencies.
- No hardcoded production data.
- No fake analytics.
- No TypeScript any to hide errors.
- No duplicate business logic.
- Write unit tests for financial calculations.
- Keep UI components separate from server-side business logic.
- Do not delete existing working features without permission.