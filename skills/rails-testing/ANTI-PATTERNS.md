# Testing Anti-Patterns

> Synthesized from: DHH's "Test-Induced Design Damage", "System Tests Have Failed", test-claude-md.md

## ❌ Don't Mock the Database

```ruby
# BAD: Mocking database interactions
test "processes without database" do
  user = mock()
  user.expects(:save).returns(true)
  # This tests nothing useful
end

# GOOD: Use real database with fixtures
test "processes with database" do
  user = users(:member)
  assert user.process_action
end
```

The fear of letting model tests talk to the database is outdated. Rails runs a persistent console process, and fixtures within transaction wrapping are incredibly fast.

## ❌ Don't Unit Test Controllers

```ruby
# BAD: Testing controller in isolation
test "controller method in isolation" do
  controller = UsersController.new
  controller.stubs(:current_user).returns(users(:member))
  # This doesn't test the integration that controllers exist for
end

# GOOD: Integration test the full stack
test "controller through integration" do
  sign_in_as users(:member)
  get users_url
  assert_response :success
end
```

The purpose of the controller is to integrate requests from the user with responses from models within the context of session. Mocking all that away to test redirects and notices makes no sense.

## ❌ Don't Over-Test UI

```ruby
# BAD: Comprehensive UI testing
test "every UI interaction" do
  visit page_url
  assert_selector ".header"
  assert_selector ".sidebar"
  assert_selector ".footer"
  assert_selector ".nav-item", count: 5
  # Too brittle! Any CSS change breaks this
end

# GOOD: Test critical paths only
test "can complete primary action" do
  visit page_url
  click_on "Critical Action"
  assert_text "Success"
end
```

## ❌ Don't Create Service Layers for Testability

```ruby
# BAD: Hexagonal architecture for "testable" controllers
class UsersRepository
  def find(id)
    User.find(id)
  end
end

class CreateUserCommand
  def initialize(repository, listener)
    @repository = repository
    @listener = listener
  end

  def execute(params)
    user = User.new(params)
    if user.save
      @listener.user_created(user)
    else
      @listener.creation_failed(user)
    end
  end
end

# This adds two extra layers of indirection for zero design benefit.
# The justification is always about testing, never about clarity.
```

## ❌ Don't Use Factories

```ruby
# BAD: Factory pattern
FactoryBot.define do
  factory :user do
    email { Faker::Internet.email }
    password { "password" }
    role { :member }
  end
end

# Each test creates fresh records, slow and unpredictable

# GOOD: Fixtures
# test/fixtures/users.yml
member:
  email: member@example.com
  encrypted_password: <%= BCrypt::Password.create("password") %>
  role: member

# Fast, consistent, transaction-wrapped
```

## ❌ Don't Test Implementation Details

```ruby
# BAD: Testing which internal method gets called
test "sends notification" do
  user = users(:member)
  user.expects(:send_notification).once
  user.complete_task(tasks(:pending))
end

# GOOD: Test the observable outcome
test "completing task notifies user" do
  user = users(:member)

  assert_difference "Notification.count" do
    user.complete_task(tasks(:pending))
  end
end
```

## ❌ Don't Test Private Methods

Private methods are implementation details. Test them through the public API that uses them.

## ❌ Don't Test Rails Itself

```ruby
# BAD: Testing that validations work
test "validates presence of email" do
  user = User.new
  assert_not user.valid?
  assert user.errors[:email].present?
  # This just tests that Rails validations work
end

# BETTER: Test meaningful business validation
test "rejects duplicate email addresses" do
  existing = users(:member)
  duplicate = User.new(email: existing.email, password: "password")

  assert_not duplicate.valid?
end
```

## ❌ Don't Follow the Testing Pyramid Dogmatically

"The testing pyramid prescribes that the unit level is where the focus should be, so people are sucked into that by default." — DHH

The testing pyramid is a guideline, not a law. If your model layer is simple but your UI is complex, be system-test heavy and model-test light. Let the design guide where to focus testing effort.

## ❌ Don't Use BDD/Outside-In Under Test-First Regime

"As long as [BDD] is done under the test-first regime, I don't think it generally helps matters much. It still leads down a road of excessive mocking and artificial boundary installations."

## The Right Questions

Before writing a test, ask:
1. Does this test earn its keep? Will it catch real bugs?
2. Am I testing behavior or implementation?
3. Am I warping my design to make this testable?
4. Could I delete this test and still be confident?
5. Will this test be brittle? Will it break when I change CSS/copy/layout?
