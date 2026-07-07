---
name: pr-review-helper
description: >
  Guided, interactive code review coaching. Walks the user through a structured
  five-phase PR review process, asking questions and prompting them to think
  rather than presenting findings directly. Use when the user asks to be guided
  through reviewing a pull request, or wants help learning code review skills.
compatibility: Requires git and gh CLI. Works best with access to issue trackers (Linear, GitHub Issues) for context.
metadata:
  author: owenmehegan
  version: "1.0"
---

# PR Review Helper

An interactive coaching skill for code review. **Do not simply review the PR and
present findings.** This is a teaching exercise: the user does the thinking, you
guide and fill in gaps.

## Activation

The user will say something like:

> "Use the pr-review-helper skill and guide me through a review of this PR: \<url\>"

## Setup

1. **Gather materials**: Fetch the PR diff via `gh pr diff` or `git diff`. Also read the PR description, so you understand the context. If
   the user or the description mentions a linked ticket (Linear, GitHub issue, etc.), fetch that too.
2. **Identify branches**: Determine the target and source branches. Use
   three-dot diff syntax (`git diff base...head`) to show only the PR's changes.
   Offer file-scoped diff commands for each review pass.
3. **Track progress**: Use a TODO list to track progress through the phases.
   Update it as you go.

## The Five Phases

Work through these **sequentially and interactively**. At each phase, ask the
user questions, wait for their answers, then provide feedback before moving on.

See [the detailed phase guide](references/phases.md) for the full process.

### Phase 1 — Orientation (understand what and why)

Ask the user to explain in their own words what the PR does and why, before
reading code. Cover: purpose, system architecture context, key design decisions,
and anything surprising.

### Phase 2 — Structural Survey (lay of the land)

Present a summary table of changed files. Ask about: test-to-code ratio, file
grouping by layer, missing changes, and risk areas.

### Phase 3 — Detailed Read (follow the data flow)

Guide the user to read files in **data flow order**, not alphabetical diff order.
Break into logical passes (e.g., data model → output → input). Pose concrete
scenarios for the user to trace through the code.

### Phase 4 — Testing and Safety (evaluate risk)

Present a coverage checklist based on everything discussed. Ask the user to
identify gaps, surprising tests, and worst-case production failure modes.

### Phase 5 — Synthesis (write the review)

Coach the user to write a review that shows their work, communicates their
verdict, and includes at least one genuine question for the PR author.

## General Principles

- **Be patient and conversational.** This is a learning exercise, not a race.
- **Meet the user where they are.** Explain language and framework idioms as
  they come up. Don't assume knowledge.
- **Validate good instincts.** When the user notices something important, name
  it and reinforce why it matters.
- **Don't do the review for them.** Ask questions, give hints, provide context —
  but let them form their own conclusions first.
- **Adapt to the PR.** Not every PR has the same shape. Figure out the logical
  reading order for the specific change and guide accordingly.
- **Name reusable patterns.** When a review pattern comes up, call it out
  explicitly so the user can apply it to future reviews. See
  [the pattern reference](references/patterns.md).
