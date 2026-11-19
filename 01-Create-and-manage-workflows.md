# 1. Configure workflow triggers and events

## 1.1 Configure workflows

---

.\
.\
.\
.\
.

---

# 1. Configure workflow triggers and events

## 1.1 Configure workflows

### Anatomy of the trigger on

The `on` block defines when the workflow runs. It accepts three forms:

```yaml
# Simple form (one event)
on: push

# List of events
on: [push, pull_request]

# Map (allows filters and settings)
on:
  push:
    branches: [main]
  pull_request:
    types: [opened, synchronize]
```

>Point of proof: when there is more than one event, the workflow runs if any of them occur (OR logic). Filters within the same event are combined using AND logic.

### Repository events

These are the most common: they react to activities in the repository.

**push**
```yaml
on:
  push:
    branches:
      - main
      - 'releases/**'
    branches-ignore:
      - 'docs/**'
    tags:
      - 'v*.*.*'
    paths:
      - 'src/**'
    paths-ignore:
      - '**.md'
```

Important rules:

- It is not possible to use `branches` and `branches-ignore` in the same event (the same applies to `tags/tags-ignore` and `paths/paths-ignore`).
- To combine inclusion and exclusion, use `!` within the same filter:

```yaml
branches:
  - 'releases/**'
  - '!releases/**-alpha'   # a ordem importa: a exclusão vem depois
```

- Branch and path filters are combined with AND: the workflow only runs if both are satisfied.
- A push that creates/deletes a branch or tag (without altering files) may not trigger path filters.






