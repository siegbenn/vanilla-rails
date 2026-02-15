---
name: review-tests
description: >
  Review test files against 37signals testing philosophy.
  Use when asked to review, assess, or critique Rails tests.
argument-hint: "<path-to-test-file-or-directory>"
allowed-tools: Read, Grep, Glob
disable-model-invocation: true
---

Review test files against 37signals testing philosophy.

## What to Evaluate

### 1. Testing Philosophy (Score 0-10)
- Is design driving tests, or are tests driving design?
- Are there signs of test-induced design damage? (Service layers, repository patterns, command objects created for testability)
- Does the test suite reflect the application's natural complexity?
- Are tests focused on confidence, not coverage metrics?

### 2. Fixture Usage (Score 0-10)
- Are fixtures used? (Good)
- Are factories used? (Bad — switch to fixtures)
- Are fixtures prototypical and reusable?
- Are fixtures modified per-test when needed? (Good pattern)
- Is `fixtures :all` in test_helper? (Good)

### 3. Test Level Appropriateness (Score 0-10)
- Model tests: testing with real database? (Good)
- Controller tests: using integration tests? (Good) Unit tests? (Bad)
- System tests: smoke tests only? (Good) Comprehensive? (Bad — cut them)
- Are private methods being tested directly? (Bad)

### 4. Test Quality (Score 0-10)
- Do tests test behavior, not implementation?
- Are tests testing Rails itself? (Bad — don't test validations work)
- Is there excessive mocking/stubbing? (Bad)
- Are test names descriptive of the behavior being tested?

### 5. Test Organization (Score 0-10)
- Is parallel testing enabled?
- Are test helpers clean and useful?
- Is there a clear `sign_in_as` helper?
- Are tests grouped logically?

### 6. Anti-Pattern Check
Flag any of these:
- FactoryBot / Fabrication usage
- Excessive mocking of database interactions
- Unit testing controllers in isolation
- Comprehensive system test suites (should be smoke only)
- Testing implementation details or private methods
- Tests that break when CSS/copy/layout changes
- Service layers created for testability

## Output Format

```
## Test Review: <file/directory>

**Overall Score: X/50**

### Testing Philosophy: X/10
### Fixture Usage: X/10
### Test Level Appropriateness: X/10
### Test Quality: X/10
### Test Organization: X/10

### Anti-Patterns Found
### Recommended Changes (Priority Order)
### Tests to Delete
[List any tests that should be removed — over-tested, brittle, or testing implementation]
```
