---
name: writebook-reference
description: >
  Reference codebase from 37signals' Writebook application showing real-world
  implementation of vanilla Rails patterns. Auto-invoke when user asks for concrete
  examples from a real 37signals codebase, wants to see how 37signals implements
  a specific pattern, or says "show me how Writebook does it" or "show me a real
  example." Do NOT load by default — only when explicit reference examples are needed,
  as the XML source is large.
---

# Writebook Reference Codebase

## About Writebook

Writebook is a 37signals application for publishing books and manuals on the web. It's part of the ONCE suite — software you buy once and host yourself. The codebase is a textbook example of vanilla Rails architecture.

## How to Use This Reference

The full Writebook codebase is available in the project knowledge as `writebook-minimal-repomix-output.xml`. This file contains all models, controllers, concerns, helpers, jobs, mailers, and configuration — everything except migrations, views/assets, and tests (which were removed to reduce size).

**When to read the reference:**
- User asks "how does 37signals actually implement X?"
- You need a concrete example of a pattern described in the skill files
- User wants to see real production code, not abstract examples
- You're unsure how a pattern works in practice

**How to search it:**
The XML file uses `<file path="...">` tags for each source file. Search by:
- File path: `app/models/book.rb`, `app/controllers/books_controller.rb`
- Class name: `class Book`, `class FirstRun`
- Pattern: `include Concern`, `has_many`, `delegated_type`
- Method name: specific domain methods

## Key Writebook Patterns Worth Studying

### Domain Models (POROs)

- **`FirstRun`** — Class method pattern for app initialization. Creates account and admin user in one call.
- **`DemoContent`** — Class method pattern for seeding demo data. Loads markdown files as book pages.
- **`QrCodeLink`** — Value object with signed URL generation.
- **`Authentication`** — Session-based auth without Devise.

### Rich Active Record Models

- **`Book`** — Core domain model with concerns for content management.
- **`User`** — Roles, authentication, access control via concerns.
- **`Leaf`** — Content pages within books, with positioning and nesting.

### Concerns in Action

- **`Accessible`** — Shared concern for access control across models.
- **`Sluggable`** — Shared concern for URL slug generation.
- **`Positioned`** — Shared concern for sortable records.

### Controller Patterns

- **`BooksController`** — Standard RESTful CRUD with direct model access.
- **`SessionsController`** — Authentication without service objects.
- **`FirstRunsController`** — Setup wizard calling `FirstRun.create!`.

### CurrentAttributes

- **`Current`** — Simple Current class with user and account.
- **`Authentication` concern** — Sets `Current.user` from session.

## Caveats

Writebook is a relatively small application (it's a book publishing tool). For examples of more complex patterns (screening systems, complex delegated types, factory objects, deep concern hierarchies), refer to the descriptions of Basecamp and HEY patterns in the other skill files — those come from 37signals blog posts and are authoritative even though the full source isn't available.
