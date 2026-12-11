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
- Section headings float above their gray background cards (video section heading now floats separately, matching the “Book your adventure” floating heading style), not inside the gray block.
- Yellow offer highlight styling is liked and retained on the March date option.
- Full promotional offer copy lives inside the Cruise Details window (highlights, included/excluded lists, DM CTA). The date dropdown stays minimal: date + yellow limited-time offer price only. No “trip at a glance” block or offer badges.

## Decisions, constraints & rationale

- Active offer: Moonima liveaboard, March 10–17, 2027, 7 nights/8 days, ~15–17 dives, $1,550 USD/person; includes manta night dive, whale shark day, beach BBQ, meals, guides, airport transfer; excludes Green Tax ($12/day, $84 total), gear rental ($210), flights, insurance, alcohol, crew tips, personal expenses.
- User explicitly reverted the earlier simplification: the supplied long offer text was removed from the date dropdown and restored into Cruise Details; date area reduced to date + price only.
- March offer placed at the bottom of the date list (date order); past date options (e.g. December 3–13) removed.
- Old Maldives map image fully removed; promotional image used in booking step 1.
- Previous cruise info text preserved but hidden, not deleted.
- Video scroll/cards deferred until user supplies YouTube links — no placeholders.
- Surgical heading/text edits; verify build passes after content edits. Global instructions live in `.bolt/prompt` (not restated here).

## Open questions & assumptions

- Confirm database writes persisted (connection was unavailable during an earlier save of the offer image/metadata).
- Exact YouTube video links pending from user.
- Whether other trips/dates will coexist with the March offer or it remains the sole option.
- Wider product scope (courses booking, contact/pricing flows) still not fully known.