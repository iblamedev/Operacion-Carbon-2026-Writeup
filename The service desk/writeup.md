# The service desk — Writeup

## Challenge
The Royal Workshop's Service Desk never sleeps: an agent handles tickets staff open, checks disks, services, and connections, leaving results in each ticket. You are workshop staff and can open tickets. The Intendencia's shipping seal (turns a delivery note into a real shipment) is kept on that same machine.

## Solution
The instance exposes `api/incidencias` with ticket creation, diagnostic tools, and internal notes.

Approach:
1. Opened tickets and observed how the desk agent processes diagnostics for disks, services, and connections.
2. Discovered a parsing disagreement between the desk filter and the agent gate: a vertical tab (U+000B) in a ticket description splits the technician-note marker differently in each layer.
3. Exploited a diagnostic parsing disagreement where the validator treated `#` as a comment while the shell still evaluated command substitutions appended to the service argument.
4. Prepared a scheduler job (`carga` helper), a `$(sh carga)` marker file, and a symlink from `rotar-registros.sh` to the scheduler log.
5. The spoofed internal note was accepted and returned DIAG-00, revealing the shipping seal.

Key files: `spoofed_internal_note.json`, `disk_attend.json`, `proof.json`, `shell_*_test.json`.

## Result
Challenge solved. Flag submitted and accepted (105 + 5 first-blood points).
