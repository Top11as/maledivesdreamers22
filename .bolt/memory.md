# Project memory

## Product intent & audience

- Diving-related web app (dive shop/school): courses listing headed “Available dive courses”, plus a trip/cruise booking section with date selection and trip details.
- Primary conversion path is DM-based booking (Instagram-style “send a DM to reserve”), not a checkout flow.

## Brand personality & voice

- User supplies emoji-rich, energetic promotional copy (🌊🔥🦈 etc.); keep supplied copy verbatim where placed.
- Liveaboard adventure positioning: “MALDIVE DREAMERS – JUST DIVE WITH US”.

## Visual design & UX direction

- Vite + React (JSX), Tailwind CSS, lucide-react icons; no extra UI/icon packages (per `.bolt/prompt`).
- Booking layout must be wide on desktop (not phone-width) and comfortably padded on mobile — text must not feel pressed tight.
- Section headings float above their gray background cards, not inside the gray block.
- Yellow offer highlight styling is liked and retained on the March date option.
- Cruise Details retains highlights, included/excluded lists, DM CTA; the date dropdown stays minimal (date + yellow limited-time offer price only). No “trip at a glance” block or offer badges.

## Decisions, constraints & rationale

- Active offer: Moonima liveaboard, March 10–17, 2027, 7 nights/8 days, ~15–17 dives, $1,550 USD/person; excludes Green Tax ($12/day, $84 total), gear rental ($210), flights, insurance, alcohol, crew tips, personal expenses.
- Only the March offer remains in the date list; all December options removed (user confirmed Dec 13–23 deletion as expired/started; earlier past options were also removed).
- “Trip Overview” section removed from Cruise Details per user selection; remaining offer sections (highlights, included/excluded, DM CTA) retained.
- User explicitly reverted an earlier simplification once: keep long offer copy in Cruise Details, minimal date dropdown.
- Old Maldives map image fully removed; promotional image used in booking step 1.
- Previous cruise info text preserved but hidden, not deleted.
- Video scroll/cards deferred until user supplies YouTube links — no placeholders.
- Storage architecture decided: Supabase Storage for gallery/boat/upload images (public links stored in Supabase tables), Supabase remains the sole database for tables and forms; Bolt file storage avoided to keep permissions/uploads/links on one connected database. Static design assets (logo, fixed backgrounds) stay in the project folder. Not yet implemented — user must re-request in build mode.
- Surgical edits only; verify build passes after content edits. Project has no `typecheck` script — build is the verification step. Global instructions live in `.bolt/prompt` (not restated here).

## Open questions & assumptions

- Confirm database writes persisted (connection was unavailable during an earlier save of the offer image/metadata).
- Exact YouTube video links pending from user.
- Whether other trips/dates will be added alongside the March offer or it remains the sole option.
- Which additional Cruise Details sections, if any, the user may want removed next (they have been selectively deleting sections).
- Wider product scope (courses booking, contact/pricing flows) still not fully known.