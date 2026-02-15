# Presenter Objects

> Synthesized from: rails-view-architecture-guide.md, DHH's ViewComponent commentary, views-claude-md.md

## When to Create a Presenter

The trigger is clear: **when helper methods start calling other helper methods.**

Other indicators:
- Complex view logic spanning multiple objects
- Need to encapsulate view-specific calculations
- Want to test view logic in isolation (without testing HTML)
- A view needs to combine data from several domain objects

## Presenter Design Rules

### Rule 1: NEVER Generate HTML

```ruby
# ❌ BAD: Presenter generating HTML
class BookPresenter
  def author_links
    @book.authors.map { |a| "<a href='/authors/#{a.id}'>#{a.name}</a>" }.join(", ")
  end
end

# ✅ GOOD: Presenter returning data
class BookPresenter
  def formatted_author_list
    @book.authors.map(&:display_name).to_sentence
  end
end
```

### Rule 2: NEVER Call Render

```ruby
# ❌ BAD: Presenter calling render
class BookPresenter
  def render_actions
    render partial: "books/actions", locals: { book: @book }
  end
end

# ✅ GOOD: Presenter returning data that views render
class BookPresenter
  def available_actions
    actions = [:read, :bookmark]
    actions << :edit if @current_user.can_edit?(@book)
    actions
  end
end

# View decides how to render:
<% @book_presenter.available_actions.each do |action| %>
  <%= render "books/actions/#{action}", book: @book %>
<% end %>
```

### Rule 3: Return Data, Not Markup

Presenters prepare data. Views decide presentation. This separation keeps presenters testable and views flexible.

## Where Presenters Live

- `app/models/` — if you have just a few
- `app/presenters/` — if you have many

Name them descriptively: `BookPresenter`, `DashboardPresenter`, `BookDashboardPresenter`

## Implementation Patterns

### Simple Presenter

```ruby
class BookPresenter
  def initialize(book, current_user)
    @book = book
    @current_user = current_user
  end

  def reading_progress_percentage
    return 0 unless current_reading
    (current_reading.current_page.to_f / @book.total_pages * 100).round
  end

  def formatted_author_list
    @book.authors.map(&:display_name).to_sentence
  end

  def available_actions
    actions = [:read, :bookmark]
    actions << :edit if @current_user.can_edit?(@book)
    actions << :delete if @current_user.owns?(@book)
    actions
  end

  private
    def current_reading
      @current_reading ||= @current_user.readings.find_by(book: @book)
    end
end
```

### Dashboard Presenter

```ruby
class BookDashboardPresenter
  def initialize(user)
    @user = user
  end

  def books_by_reading_status
    @user.readings.includes(:book).group_by(&:status).transform_values do |readings|
      readings.map(&:book)
    end
  end

  def reading_streak_days
    last_read_dates = @user.reading_sessions
                           .order(date: :desc)
                           .limit(30)
                           .pluck(:date)
    calculate_streak(last_read_dates)
  end

  def recommendations
    RecommendationEngine.new(@user).books.limit(5)
  end

  private
    def calculate_streak(dates)
      # Implementation details
    end
end
```

### Controller and View Usage

```ruby
# Controller — instantiate presenter
class DashboardController < ApplicationController
  def show
    @dashboard = BookDashboardPresenter.new(current_user)
  end
end

# View — use presenter's data
<% @dashboard.books_by_reading_status.each do |status, books| %>
  <section>
    <h3><%= status.humanize %></h3>
    <%= render books %>
  </section>
<% end %>

<p>Reading streak: <%= @dashboard.reading_streak_days %> days</p>
```

## Testing Presenters

Test presenters like models — they're plain Ruby objects:

```ruby
class BookPresenterTest < ActiveSupport::TestCase
  test "calculates reading progress" do
    book = books(:long_novel)
    user = users(:avid_reader)

    presenter = BookPresenter.new(book, user)

    assert_equal 45, presenter.reading_progress_percentage
  end

  test "includes edit action for book owner" do
    book = books(:owned_book)
    owner = users(:book_owner)

    presenter = BookPresenter.new(book, owner)

    assert_includes presenter.available_actions, :edit
  end
end
```

## The Escalation Path

1. **Start with a partial** — most view complexity is just HTML organization
2. **Add a helper** — for simple formatting needs
3. **Notice helpers calling helpers** — that's the trigger
4. **Extract to a presenter** — move the complex logic, return data
5. **Keep the view simple** — it consumes presenter data and renders HTML
