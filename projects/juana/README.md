# Juana

**A group trip planner your own AI can operate.** Live at [juana-planner.web.app](https://juana-planner.web.app).

## The problem

Group trips get planned across a chat thread, a few spreadsheets and everyone's memory. Ideas get lost, nobody knows which dates were agreed, and one person ends up doing the admin for everyone. Budgets make it worse: people won't say what they can spend in a group chat, so plans drift past what some of the group can afford.

Juana started as the itinerary app for my own honeymoon. Once it was in use, the harder and more common problem was obvious: planning with a group. So I rebuilt it as a planner for any group and any number of trips.

## The product

- **One living itinerary per trip.** Stops, nights, dates, stays and day-by-day items, shared by everyone on the trip.
- **Small changes save, big changes get a vote.** Adding a restaurant saves at once. Changing the dates, dropping a stop or replacing a stay becomes a proposal the group votes on. A trip of one skips the vote. Nobody waits on an admin to keep planning.
- **Private budgets.** Each person's budget is visible only to them. Juana tells you "within your budget" or "about $180 over" on your own screen and never shows it to anyone else, including the AI.
- **Three ways in, one data layer:** the app (web, iOS and Android from one Expo codebase), an in-trip chat planner called Ask Juana, and a remote MCP connector for the member's own Claude or ChatGPT.

## The connector: your AI acts as you

```mermaid
flowchart LR
    M[Member] --> H[Claude or ChatGPT]
    H -- "MCP over Streamable HTTP" --> S[Juana MCP server]
    S -- "OAuth sign-in" --> A[Juana auth]
    S -- "member's own token" --> D[(Firestore)]
    D -. "same security rules as the app" .- R[Rules]
    APP[Juana app] --> D
```

**Design decision: the server holds no special access.** The MCP server reads and writes as the signed-in member, using that member's own token. The same security rules that protect the app decide every connector request. A member's AI can do what that member can do in the app, nothing more, and private budgets reach only their owner.

Details:
- Members connect through standard OAuth sign-in tied to their existing Juana account.
- Writes follow the app's rules: small changes apply directly; big changes become proposals the group votes on.
- In-chat views (MCP Apps) show itinerary cards and vote buttons inside the conversation.

## Redesigning the connector from real use

The first version worked in tests and frustrated in practice. I planned real trips through it and logged every point where the assistant got stuck. Four problems came up repeatedly, and each led to a change.

| What went wrong | Change |
|---|---|
| About 80 small tools. The model often picked the wrong one or chained several calls for a simple request. | Consolidated to **46 tools** that take what a person would say, so a whole route can go in one call. |
| A refusal ended the conversation. A guessed ID was rejected, and the assistant told the member to go fix it in the app. | Tools take place names, not IDs. Every refusal names the field, what it received, the valid options, and the exact next call, so the assistant corrects itself. |
| Every write ended with a confirm link, and stale links piled up in the chat. | Confirmation moved to in-chat cards and buttons; low-impact writes apply directly with undo. |
| No visibility into how assistants actually used the tools. | Added per-tool telemetry and a usage report to see which calls fail and why. |

The lesson I took from it: for an AI-facing API, the error message is the interface. A tool that refuses well is worth more than a tool that accepts everything.

## Ask Juana: a planner that stays grounded

Not everyone has a paid AI assistant, so the app has its own chat planner inside each trip.

- **Model:** Claude Haiku on the Claude API.
- **Grounding check in code.** Every number, date, time or price in an answer must appear in the trip's data or a cited source. An answer that fails the check is replaced with a hand-off reply, never a guess.
- **Budgets never reach the model.**
- **Changes arrive as drafts.** Ask Juana proposes; the member applies. Writes are checked against the member's own permissions.
- **It knows when not to answer.** Questions that need web research are handed off with a research brief the member can take to their own assistant.

## Stack

Expo (React Native and web), TypeScript, Firebase (Firestore, Auth, Cloud Functions, Hosting), Claude API, Model Context Protocol.

## How it was built

Solo, with AI coding agents doing much of the implementation under my direction: product decisions recorded as architecture decision records, design reviews on screenshots at phone width in light and dark mode, and automated evaluation gates for the scorer, the grounding check and the connector.
