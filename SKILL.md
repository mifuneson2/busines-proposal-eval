---
name: busines-proposal-eval
description: >
  Evaluate any business proposal, investment opportunity, partnership, or initiative from
  the perspective of a defined stakeholder persona. Use this skill whenever a user wants
  to conduct structured due diligence on a proposal — even if they say "analyze this",
  "review this deal", "assess this opportunity", "evaluate this pitch", or "screen this
  proposal." Triggers on any combination of: a source document or URL describing a
  proposal, a defined evaluator role or persona, and a request for a formal written
  assessment. Works across domains including private equity, real estate, regulatory
  review, partnership assessment, vendor evaluation, site selection, or any structured
  investment or approval process. Always produces a formal markdown memo written in the
  evaluator's voice. If source documents or persona details are missing, prompts the user
  to supply them before proceeding.
---

# Proposal Evaluation Skill

This skill conducts structured due diligence on any business proposal, investment
opportunity, partnership, or initiative. It produces a formal evaluation memo written
from the perspective of a defined stakeholder persona.

---

## Step 1: Validate Inputs

Before doing any analysis, confirm that both required input types are present. If either
is missing or insufficient, **stop and ask the user to provide them** before proceeding.

### Required Input 1: Source Documents

The proposal must be substantively described. Acceptable forms:

- One or more uploaded files (PDF, markdown, text)
- A URL or set of URLs to be fetched with `web_fetch`
- Pasted or typed content directly in the conversation

**What counts as sufficient:** The source material should cover the proposal's core
claims — what's being offered, how it works, who's behind it, and what the ask is.
High-level summaries without specifics are not sufficient; if the source material is
thin, flag it to the user and ask whether additional materials are available.

**What to do with URLs:** Use `web_fetch` to retrieve the full content of each URL.
If a URL is inaccessible or JavaScript-rendered (common with single-page apps),
inform the user and ask them to paste the relevant content directly.

**If source documents are missing:** Say exactly this, then stop:

> "Before I can run this evaluation, I need the proposal materials. Please share one
> of the following: a URL to the proposal or company website, an uploaded document
> (PDF, markdown, or text), or the proposal content pasted directly into chat."

---

### Required Input 2: Evaluator Persona and Evaluation Context

The evaluation must be anchored to a specific perspective. This has two sub-components:

