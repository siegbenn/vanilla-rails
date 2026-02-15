# Decision Trees

> Practical frameworks for making architectural decisions the 37signals way.

## "Where Does This Logic Go?"

```
Is it a simple CRUD operation?
├── YES → Direct Active Record in controller
│         @project = Current.account.projects.create!(params)
│
└── NO → Is it a single model's responsibility?
    ├── YES → Method on the model
    │         @contact.designate_to(@box)
    │
    └── NO → Does it span multiple models?
        ├── YES → Is it complex enough to warrant its own class?
        │   ├── YES → PORO in app/models/ (namespaced under primary model)
        │   │         Account::Closing::Purging.new(account).run
        │   │
        │   └── NO → Method on primary model, touching others internally
        │             @recording.copy_to(destination_bucket)
        │
        └── NO → It's probably simpler than you think. Start with the model.
```

## "Should I Extract a Concern?"

```
Does this group of methods represent a distinct domain role or trait?
├── NO → Keep methods on the model. Don't extract for size alone.
│
└── YES → Can you describe it as "Model acts as X" or "Model has trait X"?
    ├── NO → It's probably an arbitrary grouping. Don't extract.
    │
    └── YES → Does it group ONLY things that belong together?
        │     (associations + callbacks + scopes + methods for ONE responsibility)
        │
        ├── NO → Split into multiple concerns, each with one trait.
        │
        └── YES → Extract the concern.
              │
              ├── Used by only this model?
              │   → app/models/<model_name>/<concern_name>.rb
              │
              └── Used by multiple models?
                  → app/models/concerns/<concern_name>.rb
```

## "Should I Extract a Class (PORO)?"

```
Is the operation complex with multiple steps?
├── NO → Keep it as a method on the model (possibly in a concern).
│
└── YES → Does it have "an independent center of gravity"?
    │     (Could it stand alone as a meaningful domain concept?)
    │
    ├── NO → Keep it in a concern. Concerns don't need independent gravity.
    │
    └── YES → Extract to a PORO in app/models/.
              │
              ├── Name it after what it IS (noun), not what it DOES (verb).
              │   ✅ Recording::Incineration
              │   ❌ IncinerationService
              │
              ├── Does the concern provide the public door?
              │   → Keep the concern, have it delegate to the PORO.
              │     recording.incinerate → Recording::Incineration.new(self).run
              │
              └── Does the operation have variants?
                  → Use inheritance under a namespace.
                    Account::Closing::Purging < Account::Closing::Base
                    Account::Closing::Incineration < Account::Closing::Base
```

## "Should I Use a Callback?"

```
Is this behavior orthogonal to the main operation?
│ (auditing, tracking, companion records, default values)
│
├── YES → Is it a simple, declarative side-effect?
│   │
│   ├── YES → Use a callback.
│   │         after_create { create_bucket! unless bucket.present? }
│   │         belongs_to :creator, default: -> { Current.person }
│   │
│   └── NO → Is it complex but still orthogonal?
│       │
│       ├── YES → Use a callback that delegates to a class.
│       │         after_create_commit :relay_later
│       │
│       └── NO → Use a factory or explicit domain method.
│                 Bucket::Recorder.new(bucket).record(recordable)
│
└── NO → Is it core business logic?
    │
    ├── YES → Use an explicit domain method called from the controller.
    │         Don't hide primary business logic in callbacks.
    │
    └── NO → You probably don't need it at all.
```

## "Do I Need a Factory?"

```
Is creating this object complex enough that callbacks aren't sufficient?
│
├── NO → Use callbacks + CurrentAttributes.
│        @project = Current.account.projects.create!(params)
│        (creator, bucket, events all handled automatically)
│
└── YES → Is the complexity about composing multiple parts?
    │
    ├── YES → Use a factory (a PORO that creates things).
    │         Bucket::Recorder.new(bucket).record(recordable, children:, parent:)
    │
    └── NO → Is it about transforming input?
        │
        ├── YES → Use an ActiveModel::Model form object.
        │         Project::InvitationToken::Signup.new(params)
        │
        └── NO → Use a class method on the model.
                  FirstRun.create!(user_params)
```

## "How Should I Test This?"

```
What kind of code is this?
│
├── Model / Domain Logic
│   → Unit test with real database and fixtures.
│     Test public API, not implementation details.
│
├── Controller
│   → Integration test (ActionDispatch::IntegrationTest).
│     Test full request/response cycle. Never mock.
│
├── View / UI
│   → Is it a critical user path?
│   │
│   ├── YES → Minimal system test (smoke test).
│   │         Sign in, complete primary action, verify result.
│   │
│   └── NO → Trust human testing. Skip automation.
│
├── Concern
│   → Test through the model that includes it.
│     Only test in isolation if genuinely complex.
│
└── PORO
    → Test like a model — instantiate, exercise, assert.
      Use fixtures for any AR objects it collaborates with.
```

## "Should I Add a Gem?"

```
Does Rails provide this functionality already?
├── YES → Use Rails. Don't add a gem for what Rails does.
│
└── NO → Is this a well-established, maintained gem?
    ├── NO → Write it yourself. It's probably simpler than you think.
    │
    └── YES → Does it replace a Rails convention with its own?
        ├── YES → Strongly consider not using it.
        │         (e.g., Trailblazer, Dry-rb, Interactor gem)
        │
        └── NO → Does it extend Rails naturally?
            ├── YES → Use it. (e.g., pg_search, image_processing, good_job)
            │
            └── NO → Evaluate carefully. Is the dependency worth it?
```

## "Partial, Helper, or Presenter?"

```
What kind of view logic is this?
│
├── HTML structure / layout
│   → Partial. Always start here.
│
├── Simple formatting (dates, numbers, strings)
│   → Helper method. Stateless, single-purpose.
│
├── Complex logic involving multiple objects
│   → Are helpers calling other helpers?
│   │
│   ├── YES → Extract to a Presenter.
│   │         Lives in app/models/ or app/presenters/.
│   │         Returns data, NEVER generates HTML.
│   │
│   └── NO → Can you simplify the helpers?
│       ├── YES → Keep as helpers.
│       └── NO → Extract to a Presenter.
│
└── Component with encapsulated behavior
    → Use a partial. NOT a ViewComponent.
      "We do not use ViewComponents at 37signals."
```
