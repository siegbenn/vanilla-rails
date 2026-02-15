---
name: kill-service-object
description: >
  Refactor a service object into a proper 37signals domain model.
  Use when asked to eliminate, refactor, or replace a service object,
  interactor, or command pattern with domain models.
argument-hint: "<path-to-service-file>"
disable-model-invocation: true
---

Refactor a service object into a proper 37signals domain model.

## Procedure

### Step 1: Understand the Service

Read the service file. Identify:
- What domain concept does it represent?
- What model(s) does it primarily operate on?
- Is it stateless or stateful?
- Does it have a `.call`, `.execute`, `.run`, or `.perform` method?

### Step 2: Choose the Right Domain Model Pattern

| Service Pattern | Domain Model Pattern |
|---|---|
| Stateless, single operation | Class method on primary model |
| Stateless, needs validations | `ActiveModel::Model` form object |
| Stateful, multi-step process | Instance-based PORO |
| Has variants with shared behavior | Nested classes with inheritance |
| Complex query logic | Query object |

### Step 3: Rename

Transform the name from verb/action to noun/concept:

| Service Name | Domain Model Name |
|---|---|
| `CreateUserService` | `User::Registration` |
| `ProcessPaymentService` | `Payment::Processing` or method on `Payment` |
| `SendNotificationService` | `Notification` (just use the model) |
| `ImportDataService` | `DataImport` or `ModelName::Importer` |
| `AuthenticateUserService` | `Authentication` |
| `GenerateReportService` | `Report::Generator` or `Report` |

### Step 4: Move the File

From: `app/services/whatever_service.rb`
To: `app/models/<appropriate_namespace>.rb`

### Step 5: Refactor the Interface

```ruby
# BEFORE: Service object
class CreateProjectService
  def self.call(params, user:)
    project = Project.new(params)
    project.creator = user
    if project.save
      project.create_bucket!
      ProjectMailer.created(project).deliver_later
      { success: true, project: project }
    else
      { success: false, errors: project.errors }
    end
  end
end

# Controller
result = CreateProjectService.call(project_params, user: current_user)
if result[:success]
  redirect_to result[:project]
end

# ──────────────────────────────────────────────

# AFTER: Domain model with callbacks + CurrentAttributes
class Project < ApplicationRecord
  belongs_to :creator, class_name: "Person", default: -> { Current.person }

  include Bucketable  # after_create { create_bucket! }

  after_create_commit :notify_creator

  private
    def notify_creator
      ProjectMailer.created(self).deliver_later
    end
end

# Controller
@project = Current.account.projects.create!(project_params)
redirect_to @project
```

### Step 6: Update All Callers

Find every reference to the old service and update to the new domain model pattern. Grep for:
- The old class name
- `Service.call`, `.execute`, `.run`, `.perform`

### Step 7: Delete the Service

Remove the service file. If `app/services/` is now empty, delete the directory.

### Step 8: Verify

- Does the new code read like natural English from the caller's perspective?
- Is business logic in the model, not the controller?
- Are callbacks handling orthogonal concerns?
- Is the public API simple? (One or two method calls, not a hash of results)

## Output Format

```
## Kill Service Object: ServiceName → DomainModelName

### Analysis
- Domain concept: [what it represents]
- Primary model: [which model it operates on]
- Pattern chosen: [class method / ActiveModel / instance / nested]

### Before (Service)
[Show original service code]

### After (Domain Model)
[Show new domain model code]

### Controller Changes
[Show before/after controller code]

### Callers Updated
| File | Old Call | New Call |
|---|---|---|
| [path] | `ServiceName.call(...)` | `model.method(...)` |

### Files to Delete
- [service file path]
- [app/services/ directory if empty]
```
