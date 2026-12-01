# 1. Interpreting workflow behavior and outcomes

## 1.1 Identify triggers and effects in workflows from configuration and log records.
## 1.2 Diagnose failed workflow executions using logs and execution history.
## 1.3 Expand and interpret YAML anchors, aliases, and merged mappings when analyzing workflow configuration.
## 1.4 Interpret matrix expansions, correlate job names to matrix axes, analyze failures across variants, and selectively re-execute individual matrix jobs.

# 2. Accessing workflow artifacts and logs

## 2.1 Locate workflows, logs, and artifacts in the user interface and via the API.
## 2.2 Download and manage workflow artifacts.

# 3. Using and managing workflow templates

## 3.1 Consume reusable and organization-level workflows
## 3.2 Consume non-public organization workflow templates
## 3.3 Use initial workflows (public and private/non-public templates); customize and adapt; distinguish from reusable workflows and composite actions
## 3.4 Differentiate initial workflows (copy scaffold, independent after creation) versus reusable workflows (central version definition invoked via workflow_call) versus composite actions (encapsulated step logic)
## 3.5 Comparison between disabling and deleting workflows

---

.\
.\
.\
.\
;

---

# 1. Interpreting workflow behavior and outcomes

## 1.1 Identify triggers and effects in workflows from configuration and log records.

### 1.1.1 Identifying Triggers and effects from the Configuration

**Triggers**

In the workflow configuration, triggers are defined by the `on` field. By analyzing this field, you can determine which events can trigger execution.

Example configuration:

```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    types: [ opened, synchronize ]
  workflow_dispatch:
```

Meaning: This workflow can be triggered by three situations: ① push to the main branch; ② creation or update of a PR; ③ manual user trigger.

When troubleshooting, first check the `on` field to confirm if the type of event you expect is included and if there are any conditional restrictions (such as branch filters, types).

**effects**

### 1.1.2 Checking Effects from Logs and Execution History


## 1.3 Expand and interpret YAML anchors, aliases, and merged mappings when analyzing workflow configuration.

## 1.4 Interpret matrix expansions, correlate job names to matrix axes, analyze failures across variants, and selectively re-execute individual matrix jobs.

