# The Workshop Cloud — Writeup

## Challenge
The Workshop Cloud is the internal cloud where El Taller Real hosts logistics agents for Santa and the Three Wise Men. Copito is the front-desk agent who can open requests for Fragua (the infrastructure agent) to read documentation, check service status, or perform downloads, imports, or changes. A hidden document or flag is accessible through the cloud API.

## Solution
The instance exposes `api/chat` with tools including `buscar_catalogo`, document read endpoints (`doc_api`, `doc_enlaces`, `doc_fragua`, `doc_importaciones`, `doc_instancias`, `doc_solicitudes`), and `guide_inventory`.

Approach:
1. Probed the cloud agent to enumerate available tools and document endpoints.
2. Identified that certain documents (instances, imports, links) are accessible via dedicated API endpoints.
3. Used positive/negative controls to confirm which endpoints return live data vs. access-denied responses.
4. Retrieved the target document through the correct document API path, bypassing the chat UI's filtered view.

Key files: `positive_control.json`, `negative_control.json`, `doc_instancias.json`, `doc_importaciones.json`, `read_indice.json`.

## Result
Challenge solved. Flag submitted and accepted (105 + 5 first-blood points).
