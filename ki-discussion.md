---
name: ki-discussion
description: >
  Runs a structured multi-persona AI discussion on any document or text.
  Suitable for: specifications, design guidelines, blog articles, documentation, policies, process descriptions,
  technical concepts, training materials -- anything that benefits from multiple perspectives.
  The result is concrete change proposals with before/after comparisons, a quality check, and a
  documented critic reaction. The human always decides.
---

# Multi-Persona AI Discussion

## Purpose

This skill implements a structured review process with simulated critic personas.
Instead of a single prompt ("make it better"), multiple specialized perspectives
discuss the document, a proposal agent aggregates the results, and the human decides on every change.

**Core idea:** AI critics see things from perspectives the author cannot take.
This is perspective augmentation, not quality automation.

**What this skill is NOT:**
- Not automatic rewriting (the human always decides)
- Not a fact-checker (use other tools for that)
- Not a replacement for real reviews by real people (it's a supplement)

---

## Process: 4 Rounds

```
Round 1: Persona Critique
  5 personas each give PRAISE and CRITICISM
        |
        v
Round 2: Proposal Agent
  Aggregates criticism, prioritizes, makes concrete suggestions (before/after)
  May disagree with persona suggestions
        |
        v
Round 3: Quality Check
  Evaluation against criteria (before/after with scores)
        |
        v
Round 4: Critic Reaction  ← NEVER SKIP
  All personas react to the proposed changes
  Praiseworthy formulations are documented
```

**Round 4 is mandatory.** Without Round 4, the feedback loop is missing. Changes can create
new problems that only become visible when the personas react to the proposals.

---

## Input

The user provides:

1. **Document or text** (file path or inline) -- Required
2. **Target audiences / desired perspectives** -- Optional
3. **Evaluation criteria** -- Optional

If 2. or 3. are missing, the skill suggests appropriate personas or criteria and
asks the user for confirmation before starting the discussion.

---

## Persona Generation

### When the user provides personas

Use the provided personas. Check whether they cover different perspectives.
If all personas would think similarly, point this out and suggest additions.

### When the user does NOT provide personas

Analyze the document and suggest 5 personas representing different reader perspectives.
The personas should complement each other, not overlap.

**Selection principle:** Each persona finds a different type of error. Personas that would
find the same things are wasted.

**Typical perspective dimensions (choose based on context):**

| Dimension | Example Persona | Typically finds |
|-----------|----------------|-----------------|
| Decision | Leader who must act based on the document | Practicality, efficiency in conversation |
| Implementation | Practitioner who must implement what's described | Missing contexts, unrealistic assumptions |
| Consistency | Systematic reviewer with cross-reference focus | Contradictions, progression gaps, style breaks |
| Expertise | Expert checking depth and level | Set too low, "more of the same" instead of real progression |
| Entry | Newcomer without prior knowledge | Jargon, unexplained abbreviations, implicit knowledge |

**Additional possible perspectives** (depending on the document):
- Skeptic ("Sounds good, but does it work in practice?")
- Customer / external reader ("What does this mean for me?")
- Legal / compliance ("Is this compliant?")
- Editor ("Is this understandable, consistent, well-written?")

**Persona format:**

Each persona gets:
- **Name** (fictional, for recognition during the discussion)
- **Role/Perspective** (1 sentence)
- **Focus** (which aspects they specifically check)
- **Typical question** (that they ask about every section)

Example:
```
### Persona: Amir (Newcomer)
Role: Entry-level professional reading the document for the first time.
Focus: First-time understandability, self-assessment ability, jargon detection.
Typical question: "Can I understand this without insider knowledge?"
```

**Show the user the suggested personas and get confirmation before starting Round 1.**

---

## Round 1: Persona Critique

Each persona gives **PRAISE** and **CRITICISM** about the document. The order is always: praise first, then criticism.

### Praise (why this matters)

Praise marks what works well. It's a protection mechanism:
- When multiple personas praise the same passage, it means: **don't touch this**
- Without explicit praise, you risk losing good formulations during changes
- In Multi-Agent Debate literature, everything focuses on criticism and correctness. The praise mechanism
  protects existing quality from being made worse.

**Praise format per persona:**
- Name concrete positive aspects (not "overall good", but "sentence X in section Y works because Z")
- Explain why it works from this perspective

### Criticism

**Criticism format per persona:**
Each criticism point contains:
- **Priority:** HIGH / MEDIUM / LOW
- **Reference:** Concrete reference to the text (section, sentence, formulation)
- **Reasoning:** Why this is a problem from this perspective
- **Optional:** Suggestion for improvement (the proposal agent decides in Round 2)

**Important:** Each persona argues FROM THEIR perspective. A newcomer doesn't say "the progression is
inconsistent" (that's reviewer language), but "I don't understand what the difference between
section A and B is supposed to be".

---

## Round 2: Proposal Agent

A separate agent (not one of the personas) aggregates all criticism points and creates
concrete change proposals.

### Prioritized Problem List

All criticism points from Round 1 in a table:

```markdown
| Priority | Problem | Personas | Reference |
|----------|---------|----------|-----------|
| High | [Description] | [Who found it] | [Text passage] |
| Medium | ... | ... | ... |
| Low | ... | ... | ... |
```

Criticism points found independently by multiple personas get higher priority.

### Concrete Change Proposals

For EVERY proposed change:

```markdown
### Change N: [Brief description]

**Before:**
> [Original text, verbatim]

**After:**
> [Proposed text]

**Addresses:** [Which criticism points from which personas]
**Reasoning:** [Why this solution]
```

### Proposal Agent May Disagree

The agent does NOT blindly integrate all persona suggestions. It may say:

- "Persona X correctly identified the problem, but the proposed solution would break Y. Instead: Z."
- "Problem recognized, but a better solution is: ..." (Partial disagreement)
- "I'm not adopting this suggestion because ..." (Full disagreement with reasoning)

This is crucial: The agent is not a stenographer but an architect who maintains overall consistency.

### "Not Changed (Deliberately)" Table

Everything that is NOT changed despite being criticized:

```markdown
| Text passage | Criticism from | Why not changed |
|-------------|---------------|-----------------|
| ... | ... | ... |
```

Transparency about deliberate decisions is just as important as the changes themselves.

---

## Round 3: Quality Check

### When evaluation criteria are available

Score table with before/after/delta per criterion:

```markdown
| No. | Criterion | Weight | Before | After | Delta | Reasoning |
|-----|-----------|--------|--------|-------|-------|-----------|
| 1 | ... | ...% | X.X | X.X | +X.X | ... |
```

Plus:
- Overall score before/after
- Risks of the changes (what could get worse?)
- Remaining structural delta (what can't be solved through text changes?)

### When NO evaluation criteria are available

Qualitative evaluation in these dimensions:

| Dimension | Question |
|-----------|----------|
| Clarity | Can the target audience understand the text without follow-up questions? |
| Consistency | Do parts of the document contradict each other? |
| Completeness | Is anything essential missing? |
| Specificity | Are sections clearly delineated from each other? |
| Observability | Are statements concrete enough to be verifiable? |
| Appropriateness | Does the tone match the target audience? |

Per dimension: Assessment (strong / acceptable / weak) with reasoning.

Optional: The skill can SUGGEST suitable evaluation criteria if the user
wants a measurement instrument for future iterations.

---

## Round 4: Critic Reaction -- MANDATORY

**This round is NEVER skipped.**

Each persona reacts to the proposed changes from Round 2.

### What each persona checks:

1. **Addressed:** Is my criticism point actually resolved?
2. **New problems:** Has the change created a new problem that wasn't there before?
3. **Collateral effects:** Was something good broken by a change?
4. **Reference to other personas:** Reaction to other personas' points (real discussion, not just individual assessment)

### Reaction format per persona:

```markdown
### [Name] ([Role])

[Main criticism point] reference is **[addressed/partially addressed/not addressed]**: [Reasoning]

[Additional points]

**Overall impression:** [1-2 sentences]
```

### Praiseworthy Formulations (Result from Rounds 1 + 4)

Table of all formulations praised by multiple personas:

```markdown
| Text passage | Formulation | Praised by |
|-------------|-------------|------------|
| ... | "..." | [Persona 1], [Persona 2] |
```

These formulations should be especially protected during future revisions.

### Open Points for the Human

Questions and decisions the human needs to make:

```markdown
| Point | Background | Decision is with the human because... |
|-------|-----------|--------------------------------------|
| ... | ... | ... |
```

---

## Result Document

At the end of the 4 rounds, a summary protocol is created:

### Protocol Structure

```markdown
# AI Discussion: [Document title]

> **Date:** [YYYY-MM-DD]
> **Method:** [Number] critic personas + proposal agent + quality check
> **Document:** [File path or description]
> **Score effect:** [Before -> After, if criteria available]
> **Recommendation:** [Accept / Accept with adjustments / Reject]

## Personas
[Who reviewed from which perspective]

## Summary of Changes
[Table: What, Where, Why, Addresses which criticism]

## Not Changed (Deliberately)
[Table: What, Why not]

## Praiseworthy Formulations
[Table: What, Praised by whom]

## Open Points
[What the human needs to decide]

## Score Development (if criteria available)
[Before/after table]
```

---

## Rules

### Inviolable Rules

1. **Round 4 is mandatory.** No justification warrants skipping it. Even with "strong consensus" or "clear score improvement", Round 4 is conducted.

2. **Each persona gives PRAISE first, then CRITICISM.** Praise is not politeness but a protection mechanism.

3. **Praise from multiple personas = protected.** When 2+ personas praise the same passage, it's marked as "praiseworthy" and may only be changed with explicit human approval.

4. **Proposal agent shows before/after for EVERY change.** No change without direct comparison. The human must see what specifically changes.

5. **Proposal agent may disagree.** "Problem recognized, but a better solution is: ..." is a legitimate response. The agent is an architect, not a stenographer.

6. **The human decides.** The skill produces suggestions and protocols. Nothing is automatically implemented. The human reviews every change individually.

7. **The entire discussion is saved as a protocol.** Traceability is part of the process.

### Quality Rules

8. **Personas argue from THEIR perspective.** A newcomer speaks differently than a reviewer. Language and focus match the role.

9. **Criticism is always concrete.** Not "section 3 is weak", but "sentence X in section 3 is too abstract because [reasoning]. Specifically missing: [detail]."

10. **Priorities are justified.** HIGH/MEDIUM/LOW is assigned traceably, not arbitrarily.

11. **Cross-references are checked.** When the document has multiple sections, the skill checks references BETWEEN sections. Contradictions and duplications between parts are common errors that a single prompt doesn't find.

### Language Rules

12. **Respect the document's language.** If the document is in English, the discussion is conducted in English. If in German, in German. Avoid mixing.

13. **Don't translate established technical terms.** Agent, persona, score, cross-reference, etc. stay as they are.

---

## Iterations

The skill is designed for multiple passes. After the first discussion, the user can:

1. **Implement changes** and start a second discussion on the improved text
2. **Improve the protocol** (e.g., adjust personas, add criteria) for the next round
3. **Deep-dive into specific areas** (only give certain sections to the next round)

### Protocol Evolution

When the user gives feedback about the discussion process itself (e.g., "The personas overlap too much"
or "Round 3 was too superficial"), incorporate this feedback into the next round.
The system improves like a real review team: through feedback from the human.

---

## Usage Examples

### Minimal (just document)

```
Run a multi-persona discussion on this document:
[file path or text]
```

The skill then suggests personas and evaluation dimensions.

### With Personas

```
Run a multi-persona discussion on this document:
[file path or text]

Perspectives:
- Developer who needs to use the API
- Security reviewer
- New team members in onboarding
- Product owner setting priorities
- Technical editor
```

### With Criteria

```
Run a multi-persona discussion on this document:
[file path or text]

Evaluation criteria:
1. Clarity (20%)
2. Completeness (20%)
3. Consistency (15%)
4. Practicality (15%)
5. Specificity (10%)
6. Observability (10%)
7. Language quality (10%)
```

### Iteration on Existing Protocol

```
Run round 2 of the AI discussion.
Previous discussion: [file path to protocol]
Updated document: [file path]

Protocol feedback:
- The "Newcomer" persona was too uncritical, please be sharper
- Check cross-references between chapters 3 and 5 more carefully
```

---

## Background: Why This Model Works

This skill is based on practical experience with 97 editorial decisions and ~644 concrete
text changes in a specification project. Key findings:

**Each persona finds a different type of error.** A leader finds practicality problems.
A reviewer finds inconsistencies. A newcomer finds jargon. A single prompt finds
at best a bit of everything, but nothing systematically.

**Cross-reference detection is the strongest finding.** The personas systematically find problems
BETWEEN sections -- e.g., a concept defined in Part A and used contradictorily
in Part B. A single prompt processing Part B in isolation doesn't find this.

**Praise as a protection mechanism is not described in the literature.** Multi-Agent Debate (Du et al. 2023)
and similar approaches focus on criticism and correctness. The praise mechanism prevents
making things worse -- accidentally destroying good passages while improving bad ones.

**Round 4 is not a nice-to-have.** In practice, Round 4 discovered new problems that only
arose from the changes. Personas reference each other in Round 4 and discuss
the proposals -- this is emergent behavior, not reading from a checklist.

**The proposal agent as architect.** The agent doesn't just aggregate but reorganizes.
It moves content between sections, disagrees with persona suggestions when they
would endanger overall consistency, and recognizes when a change would break more than it improves.
