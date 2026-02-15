---
name: extract-concern
description: >
  Guided extraction of a concern from a model following 37signals design rules.
  Use when asked to extract, create, or refactor a concern from an existing model.
argument-hint: "<path-to-model-file> [concern-name]"
disable-model-invocation: true
---

Guided extraction of a concern from a model following 37signals design rules.

If concern name is omitted, analyze the model and suggest candidates.

## Procedure

### Step 1: Analyze the Model

Read the model file completely. Identify clusters of related functionality:
- Groups of methods that serve one purpose
- Associations + callbacks + scopes that belong together
- Methods that could be described as "Model acts as X"

### Step 2: Validate the Extraction

For each candidate concern, verify ALL three criteria:

1. **Genuine domain trait?** Can you say "Model acts as [ConcernName]" or "Model has trait [ConcernName]"?
   - "User acts as Examiner"
   - NOT "User has Utilities"

2. **Groups only related things?** Would removing this concern remove exactly one capability?
   - Removing `Tombstonable` removes the ability to soft-delete a person
   - NOT Removing `Part1` removes... some random methods

3. **No independent center of gravity?** Should this be a concern or its own class?
   - If it has complex internal state and multiple collaborators → separate class
   - If it's a role/trait that belongs on the model → concern

### Step 3: Determine Placement

- **Model-specific** (most common): `app/models/<model_name>/<concern_name>.rb`
- **Shared across models**: `app/models/concerns/<concern_name>.rb`

### Step 4: Extract

Move related code into the concern:

```ruby
# app/models/<model_name>/<concern_name>.rb
module ModelName::ConcernName
  extend ActiveSupport::Concern

  included do
    # associations related to this trait
    # callbacks related to this trait
    # scopes related to this trait
    # validations related to this trait
  end

  # public methods related to this trait

  private
    # private implementation details
end
```

Update the model:
```ruby
class ModelName < ApplicationRecord
  include ConcernName
end
```

### Step 5: Verify

- Does the model's `include` list now read like a capability description?
- Is any method in the concern unrelated to the trait? (Move it out)
- Is any method on the model that belongs to this trait? (Move it in)
- Does the concern need to delegate to a PORO for complex operations?

## Output Format

```
## Concern Extraction: ModelName::ConcernName

### Validation
- Domain trait: /  "ModelName acts as ConcernName"
- Cohesive grouping: /  [explanation]
- Not an independent class: /  [explanation]

### What Moves to the Concern
- Associations: [list]
- Callbacks: [list]
- Scopes: [list]
- Public methods: [list]
- Private methods: [list]

### Resulting Files

[Show the full concern file]
[Show the updated model file]

### Should Any Complex Logic Be Delegated?
[Assessment of whether a PORO is needed behind the concern]
```
