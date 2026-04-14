# busines-proposal-eval

A [Claude Code](https://claude.ai/code) skill that conducts structured due diligence on any business proposal, investment opportunity, partnership, or initiative — producing a formal evaluation memo written from the perspective of a defined stakeholder persona.

---

## What it does

Drop in a proposal (URL, PDF, pasted text) and a description of who's evaluating it. The skill produces a formal written memo in that evaluator's voice, covering:

- **What makes the proposal attractive** — genuine strengths from the evaluator's perspective
- **Blockers and disqualifiers** — issues that would cause this evaluator to walk away
- **Major outstanding issues** — open questions that must be resolved before advancing

The memo reads as if the evaluator wrote it themselves, capturing their professional register, institutional constraints, and decision framework.

---

## Works across domains

- Private equity and venture screening
- Regulatory review (banking, securities, energy, telecom)
- Real estate and site selection
- Partnership and vendor assessment
- Government and tribal council approvals
- Any structured investment or approval process

---

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/busines-proposal-eval.git \
  ~/.claude/skills/busines-proposal-eval
```

Claude Code auto-discovers the skill from `SKILL.md`. It becomes available in all sessions immediately.

---

## How to trigger it

The skill activates on natural language — no slash command required. Phrases like:

- *"Evaluate this proposal from the perspective of an OSFI regulator"*
- *"Screen this pitch deck as a PE investment committee associate"*
- *"Review this partnership agreement as our site selection director"*
- *"Analyze this deal — here's the deck and here's our mandate"*

If source materials or evaluator context are missing, the skill will ask for them before proceeding.

---

## Inputs

Two things are required:

**1. The proposal** — any of:
- A URL (fetched automatically)
- An uploaded file (PDF, markdown, text)
- Content pasted directly in the conversation

**2. The evaluator persona** — specify:
- Role and organization type (e.g., "Investment Committee associate at a top-tier PE firm")
- Their priorities, constraints, and the specific decision they're making

The more specific the persona, the sharper the memo. Generic personas produce generic output.

---

## Output

A formal evaluation memo in markdown, saved as:

```
[proposal-name]-evaluation-[evaluator-shortname].md
```

Example outputs:
- `petrozamora-evaluation-ic-memo.md`
- `ndt-evaluation-osfi.md`
- `fort-nelson-evaluation-coreweave.md`

### Memo structure

```
# [Proposal Name] - Evaluation Memo
Evaluator: [Role / Organization]
Date: [Date]
Status: [Decline / Conditional Advance / Advance to Diligence]

## Executive Summary
## Proposal Overview
## What Makes This Attractive
## Blockers and Disqualifiers
## Major Outstanding Issues
## Recommendation
```

---

## Multi-persona evaluation

Run the same proposal through multiple stakeholder perspectives in one session. The skill generates a separate memo for each persona and presents them together — useful for understanding how a proposal lands across different decision-makers simultaneously.

---

## Iterative evaluation

If new information arrives after a first-round memo, re-run the skill. It reads the prior memo, notes what has changed, and updates the recommendation — tracking which issues have been resolved, which remain open, and whether new ones have emerged.

---

## Repository structure

```
busines-proposal-eval/
├── SKILL.md     ← Claude Code skill definition (auto-discovered)
└── README.md
```

---

## License

MIT
