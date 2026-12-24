# Hotel autopilot
Node.js program that runs a small hotel through its API: room assignment, cleaning, repairs, guest messages.

Run: copy `.env.example` to `.env`, fill it in, then `node hotel.js` (Node 18+).

- Rules in code decide rooms, cleaning, escalation. AI only reads comments and messages, with keyword fallback.
- `overrides.json` is re-read while running, to react to notices.
