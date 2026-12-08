# Preserved RoadTrip visual system

This is an extension of an established visual identity, not a replacement brand. Evidence: original passenger `App.jsx` mint/teal gradient, translucent white panels, rounded inputs/status pills and amber focus; native driver styles retain #121212 and #00E676. The adaptation keeps those attributes while adding denser task-oriented screens.

- Ground: the original emerald #ecfdf5 → teal #f0fdfa → cyan #cffafe gradient, with mint/teal surface fields.
- Text: deep teal #134e4a; secondary #426e67.
- Primary action: teal #0f766e; hover #115e59.
- Panels: translucent white; line #c6e9e2; radii 14–20px.
- Typography: locally bundled Syne Variable for wordmark and authored headings; DM Sans Variable for body, controls, navigation, operational stop names and all money. System fallbacks retain non-Latin name coverage. Headings 25–33px in the app, panel headings 16–17px; body/controls 13–16px; secondary text at least 11px. Tabular lining figures for money. Variable fonts use font-display: swap; no font-service request is required. The two-line hero uses container-relative sizing to accommodate Syne’s wide letterforms.
- Driver companion: near-black surfaces, white text, neon-green primary and red reject controls, oversized PIN/approval targets.
- The itinerary is the product's signature object. The route illustration is labeled schematic; the editable ordered itinerary carries real names, times, notes and travel modes.
- Desktop: quiet left navigation and two-column task panels. Below 850px: five labeled bottom destinations, header invitation/profile/settings controls. Mobile margins 18px; forms use native date/time/select inputs.
- Financial data: one teal/green chart language, signed meaning expressed in words, currency on values; no invented performance statistics. Reports derive from saved ledger data.
- Feedback: save spinners, restrained notifications, visible focus, native centered dialogs with accessible names, reduced-motion fallback.

Browser captures in docs/screenshots document the local database-backed UI. Provider deployment and physical-device navigation remain separate acceptance gates.
