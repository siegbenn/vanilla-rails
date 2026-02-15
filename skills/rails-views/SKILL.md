---
name: rails-views
description: >
  Partials-first view architecture following 37signals methodology for Ruby on Rails.
  Auto-invoke when creating, editing, reviewing, or discussing views, partials, helpers,
  presenters, layouts, ERB templates, Turbo Frames, Turbo Streams, Stimulus controllers,
  CSS organization, or frontend patterns. Auto-invoke when user mentions ViewComponents
  (to redirect away from that pattern), view composition, or "helpers calling helpers"
  (the presenter trigger). Do NOT load for model or controller work unless view
  rendering questions arise.
---

# Rails Views — 37signals Architecture

## The Hierarchy of Tools

1. **Partials** — primary tool for everything. Start here always.
2. **Helpers** — simple, stateless formatting only. No state, no calling other helpers.
3. **Presenters** — only when helpers start calling other helpers.
4. **Never ViewComponents** — "We do not use ViewComponents at 37signals, and have no plans to do so." — DHH

## Partials

Partials are the primary mechanism for view composition. Break large views into logical partials. One partial per distinct UI component.

### Naming Conventions
```
_resource.html.erb       # Single object partial
_resources.html.erb      # Collection wrapper
_form.html.erb           # Form partial
_search.html.erb         # Feature-specific partial
```

### Rendering Patterns
```erb
<%# Single object — uses convention to find partial %>
<%= render @resource %>
<%= render "resource", resource: @resource %>

<%# Collections — renders _resource.html.erb for each %>
<%= render @resources %>
<%= render partial: "resource", collection: @resources %>

<%# With locals %>
<%= render "shared/header", title: @page_title %>

<%# Polymorphic rendering with delegated types %>
<%= render bucket.to_bucketable_partial_path, bucket: bucket %>
```

### Partial Organization Rules
- Break large views into logical partials
- One partial per distinct UI component
- Share partials in `app/views/shared/` when truly reusable
- Keep partials focused and single-purpose
- Use collection rendering (`<%= render @resources %>`) for performance

## Helpers

Simple formatting only. Stateless. Single-purpose. No calling other helpers.

```ruby
# app/helpers/application_helper.rb
module ApplicationHelper
  def format_date(date)
    date&.strftime("%B %d, %Y")
  end

  def format_currency(amount)
    number_to_currency(amount)
  end

  def admin_badge_if(condition)
    tag.span("Admin", class: "badge") if condition
  end
end

# app/helpers/books_helper.rb
module BooksHelper
  def book_cover_image(book, size: :medium)
    if book.cover.attached?
      image_tag book.cover.variant(size), alt: book.title
    else
      image_tag "book-placeholder.png", alt: "No cover available"
    end
  end

  def reading_status_badge(book, user)
    if reading = user.readings.find_by(book: book)
      content_tag :span, reading.status.humanize,
                  class: "badge badge-#{reading.status}"
    end
  end
end
```

## The Presenter Trigger

**"If you have helper methods that call other helper methods, you may benefit from a presenter object."** — DHH

This is the key indicator. When you see:
```ruby
# BAD: Helpers calling helpers — time for a presenter
def complex_resource_display(resource)
  content_tag :div, class: resource_wrapper_class(resource) do
    resource_header(resource) + resource_body(resource)
  end
end
```

### Presenter Rules

1. Live in `app/models/` (or `app/presenters/` if you have many)
2. **NEVER** generate HTML or call `render`
3. Return data/strings that views consume
4. Name descriptively: `BookPresenter`, `DashboardPresenter`
5. Instantiate in the controller, use in the view

```ruby
# app/models/book_presenter.rb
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

# In controller
@book_presenter = BookPresenter.new(@book, current_user)

# In view
<%= @book_presenter.formatted_author_list %>
<% @book_presenter.available_actions.each do |action| %>
  <%= render "books/actions/#{action}", book: @book %>
<% end %>
```

For full presenter patterns, read [PRESENTERS.md](PRESENTERS.md).

## When to Use Each Tool

| Tool | When |
|---|---|
| **Partials** | Breaking up large views, reusable UI components, shared view code |
| **Helpers** | Simple formatting (dates, numbers, strings), single-purpose utilities, stateless methods |
| **Presenters** | Complex view logic involving multiple objects, helpers calling helpers, view-specific calculations |
| **ViewComponents** | **NEVER** — use partials instead |

## Forms

```erb
<%= form_with model: @resource do |form| %>
  <div class="field">
    <%= form.label :name %>
    <%= form.text_field :name, class: "input" %>
  </div>
  <%= form.submit class: "btn btn--primary" %>
<% end %>
```

## CSS Organization

37signals uses vanilla CSS with no preprocessors or frameworks. The Campfire approach:

```
app/assets/stylesheets/
  application.css           # Manifest and custom properties
  base.css                  # Reset and defaults
  components/               # Component styles
    buttons.css
    forms.css
  utilities.css             # Utility classes
```

For modern CSS patterns (oklch colors, custom properties as APIs, :has() selectors, responsive design without viewport queries), read [CSS-PATTERNS.md](CSS-PATTERNS.md).

## Semantic HTML

```erb
<nav aria-label="Main">
  <ul>
    <li><%= link_to "Home", root_path %></li>
  </ul>
</nav>

<%= form_with model: @resource do |form| %>
  <fieldset>
    <legend>User Information</legend>
    <%# fields %>
  </fieldset>
<% end %>
```

## Performance

- Use `<%= render collection: @resources %>` for collections (faster than looping)
- Leverage fragment caching for expensive partials
- Lazy load images and non-critical assets
- Never run database queries in views — load data in controllers

## Anti-Patterns

1. **ViewComponents** — don't add component frameworks
2. **HTML in helpers/presenters** — keep HTML in views only
3. **Complex ERB logic** — extract to presenters
4. **Inline styles** — use CSS classes
5. **Database queries in views** — load data in controllers
6. **JavaScript in ERB** — use Stimulus controllers
7. **Helpers calling helpers** — extract to presenters
