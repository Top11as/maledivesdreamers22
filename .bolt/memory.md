# Project memory

## Product intent & audience

- Diving-related web app (dive shop/school): courses listing headed “Available dive courses”, plus a trip/cruise booking section with date selection and trip details.
- Primary conversion path appears to be DM-based booking (Instagram-style “send a DM to reserve”), not a checkout flow.

## Brand personality & voice

- Promotional copy uses emoji-rich, energetic marketing tone (🌊🔥 etc.), which the user supplies; keep provided copy verbatim where slotted.
- Liveaboard adventure positioning: “MALDIVE DREAMERS – JUST DIVE WITH US”.

## Visual design & UX direction

- Vite + React (JSX), Tailwind CSS, lucide-react icons; no extra UI/icon packages (per `.bolt/prompt`).
- Sections use a gray background; planned video area should match: horizontally scrolling row of 3 rounded-corner video preview cards, smooth scrolling, click-to-activate playback. Not yet built — user will supply YouTube links later.
- Enlarged header text in video section should visually match the “Book your adventure” heading style (floating).
- Keep existing cruise-details styling when updating trip info; special offers (price, dates) belong in the date-selection area, highlighted as limited-time; informational highlights/inclusions belong in trip details.

## Decisions, constraints & rationale

- Trip details replaced with Moonima liveaboard offer: March 10–17, 2027, boat Moonima, 7 nights/8 days, ~15–17 dives, $1,550 USD/person; includes manta night dive, whale shark day, beach BBQ, meals, guides, airport transfer; excludes Green Tax ($12/day), gear rental ($210), flights, insurance, alcohol, tips.
- New promotional image added to the database and replaces the Maldives map image in booking step 1; the old map image file is retained (not deleted) for future reuse.
- Previous cruise info text is preserved but hidden, not deleted.
- December 3–13 date option removed (past date).
- Video scroll/cards are deferred until user provides YouTube links — do not build placeholders ahead of that.
- Follow `.bolt/prompt` for global design/build instructions (not restated here).
- Heading/text edits should be surgical; verify build passes after content edits.

## Open questions & assumptions

- Database connection was unavailable when saving the offer image/metadata; confirm reconnect succeeded and data persisted.
- Exact YouTube video links for the preview scroll pending from user.
- Whether other trips/dates will coexist with the March offer or it is the sole option.
- Wider product scope (courses booking, contact/pricing flows) still not fully known.