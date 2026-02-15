# Active Record Patterns

> Synthesized from: "Active Record, Nice and Blended" (Jorge Manrubia), "Building Basecamp Project Stacks with Hotwire"

## The Principle

Active Record restates the traditional question of how to separate persistence from domain logic: what if you don't have to?

Rails' Active Record works so well in practice because it reduces the impedance mismatch to a minimum. It looks and feels like Ruby, and it comes with innovative answers for recurring persistence needs.

## Associations — Use Them Extensively

Associations are one of the best features of Active Record. When studying OOP, associations between objects are fundamental. Same with relationships in the relational world. Direct support for translating those into code is a feature to embrace, not avoid.

### Through Relationships for Aggregated Access

```ruby
module Topic::Entries
  extend ActiveSupport::Concern

  included do
    has_many :entries, dependent: :destroy
    has_many :entry_attachments, through: :entries, source: :attachments
    has_many :receipts, through: :entries
    has_many :addressed_contacts, -> { distinct }, through: :entries
    has_many :entry_creators, -> { distinct }, through: :entries, source: :creator
    has_many :blocked_trackers, through: :entries, class_name: "Entry::BlockedTracker"
    has_many :clips, through: :entries
  end
end
```

### Self-Referencing with Tree Concern

```ruby
module Tree
  extend ActiveSupport::Concern

  included do |base|
    belongs_to :parent, class_name: base.to_s, touch: true, optional: true, inverse_of: :children
    has_many :children, class_name: base.to_s, foreign_key: :parent_id, dependent: :destroy, inverse_of: :parent

    scope :roots, -> { where(parent: nil) }
    scope :children_of, ->(parent) { where(parent: parent) }
  end

  def adopt(children)
    transaction do
      Array(children).each do |child|
        child.update! parent: self
      end
    end
  end
end
```

## Delegated Types

For composition where a parent wraps different types (the pattern that originated from Rails' delegated types):

```ruby
class Bucket < ApplicationRecord
  include Pinnable
  delegated_type :bucketable, types: %w[ Project Stack ]
end

class Project < ApplicationRecord
  include Bucketable
end

class Stack < ApplicationRecord
  include Bucketable
  belongs_to :creator, class_name: "Person", default: -> { Current.person }
end

module Bucketable
  extend ActiveSupport::Concern
  included do
    has_one :bucket, as: :bucketable
  end
end
```

Polymorphic partial rendering with delegated types:
```erb
<% Current.user.pinned_buckets.each do |bucket| %>
  <%= render bucket.to_bucketable_partial_path, bucket: bucket %>
<% end %>
```

## Single Table Inheritance

For type hierarchies sharing a table:

```ruby
class Box < ApplicationRecord
end

class Box::Imbox < Box
end

class Box::Trailbox < Box
end
```

## Scopes for Query Organization

Scopes combine with associations and other scopes for natural-looking complex queries:

```ruby
module Topic::Accessible
  extend ActiveSupport::Concern

  included do
    has_many :accesses, dependent: :destroy
    scope :accessible_to, ->(contact) {
      not_deleted.joins(:accesses).where(accesses: { contact: contact })
    }
  end
end

# Usage reads like natural English:
@collection.topics.active.accessible_to(Acting.contact)
```

### Performance-Optimized Scopes

When needed, scopes can include database hints and optimizations while still reading cleanly:

```ruby
module Posting::Involving
  extend ActiveSupport::Concern

  DEFAULT_INVOLVEMENTS_JOIN = "INNER JOIN `involvements` USE INDEX(...) ON ..."
  OPTIMIZED_INVOLVEMENTS_JOIN = "STRAIGHT_JOIN `involvements` USE INDEX(...) ON ..."

  included do
    scope :involving, ->(contacts, involvements_join: DEFAULT_INVOLVEMENTS_JOIN) do
      where(postable_type: "Topic")
        .joins(involvements_join)
        .where(involvements: { contact_id: Array(contacts).map(&:id) })
        .distinct
    end

    scope :involving_optimized_for_user_filtering, ->(contacts) do
      involving(contacts, involvements_join: OPTIMIZED_INVOLVEMENTS_JOIN)
        .use_index(:index_postings_on_user_id_and_postable_and_active_at)
        .joins(:user)
        .where("`users`.`account_id` = `involvements`.`account_id`")
        .select(:id, :active_at)
    end
  end
end
```

## Encapsulation with Plain Ruby

Active Record blends naturally with Ruby — the persistence bits look natural and easy to follow. The code doesn't feel like a mix of concerns that don't belong together; you don't see a cognitive jump between "business logic" and "persistence duties."

### Private Methods for Internal Organization

```ruby
module Contact::Designatable
  extend ActiveSupport::Concern

  included do
    has_many :designations, class_name: "Box::Designation", dependent: :destroy
  end

  def designate_to(box)
    if box.imbox?
      undesignate_from(box.identity.boxes)
    else
      update_or_create_designation_to(box)
    end
  end

  def undesignate_from(box)
    designations.destroy_by box: box
  end

  def designated?(by:)
    designation_within(by.boxes).present?
  end

  private
    def update_or_create_designation_to(box)
      if designation = designation_within(box.identity.boxes)
        designation.update!(box: box)
      else
        designations.create!(box: box)
      end
    end

    def designation_within(boxes)
      designations.find_by box: boxes
    end
end
```

Everything — domain logic and persistence — is hidden behind `#designate_to`, which is the natural interface seen from the system boundaries.

### POROs for Complex Querying

When query logic becomes complex, encapsulate it in a query object:

```ruby
class Reports::Users::ProgressController < ApplicationController
  def show
    @events = Timeline::Aggregator.new(Current.person, filter: current_page_by_creator_filter).events
  end
end

class Timeline::Aggregator
  def initialize(person, filter: nil)
    @person = person
    @filter = filter
  end

  def events
    Event.where(id: event_ids).preload(:recording).reverse_chronologically
  end

  private
    def event_ids
      event_ids_via_optimized_query(1.week.ago) ||
        event_ids_via_optimized_query(3.months.ago) ||
        event_ids_via_regular_query
    end
end
```

## Serialized Attributes for Value Objects

Use `serialize` or `store` for complex data that doesn't need its own table.

## Positioned Concern Pattern

For sortable records with parent-aware positioning:

```ruby
module Positioned
  extend ActiveSupport::Concern

  included do
    scope :ordered, -> { order(:position) }
  end

  class_methods do
    def shift_positions_upward
      shift_positions_by(-1)
    end

    def shift_positions_downward
      shift_positions_by(+1)
    end

    def shift_positions_by(change)
      update_all(["position = position + ?", change])
    end
  end

  def reposition_to(position_identifier, new_parent: nil)
    # Position-aware logic that respects parent_id groupings
  end
end
```

## Kent Beck's Cohesion Insight

"An element is cohesive to the degree that its subelements are coupled. A perfectly cohesive element requires all subelements to change at the same time."

In a database-powered application, domain logic is indissolubly linked to persistence. Instead of asking "how can I isolate persistence from domain logic," the question becomes "why would I?" — if the ORM blends with the host language, comes with good answers for persisting object models, and offers good encapsulation mechanisms.
