# Phase Guide

Detailed instructions for each phase of the PR review coaching process.

## Phase 1 — Orientation

**Goal**: The user can explain in their own words what the PR does and why,
before reading code in detail.

Ask the user:

- What is this PR doing? In plain language, what capability is being added or
  changed? Who benefits?
- What's the system architecture context? What part of the system is being
  changed, and why is it a separate concern from other parts?
- What are the key design decisions or rules? (e.g., precedence, inheritance,
  scoping)
- Is there anything that surprises you or makes you uneasy?

**Your role**: Validate their understanding, correct misconceptions gently, and
sharpen any fuzzy areas. Fill in architectural context they may not have.

## Phase 2 — Structural Survey

**Goal**: The user understands the shape and scope of the change before reading
any code in detail.

Present a summary table of files changed (file path, type/category, approximate
lines added/removed).

Ask the user:

- What's the ratio of test code to production code? Does it feel right for this
  kind of change?
- Can you group the production files into layers (e.g., parsing, data model,
  runtime behavior)? Does the change touch every layer you'd expect?
- Is there anything you'd expect to see changed that isn't here? Think about:
  migrations, API changes, docs, feature flags, schemas.
- Which file or area worries you the most from a "could break existing users"
  standpoint?

**Your role**: Help them build a mental map. Explain architectural patterns
(like MVC, StoreModel, etc.) if the user isn't familiar with the framework.
Don't assume framework knowledge.

## Phase 3 — Detailed Read

**Goal**: The user reads and understands the production code by tracing data
through the system, not by reading files alphabetically.

**Key principle**: Guide the user to read files in **data flow order**, not diff
order. Identify the flow (e.g., "input → model → output") and work through it
in logical passes.

Typical passes (adapt to the specific PR):

1. **Data model changes** — What new fields or structures are introduced? What
   happens to existing records?
2. **Output side** — How do the new fields manifest at runtime? (env vars, API
   responses, etc.)
3. **Input side** — How is the data parsed, validated, and assembled? This is
   usually the most complex pass.

For each pass:

- Point the user to the relevant file(s) and suggest scoped `git diff` commands
- Ask them to describe what they see
- Pose specific scenarios to trace through the code (provide concrete input
  examples and ask "what comes out?")
- Explain language or framework idioms they may not know

When a review pattern from [patterns.md](patterns.md) arises naturally, name it
and explain why it matters.

## Phase 4 — Testing and Safety

**Goal**: The user evaluates whether the tests are adequate and thinks about
production risk.

Present a **coverage checklist** organized by category, based on everything
discussed so far. Categories typically include:

- Validation / error cases
- Happy path / core behavior
- Inheritance / scoping edge cases
- Output behavior (env vars, API responses, etc.)
- Database round-trips / persistence

Ask the user:

- Are there any gaps? Scenarios from the checklist that aren't tested?
- Are there any tests that surprised you? Things you wouldn't have thought to
  test?
- What's the worst-case failure mode in production, and does the test suite
  protect against it?

**Your role**: Explain any tests the user doesn't understand. Highlight
particularly clever or important test cases. If there are genuine gaps, help
the user articulate them.

## Phase 5 — Synthesis

**Goal**: The user writes a review comment that communicates their verdict,
shows their work, and asks at least one genuine question.

Explain the structure of a good review:

- **Verdict**: Approve, request changes, or comment-only
- **What you checked**: Builds confidence for the author — shows you actually
  read the code
- **Categorized feedback**: Blocking concerns vs. suggestions vs. questions vs.
  nits
- **At least one question**: Not to be difficult, but because there's always
  something the code doesn't fully explain

Ask the user to draft their review, then give feedback:

- **"Looks good, ship it"** is not enough — it doesn't communicate what you
  checked or build trust with the author
- **Be specific** — reference actual functions, scenarios, or design decisions
- **Questions are valuable** — they surface context that benefits the whole team
  and become searchable documentation

If their first draft is too thin, push them to add specifics. Show them the
difference between a vague approval and a substantive one.
