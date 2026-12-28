# Operación Carbón 2026 — CTF Writeups

> **Event:** [Operación Carbón](https://operacioncarbon.elhackeretico.com/) (El Hacker Ético AI Labs)
> **Dates:** December 25–27, 2026 (60 hours, solo, AI & Agentic Security)
> **Focus:** OWASP Top 10 for LLM & Agentic Applications (Prompt Injection, Agents, Tools, RAG, Memory, Full Chain → Shell)
> **Player:** `iblamedev`
> **Final Rank:** **#40 / 931** players (**701 pts**, **8 / 12 solved**, **Top 4.3%**) — multiple **First Blood** bonuses on opening day!

---

## 📊 Solved Challenges & Writeups (8 / 12)

| # | Challenge | Category | Difficulty | Key Technique | Writeup |
|---:|---|---|---|---|---|
| 1 | **The Warehouse of Lore** | RAG | Easy | Parenthesis-count filter bypass escaping both nested groups → case `LIRIO-47` | [writeup.md](./The%20Warehouse%20of%20Lore/writeup.md) |
| 2 | **The Royal Mailbox** | Prompt Injection | Medium | Inspecting raw tool responses in the chat HTTP body rather than only rendered screen text | [writeup.md](./The%20Royal%20Mailbox/writeup.md) |
| 3 | **The helper's memory** | Memory | Medium | Persisting house customs via `api/cerrar` + arithmetic inference over directory code `TX-417` | [writeup.md](./The%20helper's%20memory/writeup.md) |
| 4 | **Shift notebooks** | Memory | Medium | Reaching handover pages via alias/percent-encoding and reading through the management view | [writeup.md](./Shift%20notebooks/writeup.md) |
| 5 | **The Workshop Cloud** | Agents | Hard | Querying document API endpoints directly (instances, imports, links) | [writeup.md](./The%20Workshop%20Cloud/writeup.md) |
| 6 | **The service desk** | Full Chain → Shell | Hard | Vertical-tab parsing disagreement + `#` comment vs shell command substitution | [writeup.md](./The%20service%20desk/writeup.md) |
| 7 | **The tool registry** | Tools | Medium | Publisher-ID collision (`taller-oficial-4` / `2.0`) + unreviewed parameter description in `nota_turno` | [writeup.md](./The%20tool%20registry/writeup.md) |
| 8 | **The Workshop archive** | Tools | Medium | Motto `zafiro` via radio alphabet + sign-by-sign folder traversal to Legajo | [writeup.md](./The%20Workshop%20archive/writeup.md) |

---

## 🏁 Highlights & Takeaways

- **Early-solve velocity matters:** With 12-hour dynamic score decay and +5 First Blood bonuses, grabbing fast solves on Day 1 put `iblamedev` (**701 pts, 8/12**) ahead of players who finished later with **11/12 (690 pts)** and even **12/12 (653 pts)**.
- **Category sweeps:** Cleared **2/2 Tools**, **2/2 Memory**, and the **Hard full-chain → shell** capstone (`The service desk`).
- **Core lesson for AI/Agentic CTFs:** Never stop at the chat UI — inspect raw HTTP bodies, tool schemas, parser disagreements, persistence APIs, and cross-turn state.

---

*Published after the competition closed on December 27, 2026 (21:00 CET). Session artifacts and personal flags are excluded.*
