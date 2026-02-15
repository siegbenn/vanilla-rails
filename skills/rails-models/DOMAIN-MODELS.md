# Domain Models (POROs)

> Synthesized from: "Vanilla Rails is Plenty" (Signup example), domain-models-guide.md, "Good Concerns" (Account::Closing), Writebook codebase (FirstRun, QrCodeLink, DemoContent)

## The Principle

We don't use services as first-class architectural artifacts in the DDD sense (stateless, named after a verb), but we have many classes that exist to encapsulate operations. We don't call those "services" and they don't receive special treatment. We prefer to present them as domain models that expose functionality naturally, rather than using procedural syntax to invoke operations.

Active Record models and POROs are both domain models — the distinction between persisted and non-persisted is irrelevant from the business logic consumer's perspective.

## When to Create a PORO

1. **Complex multi-step processes** — `User::Registration`, `Account::Closing::Retention`
2. **Operations spanning multiple AR models** — `Recording::Copier`
3. **External API integrations** — wrap external services as domain models
4. **Value objects with behavior** — `QrCodeLink`
5. **Form-like objects** — `Project::InvitationToken::Signup` (uses `ActiveModel::Model`)
6. **Complex query encapsulation** — `Timeline::Aggregator`
7. **Setup/initialization objects** — `FirstRun`, `DemoContent`

## Naming — The Most Critical Rule

Name after what they ARE (nouns), not what they DO (verbs):

| ✅ Domain Model | ❌ Service Object |
|---|---|
| `User::Registration` | `UserRegistrationService` |
| `Authentication` | `AuthenticateUserService` |
| `Account::Closing::Retention` | `CloseAccountCommand` |
| `Project::InvitationToken::Signup` | `ProcessSignupInteractor` |
| `Recording::Incineration` | `IncinerationService` |
| `Recording::Copier` | `CopyRecordingService` |
| `FirstRun` | `InitializeAppService` |
| `QrCodeLink` | `QrCodeGeneratorService` |
| `DemoContent` | `SeedDemoDataService` |
| `Timeline::Aggregator` | `AggregateTimelineService` |
| `Timeline::Relayer` | `RelayTimelineService` |
| `Timeline::Revoker` | `RevokeTimelineService` |

One can argue a domain model is just syntax sugar away from a service. But as Jorge Manrubia puts it: "it's just plain object orientation with Ruby to give a domain concept a proper representation in code."

## Where They Live

ALL domain models live in `app/models/`. Never create `app/services/`, `app/interactors/`, or `app/commands/`.

File structure follows namespacing:
```
app/models/
  first_run.rb
  authentication.rb
  qr_code_link.rb
  demo_content.rb
  user/
    registration.rb
  account/
    closable.rb           # concern
    closing/
      base.rb
      purging.rb
      retention.rb
  recording/
    incineratable.rb      # concern
    copyable.rb           # concern
    incineration.rb       # PORO
    copier.rb             # PORO
  timeline/
    aggregator.rb
    relayer.rb
    revoker.rb
  project/
    invitation_token/
      signup.rb
```

## Implementation Patterns

### Pattern 1: Class Methods for Simple Stateless Operations

Best for setup/initialization where there's no instance state to track:

```ruby
# app/models/first_run.rb
class FirstRun
  def self.create!(user_params)
    account = Account.create!(name: "Writebook")
    User.create!(user_params.merge(role: :administrator)).tap do |user|
      DemoContent.create_manual(user)
    end
  end
end

# app/models/demo_content.rb
class DemoContent
  class << self
    def create_manual(user)
      book = create_book(user)
      load_markdown_pages(book)
    end

    private
      def create_book(user)
        Book.create(title: "The Writebook Manual", author: "37signals").tap do |book|
          book.update_access(readers: [], editors: [user.id])
        end
      end

      def load_markdown_pages(book)
        # Implementation details hidden
      end
  end
end
```

### Pattern 2: ActiveModel::Model for Form-Like Objects

When the object needs validations, attribute accessors, and form integration:

```ruby
# app/models/project/invitation_token/signup.rb
class Project::InvitationToken::Signup
  include ActiveModel::Model
  include ActiveModel::Validations::Callbacks

  attr_accessor :name, :email_address, :password, :time_zone_name, :account

  validate :validate_email_address, :validate_identity, :validate_account_within_user_limits

  def create_identity!
    # ...
  end
end

# Controller usage — reads naturally
class Projects::InvitationTokens::SignupsController < Projects::InvitationTokens::BaseController
  def create
    @signup = Project::InvitationToken::Signup.new(signup_params)

    if @signup.valid?
      claim_invitation @signup.create_identity!
    else
      redirect_to invitation_token_join_url(@invitation_token), alert: @signup.errors.first.message
    end
  end
end
```

