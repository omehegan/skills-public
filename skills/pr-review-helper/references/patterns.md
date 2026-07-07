# Review Patterns

Reusable patterns to watch for during code review. When one of these arises
naturally during a review, name it explicitly so the user can recognize and
apply it in the future.

## New field on a persisted model

**When**: A new attribute is added to a model that is stored in a database
(whether as a column or inside a JSON/JSONB blob).

**Check**: What happens to existing records that don't have this field? The
answer should be "nothing changes." Look for:

- A safe default (usually `nil` or a sensible zero-value)
- Guard clauses that skip behavior when the field is absent
- Tests that verify old records load correctly with the new code

## Three-state semantics (nil / true / false)

**When**: A boolean field where "not set" is meaningfully different from both
`true` and `false`.

**Check**: Does every consumer of this field handle all three states? Watch for:

- `if field` treating `nil` and `false` the same (usually a bug)
- `unless field.nil?` guards before acting on the value
- Tests that explicitly cover `nil`, `true`, and `false` as separate cases

## Refactored conditions

**When**: An existing `if`/`unless`/guard clause is restructured (e.g., moving
a nil check from an outer condition to an inner one).

**Check**: Is the old behavior preserved for all existing inputs? Trace the
before-and-after carefully. The refactor may be correct, but it's your job to
verify it.

## Degenerate inputs

**When**: Code processes user-supplied data structures (hashes, arrays, YAML
blocks, etc.).

**Check**: What happens with edge-case inputs?

- Empty hash `{}`
- `nil`
- Wrong type entirely (string instead of hash, integer instead of boolean)
- Keys with typos

Look for: validation that rejects bad inputs, early returns for empty inputs,
and tests that cover these cases.

## Scoping and leaking

**When**: Configuration is parsed from one context (a request, an upload, a
file) and applied to another.

**Check**: Does the configuration leak across boundaries it shouldn't?

- Across separate API calls or requests
- Across separate dynamic uploads in the same build
- Across unrelated pipelines or steps
- Into a shared global or instance variable that persists

Look for tests that explicitly verify isolation — e.g., "config from upload A
does not affect upload B."

## Precedence and override ordering

**When**: The same setting can be specified at multiple levels (global,
pipeline, step, environment variable, agent flag, etc.).

**Check**: Is the precedence clearly defined and consistently applied?

- Which level wins when there's a conflict?
- Is the override direction intuitive for users?
- Are there tests for every level overriding the one below it?
- Is the precedence documented anywhere (comments, docs, PR description)?

## Structured config vs. raw values

**When**: A new structured configuration block (like `checkout: { skip: true }`)
coexists with a raw equivalent (like `env: { BUILDKITE_SKIP_CHECKOUT: "true" }`).

**Check**: What happens when both are set? Typically the structured config
should win (it's more intentional), but verify:

- The override happens at the right layer (not too early, not too late)
- There are tests for the conflict case
- The behavior would make sense to a user who set both without thinking about it
