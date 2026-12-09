# 1. Interpret workflow behavior and results

## 1.1 Identify workflow triggers and their effects from workflow configuration and logs.
## 1.2 Troubleshoot failed workflow runs using logs and run history.
## 1.3 Expand and interpret YAML anchors, aliases, and merge mappings when analyzing workflow configuration.
## 1.4 Interpret matrix expansions, correlate job names with matrix axes, analyze failures across matrix variants, and selectively rerun individual matrix jobs.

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

# 1. Interpret workflow behavior and results

## 1.1 Identify workflow triggers and their effects from workflow configuration and logs.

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

The Effect is the system's consequent response to the triggering event. While the Trigger is in the `on:` field, the Effect is declared in the execution structure: `jobs:`, `steps:`, `run:` / `uses:`.

- Macro level: jobs:

The jobs: block is the first layer of the effect. Each job declares a unit of work that will be executed when the trigger occurs.

```yaml
on:
  push:
    branches: [ main ]

jobs:
  build:              # ← job = efeito de 1ª camada
    runs-on: ubuntu-latest
    steps:
      - run: npm ci
      - run: npm test
```

The `build` method only exists because `on: push` triggered it.

The job name, its dependencies (`needs:`), and conditions (`if:`) define which effects will be executed and in what order.

- Micro level: steps: with run: and uses:

Within each job, the steps are the concrete effects — the actual operations performed.

| Field | Meaning as an Effect |
|---|---|
| `run:` | Executes a shell command (direct effect, e.g., `npm test`) |
| `uses:` | Invokes a reusable Action (delegated effect, e.g., `actions/checkout@v4`) |
| `with:` | Input parameters of the effect |
| `env:` | Environment variables that condition the effect |
| `if:` | Condition that decides **if** the effect will be executed |
| `needs:` | Dependency that defines **when** the effect will be executed |

- Output Effects:

The effect is not just about "executing"—it's also about producing a result. The outputs fields (in the job or step) declare the data that the effect generates for later use.

```yaml
jobs:
  build:
    outputs:
      version: ${{ steps.meta.outputs.version }}   # efeito → saída declarada
    steps:
      - id: meta
        run: echo "version=1.0.0" >> $GITHUB_OUTPUT
```

- How to Identify the Effect in Practice (Step-by-Step)
   - Locate the `on`: → confirm which event triggers it.
   - Go down to `jobs`: → each job is a first-layer effect.
   - For each job, read `needs` and `if`: → this defines the order and conditions of the effects.
   - Within the job, expand `steps`: → each `run` or `uses` is a concrete effect.
   - Check `outputs` and `with`: → identify the effect's inputs and outputs.
   - Pay attention to `strategy` / `matrix`: → the effect can be multiplied into several variants (see topic 1.4).

## 1.2 Troubleshoot failed workflow runs using logs and run history.

### 1.2.1 Overview

<p align="justify">This study topic covers how to diagnose GitHub Actions failures by systematically reading logs and reconstructing what happened across run attempts and historical runs. The core skill is distinguishing a real, reproducible failure from a transient infrastructure issue or flake, and knowing when a failure is actually an access/configuration problem rather than a code problem.</p>

### 1.2.2 Understanding workflow runs

A workflow run is an instance of a workflow execution triggered by an event.

For example, consider this workflow:

```yaml
name: Java CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Build
        run: ./gradlew build
```

When a developer pushes code to main, GitHub Actions creates a new workflow run.

The execution hierarchy is:

<img width="950" height="394" alt="Screenshot from 2026-12-09 11-49-18" src="https://github.com/user-attachments/assets/b512be1a-e3e2-405f-aedb-acf82bcd5d8e" />

Important: A workflow run can contain multiple jobs, and each job can contain multiple steps. Logs are available at different levels of execution.


## 1.3 Expand and interpret YAML anchors, aliases, and merge mappings when analyzing workflow configuration.

## 1.4 Interpret matrix expansions, correlate job names with matrix axes, analyze failures across matrix variants, and selectively rerun individual matrix jobs.