### Pattern 3: Instance Methods for Stateful Operations

When the object tracks state through its lifecycle:

```ruby
# app/models/user/registration.rb
class User::Registration
  attr_reader :user, :email, :password, :name

  def initialize(email:, password:, name:)
    @email = email
    @password = password
    @name = name
  end

  def save
    @user = User.create!(email: email, password: password, name: name)
    send_welcome_email
    true
  rescue ActiveRecord::RecordInvalid
    false
  end

  def errors
    user&.errors || []
  end

  private
    def send_welcome_email
      UserMailer.welcome(user).deliver_later
    end
end

# Controller usage
def create
  registration = User::Registration.new(
    email: params[:email],
    password: params[:password],
    name: params[:name]
  )

  if registration.save
    sign_in registration.user
    redirect_to dashboard_path
  else
    @errors = registration.errors
    render :new
  end
end
```

### Pattern 4: Value Objects with Behavior

Objects that represent a value and provide domain operations on it:

```ruby
# app/models/qr_code_link.rb
class QrCodeLink
  attr_reader :url

  def initialize(url)
    @url = url
  end

  def signed
    self.class.verifier.generate(@url, purpose: :qr_code)
  end

  def self.from_signed(signed)
    new verifier.verify(signed, purpose: :qr_code)
  end

  private
    class << self
      def verifier
        ActiveSupport::MessageVerifier.new(secret, url_safe: true)
      end

      def secret
        Rails.application.key_generator.generate_key("qr_codes")
      end
    end
end
```

### Pattern 5: Nested Under Primary Model with Inheritance

For complex operations with shared behavior across variants:

```ruby
# app/models/account/closing/base.rb (or using plain inheritance)
class Account::Closing::Retention
  attr_reader :account

  def initialize(account)
    @account = account
  end

  def run
    account.transaction do
      account.subscriptions.each(&:cancel!)
      account.users.each(&:deactivate!)
      account.update!(closed_at: Time.current)
      retain_required_data
    end
  end

  private
    def retain_required_data
      # Keep only legally required data
    end
end

class Account::Closing::Deletion
  attr_reader :account

  def initialize(account)
    @account = account
  end

  def run
    account.transaction do
      account.destroy!
    end
  end
end
```

### Pattern 6: Query Objects for Complex Data Retrieval

When queries become too complex for scopes:

```ruby
# app/models/timeline/aggregator.rb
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
      # Multi-stage optimization strategy
      event_ids_via_optimized_query(1.week.ago) ||
        event_ids_via_optimized_query(3.months.ago) ||
        event_ids_via_regular_query
    end

    def event_ids_via_optimized_query(created_since)
      limit = extract_limit
      event_ids = filtered_ordered_recordings
        .where("recordings.created_at >= ?", created_since)
        .pluck("relays.event_id")
      event_ids if event_ids.length >= limit
    end

    def event_ids_via_regular_query
      filtered_ordered_recordings.pluck("relays.event_id")
    end
end
```

## BAD Examples — What NOT to Do

### ❌ Service Objects with Procedural Names

```ruby
# app/services/user_registration_service.rb — WRONG
class UserRegistrationService
  def self.call(params)
    new(params).call
  end

  def call
    user = User.new(@params)
    if user.save
      send_welcome_email(user)
      { success: true, user: user }
    else
      { success: false, errors: user.errors }
    end
  end
end
```

### ❌ Interactor Pattern

```ruby
# app/interactors/authenticate_user.rb — WRONG
class AuthenticateUser
  include Interactor

  def call
    user = User.find_by(email: context.email)
    if user && user.authenticate(context.password)
      context.user = user
    else
      context.fail!(message: "Invalid credentials")
    end
  end
end
```

### ❌ Command Pattern with Execute

```ruby
# app/commands/create_subscription_command.rb — WRONG
class CreateSubscriptionCommand
  def execute
    validate_inputs!
    charge_payment
    create_subscription
    send_confirmation
  end
end
```

## Key Differences Summary

| Service Objects | Domain Models |
|---|---|
| Named after actions (`UserRegistrationService`) | Named after concepts (`User::Registration`) |
| Live in `app/services` | Live in `app/models` |
| Class method `.call` or `.execute` | Instance methods that make sense for the domain |
| Focus on the process | Focus on the domain concept |
| Often stateless | Can be stateful |
| Return generic results (`{ success: true }`) | Return domain-specific results |
