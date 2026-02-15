# Concern Design Principles

> Synthesized from: "Good Concerns" (Jorge Manrubia), DHH's discuss.rubyonrails.org posts, "Vanilla Rails is Plenty", "Fractal Journeys"

## Placement Convention

```
app/models/concerns/eventable.rb        # Shared: applies to Access, Clip, etc.
app/models/recording/completable.rb     # Model-specific: just for Recording
app/models/recording/copyable.rb
app/models/user/examiner.rb
app/models/contact/petitioner.rb
app/models/contact/designatable.rb
app/models/account/closable.rb
app/models/bucket/eventable.rb
app/models/event/relaying.rb
```

The namespace convention removes the need to repeat namespaces when including:
```ruby
class Recording < ApplicationRecord
  include Completable  # loads Recording::Completable automatically
end

# app/models/recording/completable.rb
module Recording::Completable
  extend ActiveSupport::Concern
end
```

For controllers, the situation is inverted. Most controller concerns go in `controllers/concerns/`, with subsystem-specific concerns in `controllers/concerns/<subsystem>/`.

## The Design Test

Each concern must pass ALL three criteria:

### 1. Does it represent a genuine domain trait or role?

Good concern names:
- ✅ `Examiner`, `Petitioner`, `Tombstonable`, `Closable`, `Copyable`
- ✅ `Accessible`, `Incineratable`, `Eventable`, `Relaying`, `Designatable`
- ✅ `Entries`, `Journal`, `Postable`, `Publishable`, `Sortable`

Bad concern names:
- ❌ `Utilities`, `Helpers`, `SharedMethods`, `RecordingStuff`
- ❌ `Validations`, `Callbacks`, `Queries` (arbitrary groupings)

### 2. Does it group ONLY things that belong together?

A concern bundles associations, callbacks, scopes, public methods, and private methods for ONE cohesive responsibility. If you removed it, one distinct capability would disappear entirely.

```ruby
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

  def has_denied?(contact)
    # ...
  end
end
```

Everything in this concern is about the examiner role — the association, the query methods, the action methods. Nothing else.

### 3. Could you describe it as "Model acts as X" or "Model has trait X"?

- "User acts as Examiner" ✅
- "Contact acts as Petitioner" ✅
- "Recording has trait Incineratable" ✅
- "Account has trait Closable" ✅
- "Recording has trait Utilities" ❌ — what does that even mean?

## Size Is Not the Criteria

Even 1-2 methods can warrant a concern if they represent a distinct domain role:

```ruby
module Identity::Accessor
  def accessible_topics
    Topic.joins(:accesses).where(accesses: { contact: contacts })
  end

  def accessible_entries
    Entry.joins(:topic).merge(accessible_topics)
  end
end
```

DHH on this: "These objects absolutely could just have been declared in Identity, but add all those concerns up we have in Identity, and you'll see that Identity would be a big basket of dozens of methods. Sure, all these methods are about Identity, but there's a grouping below that."

The question is whether the methods have "an independent center of gravity" as a class — usually they don't. They don't warrant being their own class. They represent a role that belongs on the model.

## How Concerns Enhance OO Design

**This is a false dichotomy:** concerns vs. good object-oriented design. Concerns work WITH inheritance, composition, and design patterns. A concern provides the nice public API on the model while delegating to systems of objects underneath.

### Pattern: Concern as door to a subsystem

```ruby
# The concern provides the door — a one-liner API
module Recording::Incineratable
  def incinerate
    Incineration.new(self).run
  end
end

# The PORO handles the complexity
class Recording::Incineration
  def initialize(recording)
    @recording = recording
  end

  def run
    # Complex multi-step incineration logic with its own subsystem
  end
end
```

### Pattern: Concern hiding inheritance hierarchy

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

Behind the concern, `Account::Closing::Purging` and `Account::Closing::Incineration` share common code via inheritance from a base class. The caller just says `account.terminate` — all complexity is hidden.

### Pattern: Concern with associations and delegation

```ruby
module Recording::Copyable
  extend ActiveSupport::Concern

  included do
    has_many :copies, foreign_key: :source_recording_id
  end

  def copy_to(bucket, parent: nil)
    copies.create! destination_bucket: bucket, destination_parent: parent
  end
end
```

The `Copy` model handles the actual copying via `Recording::Copier`, which is triggered by a callback. The concern just defines the association and the simple public API.

## SRP at the Right Level

The model stays a facade. SRP violations at the interface level are acceptable when the model delegates to cohesive classes underneath. Michael Feathers in "Working Effectively with Legacy Code":

> "The SRP violation we care more about is violation at the implementation level. If it delegates, we don't have a large monolithic class; we just have a class that is a facade, a front end for a bunch of little classes."

## Real-World Scale

HEY's Topic model includes: `Accessible`, `Breakoutable`, `Deletable`, `Entries`, `Incineratable`, `Indexed`, `Involvable`, `Journal`, `Mergeable`, `Named`, `Nettable`, `Notifiable`, `Postable`, `Publishable`, `Preapproved`, `Collectionable`, `Recycled`, `Redeliverable`, `Replyable`, `Restorable`, `Sortable`, `Spam`, `Spanning`.

HEY's Identity includes: `Accessor`, `Authenticable`, `Boxes`, `ClearancePreapproval`, `Clipper`, `Creator`, `Eventable`, `Examiner`, `Filer`, `Member`, `PasswordReset`, `Poster`, `Reaching`, `Regional`, `TopicMerger`.

This works because each concern is a cohesive trait, not an arbitrary bucket of methods. Reading the include list tells you what the model can do — it's structured writing.

## Concern Standard Template

```ruby
module ModelName::TraitName
  extend ActiveSupport::Concern

  included do
    # associations
    # callbacks
    # scopes
    # validations
  end

  # public methods related to this trait

  private
    # private implementation details
end
```

## Common Anti-Patterns

### ❌ Concerns as arbitrary code containers
```ruby
module User::Part1  # What does "Part1" mean?
  # Random 50 methods that happened to be at the top of the file
end
```

### ❌ Concerns without domain semantics
```ruby
module User::Validations  # Arbitrary technical grouping
  included do
    validates :email, presence: true
    validates :name, presence: true
  end
end
```

### ❌ Concerns that are really standalone classes
If a concern has complex internal state, multiple collaborators, and no real connection to the host model's identity — it should be a separate class, not a concern.

### ❌ Using inline Concerning
DHH: "I'm actually not that big a fan of Concerning. That is adding inline concerns in a class. We don't use that at Basecamp any more."
