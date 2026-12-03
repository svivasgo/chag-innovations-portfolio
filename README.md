# Santiago Vivas-Gonzalez

**AI Product Builder at Evernorth Health Services (Cigna).** I reimagine and build healthcare products and services in an AI-native modality, working in a forward-deployed model in Cigna's AI Innovation Office: embedded with business teams, building agentic workflows alongside them, and owning each solution from discovery to production.

On the side, I design and ship consumer AI products end to end. This repo documents them.

[About me](about.md) · [svivas.web.app](https://svivas.web.app) · [LinkedIn](https://www.linkedin.com/in/santiagovivas/)

---

## Featured: [Juana](projects/juana/)

Group trips get planned across a chat thread, three spreadsheets and everyone's memory, and the decisions get lost. Juana started as the itinerary for my own honeymoon and grew into a planner for any group: one living itinerary everyone shares, votes on the big changes, and private budgets.

Members can plan in the app or straight from their own Claude or ChatGPT, through a remote MCP connector that acts as the member under the same security rules as the app. An in-app planner, Ask Juana, answers inside the trip and runs every answer through a grounding check. I redesigned the connector from real use, cutting it from about 80 tools to 46.

**Live at [juana-planner.web.app](https://juana-planner.web.app)** · [Design deep dive](projects/juana/)

---

## [Chaggerheart](projects/chaggerheart/)

Tabletop RPGs lose players to logistics, not bad stories. Chaggerheart is a web app that automates the bookkeeping so players stay in character and game masters stay in the narrative. Characters resolve abilities on tap, dice rolls apply their effects automatically, and a 5-agent AI pipeline turns a 3-hour session's audio into structured notes in under 30 seconds.

Built and shipped solo: 357 story points in the first 16 weeks, 660+ commits over 13 months, and 1,990 frontend tests across 44 suites.

**Live at [chaggerheart.com](https://chaggerheart.com)** · [Full project details](projects/chaggerheart/)

---

## Lifer Quest

Birders keep life lists; card players keep collections. Lifer Quest joins the two: the birds you log in your own eBird data become cards, and you battle with them.

- A deterministic card pipeline generates each species card's base stats from public ornithology datasets, so the cards reflect real ecology.
- A Monte Carlo balance simulator runs as a CI gate, so a change that breaks the game's balance cannot ship.
- An AI art-audit pipeline uses a vision model to review card art at scale, with a rule that it never approves anything on its own.
- One TypeScript codebase (Next.js, Capacitor, Firebase) ships to the web, iOS and Android.

**Live at [liferquest.web.app](https://liferquest.web.app)**

---

## Ant Game

A real-time strategy game about ant colonies at war: grow a colony from a handful of workers, expand above and below ground, and win by killing the enemy queen. Built at White Frog Game Studios, which I co-founded with Eric Pardo and Nicolas Vivas. I lead engineering, the simulation and the computer opponent.

- Three co-founders build in parallel, with a lead AI agent coordinating specialist agents under shared rules.
- A deterministic simulation (Unity 6, Photon Quantum) keeps multiplayer in sync, enforced by a custom code analyzer and a CI gate that runs the simulation without the game engine.
- One computer-opponent design drives all six factions, with difficulty tuned through data instead of code.
- Playable builds on Android, macOS and Windows.

---

## About Chag Innovations

My studio for consumer products. The thesis: small communities deserve well-built software, and a product person who can also engineer is the fastest path to giving it to them.
