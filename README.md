# Multi-Persona AI Discussion Skill

A structured review process for any document using simulated critic personas. Instead of a single prompt ("make it better"), multiple specialized perspectives discuss the document, a proposal agent aggregates the results, and the human decides on every change.

## What This Is

This is a [Claude Code Skill](https://docs.anthropic.com/en/docs/claude-code) that implements a 4-round multi-persona discussion protocol. It works with any document that benefits from multiple reader perspectives: specifications, documentation, guidelines, policies, blog articles, design systems, training materials, and more.

**Core idea:** AI critics see things from perspectives the author cannot take. This is perspective augmentation, not quality automation.

## How It Works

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

## Key Principles

1. **Praise protects existing quality.** When multiple personas praise the same passage, it's marked as "protected" and won't be changed without explicit human approval. This prevents making things worse while trying to make them better.

2. **The proposal agent is an architect, not a stenographer.** It doesn't blindly merge all persona suggestions. It may disagree: "Persona X correctly identified the problem, but the proposed solution would break Y. Instead: Z."

3. **The human decides.** The skill produces suggestions and protocols. Nothing is automatically applied. The human reviews every change individually.

4. **Round 4 is mandatory.** Changes can create new problems that only become visible when the personas react to the proposals. Skipping Round 4 means missing this feedback loop.

## Usage

### Installation

Copy `ki-discussion.md` into your Claude Code skills directory:

```bash
cp ki-discussion.md ~/.claude/skills/
```

### Minimal (just a document)

```
Run a multi-persona discussion on this document:
[file path or text]
```

The skill will suggest personas and evaluation dimensions, then ask for confirmation.

### With Custom Personas

```
Run a multi-persona discussion on this document:
[file path or text]

Perspectives:
- Developer who needs to use the API
- Security reviewer
- New team member in onboarding
- Product owner setting priorities
- Technical editor
```

### With Evaluation Criteria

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

### Iteration

```
Run round 2 of the discussion.
Previous discussion: [file path to protocol]
Updated document: [file path]

Protocol feedback:
- The "Newcomer" persona was too uncritical, please be sharper
- Check cross-references between chapters 3 and 5 more carefully
```

## This Is a Starting Point

This skill is a generic foundation. For better results, derive your own project-specific skill with:

- **Custom personas** based on your actual users/stakeholders
- **Custom evaluation criteria** tailored to your quality standards
- **Domain context** that the personas can reference

The generic skill works out of the box. A project-specific skill works significantly better.

## Background

This skill is based on practical experience with 97 editorial decisions and ~644 concrete text changes in a specification project. The approach was refined over multiple rounds, with the protocol itself improving based on human feedback.

Related research:
- Multi-Agent Debate (Du et al. 2023) -- focuses on factuality through debate
- Producer-Critic Pattern (Andrew Ng) -- 1:1 generate-critique loop
- Debate-to-Write (COLING 2025) -- personas generate diverse arguments

What's different here: personas from real user feedback, praise as a protection mechanism (not found in existing literature), quantitative AND qualitative evaluation, and the human as final decision-maker on every change.

## Files

| File | Description |
|------|-------------|
| `ki-discussion.md` | The skill (English) |
| `ki-discussion-de.md` | The skill (German) |
| `README.md` | This file |

## License

MIT
