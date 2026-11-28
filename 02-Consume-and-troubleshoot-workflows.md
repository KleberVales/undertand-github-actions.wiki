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

This section teaches you how to read a GitHub Actions workflow file to determine **what causes it to run** (trigger) and **what it does when it runs** (effect), then verify those expectations against actual execution logs.

### Core Principle

Every workflow file has two distinct halves you must analyze separately:

| Configuration Section | Answers the Question |
|---|---|
| `on:` | **Trigger** — What event starts this workflow? |
| `jobs:` / `steps:` | **Effect** — What does the workflow actually do? |

A workflow can have perfect syntax but still be misconfigured if the trigger and effect do not align with your intent.

---

### Step 1: Read the `on:` Block to Identify Triggers

The `on` key defines the events that cause the workflow to execute . Common trigger types include:

| Trigger | Meaning |
|---|---|
| `push` | Runs when commits are pushed to specified branches |
| `pull_request` | Runs when PRs are opened, updated, or reopened |
| `workflow_dispatch` | Manual trigger via UI or API |
| `schedule` | Cron-based timed execution |
| `repository_dispatch` | External system webhook |

**Example configuration:**

```yaml
on:
  push:
    branches: [main]
  pull_request:
    types: [opened, synchronize]
  workflow_dispatch:
```

**Interpretation:** This workflow runs automatically on pushes to `main`, on new or updated pull requests, and can be manually triggered by a user .

#### Filters Narrow the Trigger

Branch and path filters refine when the workflow actually fires. If you define both `branches` and `paths`, **both** must be satisfied for the workflow to run .

```yaml
on:
  push:
    branches: [releases/**]
    paths:
      - 'src/**'
      - '!src/docs/**'
```

This runs only on pushes to branches matching `releases/**` that also change files under `src/` while excluding `src/docs/` .

---

### Step 2: Read `jobs:` and `steps:` to Identify Effects

The `jobs` block defines **what the workflow does**. Each job runs on a runner and contains sequential steps .

**Example configuration:**

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: npm ci
      - name: Run tests
        run: npm test
```

**Interpretation:** The workflow checks out the repository, installs dependencies, and runs the test suite on an Ubuntu runner .

#### Key Effect Modifiers

| Element | Effect on Execution |
|---|---|
| `if:` | Step or job runs only when condition is true |
| `env:` | Sets environment variables available to steps |
| `continue-on-error:` | Allows workflow to proceed even if step fails |
| `needs:` | Creates dependency between jobs (sequential execution) |

---

### Step 3: Verify Triggers from Log Records

Once a workflow has run, you can confirm the actual trigger from the execution record. There are three reliable methods.

#### Method A: Actions UI Summary

In the repository's **Actions** tab, select the workflow run. The event type (e.g., `push`, `pull_request`, `workflow_dispatch`) appears at the top of the run summary .

#### Method B: `github.event_name` Context Variable

GitHub exposes the triggering event name inside the workflow runtime. You can print it for debugging :

```yaml
- name: Show event trigger
  run: echo "Triggered by ${{ github.event_name }}"
```

This produces output like `Triggered by push` in the job logs, providing definitive confirmation.

#### Method C: Infer from Repository Activity

If you cannot access the run directly, correlate timestamps and repository events :

| Observed Activity | Likely Trigger |
|---|---|
| New commit on `main` at the time of the run | `push` |
| PR opened or updated just before the run | `pull_request` |
| Contributor clicked "Run workflow" | `workflow_dispatch` |
| Run occurred at a fixed time (e.g., 03:17 UTC daily) | `schedule` |
| External service called after deployment | `repository_dispatch` |

---

### Step 4: Correlate Configuration Effect with Log Evidence

The logs reveal whether the workflow actually performed its intended effect. Compare the `jobs` and `steps` in the configuration with the executed steps in the log viewer.

**In the Actions run page:**

1. Expand each job and step.
2. Failed steps appear with red indicators and expanded error output .
3. Look for the step name from your configuration (e.g., "Run tests") and confirm it executed.

**Example log evidence for the configuration above:**

```
Run npm test
> project@1.0.0 test
> jest --coverage
PASS  src/utils.test.js
```

This confirms the `run: npm test` step from the configuration actually executed and produced the expected test run.

**If a configured step does not appear in the logs,** the step's `if:` condition likely evaluated to false, or an earlier step failed and prevented subsequent steps from running (unless `continue-on-error` was set).

## 1.2 Diagnose failed workflow executions using logs and execution history.
## 1.3 Expand and interpret YAML anchors, aliases, and merged mappings when analyzing workflow configuration.
## 1.4 Interpret matrix expansions, correlate job names to matrix axes, analyze failures across variants, and selectively re-execute individual matrix jobs.

