# Naming and Domain Language

> Synthesized from: "Domain Driven Boldness" (Jorge Manrubia), "Fractal Journeys", domain-models-guide.md

## The Philosophy

At 37signals, naming isn't just labeling — it's design. The name you choose shapes how people think about the concept, how they use it, and what they expect from it.

"Don't be aseptic! The system is for people, so making it vivid, memorable, and creative is a plus, not a guilty pleasure." — Jorge Manrubia

DHH and the 37signals team use a dictionary. They debate names. They choose words that carry the right weight, formality, and connotation.

## Bold Naming in Practice

### HEY's Screening System

HEY has a screening system for first-time senders. They didn't call it "filtering" or "approval workflow":

| Concept | Name Chosen | Why |
|---|---|---|
| The screening process | **Clearance** | Formal. Like security clearance. Implies authority. |
| Someone requesting entry | **Petitioner** | Not "requester" — implies formality, supplication |
| Someone granting entry | **Examiner** | Not "approver" — implies careful scrutiny |
| The request itself | **Petition** | Not "request" — carries weight and ceremony |

The result reads naturally:
```ruby
class Contact::Petitioner
  def petition_for_clearance
    Clearance.create!(petitioner: self, examiner: identity.examiner)
  end
end

class User::Examiner
  def approve(contacts)
    contacts.each { |contact| contact.clearance.approve! }
  end
end
```

### Person::Tombstonable

When someone leaves an account, they're "deceased" and a "tombstone" is erected:

```ruby
module Person::Tombstonable
  def decease
    erect_tombstone
    # ...
  end

  private
    def erect_tombstone
      Tombstone.create! person: self, epitaph: generate_epitaph
    end
end
```

`soft_delete` would work mechanically, but `decease` is memorable, precise, and communicates what actually happens in domain terms.

### Account::Closable

An account doesn't `remove_data` — it `terminates`. And termination comes in two flavors: `purging` (fast, irreversible) and `incineration` (thorough, background):

```ruby
module Account::Closable
  def terminate
    purge_or_incinerate if terminable?
  end
end

class Account::Closing::Purging < Account::Closing::Base
  def run
    # Fast deletion of critical data
  end
end

class Account::Closing::Incineration < Account::Closing::Base
  def run
    # Thorough background deletion
  end
end
```

## The Process

Before coding a complex subsystem, write it out in plain English first:

> "When a new contact emails you for the first time, their message goes through clearance. The contact becomes a petitioner — they're petitioning for access to your attention. You, as the examiner, review the petition and either approve or deny it."

This plain-text description tells you the names: `Clearance`, `Petitioner`, `Examiner`, `Petition`, `approve`, `deny`.

## Naming Rules

### 1. Name classes after what they ARE, not what they DO

| ✅ Good | ❌ Bad |
|---|---|
| `User::Registration` | `UserRegistrationService` |
| `Authentication` | `AuthenticateUserService` |
| `Account::Closing::Retention` | `CloseAccountCommand` |
| `Recording::Incineration` | `IncinerationService` |
| `Recording::Copier` | `CopyRecordingService` |
| `FirstRun` | `InitializeAppService` |
| `Timeline::Aggregator` | `AggregateTimelineService` |

### 2. Name methods after the domain action, not the technical operation

| ✅ Domain | ❌ Technical |
|---|---|
| `person.decease` | `person.soft_delete` |
| `contact.designate_to(box)` | `contact.move_to_box(box)` |
| `account.terminate` | `account.close_and_delete` |
| `recording.incinerate` | `recording.permanently_delete` |
| `petition.approve!` | `petition.update_status!("approved")` |

### 3. Name concerns after the role or trait

| ✅ Role/Trait | ❌ Technical |
|---|---|
| `Examiner` | `ApprovalMethods` |
| `Petitioner` | `RequestMethods` |
| `Tombstonable` | `SoftDeletable` |
| `Closable` | `AccountCleanupMethods` |
| `Incineratable` | `DeletionMethods` |
| `Accessible` | `AccessControlMethods` |
| `Postable` | `PostingLogic` |

### 4. Avoid generic names

These names tell you nothing about the domain:

- ❌ `process`, `handle`, `execute`, `run`, `call`, `perform`
- ❌ `Manager`, `Handler`, `Processor`, `Coordinator`
- ❌ `Service`, `Interactor`, `Command`, `UseCase`
- ❌ `Helper`, `Utility`, `Wrapper`, `Adapter` (for domain concepts)

Replace with specific domain verbs and nouns:

- ✅ `incinerate`, `purge`, `designate`, `petition`, `examine`, `relay`
- ✅ `Incineration`, `Copier`, `Aggregator`, `Relayer`, `Examiner`, `Registration`

### 5. Use the right level of formality

A petition is more formal than a request. An examination is more thorough than a check. A clearance is more authoritative than an approval. Choose words that carry the right weight for your domain.

## Namespace Conventions

### Model-Specific Organization

```
app/models/
  recording.rb
  recording/
    completable.rb        # concern
    copyable.rb           # concern
    incineratable.rb      # concern
    incineration.rb       # PORO
    copier.rb             # PORO
```

Reading the directory tells you: a Recording can be completed, copied, or incinerated. If you need to understand incineration, look at `Recording::Incineration`. If you need to understand what the recording exposes publicly, look at the concern `Recording::Incineratable`.

### Deep Nesting for Complex Subsystems

```
app/models/
  account/
    closable.rb           # concern — the public door
    closing/
      base.rb             # shared behavior
      purging.rb           # fast deletion variant
      incineration.rb      # thorough deletion variant
      retention.rb         # keep-some-data variant
```

This tells a story: Account has a Closable trait. Closing is a subsystem with a shared Base and three variants.

### Controller Naming

Controllers should follow the RESTful naming convention, nesting under the parent resource:

```
app/controllers/
  boxes/
    designations_controller.rb    # not BoxDesignationController
  buckets/
    pins/
      positions_controller.rb     # not BucketPinPositionController
  projects/
    invitation_tokens/
      signups_controller.rb
```

## The Fractal Quality of Names

Good names work at every level of the fractal:

```ruby
# Class level (H1) — what is it?
class Event::Relaying
  # Concern level (H2) — what trait does it have?
  include Broadcastable

  # Public method level (H3) — what can it do?
  def relay_now
    # Private method level (H4) — how does it do it?
    broadcast_to_participants
    update_relay_timestamp
  end
end
```

Each level operates at one abstraction level. Each name speaks the domain. Each jump has one responsibility.

## Tools for Naming

1. **A dictionary** — look up synonyms, find the right word
2. **Plain English descriptions** — write the feature in prose before coding
3. **Team discussion** — naming deserves debate
4. **Domain expert input** — how do people in this industry talk about this?
5. **Reading aloud** — `user.decease` sounds right; `user.soft_delete` sounds mechanical
