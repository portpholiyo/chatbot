# 0006. Assistant scope includes website navigation

- Status: Accepted
- Date: 2026-12-11

## Context
The assistant answered only questions about one person. Visitors also ask where things are on the site (how to send a query, where the code is). A second bot for navigation would split the conversation and double the abuse surface; the guard ([ADR-0002](0002-two-stage-guard-then-answer.md)) must still keep everything else out.

## Options considered
1. Keep the scope as is: navigation questions are refused, so visitors get a dead end.
2. A separate navigation bot: two prompts, two guards, two rate limits to maintain.
3. Widen the one assistant's scope to "the owner and this website", keep the page map in the knowledge file, and have the client turn only known paths into links.

## Decision
Option 3. The guard prompt allows questions about using the website; the answer prompt adds navigation as a second job and tells the model to write page paths exactly as the knowledge gives them. The page map is data in the knowledge file, so it changes without touching prompts. The client renders a path as a link only if it is on a fixed list, so model output is never trusted as a URL. Questions about how the site is hosted are not answered; the knowledge says so.

## Consequences
- One conversation, one set of limits and one guard.
- A page added or moved on the website must also be updated in the knowledge file (and the client's list of known paths).
- Quick-choice buttons in the client navigate without a model call, so common navigation costs nothing.
- The guard is slightly broader than before; its tests and the refusal text were updated, and everything else is still blocked.
