---
name: review-controller
description: >
  Review a controller file against 37signals thin controller principles.
  Use when asked to review, assess, or critique a Rails controller.
argument-hint: "<path-to-controller-file>"
allowed-tools: Read, Grep, Glob
disable-model-invocation: true
---

Review a controller file against 37signals thin controller principles.

## What to Evaluate

### 1. Thinness (Score 0-10)
- Does the controller coordinate without implementing business logic?
- Are actions mostly 1-3 lines of business logic?
- Is complex logic pushed to domain models?
- Are there private methods? (Fine for `set_*` and params — bad for business logic)

### 2. Direct Model Access (Score 0-10)
- Does the controller talk to models directly?
- Are there service object calls? (Bad — call models instead)
- Is `Current.account` or `Current.person` used for scoping? (Good)
- Are domain methods called with natural syntax? (`@contact.designate_to(@box)`)

### 3. RESTful Design (Score 0-10)
- Does it stick to the magnificent seven actions?
- Are there non-RESTful custom actions? (Should probably be a new controller)
- Is routing nested appropriately for related resources?
- Controller name clearly represents the resource?

### 4. Response Handling (Score 0-10)
- Does it use `respond_to` for format handling?
- Are Turbo Stream responses using server-side partials? (Good — no duplication)
- Are flash messages meaningful?
- Are redirects/renders appropriate for each action?

### 5. Authentication & Authorization (Score 0-10)
- Is `before_action` used for auth checks?
- Is `allow_unauthenticated_access` or `require_unauthenticated_access` used properly?
- Is rate limiting applied where appropriate?
- Is CurrentAttributes set up for request context?

### 6. Anti-Pattern Check
Flag any of these:
- Business logic in controller actions
- Service object instantiation/calls
- Complex conditionals (push to models)
- Instance variable soup (too many `@variables`)
- Extracting session/auth logic to commands
- Controller doing what a model should do

## Output Format

```
## Controller Review: <ControllerName>

**Overall Score: X/50**

### Thinness: X/10
### Direct Model Access: X/10
### RESTful Design: X/10
### Response Handling: X/10
### Authentication & Authorization: X/10

### Anti-Patterns Found
### Recommended Refactorings (Priority Order)
### Example: Before/After
```
