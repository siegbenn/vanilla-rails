---
name: rails-models
description: >
  Rich domain model architecture following 37signals/DHH methodology for Ruby on Rails.
  Auto-invoke when creating, editing, reviewing, or discussing models, concerns, POROs,
  domain objects, or any file in app/models/. Auto-invoke when user mentions service objects,
  interactors, commands, use cases (to redirect away from those patterns), or when discussing
  callbacks, CurrentAttributes, associations, scopes, delegated types, or STI.
  Do NOT load for pure controller, view, or test work unless a model architecture
  question arises during that work.
---

# Rails Models — 37signals Architecture

## The Core Insight

From the business logic consumer's point of view, it is irrelevant whether a model is persisted or not. Active Record models and POROs are both domain models. They all live in `app/models/`. There is no `app/services/`, no `app/interactors/`, no `app/commands/`.

We don't separate application-level and domain-level artifacts. We have a set of domain models (both Active Records and POROs) exposing public interfaces invoked from system boundaries — typically controllers or jobs. We find little value in an additional layer to orchestrate access to them.

## Rich Domain Models, Not Anemic Data Holders

Models expose natural, domain-driven APIs. The caller should never need to know about internal complexity. These three are NOT equivalent — the first form is strongly preferred:

```ruby
recording.incinerate                              # ✅ Preferred — hides complexity, reads like English
Recording::Incineration.new(recording).run        # ❌ Shifts composition burden to the caller
Recording::IncinerationService.execute(recording) # ❌ Procedural, not object-oriented
```

Models tell a story. A person doesn't `soft_delete` — they `decease`. A petition is different from a request because it implies formality. An account doesn't `remove_data` — it `terminates`, and termination either `purges` or `incinerates`. Use a dictionary. Be bold with naming.

The resulting API from the caller's perspective should feel like natural English:

```ruby
@contact.designate_to(@box)
account.terminate
recording.copy_to(destination_bucket)
user.approve(contacts)
```

## Concern Architecture

Concerns are structured writing. DHH's metaphor: "The class is an H1, the concern is a H2, the public method is an H3, and private methods could play H4/p. It's a way to structure a large argument."

Two placement rules:
- **Model-specific concerns:** `app/models/<model_name>/<concern_name>.rb`
- **Shared concerns** (less common): `app/models/concerns/<concern_name>.rb`

The majority of concerns are model-specific — just a way of breaking up a large argument into smaller ones, like subheadings in structured writing.

Every concern MUST have genuine "has trait" or "acts as" semantics. They are NOT arbitrary containers to split a model into smaller files. A concern with even 1-2 methods is valid if it represents a distinct domain role (like `Identity::Accessor` with just `accessible_topics` and `accessible_entries`).

A concern "doesn't have an independent center of gravity" — it doesn't warrant being its own class. It represents a role that belongs on the model.

```ruby
class User < ApplicationRecord
  include Examiner
end

module User::Examiner
  extend ActiveSupport::Concern

  included do
    has_many :clearances, foreign_key: "examiner_id", class_name: "Clearance", dependent: :destroy
  end

  def approve(contacts)
    # ...
  end

  def has_approved?(contact)
    # ...
  end
end
```

The namespace convention removes the need to repeat namespaces when including:
```ruby
class Recording < ApplicationRecord
  include Completable  # loads Recording::Completable automatically
end
```

For full concern design principles, inheritance with delegated operations, and the interplay between concerns and OO design, read [CONCERNS.md](CONCERNS.md).

## Complex Operations Pattern

When operations are genuinely complex, the concern provides the door (simple public API) and delegates to a subsystem of classes hidden from the caller:

```ruby
module Account::Closable
  def terminate
    purge_or_incinerate if terminable?
  end

  private
    def purge_or_incinerate
      eligible_for_purge? ? purge : incinerate
    end

    def purge
      Account::Closing::Purging.new(self).run
    end

    def incinerate
      Account::Closing::Incineration.new(self).run
    end
end
```

This is NOT fat models. The model is a facade. `Account::Closing::Purging` and `Account::Closing::Incineration` are cohesive classes that do one thing, possibly sharing logic via inheritance. The account model just offers the door. As Michael Feathers says: differentiate between SRP violations at the interface level versus the implementation level. If the model delegates, it's not a monolithic class — it's a facade.

For POROs, domain model patterns, and when to create them, read [DOMAIN-MODELS.md](DOMAIN-MODELS.md).

## Callbacks and CurrentAttributes

Callbacks are appropriate for orthogonal concerns: auditing, tracking, creating companion records. They are NOT appropriate for complex business logic flows.

```ruby
# Good: secondary function, declarative, orthogonal to main purpose
belongs_to :creator, class_name: "Person", default: -> { Current.person }
after_create_commit :track_event
after_create { create_bucket! account: account unless bucket.present? }

# Bad: complex orchestration that should be explicit
after_create :process_payment, :send_emails, :update_analytics
```

The combination of callbacks + CurrentAttributes enables seamless auditing where you can create records normally and tracking happens transparently. When complexity justifies it, use a factory instead (like `Bucket::Recorder`). Use `.suppress` for exceptional callback suppression.

For the full CurrentAttributes setup and callback decision framework, read [CALLBACKS-AND-CURRENT-ATTRIBUTES.md](CALLBACKS-AND-CURRENT-ATTRIBUTES.md).

## Active Record: Persistence and Domain Logic Together

Don't separate persistence from domain logic. Active Record blends both and this is a feature, not a compromise. Use associations extensively — they are one of the best AR features. Use scopes for query organization. Combine scopes + associations for natural-looking complex queries:

```ruby
@collection.topics.active.accessible_to(Acting.contact)
```

Kent Beck's insight: "An element is cohesive to the degree that its subelements are coupled." In a database-powered application, domain logic is indissolubly linked to persistence. Active Record acknowledges this coupling and makes it a strength.

For STI, delegated types, serialized attributes, scopes, and encapsulation patterns, read [ACTIVE-RECORD-PATTERNS.md](ACTIVE-RECORD-PATTERNS.md).

## Anti-Patterns — Never Do These

- `app/services/` directory with `*Service` classes
- Interactors, Commands, Use Cases as architectural patterns
- Repository pattern wrapping Active Record
- Anemic domain models where services hold all behavior
- Generic method names: `process`, `handle`, `execute`, `run`, `call`
- Concerns as arbitrary code containers without domain semantics
- Separating persistence from domain logic via Data Mappers or DAOs
- Complex business logic in callbacks (use explicit domain methods)
- Controllers that only delegate to services (they should talk to models directly)
- Avoiding Active Record associations, scopes, callbacks, or delegated types
