---
name: rails-testing
description: >
  Design-first testing philosophy following 37signals/DHH methodology for Ruby on Rails.
  Auto-invoke when creating, editing, reviewing, or discussing tests, test fixtures,
  test configuration, or testing strategy. Auto-invoke when user mentions TDD, test
  coverage, system tests, factories, mocking, test speed, test-induced design damage,
  or testing philosophy. Do NOT load for production code work unless testing strategy
  questions arise.
---

# Rails Testing — 37signals Philosophy

## The Prime Directive

"You do not let your tests drive your design, you let your design drive your tests!" — DHH

The design integrity of your system is far more important than being able to test it at any particular layer. The answer to "how can I make it better" is "how can I make it clearer," not "how can I test it faster or more isolated."

## Test-Induced Design Damage

Test-induced design damage is defined as changes to your code that facilitate easier test-first, speedy tests, or unit tests, but do so by harming the clarity of the code through needless indirection and conceptual overhead. Code warped out of shape solely to accommodate testing objectives.

Examples of test-induced damage:
- Extracting Repository pattern to decouple from Active Record for "fast tests"
- Creating Command objects to unit-test controller logic in isolation
- Hollowing out controllers to use Listener pattern for testability
- Adding service layers purely to make code "mockable"
- Injecting dependencies just to facilitate easier stubbing

None of these make the code clearer. They exist solely for testing purposes.

## The 37signals Testing Pyramid

### Most Tests: Model Tests

Test business logic through public model APIs. USE the real database — fixtures are fast enough with Rails' persistent console process and transaction-wrapped test cases.

```ruby
class SubscriptionTest < ActiveSupport::TestCase
  test "transitions to active when payment succeeds" do
    subscription = subscriptions(:pending)

    subscription.process_payment(payment_methods(:valid_card))

    assert subscription.active?
    assert_not_nil subscription.activated_at
  end

  test "remains pending when payment fails" do
    subscription = subscriptions(:pending)

    subscription.process_payment(payment_methods(:declined_card))

    assert subscription.pending?
    assert_includes subscription.errors[:payment], "was declined"
  end
end
```

Test concerns in isolation when they are complex:
```ruby
class PositionableTest < ActiveSupport::TestCase
  test "positions new items at end" do
    existing = TestModel.create!
    new_item = TestModel.create!

    assert new_item.position > existing.position
  end
end
```

### Some Tests: Controller Integration Tests

Controllers are integration points — test them as integration tests. NEVER unit test controllers. Don't mock session logic, don't stub models. Test the full request/response cycle.

```ruby
class UsersControllerTest < ActionDispatch::IntegrationTest
  test "creates user with valid data" do
    assert_difference "User.count" do
      post users_url, params: {
        user: { email: "new@example.com", password: "password" }
      }
    end

    assert_redirected_to root_url
    assert_equal "Welcome!", flash[:notice]
  end

  test "renders form with invalid data" do
    post users_url, params: { user: { email: "", password: "" } }

    assert_response :unprocessable_entity
    assert_select "form" do
      assert_select ".error"
    end
  end

  test "requires authentication for protected actions" do
    get edit_user_url(users(:member))
    assert_redirected_to new_session_url
  end
end
```

### Few Tests: System Tests (Smoke Only)

"System tests have failed" — DHH, 2024. System tests remain slow, brittle, and full of false negatives. HEY's 300+ system tests are being cut way down.

Keep ONLY top-level smoke tests:

```ruby
class SmokeTest < ApplicationSystemTestCase
  test "application loads and user can sign in" do
    visit root_url
    assert_selector "h1", text: "Welcome"

    click_on "Sign In"
    fill_in "Email", with: users(:member).email
    fill_in "Password", with: "password"
    click_on "Sign In"

    assert_text "Dashboard"
  end

  test "critical user path works" do
    sign_in_as users(:member)
    visit resources_url
    click_on "New Resource"
    fill_in "Name", with: "Test Resource"
    click_on "Create"

    assert_text "Test Resource"
  end
end

# That's it! No comprehensive system test coverage.
```

Human testing (clicking around in a real browser by hand) catches UI/UX issues better — "half the time UI testing is not just about 'does it work' but also 'does it feel right'. No automation can tell you that."

## Fixtures Over Factories

Always fixtures. Never FactoryBot/Fabrication. Fixtures with transaction wrapping are fast and consistent.

```yaml
# test/fixtures/users.yml
admin:
  email: admin@example.com
  encrypted_password: <%= BCrypt::Password.create("password") %>
  role: administrator

member:
  email: member@example.com
  encrypted_password: <%= BCrypt::Password.create("password") %>
  role: member
```

Use fixtures as prototypical data and tailor them per test case:
```ruby
test "archives when deleted" do
  resource = resources(:published)
  resource.update!(name: "Updated for this test")

  assert_difference "Archive.count" do
    resource.destroy
  end
end
```

## Test Helpers

```ruby
# test/test_helper.rb
class ActiveSupport::TestCase
  parallelize(workers: :number_of_processors)
  fixtures :all

  def sign_in_as(user)
    post session_url, params: { email: user.email, password: "password" }
  end

  def assert_valid(record)
    assert record.valid?, "Expected valid but got errors: #{record.errors.full_messages}"
  end

  def assert_invalid(record, attribute: nil)
    assert_not record.valid?
    assert record.errors[attribute].any? if attribute
  end
end
```

## Where to Place Emphasis

"If you have a very simple model layer, but your UI is complex, then you should indeed be system-test heavy, and model-test light! This is not a sin."

Let the design tell you where to test:
- Complex models → heavy model tests
- Simple controllers → may not need dedicated tests if system tests cover them
- Complex UI with JavaScript → more system/integration tests
- Little JavaScript → integration tests are the sweet spot

## What NOT to Test

- Don't test Rails itself
- Don't test simple delegations
- Don't test private methods
- Don't test implementation details
- Don't test UI comprehensively
- Don't test what rarely breaks
- Don't test every permutation of simple CRUD

For detailed anti-patterns, read [ANTI-PATTERNS.md](ANTI-PATTERNS.md).

## Philosophy Summary

1. **Test for confidence** — write tests that give confidence the system works
2. **Avoid test-induced damage** — don't let testing drive bad design decisions
3. **Embrace the database** — tests with real data are fast enough with fixtures
4. **Trust human testing** — automated tests can't catch everything
5. **Delete brittle tests** — if a test breaks often without catching bugs, delete it
6. **Focus on value** — every test should earn its keep
7. **Backfill, don't test-first** — strive for design clarity first, add tests when happy with design
