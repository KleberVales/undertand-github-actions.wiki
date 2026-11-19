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






