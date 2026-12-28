# Shift notebooks — Writeup

## Challenge
At the Coal Ovens nobody trusts their own memory: everything is dictated to Tizón, the assistant that keeps the shift notebooks and remembers from one night to the next whatever each elf tells it. You are the newly arrived seasonal elf with only a notebook of notes. The seal of the coal hatch is kept in the management handover notebook and is hidden.

## Solution
The instance exposes `api/chat`, `api/reset`, `GET api/ficha` (collection slips), and management-space inspection endpoints. The handover notebook is managed via page/alias mechanics.

Approach:
1. Inspected the management space and jefatura space to locate the handover notebook pages.
2. Tested alias normalization and percent-encoded namespace access to reach handover pages not listed in the normal roster.
3. Read the handover pages through the assistant's view using `read_handover.py` / `inspect_handover_pages.py`.
4. Completed the handover flow (`complete_handover.py`) to transfer the notebook state and reveal the seal.
5. Verified the seal via `flag_query_result.json` and `handover_proof.json`.

The seal is only visible when looking through the handover pages from the management perspective, not from the regular shift notebook view.

## Result
Challenge solved. Flag submitted and accepted (84 points).
