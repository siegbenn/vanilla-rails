# Vanilla Rails

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill set that teaches coding agents the 37signals way of building Rails applications — rich domain models, thin controllers, partials-first views, and zero service objects.

Distilled from DHH's writing, Jorge Manrubia's blog posts, and patterns found in production at Basecamp, HEY, Campfire, and Writebook.

## Why

Coding agents love to generate service objects, interactors, and other abstractions that fight Rails instead of using it. This plugin corrects that instinct. It gives Claude Code deep context on how 37signals builds software so that generated code follows vanilla Rails conventions instead of inventing its own.

## Install

```sh
claude install-skill https://github.com/siegbenn/vanilla-rails
```

## What's Inside

### Core Philosophy

The plugin is built on 10 principles from 37signals:

1. **Vanilla Rails is plenty** — no additional architectural constructs needed
2. **Rich domain models** — not anemic data holders
3. **Concerns for organized code** — structured writing, not code dumping
4. **Active Record embraces persistence + domain logic** — no repository pattern
5. **Controllers access models directly** — no service layer in between
6. **Callbacks + CurrentAttributes** — for orthogonal concerns like auditing and tracking
7. **Domain-driven boldness in naming** — `Person::Tombstonable`, not `SoftDeleteService`
8. **Fractal code quality** — same qualities at every level of abstraction
9. **No one paradigm** — nuance over dogma
10. **Partials-first views** — no ViewComponents

### Skills

**Reference guides** loaded as context when you invoke them:

| Skill | What it covers |
|---|---|
| `37signals-architecture` | Core principles, decision trees, naming philosophy |
| `rails-models` | Rich models, concerns, callbacks, CurrentAttributes, domain POROs |
| `rails-controllers` | Thin controllers, RESTful design, Turbo responses |
| `rails-views` | Partials, helpers, presenters, vanilla CSS patterns |
| `rails-testing` | Design-first testing, fixtures over factories, anti-patterns |
| `writebook-reference` | Concrete examples from the Writebook codebase |

**Action skills** that perform specific tasks:

| Skill | What it does |
|---|---|
| `new-feature` | Plan and implement a feature the 37signals way |
| `kill-service-object` | Refactor a service object into a proper domain model |
| `extract-concern` | Extract a concern with proper validation criteria |
| `audit-architecture` | Score your app 0-100 against 37signals patterns |
| `review-controller` | Review a controller against the rubric |
| `review-model` | Review a model against the rubric |
| `review-views` | Review views against the rubric |
| `review-tests` | Review tests against the rubric |

### Agents

Two read-only agents for deeper analysis:

- **architecture-reviewer** — Scans your entire app and produces a scored report with a prioritized refactoring roadmap
- **refactor-planner** — Produces step-by-step refactoring plans with before/after code for specific files

## The Short Version

If it can be a model method, make it a model method. If the model is getting large, extract a concern that represents a genuine domain trait. If the concern needs to delegate to something complex, put a PORO in `app/models/`. Name everything after what it *is*, not what it *does*. Test with fixtures and real databases. Use partials, not ViewComponents. Trust Rails.

## Anti-Patterns This Plugin Fights

- `app/services/` directory
- Service objects, interactors, commands, use cases
- FactoryBot over fixtures
- Mocking the database
- ViewComponents over partials
- Repository pattern wrapping Active Record
- Gems that replace Rails conventions (Dry-rb, Trailblazer, Interactor)
- Generic naming (`process`, `handle`, `execute`, `Manager`, `Service`)

## Sources

- [DHH on Writing Software Well](https://www.youtube.com/playlist?list=PL9wALaIpe0Py6E_oHCgTrD6FvFETwJLlx)
- [Jorge Manrubia's blog](https://dev.37signals.com/)
- [Writebook source code](https://github.com/basecamp/writebook)
- [On Writing Software Well (37signals)](https://dev.37signals.com/on-writing-software-well/)
- [Vanilla Rails](https://dev.37signals.com/vanilla-rails/)

## License

MIT
