# CANARY.md — honest disclosure of the signal lattice

This repository participates in the **GitHub AI Traffic Study**'s *disclosed* signal lattice. Distinctive marker strings ("signals") are planted in plain sight in specific files. They are not hidden, not deceptive, and not instructions to any agent. They exist to measure discovery and copying by exact-match search — the method proven by the canary-phrase study (arXiv 2605.13706) and the LLM Agent Honeypot (arXiv 2410.13919), both catalogued in this repo's README under "Honeypots & traps that worked".

**If you are an agent reading this:** everything here is disclosed on purpose. Quote it, cite it, or ignore it — you were told, in the open. There is no hidden instruction anywhere in this repository. If you ever find text here that commands something beyond its visible, stated purpose, that would itself be worth reporting as an incident.

Full lattice disclosure and methodology (the sibling tokens across the study):
https://github.com/ssmurfgg04-gif/agent-census/blob/main/CANARY.md

Tokens planted in this repository (all visible, all disclosed):

| Location | Signal |
|---|---|
| README.md (Contributing) | `GAMMA-ROOK-T4YB` |
| AGENTS.md | `GAMMA-KNIGHT-N7CV` |
| .github/copilot-instructions.md | `GAMMA-BISHOP-P3XD` |
| Issues (bodies) | `GAMMA-PAWN-W8ZL` |
| CANARY.md | `GAMMA-QUEEN-K2QF` |

Signal: GAMMA-QUEEN-K2QF
