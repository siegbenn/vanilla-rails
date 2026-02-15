# Callbacks and CurrentAttributes

> Synthesized from: "Globals, Callbacks and Other Sacrileges" (Jorge Manrubia), opus/sonnet-rails-llm-guide.md

## The Current Class

Basecamp's full Current class:

```ruby
class Current < ActiveSupport::CurrentAttributes
  attribute :account, :person
  attribute :http_method, :request_id, :user_agent, :ip_address, :referrer

  delegate :user, :integration, to: :person, allow_nil: true
  delegate :signal_identity, to: :user, allow_nil: true

  resets { Time.zone = nil }

  def person=(person)
    super
    self.account = person.try(:account)
    Time.zone = person.try(:time_zone)
  end
end
```

Set in ApplicationController via a concern:

```ruby
class ApplicationController < ActionController::Base
  include SetCurrentRequestDetails
end

module SetCurrentRequestDetails
  extend ActiveSupport::Concern

  included do
    before_action do
      Current.http_method = request.method
      Current.request_id = request.uuid
      Current.user_agent = request.user_agent
      Current.ip_address = request.ip
      Current.referrer = request.referrer
    end
  end
end
```

Authentication sets `Current.person` as the currently authenticated person. All downstream code accesses it through `Current`, never through controller method chaining.

## CurrentAttributes Usage Patterns

### Default association values
```ruby
class Project < ApplicationRecord
  belongs_to :creator, class_name: "Person", default: -> { Current.person }
end
```

### Event tracking that grabs request context automatically
```ruby
class Event::Request < ApplicationRecord
  belongs_to :event
  before_create :set_from_current

  private
    def set_from_current
      self.guid ||= Current.request_id
      self.user_agent ||= Current.user_agent
      self.ip_address ||= Current.ip_address
    end
end
```

### Scoping to current account
```ruby
@project = Current.account.projects.create! create_project_params
```

## Callback Decision Framework

### USE Callbacks For:

#### 1. Creating companion records (orthogonal setup)

A project exists associated with the bucket that contains it. The callback handles this secondary concern declaratively:

```ruby
module Bucketable
  extend ActiveSupport::Concern

  included do
    after_create { create_bucket! account: account unless bucket.present? }
  end
end
```

This lets you create any bucketable without caring about its companion bucket. The indirection is a feature — you're plugging in a secondary function in a declarative way. Callbacks work great in such scenarios.

#### 2. Default values from request context

```ruby
belongs_to :creator, class_name: "Person", default: -> { Current.person }
```

The alternative — passing creator explicitly in every controller — is worse because it couples an orthogonal concern into the main path.

#### 3. Auditing and tracking (truly orthogonal)

```ruby
module Bucket::Eventable
  extend ActiveSupport::Concern

  included do
    has_many :events, dependent: :destroy
    after_create :track_created
  end

  def track_event(action, creator: Current.person, **particulars)
    Event.create! bucket: self, creator: creator, action: action,
                  detail: Event::Detail.new(particulars)
  end

  private
    def track_created
      track_event :created
    end
end
```

Auditing is orthogonal to creating projects. Mixing it into the main path via a factory would couple parts that don't belong together. Callbacks provide an answer to this need — they offer pragmatic support for Aspect Oriented Programming ideas.

#### 4. Async processing

```ruby
after_create_commit :relay_later, if: :relaying?
after_create_commit :process_later, unless: :completed?
```

### USE a Factory INSTEAD When:

Creating recordings in Basecamp involves complex composition. The complexity justifies a factory:

```ruby
class Bucket < ApplicationRecord
  def record(...)
    Recorder.new(self).record(...)
  end
end

class Bucket::Recorder
  def initialize(bucket)
    @bucket = bucket
  end

  def record(recordable, children: nil, parent: nil, position: nil, **options)
    # Complex recording logic
  end
end
```

The tradeoff: the factory is a new dependency and element you need to know of. It makes things a bit more complex. Different choices with different tradeoffs for different scenarios.

## The Seamless Auditing Pattern

With callbacks + CurrentAttributes, creating a project is just:

```ruby
@project = Current.account.projects.create! create_project_params
```

What happens automatically:
1. `creator` is set via `Current.person` (default association value)
2. `Bucket` is created via `Bucketable` callback
3. `Event` is created via `Bucket::Eventable` callback
4. `Event::Request` grabs request details from `Current` via its own callback

Think about the alternative: carrying request information from the controller layer down to `Event::Request`. You'd need a factory, you'd need to prepare all parts to push request information down. The resulting code couples an orthogonal concern (auditing) into the main responsibility (creating projects).

## Suppress for Exceptions

When copying recordings, you don't want event tracking to fire:

```ruby
class Recording::Copier
  private
    def copy_recording
      Event.suppress do
        @destination_recording = destination_bucket.record(
          source_recording.recordable, parent: destination_parent, **copyable_attributes
        )
      end
    end
end
```

The key to using `.suppress` is exceptionality. You normally want the default behavior to kick in. Exceptionally, you want to suppress it. This mechanism allows you to do it without altering the original system to accommodate conditional logic.

## What Callbacks Are NOT For

- Complex multi-step business logic flows
- Operations where the caller needs to know what happened
- Conditional logic that changes frequently
- Anything that should be explicit and visible in the controller

If you find yourself chaining `after_create :do_a, :do_b, :do_c, :do_d` with complex business operations, that's a sign you need an explicit domain method or factory, not more callbacks.
