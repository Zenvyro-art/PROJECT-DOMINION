# PROJECT DOMINION — Prototype 0.1

## Run it
1. Extract the ZIP.
2. Open `index.html` in a modern browser with an internet connection.
3. The Three.js engine loads from jsDelivr CDN.
4. Press START MATCH.

If direct file opening is blocked by your browser, run a local static server:
- On a computer with Python: `python -m http.server 8000`
- Open `http://localhost:8000`

## Controls
- WASD / arrow keys: move
- Mouse: aim
- Hold left mouse button: fire
- Shift: sprint
- Space: jump visual test
- On touch devices: left stick moves, right stick aims, FIRE button shoots

## What's in this prototype
- 3D arena, player avatar and 39 local AI opponents
- Basic movement, shooting, health, eliminations
- Shrinking safe zone
- Local match result and demo cosmetic points

## Important limitations
This is a local playable prototype, not a production game:
- Bots run locally; there are no real online players or authoritative multiplayer server.
- Points are demo-only, not redeemable and not saved to an account.
- No payments, cash rewards, wallet, marketplace or cloud leaderboard.
- No persistent accounts, anti-cheat, matchmaking or production analytics.
- The prototype uses Three.js from a CDN and needs internet access.

## Suggested next production milestones
1. Extract game logic into modules and add automated tests.
2. Build authoritative Node.js multiplayer server and WebSocket matchmaking.
3. Add account system, persistent cosmetic inventory and server-side points.
4. Add moderation, anti-cheat, privacy/security controls and telemetry.
5. Add cosmetic store, season pass and tournament tools with clear terms.
6. Load test 40-player matches, mobile performance and reconnect flows.

Do not advertise financial earnings or promise cash value for points. Make cosmetic reward rules, odds (if any), prices and eligibility transparent.