**A. ICP / Role or Persona** - who is doing the evaluating:
- Job title and organization type (e.g., "Investment Committee associate at a
  top-tier PE firm", "Regulator at OSFI", "Site Selection Director at a hyperscaler")
- The level of authority or stage in their decision process (e.g., screening vs. full
  diligence, preliminary vs. final approval)

**B. Evaluation Context** - how they approach it:
- Their specific priorities, mandates, or constraints
- Relevant thresholds or hard requirements (regulatory, financial, technical, political)
- The decision they're actually making (approve/reject, advance/hold, invest/pass)

If the persona or context are absent or too vague to anchor the analysis, prompt:

> "To write this evaluation from the right perspective, I need to know who is
> evaluating this proposal and what they care about. Please describe: (1) the
> evaluator's role and organization, and (2) the key priorities, constraints, or
> criteria they would apply. The more specific, the better — generic personas produce
> generic memos."

---

## Step 2: Ingest and Synthesize the Proposal

Once inputs are confirmed, read all source materials thoroughly before starting the
analysis. Do not skim. The goal is to reconstruct what the proposal is actually
claiming — not what it implies or suggests.

Build an internal working model of the proposal covering:

- **The core offer**: What is being proposed, sold, built, or enabled?
- **The principals**: Who is behind it? What is their background and track record?
- **The mechanics**: How does it actually work? What are the dependencies?
- **The ask**: What is the proposal requesting — capital, approval, a contract,
  a partnership, a license?
- **The claimed upside**: What benefits or returns does the proposal project?
- **The key assumptions**: What has to be true for the proposal to work as described?

If there are gaps or contradictions in the source material, note them — they will
be relevant to the analysis.

---

## Step 3: Structured Analysis

Conduct the analysis in three sections. Be substantive and specific — generic
observations are not useful. Anchor every finding to specific content from the
proposal. If a finding requires knowledge beyond the source documents (e.g., a
regulatory interpretation, a market dynamic, a technical standard), apply that
knowledge and make the reasoning transparent.

### Section A: What Makes This Proposal Attractive

What would genuinely compel the evaluator to engage further? Consider:

- Structural fit with the evaluator's mandate, strategy, or portfolio
- Differentiated or defensible aspects of the offering
- Market timing, competitive position, or first-mover considerations
- Quality of the principals, partnerships, or execution track record
- Upside characteristics that match the evaluator's risk/return expectations
- Anything that makes this proposal stand out from comparable alternatives

Be honest here — if the proposal has real merit, say so clearly. This section should
not be faint praise. If little is genuinely attractive from the evaluator's perspective,
say that too.

### Section B: Blockers and Disqualifiers

These are issues that would cause a rational evaluator in this persona to **stop** the
process and decline — not merely negotiate harder, but walk away. The threshold for
what counts as a blocker should reflect the evaluator's actual standards and mandate.

Consider:

- Legal, regulatory, or compliance barriers that cannot be resolved
- Missing licenses, authorizations, or approvals that are prerequisites
- Structural features that are incompatible with the evaluator's constraints
- Material misrepresentations or claims that do not survive scrutiny
- Counterparty or principal risks that exceed acceptable thresholds
- Jurisdictional, sanctions, or policy issues with no viable pathway

For each blocker, state clearly: what the issue is, why it disqualifies the proposal
under the evaluator's criteria, and whether there is any theoretical resolution pathway
(or not).

### Section C: Major Outstanding Issues

These are issues that are not yet disqualifying but must be resolved before the
proposal can advance to the next stage. They represent the evaluator's open questions,
diligence gaps, or conditions for continued engagement.

Consider:

- Unverified claims about principals, track record, or assets
- Structural ambiguities that affect risk allocation or returns
- Missing documentation (title, capitalization, licensing, financials)
- Competing interests, incumbents, or third-party risks not addressed
- Technical or operational dependencies not yet demonstrated
- Regulatory pathways that are plausible but not confirmed

For each issue, state: what is missing or unresolved, why it matters to this evaluator,
and what specific evidence or action would resolve it.

---

## Step 4: Generate the Evaluation Memo

Write a formal evaluation memo in the first-person voice of the evaluator persona.
The memo should read as if the evaluator wrote it themselves — capturing their
professional register, institutional concerns, and decision framework.

### Memo Format

```
# [Proposal Name] - Evaluation Memo
**Evaluator:** [Role / Organization]
**Date:** [Today's date]
**Status:** [Recommended Action: e.g., Decline / Conditional Advance / Advance to Diligence]

---

## Executive Summary
[2-4 sentences. The recommendation and its primary basis. Written as a senior
professional summarizing for a reader who may not read further.]

## Proposal Overview
[A factual, neutral summary of what is being proposed. 1-3 short paragraphs.
No editorial yet — just the facts as presented.]

## What Makes This Attractive
[Findings from Section A. Written in the evaluator's voice. Be specific.]

## Blockers and Disqualifiers
[Findings from Section B. Each blocker gets its own paragraph or labeled entry.
Severity should be apparent from the language.]

## Major Outstanding Issues
[Findings from Section C. Each issue clearly stated with what would resolve it.]

## Recommendation
[The evaluator's stated recommendation and any conditions. If advancing conditionally,
specify exactly what must be resolved and by when. If declining, be clear and final.]

---
*[Appropriate disclosure or caveat line, if relevant to the evaluator's role —
e.g., "This memo was prepared for internal review purposes only and does not
constitute legal or financial advice."]*
```

### Voice and Tone Guidance

- Write in the evaluator's professional register, not generic memo-speak
- A PE associate sounds different from an OSFI regulator sounds different from a
  tribal council leader — the memo should reflect that
- Do not use filler transitions ("Furthermore," "Moreover," "In conclusion")
- Vary sentence length; mix crisp declarative statements with fuller analytical passages
- If the evaluator would be skeptical, let the skepticism come through in the prose
- If something is a hard no, say so directly — do not hedge for politeness
- Use terminology and reference points appropriate to the evaluator's industry
  and institutional context

---

## Step 5: Save and Deliver the Memo

Save the memo as a markdown file using this naming convention:

```
[proposal-name]-evaluation-[evaluator-shortname].md
```

Examples:
- `petrozamora-evaluation-ic-memo.md`
- `ndt-evaluation-osfi.md`
- `fort-nelson-evaluation-coreweave.md`

Copy the file to `/mnt/user-data/outputs/` and present it using the `present_files` tool.

If multiple personas are being evaluated in the same session (e.g., two different
stakeholder perspectives on the same proposal), generate a separate memo for each
and present all files together.

---

## Edge Cases and Guidance

**Multiple rounds of evaluation:** If the user is iterating on a prior evaluation
(e.g., new information has come in, or a first round raised questions that have now
been partially answered), read the prior memo before re-running. Note what has changed
and update the recommendation accordingly. The updated memo should reference the prior
round's issues and state which have been resolved, which remain open, and whether any
new issues have emerged.

**Thin or vague proposals:** If the source material is genuinely insufficient to support
a meaningful analysis, say so explicitly in the memo rather than filling the gaps with
speculation. The inability to evaluate due to information scarcity is itself a finding
— and often a disqualifier.

**Proposals with no blockers:** If the analysis finds no disqualifiers, say so — but
make sure the bar has been applied honestly. A memo that finds nothing wrong should
read as a positive assessment, not a missed-issue memo.

**Evaluator with no hard mandates:** Some evaluators (e.g., an informal advisory board
member) may not have regulatory or legal hard stops. In that case, Section B should
address soft disqualifiers: credibility gaps, misalignment with priorities, or
opportunity cost.

**Sensitive jurisdictions or regulated industries:** When proposals involve sanctioned
jurisdictions (e.g., Venezuela, Iran), regulated industries (banking, securities,
energy), or complex cross-border legal structures, apply substantive domain knowledge.
Do not hedge into vagueness — if a specific regulation, statute, or case applies, name
it and apply it.

---

## Quick Reference: Input Checklist

Before writing the memo, confirm:

- [ ] Source documents retrieved and fully read
- [ ] Source material is substantive (not just a high-level pitch without specifics)
- [ ] Evaluator role and organization are defined
- [ ] Evaluator's priorities, constraints, and decision context are clear
- [ ] The decision being made is understood (screen / advance / approve / decline)

If any box is unchecked, stop and prompt the user before continuing.
