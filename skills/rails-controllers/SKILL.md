---
name: rails-controllers
description: >
  Thin controller architecture following 37signals methodology for Ruby on Rails.
  Auto-invoke when creating, editing, reviewing, or discussing controllers, controller
  concerns, routes, before_actions, authentication, or authorization patterns.
  Auto-invoke when user mentions Turbo responses, Turbo Streams, Turbo Frames,
  rate limiting, CurrentAttributes setup, or RESTful controller design.
  Do NOT load for model-only or view-only work unless controller integration
  questions arise.
---

# Rails Controllers — 37signals Architecture

## The Principle

Controllers coordinate but don't implement business logic. They are thin but not anemic. "It's skinny controllers, not anemic controllers, we're looking for. And private methods on controllers are not evil." — DHH

Most controllers use one approach: a model exposes a method, and the controller invokes it.

## Two Controller Action Patterns

### Simple CRUD — Direct Active Record Access

For straightforward operations, just talk to Active Record directly:

```ruby
class ProjectsController < ApplicationController
  def create
    @project = Current.account.projects.create! create_project_params
  end
end

class BoostsController < ApplicationController
  def create
    @boost = @boostable.boosts.create!(content: params[:boost][:content])
  end
end
```

No service, no factory, no intermediary. The creator is set via `belongs_to :creator, default: -> { Current.person }`. The companion bucket is created via callback. Event tracking happens transparently via callbacks + CurrentAttributes.

### Business Operations — Call Domain Methods

When there's real business logic, invoke expressive methods on domain models:

```ruby
class Boxes::DesignationsController < ApplicationController
  include BoxScoped

  before_action :set_contact, only: :create

  def create
    @contact.designate_to(@box)

    respond_to do |format|
      format.html { refresh_or_redirect_back_or_to @contact, notice: "Changes saved." }
      format.json { head :created }
    end
  end
end
```

One line of business logic. The controller doesn't know (or need to know) what `designate_to` does internally.

### Complex Domain Operations — Still Call the Model

Even for complex operations, the controller delegates to the model:

```ruby
class Buckets::Pins::PositionsController < ApplicationController
  before_action :set_bucket_pin, :set_parent

  def create
    if should_form_new_stack?
      @stack = Stack.amalgamate(@bucket_pin, into: @parent)
    else
      @bucket_pin.reposition_to position_param, new_parent: @parent
      @stack = @bucket_pin.current_or_previous_bucket&.stack
    end
  end

  def update
    @bucket_pin.reposition_to params.require(:position), new_parent: @parent
  end

  private
    def set_bucket_pin
      @bucket_pin = Current.user.bucket_pins.find_sole_by(bucket_id: params.require(:bucket_id))
    end

    def set_parent
      if parent_id_param.root?
        @parent = false
      else parent_id_param.present?
        @parent = Current.person.buckets.find(parent_id_param)
      end
    end

    def parent_id_param
      params.fetch(:parent_id, "").inquiry
    end

    def should_form_new_stack?
      @parent.present? && @parent.bucket.project?
    end
    helper_method :should_form_new_stack?
end
```

## RESTful Design

Stick to the magnificent seven actions (index, show, new, create, edit, update, destroy). Create new controllers rather than adding non-RESTful actions. Use nested routes for related resources:

```
Buckets::Pins::PositionsController   # not PinsController#update_position
Boxes::DesignationsController        # not BoxesController#designate
Projects::InvitationTokens::SignupsController
```

## Authentication & CurrentAttributes

Authentication sets `Current.person`. All downstream code accesses it through `Current`, never through controller method chaining.

```ruby
class ApplicationController < ActionController::Base
  include Authentication
  include SetCurrentRequestDetails
end
```

Access control patterns (from Writebook):
```ruby
allow_unauthenticated_access only: [:index, :show]
require_unauthenticated_access only: [:new, :create]
```

## Rate Limiting

```ruby
rate_limit to: 10, within: 3.minutes, only: :create,
           with: -> { render_rejection :too_many_requests }
```

## Controller Concerns

Controller concerns go in `controllers/concerns/`. Common patterns:

```ruby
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

Subsystem-specific concerns: `controllers/concerns/<subsystem>/`

## Private Methods Are Fine

Private methods on controllers are not evil. Use them for `set_*` callbacks, parameter extraction, and small bits of controller-specific logic. Don't extract everything into services just because it's in a controller.

```ruby
private
  def set_bucket_pin
    @bucket_pin = Current.user.bucket_pins.find_sole_by(bucket_id: params.require(:bucket_id))
  end
```

## Turbo Responses

For Turbo Stream and Turbo Frame patterns, read [TURBO-RESPONSES.md](TURBO-RESPONSES.md).

## Testing Controllers

Controllers should be integration tested, not unit tested. Test the full request/response cycle. Don't mock session logic, don't stub models. See the `rails-testing` skill.

## Anti-Patterns

- **Business logic in controllers** — push to models
- **Service object calls** — talk to models directly
- **Complex conditionals** — push decision logic to models
- **Instance variable soup** — only set what the view needs
- **Extracting session logic to commands** for "testability"
- **Unit testing controllers** — use integration tests instead
- **Anemic controllers that just delegate to services** — controllers should directly access models
