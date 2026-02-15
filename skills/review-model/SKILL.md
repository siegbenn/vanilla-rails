---
name: review-model
description: >
  Review a model file against 37signals architecture principles.
  Use when asked to review, assess, or critique a Rails model.
argument-hint: "<path-to-model-file>"
allowed-tools: Read, Grep, Glob
disable-model-invocation: true
---

Review a model file against 37signals architecture principles.

## What to Evaluate

### 1. Domain Richness (Score 0-10)
- Does the model expose natural, domain-driven public APIs?
- Does the caller need to know about internal complexity? (Bad if yes)
- Are method names bold and domain-specific? (`decease` > `soft_delete`)
- Are there generic names like `process`, `handle`, `execute`? (Bad)

### 2. Concern Quality (Score 0-10)
- Do concerns represent genuine domain traits? ("acts as" / "has trait" test)
- Are concerns placed correctly? (model-specific in `model_name/`, shared in `concerns/`)
- Do concerns group ONLY related things? (One trait per concern)
- Are there concerns that are just arbitrary code containers? (Bad)
- Even small concerns (1-2 methods) are valid if they represent distinct roles

### 3. API Design (Score 0-10)
- Would calling code read like natural English?
- Is the model a good facade? (Simple public API, hidden complexity)
- Are complex operations delegated to POROs behind concerns?
- Does the caller ever need to compose multiple steps? (Bad — model should handle it)

### 4. Callback Appropriateness (Score 0-10)
- Are callbacks used for orthogonal concerns? (auditing, tracking, companion records — Good)
- Is complex business logic in callbacks? (Bad — use explicit methods)
- Is CurrentAttributes used for request context? (Good)
- Are there long callback chains? (Bad — consider a factory)

### 5. Active Record Usage (Score 0-10)
- Are associations used extensively? (Good)
- Are scopes used for query organization? (Good)
- Are delegated types or STI used where appropriate? (Good)
- Is persistence logic artificially separated from domain logic? (Bad)

### 6. Anti-Pattern Check
Flag any of these:
- Service object patterns (`*Service`, `*Interactor`, `*Command`)
- Anemic model (data holder with no behavior)
- Business logic that should be in a concern or PORO
- Overly complex callbacks
- Missing associations (raw SQL or manual joins instead)

## Output Format

```
## Model Review: <ModelName>

**Overall Score: X/50**

### Domain Richness: X/10
[Assessment with specific examples]

### Concern Quality: X/10
[Assessment with specific examples]

### API Design: X/10
[Assessment with specific examples]

### Callback Appropriateness: X/10
[Assessment with specific examples]

### Active Record Usage: X/10
[Assessment with specific examples]

### Anti-Patterns Found
- [List any anti-patterns]

### Recommended Refactorings (Priority Order)
1. [Highest impact change]
2. [Next change]
3. [etc.]

### Example: Before/After
[Show specific code transformation for the highest-priority refactoring]
```
