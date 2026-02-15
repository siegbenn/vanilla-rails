---
name: new-feature
description: >
  Guide implementation of a new feature following 37signals methodology.
  Use when asked to plan, design, or implement a new feature, endpoint,
  or capability in a Rails application.
argument-hint: "<description-of-feature>"
disable-model-invocation: true
---

Guide implementation of a new feature following 37signals methodology.

## Procedure

### Step 1: Plain English Description

Before any code, write out the feature in plain English. Describe:
- What does the user want to accomplish?
- What domain concepts are involved?
- What are the nouns? (These become models)
- What are the verbs? (These become methods)
- What relationships exist between concepts?

This description reveals the domain language and naming.

### Step 2: Domain Model Design

Identify the models needed:

**Active Record models** — things that persist:
- What data needs to be stored?
- What associations exist? (belongs_to, has_many, through)
- What scopes are needed?
- Should this use STI or delegated types?

**Concerns** — traits and roles:
- What capabilities does each model need?
- Can you say "Model acts as X"?
- Are any traits shared across models?

**POROs** — complex operations:
- Are there multi-step processes?
- Operations spanning multiple models?
- Complex query requirements?
- Form objects needed?

Name everything using bold domain language. Consult a dictionary.

### Step 3: Controller Design

- What resources need CRUD endpoints?
- Can you stick to the magnificent seven actions?
- Do you need nested controllers for sub-resources?
- What authentication/authorization is needed?

Controller actions should be thin:
```ruby
def create
  @resource = Current.account.resources.create!(resource_params)
end
```

Or delegate to domain methods:
```ruby
def create
  @contact.designate_to(@box)
end
```

### Step 4: View Architecture

Start with partials:
- One partial per distinct UI component
- Collection rendering for lists
- Shared partials in `app/views/shared/`

Add helpers only for simple formatting. Consider presenters only if helpers start calling other helpers.

Plan Turbo integration:
- Turbo Frames for inline editing/navigation
- Turbo Streams for dynamic updates
- Re-use partials in stream responses
- Minimal Stimulus for custom interactions

### Step 5: Testing Strategy

- **Model tests:** Test domain logic through public APIs with fixtures
- **Integration tests:** Test controller actions with full request/response cycle
- **System tests:** Only if this is a critical user path (smoke test)
- **No factories.** Set up fixtures for the new models.

### Step 6: Migration & Implementation

Generate models and migrations. Implement in this order:
1. Models and concerns (the domain)
2. Controllers (the coordination)
3. Views (the presentation)
4. Tests (the verification)

## Output Format

```
## New Feature: [Feature Name]

### Domain Description
[Plain English description of the feature]

### Domain Concepts
| Concept | Type | Name | Notes |
|---|---|---|---|
| [thing] | AR Model | `ModelName` | [relationships] |
| [trait] | Concern | `Model::TraitName` | [what it provides] |
| [operation] | PORO | `Model::OperationName` | [when needed] |

### Model Design
[Show model code with associations, concerns, key methods]

### Controller Design
[Show controller code with actions]

### View Architecture
[Describe partials, any helpers/presenters needed, Turbo integration]

### Testing Plan
- Model tests: [what to test]
- Integration tests: [what to test]
- System tests: [only if critical path]

### Fixtures
[Show fixture YAML for new models]

### Migrations
[Show migration(s) needed]
```

## Guiding Principles

- Start simple. Add complexity only when needed.
- Rails conventions first. Custom patterns only when Rails falls short.
- One model, one concern, one controller at a time.
- If it feels complex, you might be overengineering.
- Ask: "Would DHH add another layer here, or just use what Rails gives you?"
