---
name: audit-architecture
description: >
  Perform a full architectural audit of a Rails application against 37signals principles.
  Use when asked to audit, assess, or score an application's architecture, evaluate
  adherence to vanilla Rails conventions, or produce a refactoring roadmap.
argument-hint: "[path-to-app-root]"
allowed-tools: Read, Grep, Glob
disable-model-invocation: true
---

Perform a full architectural audit of the Rails application against 37signals principles.

Defaults to current directory if no path specified.

## Procedure

### Step 1: Scan Directory Structure

Map out the application layout:
- `app/models/` — all models, concerns, POROs
- `app/controllers/` — all controllers and controller concerns
- `app/views/` — view templates, partials, layouts
- `app/helpers/` — helper modules
- `app/services/` — SHOULD NOT EXIST (flag immediately)
- `app/interactors/` — SHOULD NOT EXIST (flag immediately)
- `app/commands/` — SHOULD NOT EXIST (flag immediately)
- `test/` — test files, fixtures, test_helper
- `Gemfile` — dependency audit

### Step 2: Score Each Layer

#### Models Layer (0-25)
- Count models vs service objects
- Check concern quality (genuine traits vs arbitrary containers)
- Assess domain richness (bold naming vs generic)
- Check callback usage (orthogonal vs complex business logic)
- Verify all domain objects live in `app/models/`
- Look for anemic models (data holders with no behavior)

#### Controllers Layer (0-25)
- Measure controller thickness (LOC per action)
- Check for direct model access vs service delegation
- Verify RESTful action adherence
- Check for business logic in controllers
- Verify authentication/CurrentAttributes setup

#### Views Layer (0-25)
- Check for ViewComponent usage (should be zero)
- Assess partial usage and organization
- Check helper complexity (any calling other helpers?)
- Look for database queries in views
- Verify Turbo integration patterns

#### Tests Layer (0-25)
- Check for FactoryBot vs fixtures
- Count system tests (should be minimal)
- Verify integration tests for controllers
- Look for test-induced design damage
- Check for excessive mocking

### Step 3: Cross-Reference

- Controllers calling service objects → should call models
- Service objects wrapping model logic → should be model methods or POROs
- Views with complex logic → should use presenters
- Tests with factories → should use fixtures

### Step 4: Gemfile Audit

Flag gems that conflict with 37signals philosophy:
- `dry-rb` family (unnecessary abstraction)
- `trailblazer` (operation/service pattern)
- `interactor` (interactor pattern)
- `factory_bot` (use fixtures)
- `view_component` (use partials)
- `draper` (use presenters or helpers)
- `pundit` / `cancancan` (consider if simpler auth suffices)

## Output Format

```
## Architecture Audit Report

**Date:** [date]
**Application:** [name]
**Overall Score: X/100**

### Executive Summary
[2-3 sentence overview of adherence level and biggest issues]

### Models Layer: X/25
[Detailed findings]

### Controllers Layer: X/25
[Detailed findings]

### Views Layer: X/25
[Detailed findings]

### Tests Layer: X/25
[Detailed findings]

### Critical Issues (Fix First)
1. [Most impactful issue]
2. [Next issue]

### Recommended Roadmap
**Week 1-2:** [Quick wins]
**Week 3-4:** [Medium effort refactors]
**Month 2:** [Larger structural changes]

### Files Requiring Attention
| File | Issue | Priority |
|---|---|---|
| [path] | [description] | High/Medium/Low |
```
