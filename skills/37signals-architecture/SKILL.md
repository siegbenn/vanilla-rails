---
name: 37signals-architecture
description: >
  Core 37signals/DHH architectural philosophy for vanilla Rails development.
  Auto-invoke when making architectural decisions, discussing code organization,
  evaluating gems or libraries, debating approaches like service objects vs domain
  models, choosing between patterns, or planning a new feature's structure.
  Auto-invoke when user asks about "the 37signals way," "how would DHH do this,"
  "vanilla Rails," or references Basecamp/HEY patterns.
  Do NOT load for routine CRUD implementation where layer-specific skills suffice.
---

# 37signals Architectural Philosophy

## The Ten Principles

### 1. Vanilla Rails Is Plenty
Always start with Rails defaults and conventions. Avoid premature abstraction into services, interactors, or complex patterns. Basecamp (400 controllers, 500 models, 9+ years old) and HEY are vanilla Rails apps serving millions. Additional constructs, harnesses, and conventions on top of Rails are not needed.

### 2. Rich Domain Models, Not Anemic Data Holders
Models expose natural, domain-driven APIs. Business logic lives in models, not in service layers. The caller should never need to know about internal complexity. `recording.incinerate` is preferred over `IncinerationService.execute(recording)`.

### 3. Concerns for Organized Code
Concerns are structured writing — subheadings in a larger argument. They must represent genuine domain traits ("acts as" / "has trait" semantics). They enhance but do not replace good object-oriented design.

### 4. Active Record: Persistence and Domain Logic Together
Don't fight Active Record by separating persistence from domain logic. Embrace associations, scopes, callbacks, delegated types, and STI. The question isn't "how to isolate persistence" — it's "why would you?"

### 5. Controllers Access Models Directly
No intermediary services, interactors, or application layers. Simple CRUD uses direct Active Record access. Business operations call expressive domain methods on models.

### 6. Callbacks + CurrentAttributes for Orthogonal Concerns
Use callbacks for auditing, tracking, and companion record creation. CurrentAttributes provides request-level context transparently. The combination enables seamless operations where `projects.create!` handles everything automatically.

### 7. Domain-Driven Boldness
Don't be aseptic with naming. A person `deceases`, an account `terminates`, a petition goes through `clearance`. Use a dictionary. Bold, expressive naming makes code clearer and more memorable.

### 8. Fractal Code Quality
Good code is a fractal: the same qualities recur at every level of abstraction. Every jump should have one responsibility, one level of abstraction, with domain-driven names and hidden details. Four essential qualities: domain-driven, encapsulated, cohesive, symmetric.

### 9. No One Paradigm
Software development benefits from nuance, not maximalist positions. "Never use callbacks" or "always use services" are harmful dogma. Every choice comes with tradeoffs. Rails embraces sharp knives — powerful tools that can cut both ways.

### 10. Partials-First Views
Use partials for view composition, helpers for simple formatting, presenters only when helpers call other helpers. Never ViewComponents. Vanilla CSS with no build step.

## Decision Trees

For specific decision frameworks (when to extract, when to use callbacks vs factories, class extraction criteria), read [DECISION-TREES.md](DECISION-TREES.md).

## Naming and Language Guide

For detailed naming conventions, domain language patterns, and the boldness philosophy, read [NAMING-AND-LANGUAGE.md](NAMING-AND-LANGUAGE.md).

## The Scale Evidence

These are not theoretical principles. They're production-proven in:
- **Basecamp**: 400 controllers, 500 models, 9+ years, millions of users
- **HEY**: Complex email system, millions of users, vanilla Rails
- **ONCE/Campfire**: Modern, #nobuild, vanilla CSS, minimal JavaScript

Jorge Manrubia: "37signals' code is the best I've seen in my career. In particular, it is the best incarnation of DDD principles I've seen, even if it doesn't use most of its building blocks."

## What This Approach Won't Do

It won't prevent you from having to know how to write software — no alternative will. These patterns don't replace the need to design your system properly. Active Record doesn't help you design well if you don't know how. Concerns can cause trouble when misused. Callbacks are sharp knives.

But with experience and judgment, this approach produces maintainable, evolvable, large-scale Rails applications. It brings you back to happy territory.
