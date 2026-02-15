---
name: review-views
description: >
  Review view files against 37signals partials-first architecture.
  Use when asked to review, assess, or critique Rails views, partials,
  helpers, or presenters.
argument-hint: "<path-to-view-directory-or-file>"
allowed-tools: Read, Grep, Glob
disable-model-invocation: true
---

Review view files against 37signals partials-first architecture.

## What to Evaluate

### 1. Partial Usage (Score 0-10)
- Are large views broken into logical partials?
- Is collection rendering used? (`<%= render @resources %>`)
- Are partials focused and single-purpose?
- Is polymorphic rendering used where appropriate?
- Are shared partials in `app/views/shared/`?

### 2. Helper Appropriateness (Score 0-10)
- Are helpers simple and stateless?
- Are helpers single-purpose formatters?
- Are helpers calling other helpers? (Presenter trigger!)
- Is there HTML generation in helpers? (Bad — keep HTML in views)

### 3. Presenter Check (Score 0-10)
- Should any helpers be extracted to presenters?
- Are existing presenters returning data only? (Never HTML)
- Are presenters instantiated in controllers and consumed in views?
- Are there complex ERB conditionals that should be presenters?

### 4. Turbo Integration (Score 0-10)
- Are Turbo Frames used for inline navigation/editing?
- Do Turbo Stream responses re-use existing partials?
- Is Stimulus usage minimal and focused?
- Is the server deciding what to update (not the client)?

### 5. CSS & HTML Quality (Score 0-10)
- Is semantic HTML used? (`nav`, `section`, `article`, `fieldset`)
- Is CSS vanilla (no preprocessor dependencies)?
- Are inline styles avoided?
- Are CSS classes descriptive?

### 6. Anti-Pattern Check
Flag any of these:
- ViewComponent usage (should not exist)
- HTML generation in helpers or presenters
- Database queries in views
- Complex ERB logic (extract to presenter)
- Heavy JavaScript (should be minimal Stimulus)
- Duplicated markup across templates

## Output Format

```
## View Review: <directory/file>

**Overall Score: X/50**

### Partial Usage: X/10
### Helper Appropriateness: X/10
### Presenter Check: X/10
### Turbo Integration: X/10
### CSS & HTML Quality: X/10

### Anti-Patterns Found
### Recommended Refactorings (Priority Order)
### Example: Before/After
```
