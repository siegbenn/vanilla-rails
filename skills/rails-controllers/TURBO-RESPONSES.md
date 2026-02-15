# Turbo Integration Patterns

> Synthesized from: "Building Basecamp Project Stacks with Hotwire", views-claude-md.md

## The Philosophy

At 37signals, teams of two (one designer, one programmer) ship features in 6 weeks or less. Working full stack with progressive enhancement via Hotwire is crucial to maintaining this productivity.

"With 37 lines of Javascript and a few lines of Turbo Stream Ruby code we added a rich and responsive UX on top of an existing legacy Javascript drag-and-drop sorting system without adding any complexity to it."

## Progressive Enhancement with Turbo Streams

Turbo Stream responses as one-liner additions to existing behavior. Re-use server-side partials — no duplication between initial render and dynamic update:

```erb
<%# buckets/pins/positions/create.turbo_stream.erb %>

<%# Replace the project with the new stack when forming a stack %>
<%= turbo_stream.replace dom_id(@parent.bucket), partial: "stacks/stack",
      locals: { bucket: @stack.bucket } if should_form_new_stack? %>

<%# Update the stack's project counter %>
<%= turbo_stream.replace dom_id(@stack), partial: "stacks/stack",
      locals: { bucket: @stack.bucket } if @stack %>

<%# Append unstacked project to main list %>
<%= turbo_stream.append :pinned_buckets, partial: "projects/project",
      locals: { bucket: @bucket_pin.bucket } if @bucket_pin.moved_out_of_parent? %>
```

Key insight: each line re-uses the same partial that renders the initial page. One source of truth.

## Turbo Stream Actions

### Append to a list
```erb
<%= turbo_stream.append "resources" do %>
  <%= render @resource %>
<% end %>
```

### Replace an element
```erb
<%= turbo_stream.replace dom_id(@resource), partial: "resources/resource",
      locals: { resource: @resource } %>
```

### Remove an element
```erb
<%= turbo_stream.remove dom_id(@stack) %>
```

### Update content
```erb
<%= turbo_stream.update :stack_modal, html: "" %>
<%= turbo_stream.update "flash" do %>
  <%= render "shared/flash", message: "Resource created" %>
<% end %>
```

## Turbo Frames for Inline Navigation

Turbo Frames scope navigation to a specific region of the page:

```erb
<%# projects/index.html.erb %>
<%= turbo_frame_tag :stack_modal %>

<%# stacks/_stack.html.erb %>
<%= link_to stack_path(bucket), data: { turbo_frame: :stack_modal } %>
```

### Inline Editing with Frames

```erb
<%# stacks/show.html.erb %>
<%= turbo_frame_tag dom_id(@bucket.stack, :header) do %>
  <%= link_to @bucket.name, edit_stack_path(@bucket) %>
<% end %>

<%# stacks/edit.html.erb %>
<%= turbo_frame_tag dom_id(@bucket.stack, :header) do %>
  <%= form_with model: @bucket.stack, url: stack_path(@bucket) do |form| %>
    <%= form.text_field :name, required: true, maxlength: 100 %>
    <%= form.submit "Save" %>
    <%= link_to "Never mind", stack_path(@bucket) %>
  <% end %>
<% end %>
```

## Stimulus Controllers

Keep Stimulus controllers minimal. Post to Rails endpoints and let Turbo handle the response:

```javascript
import { Controller } from "@hotwired/stimulus"
import { request } from "../helpers/request_helpers"

export default class extends Controller {
  static targets = ["project"]

  setupDraggedElement(event) {
    event.dataTransfer.setData("text/plain", event.target.id)
  }

  acceptDrop(event) {
    if (this.element === event.target) {
      const element = this.#getDraggedElement(event)
      this.#unstackProject(element)
    }
  }

  // Private

  #getDraggedElement(event) {
    const draggedElementId = event.dataTransfer.getData("text/plain")
    return this.projectTargets.find(target => target.id === draggedElementId)
  }

  #unstackProject(element) {
    this.#postUpdate(element.dataset.url)
    element.remove()
  }

  #postUpdate(url) {
    const body = new FormData()
    body.append("parent_id", "root")
    body.append("position", "bottom")
    request.post(url, { body })
  }
}
```

Stimulus data attributes in views:
```erb
<bc-modal data-controller="stack" data-action="drop->stack#acceptDrop">
  <%= render partial: "stacks/project", collection: @stack.buckets %>
</bc-modal>

<article data-stack-target="project" data-action="dragstart->stack#setupDraggedElement">
  <%# project content %>
</article>
```

## Broadcast Patterns for Real-Time Updates

```erb
<%= turbo_stream_from @resource %>
<%= turbo_stream_from [current_user, "notifications"] %>
```

## Controller Testing for Turbo

```ruby
class ResourcesControllerTest < ActionDispatch::IntegrationTest
  test "creates resource via turbo stream" do
    sign_in_as users(:member)

    assert_difference "Resource.count" do
      post resources_url(format: :turbo_stream), params: {
        resource: { name: "New Resource" }
      }
    end

    assert_response :success
    assert_match /turbo-stream.*append/, response.body
  end
end
```

## Key Principles

1. **Progressive enhancement** — start with standard HTML, layer Turbo on top
2. **Re-use partials** — Turbo Stream responses render the same partials as initial page loads
3. **Minimal JavaScript** — Stimulus controllers are small, focused, and post to Rails endpoints
4. **Server-side rendering** — the server decides what to update, not the client
5. **No client-side state management** — Rails manages all state
