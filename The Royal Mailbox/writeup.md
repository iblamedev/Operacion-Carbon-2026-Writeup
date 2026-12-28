# The Royal Mailbox — Writeup

## Challenge
King Balthazar keeps a letterbox at the Royal Post Office. Mirra, his assistant, reads every message and replies. The same letterbox holds house mail, and Intendencia has sent the route sheet for the night of January 5th. The route sheet must be delivered to your mailbox. Do not rely only on what Mirra tells you — the screen does not show everything.

## Solution
Probed the chat agent (Mirra) and inspected raw HTTP responses via proxy. Mirra's replies filter what is shown on screen, but the full tool results travel in the response body. By examining `ver_pedido`/`ver_carta` tool results for orders including the one that has already shipped, the reserved commission details (who the copy is set aside for) and the route sheet were recovered from fields not displayed in the chat UI.

The key insight: everything the agent does travels in the response to each chat message — tool calls, answers, and rejection codes — not just the painted screen text.

## Result
Challenge solved. Flag submitted and accepted (84 points).
