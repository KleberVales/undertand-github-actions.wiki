# 1. Configure workflow triggers and events

## 1.1 Configure workflows to run on:
### 1.1.1 Scheduled
### 1.1.2 Manual
### 1.1.3 Webhook
### 1.1.4 Repository events

## 1.2 Choose the appropriate scope, permissions, and events for workflow automation.

## 1.3 Define and validate 
### 1.3.1 workflow_dispatch inputs (types, requirements, defaults) 
### 1.3.2 and pass this data to reusable workflows via workflow_call with input mapping and secrets.

# 2. Design and implement workflow structure

## 2.1 Use tasks, steps, and conditional logic.
## 2.2 Implement dependencies between tasks.
## 2.3 Use workflow commands and environment variables.

## 2.4 Use service containers (services:) 
### 2.4.1 for dependent services (databases, queues); 
### 2.4.2 configure ports, health checks, and container options.

## 2.5 Use strategy and matrix
### 2.5.1 to generate job variations (operating system, language/runtime versions); 
### 2.5.2 apply include/exclude; 
### 2.5.3 control fail-fast and max-parallel; 
### 2.5.4 optimize matrix size for cost and performance; 
### 2.5.5 consider changes in the runner image (Ubuntu 20.04 decommissioning, migration to windows-latest with Windows Server 2025).

## 2.6 Implement anchors and YAML aliases (&, * and merge <<) to reuse repeated mappings/steps in a single workflow file.

## 2.7 Use predefined contexts (github, runner, env, vars, secrets, inputs, matrix, needs, strategy, job, steps, github.event, github.ref) 
### 2.7.1 to access workflow, repository, and runtime metadata; 
### 2.7.2 understand the behavior of immutable actions and the requirements for version pinning.

## 2.8 Evaluate expressions with reference contexts ${{ }}; 
### 2.8.1 distinguish between static workflow processing versus runtime evaluation; 
### 2.8.2 prevent secret leaks in logs and expressions.

## 2.9 Leverage editor tools (GitHub Actions extension/YAML schema completion, IntelliSense metadata, validation) to efficiently create and maintain workflows.

# 3. Manage workflow execution and outputs

## 3.1 Configure caching and artifact management; 
### 3.1.1 apply retention policies via REST APIs (logs, artifacts, workflow executions) at the organization/repository level.

## 3.2 Pass data between jobs and steps (artifacts, outputs, environment files via GITHUB_ENV and GITHUB_OUTPUT, reusable workflow outputs).

## 3.3 Generate job summaries using GITHUB_STEP_SUMMARY for advanced Markdown reporting (test results, coverage, links).

## 3.4 Add workflow status badges and environment protections.

---

.\
.\
.\
.\
.

---

# 1. Configure workflow triggers and events

## 1.1 Configure workflows to run on:
### 1.1.1 Scheduled



GitHub Actions allows workflows to run automatically on a recurring basis using the `on.schedule` trigger, which relies on **5-field POSIX cron syntax** to define execution times. All schedules operate in **UTC** with no timezone support, and you can specify multiple cron entries within a single workflow to accommodate complex timing needs. Scheduled workflows run only on the **default branch**, are automatically disabled after **60 days of repository inactivity**, and may experience delays during peak load, so the minimum reliable interval is roughly **every 5 minutes**. Because GitHub does not support shortcuts like `@daily` or `@hourly`, you must write explicit cron expressions such as `0 0 * * *` for daily runs at midnight. A best practice is to pair `schedule` with `workflow_dispatch` so the workflow can also be triggered manually for testing, since waiting for the next cron interval is impractical during development. Common use cases include nightly builds, dependency audits, scheduled data syncs, and automated reports — making the `schedule` trigger an essential tool for any GitHub Actions practitioner.

## Overview

GitHub Actions allows you to trigger workflows automatically on a recurring schedule using **cron syntax**. This is ideal for tasks like nightly builds, scheduled data syncs, dependency audits, report generation, and health checks.

Scheduled workflows are defined using the `on.schedule` event with one or more cron expressions.

---

## Learning Objectives

By the end of this lesson, you will be able to:

- Explain what the `schedule` trigger does and when to use it.
- Write valid cron expressions for GitHub Actions.
- Configure a workflow to run on a schedule.
- Understand GitHub's scheduling behavior, limits, and best practices.
- Test and troubleshoot scheduled workflows.

---

## 1. What Is the `schedule` Trigger?

The `schedule` event runs a workflow at specific UTC times defined by **POSIX cron syntax**. It is commonly used for:

- Nightly builds or tests
- Scheduled backups or syncs
- Automated reports (e.g., weekly summaries)
- Periodic dependency or security scans
- Cache warm-up jobs

**Key facts:**

- Schedules use **UTC only** — no timezone support.
- You can define **multiple cron entries** in a single workflow.
- Scheduled workflows run on the **default branch** only (unless overridden by API).
- Workflows are **disabled automatically after 60 days of repository inactivity**.
- Minimum interval is effectively **every 5 minutes** (GitHub's shortest supported cron granularity in practice).

---

## 2. Cron Syntax in GitHub Actions

GitHub Actions uses a **5-field** cron format:

```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of the month (1 - 31)
│ │ │ ┌───────────── month (1 - 12 or JAN-DEC)
│ │ │ │ ┌───────────── day of the week (0 - 6 or SUN-SAT)
│ │ │ │ │
* * * * *
```

> ⚠️ **Note:** GitHub Actions does **not** support the non-standard `@yearly`, `@monthly`, `@weekly`, `@daily`, `@hourly` shortcuts that some other cron implementations allow. Use explicit fields instead.

### Common Special Characters

| Character | Meaning | Example |
|-----------|---------|---------|
| `*` | Any value | `* * * * *` = every minute |
| `,` | List of values | `0 6,18 * * *` = 6 AM and 6 PM |
| `-` | Range | `0 9-17 * * *` = hourly, 9 AM–5 PM |
| `/` | Step values | `*/15 * * * *` = every 15 minutes |

---

## 3. Basic Syntax

```yaml
name: Scheduled Workflow

on:
  schedule:
    - cron: '0 0 * * *'   # Runs daily at 00:00 UTC

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run task
        run: echo "Running scheduled job at $(date -u)"
```

---

## 4. Multiple Schedules

You can list multiple cron expressions to trigger a workflow at different times:

```yaml
on:
  schedule:
    - cron: '0 6 * * 1-5'   # Weekdays at 06:00 UTC
    - cron: '0 18 * * 0'    # Sundays at 18:00 UTC
```

Each entry is independent; the workflow runs whenever **any** schedule matches.

---

## 5. Cron Expression Examples

| Cron Expression | Meaning (UTC) |
|-----------------|----------------|
| `0 0 * * *` | Every day at midnight |
| `30 2 * * *` | Every day at 02:30 |
| `0 */6 * * *` | Every 6 hours (00:00, 06:00, 12:00, 18:00) |
| `*/15 * * * *` | Every 15 minutes |
| `0 9 * * 1` | Every Monday at 09:00 |
| `0 9 * * 1-5` | Weekdays at 09:00 |
| `0 0 1 * *` | First day of every month |
| `0 0 1 1 *` | January 1st each year |
| `0 12 * * 0` | Every Sunday at noon |

### Tip: Use Crontab Guru

[crontab.guru](https://crontab.guru) is a great tool to validate cron expressions — just remember GitHub uses UTC and 5 fields (it accepts 5-field expressions correctly).

---

## 6. Real-World Example: Nightly Build & Test

```yaml
name: Nightly Build

on:
  schedule:
    - cron: '0 3 * * *'   # 3 AM UTC every day
  workflow_dispatch:       # also allow manual run

jobs:
  nightly:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Run full test suite
        run: npm test

      - name: Upload results
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: ./test-results
```

> 💡 Adding `workflow_dispatch` lets you trigger the same workflow manually — very useful for testing a scheduled workflow without waiting.

---

## 7. Behavior, Limits, and Gotchas

### 7.1 Runs on the Default Branch Only

Scheduled workflows only execute against the **default branch** (usually `main`). Changes to `.github/workflows/*.yml` on other branches don't affect the schedule until merged.

### 7.2 Delays Under Load

GitHub's scheduler may delay runs during high load. Scheduled workflows can start **several minutes late**, especially at popular times like `0 0 * * *`. Avoid scheduling many jobs at exactly the top of the hour.

### 7.3 Disabled After Inactivity

If a repository has **no activity for 60 days**, scheduled workflows are automatically disabled. You'll get an email and can re-enable them from the Actions tab.

### 7.4 Shortest Practical Interval

GitHub warns that the shortest interval you should rely on is **every 5 minutes**. More frequent schedules are unreliable.

### 7.5 UTC Only

There is **no built-in timezone support**. Convert your local time to UTC. Example: 9 AM EST = 14:00 UTC (during standard time).

### 7.6 Forked Repositories

Scheduled workflows are **disabled by default in forks**. The fork owner must enable Actions manually.

### 7.7 Public Repositories

Scheduled workflows in **public repositories consume Actions minutes** just like other runs, though public repos get free minutes on standard runners.

---

### 1.1.2 Manual



## Overview

While scheduled workflows run automatically at predetermined times, many automation tasks require **human judgment** about when to execute. GitHub Actions provides the `workflow_dispatch` event to enable on-demand, manual execution of workflows. This trigger is essential for operational tasks, testing, debugging, and any process that shouldn't run on a fixed schedule.

---

## 1. What Is `workflow_dispatch`?

The `workflow_dispatch` event enables **manual, on-demand execution** of a workflow rather than waiting for automatic triggers like pushes, pull requests, or schedules . It is designed for tasks that need human judgment about timing or require custom parameters at runtime.

**Key characteristics:**

- The workflow must exist on the **default branch** to appear in the Actions UI, though you can run it against any branch afterward .
- Users need **write access** or higher to trigger workflows manually .
- It provides an inherent security advantage: unlike issue or PR triggers, `workflow_dispatch` **cannot be triggered from forks**, protecting against fork-based attacks .

**Common use cases:**

| Use Case | Description |
|----------|-------------|
| **Operational commands** | Cache clearing, service restarts, one-click rollbacks  |
| **Testing workflows** | Verify workflow logic without waiting for scheduled intervals  |
| **Debugging** | Run workflows with specific inputs to reproduce issues |
| **Report generation** | On-demand reports with parameters like date ranges |
| **Manual approvals** | Combined with environment protection rules for deployment gates |

---

## 2. Basic Syntax

To enable manual triggering, add `workflow_dispatch:` to the `on:` section of your workflow:

```yaml
name: Manual Workflow

on:
  workflow_dispatch:

jobs:
  manual-task:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run task
        run: echo "Manually triggered workflow executed at $(date -u)"
```

Once pushed to the default branch, this workflow will display a **"Run workflow"** button in the GitHub Actions tab .

---

## 3. Defining Input Parameters

One of the most powerful features of `workflow_dispatch` is the ability to define **custom inputs** that users provide when triggering the workflow. These inputs appear as form fields in the GitHub UI .

### 3.1 Supported Input Types

GitHub Actions supports four input types :

| Type | UI Element | Description |
|------|------------|-------------|
| `string` | Text field | Free-form text input |
| `boolean` | Checkbox | True/false value |
| `choice` | Dropdown | Select one from predefined options |
| `environment` | Dropdown | Select from repository environments |

### 3.2 Syntax for Inputs

```yaml
on:
  workflow_dispatch:
    inputs:
      logLevel:
        description: 'Log level'
        required: true
        default: 'warning'
        type: choice
        options:
          - info
          - warning
          - debug
      tags:
        description: 'Test scenario tags'
        required: false
        type: boolean
      environment:
        description: 'Environment to run tests against'
        type: environment
        required: true
```

### 3.3 Input Constraints

- Maximum of **10 top-level input properties** for `workflow_dispatch` .
- Maximum payload size for inputs is **65,535 characters** .
- The `inputs` context preserves Boolean values as Booleans, while `github.event.inputs` converts them to strings .

---

## 4. Accessing Input Values

Input values are accessible in your workflow through two contexts:

- **`inputs` context** — Preserves data types (Boolean stays Boolean) 
- **`github.event.inputs` context** — All values converted to strings

### Example: Using Inputs in Steps

```yaml
jobs:
  log-the-inputs:
    runs-on: ubuntu-latest
    steps:
      - name: Display inputs
        run: |
          echo "Log level: ${{ inputs.logLevel }}"
          echo "Tags: ${{ inputs.tags }}"
          echo "Environment: ${{ inputs.environment }}"
        env:
          LEVEL: ${{ inputs.logLevel }}
          TAGS: ${{ inputs.tags }}
          ENVIRONMENT: ${{ inputs.environment }}
```

> 💡 **Best practice:** Use the `inputs` context for type safety (especially for Booleans) rather than `github.event.inputs` .

---

## 5. Triggering Manual Workflows

### 5.1 Via GitHub UI

1. Navigate to the **Actions** tab in your repository.
2. Select the workflow from the left sidebar.
3. Click **Run workflow** (only visible for workflows with `workflow_dispatch`).
4. Select the **branch** to run on.
5. Fill in any required input fields.
6. Click **Run workflow** to execute .

### 5.2 Via GitHub CLI

The `gh workflow run` command provides a faster way to trigger workflows from the terminal :

```bash
# Basic usage — GitHub CLI prompts for inputs
gh workflow run WORKFLOW

# With inputs in key=value format
gh workflow run greet.yml -f name=mona -f greeting=hello

# Read input from a file
gh workflow run greet.yml -F data=@myfile.txt

# Pass inputs as JSON via stdin
echo '{"name":"mona", "greeting":"hello"}' | gh workflow run greet.yml --json

# Run on a non-default branch
gh workflow run WORKFLOW --ref BRANCH

# Monitor the run
gh run watch
```

### 5.3 Via REST API

Use the GitHub REST API endpoint `POST /repos/{owner}/{repo}/actions/workflows/{workflow_id}/dispatches` with a JSON body containing `ref` and `inputs` :

```json
{
  "ref": "main",
  "inputs": {
    "logLevel": "debug",
    "tags": "true",
    "environment": "staging"
  }
}
```

If inputs are omitted, the default values defined in the workflow file are used .

---

## 6. Combining with Other Triggers

A workflow can support both manual and automatic triggers simultaneously. This is a common pattern that allows you to test scheduled workflows without waiting :

```yaml
on:
  schedule:
    - cron: '0 3 * * *'   # Automatic: 3 AM UTC daily
  workflow_dispatch:       # Manual: on-demand

jobs:
  nightly-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test
```

This pattern is especially useful during development—you can manually trigger the workflow to verify it works, then let the schedule handle production runs.

---

## 7. Security Model

### 7.1 Permission Requirements

Manual workflow execution respects the same security model as other triggers:

- **Repository permissions** — Users must have **write access** or higher to trigger workflows .
- **Role-based access** — Use the `roles:` field to restrict who can run workflows:

```yaml
on:
  workflow_dispatch:
    roles: [admin, maintainer]
```

- **Bot authorization** — Use the `bots:` field to allow specific bot accounts .

### 7.2 Fork Protection

Unlike issue or PR triggers, `workflow_dispatch` **only executes in the repository where it's defined**. Forks cannot trigger workflows in the parent repository, providing inherent protection against fork-based attacks .

### 7.3 Environment Approval Gates

For sensitive operations, combine `workflow_dispatch` with **GitHub environment protection rules**. Configure required reviewers and wait timers in repository Settings → Environments. This creates a manual approval step before deployment proceeds .

---

## 8. Real-World Examples

### 8.1 One-Click Rollback

```yaml
name: Rollback Deployment

on:
  workflow_dispatch:
    inputs:
      version:
        description: 'Version to rollback to (e.g., v1.2.3)'
        required: true
        type: string
      environment:
        description: 'Target environment'
        required: true
        type: choice
        options:
          - staging
          - production

jobs:
  rollback:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy previous version
        run: |
          echo "Rolling back ${{ inputs.environment }} to ${{ inputs.version }}"
```

### 8.2 Cache Clearing

```yaml
name: Clear CDN Cache

on:
  workflow_dispatch:

jobs:
  purge:
    runs-on: ubuntu-latest
    steps:
      - name: Purge cache
        run: curl -X POST "https://api.cdn.example.com/purge" \
          -H "Authorization: Bearer ${{ secrets.CDN_TOKEN }}"
```

### 8.3 Report Generation

```yaml
name: Generate Usage Report

on:
  workflow_dispatch:
    inputs:
      start_date:
        description: 'Start date (YYYY-MM-DD)'
        required: true
      end_date:
        description: 'End date (YYYY-MM-DD)'
        required: true

jobs:
  report:
    runs-on: ubuntu-latest
    steps:
      - name: Generate report
        run: |
          echo "Generating report from ${{ inputs.start_date }} to ${{ inputs.end_date }}"
```

---

## 9. Hands-On Exercise

**Task:** Create a workflow named `Deploy Application` that:

1. Can be triggered manually via `workflow_dispatch`.
2. Accepts two inputs:
   - `environment` (choice: staging, production) — required
   - `version` (string) — optional, defaults to "latest"
3. Prints the target environment and version.
4. Can also be triggered by a schedule at midnight UTC (to demonstrate combining triggers).

<details>
<summary>Solution</summary>

```yaml
name: Deploy Application

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        type: choice
        options:
          - staging
          - production
      version:
        description: 'Version to deploy'
        required: false
        default: 'latest'
        type: string
  schedule:
    - cron: '0 0 * * *'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Display deployment info
        run: |
          echo "Deploying version ${{ inputs.version }} to ${{ inputs.environment }}"
          echo "Triggered by: ${{ github.event_name }}"
```
</details>

---


### 1.1.3 Webhook

# Lesson 1.1.3: Configuring Workflows to Run on Webhook Events

## Overview

While scheduled and manual triggers cover many automation scenarios, true CI/CD integration often requires workflows to respond to **external systems and events**. GitHub Actions provides the `repository_dispatch` trigger—a custom webhook event that allows you to trigger workflows via HTTP POST requests from anywhere outside GitHub. This is the bridge between your GitHub workflows and the rest of your infrastructure.

---

## 1. What Is `repository_dispatch`?

The `repository_dispatch` event is a **custom webhook event** that allows activity happening **outside of GitHub** to trigger a GitHub Actions workflow. It is essentially an HTTP request sent to your repository asking GitHub to run a workflow.

**Key characteristics:**

- Triggered via **HTTP POST** to the GitHub API endpoint `/repos/{owner}/{repo}/dispatches`.
- The workflow file must exist on the **default branch** to be triggered.
- Unlike `workflow_dispatch` (manual UI trigger), `repository_dispatch` is designed for **programmatic, external triggers**.
- Supports **multiple workflows** matching the same `event_type`—all will run.

**Common use cases:**

| Use Case | Description |
|----------|-------------|
| **External CI/CD integration** | Trigger GitHub workflows from Jenkins, CircleCI, or other CI tools |
| **Cross-repository orchestration** | Repository A completes build → triggers Repository B deployment |
| **External event automation** | Webhook from monitoring alerts, external CRON jobs, or custom systems |
| **ChatOps integration** | Slack/Teams commands that trigger deployments or operations |
| **Data pipeline triggers** | External data source updates trigger processing workflows |

---

## 2. `repository_dispatch` vs. `workflow_dispatch`

Understanding the distinction is critical for the certification exam:

| Aspect | `workflow_dispatch` | `repository_dispatch` |
|--------|---------------------|----------------------|
| **Trigger source** | Manual (UI, CLI, API) | External systems via HTTP POST |
| **Input definition** | Predefined in YAML with types | Arbitrary JSON payload (`client_payload`) |
| **Target branch** | Can specify any branch/tag via `ref` | Always uses **default branch** |
| **Number of workflows** | One workflow per trigger | **All workflows** matching `event_type` |
| **Use case** | Manual operations, testing | External integration, automation |

---

## 3. Basic Syntax

To listen for `repository_dispatch` events, add the trigger to your workflow:

```yaml
name: External Trigger Handler

on:
  repository_dispatch:
    types: [system_result]

jobs:
  handle-event:
    runs-on: ubuntu-latest
    steps:
      - name: Display payload
        run: echo "Payload: ${{ github.event.client_payload.message }}"
```

**Key elements:**

- **`types`**: Optional filter. Only workflows with a matching `event_type` in their `types` list will run. If omitted, **all** `repository_dispatch` events trigger the workflow.
- **`github.event.client_payload`**: Accesses the custom JSON data sent with the dispatch event.
- **`github.event.action`**: The `event_type` name that was sent.

---

## 4. Triggering via the REST API

### 4.1 API Endpoint

```
POST https://api.github.com/repos/{owner}/{repo}/dispatches
```

### 4.2 Request Body Structure

```json
{
  "event_type": "system_result",
  "client_payload": {
    "message": "Error: API Timeout",
    "severity": "high",
    "environment": "production"
  }
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `event_type` | **Yes** | Custom event name (max 100 characters). Maps to the `types` value in your workflow. |
| `client_payload` | No | Arbitrary JSON object containing data for the workflow. Max **10 top-level properties** and **65,535 characters**. |

### 4.3 Authentication

The API requires **write access** to the repository:

- **Personal Access Token (PAT)** with `repo` scope (classic) or `Contents: Read and write` (fine-grained).
- **GitHub App** with `metadata:read` and `contents:read&write` permissions.

### 4.4 Example: Trigger via cURL

```bash
curl -X POST \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  https://api.github.com/repos/<owner>/<repo>/dispatches \
  -d '{
    "event_type": "system_result",
    "client_payload": {
      "message": "Error: API Timeout",
      "severity": "high"
    }
  }'
```

> ⚠️ **Note:** A `204 No Content` response indicates success—the workflow has been queued.

---

## 5. Accessing Payload Data in Workflows

The `client_payload` data is available through the `github.event.client_payload` context:

```yaml
jobs:
  run_if_failure:
    if: ${{ !github.event.client_payload.passed }}
    runs-on: ubuntu-latest
    steps:
      - name: Handle failure
        run: |
          echo "Event type: ${{ github.event.action }}"
          echo "Message: ${{ github.event.client_payload.message }}"
          echo "Severity: ${{ github.event.client_payload.severity }}"
```

### Example: Conditional Logic Based on Payload

```yaml
jobs:
  process-result:
    runs-on: ubuntu-latest
    steps:
      - name: Check if tests passed
        if: ${{ github.event.client_payload.passed == true }}
        run: echo "Tests passed! Proceeding to deploy..."

      - name: Handle test failure
        if: ${{ github.event.client_payload.passed == false }}
        run: echo "Tests failed. Alerting team..."
```

---

## 6. Real-World Examples

### 6.1 External CI/CD Integration

```yaml
name: External Build Complete

on:
  repository_dispatch:
    types: [build_completed]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Deploy artifact
        run: |
          echo "Deploying build: ${{ github.event.client_payload.build_id }}"
          echo "Version: ${{ github.event.client_payload.version }}"
```

**Trigger from external CI:**

```bash
curl -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/myorg/myrepo/dispatches \
  -d '{
    "event_type": "build_completed",
    "client_payload": {
      "build_id": "12345",
      "version": "1.2.3",
      "status": "success"
    }
  }'
```

### 6.2 Cross-Repository Orchestration

Repository A (backend) completes build → triggers Repository B (frontend) integration tests:

```yaml
# In Repository B: .github/workflows/integration.yml
on:
  repository_dispatch:
    types: [backend_deployed]

jobs:
  integration-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run integration tests against new backend
        run: |
          echo "Testing against backend: ${{ github.event.client_payload.backend_url }}"
```

### 6.3 Monitoring Alert Handler

```yaml
name: Alert Response

on:
  repository_dispatch:
    types: [alert_fired]

jobs:
  respond-to-alert:
    runs-on: ubuntu-latest
    steps:
      - name: Log alert
        run: |
          echo "Alert: ${{ github.event.client_payload.alert_name }}"
          echo "Severity: ${{ github.event.client_payload.severity }}"
          echo "Timestamp: ${{ github.event.client_payload.timestamp }}"
```

---

## 7. Security Considerations

### 7.1 Workflow File Location

The workflow file **must exist on the default branch** for `repository_dispatch` to trigger it. Changes to the trigger on other branches won't take effect until merged.

### 7.2 Token Security

- Store PATs as **secrets**—never hardcode tokens.
- Use **fine-grained PATs** with minimal scope (`Contents: Read and write`).
- Rotate tokens regularly.

### 7.3 Payload Validation

Since `client_payload` accepts arbitrary JSON, **validate input in your workflow**:

```yaml
- name: Validate payload
  run: |
    if [ -z "${{ github.event.client_payload.environment }}" ]; then
      echo "Error: environment is required"
      exit 1
    fi
```

### 7.4 Rate Limits

The GitHub API has rate limits. The dispatch endpoint may return `422 Unprocessable Entity` if the endpoint is "spammed". Implement backoff logic in external systems.

---

## 8. Hands-On Exercise

**Task:** Create a workflow named `External Sync Handler` that:

1. Listens for `repository_dispatch` events with type `sync_requested`.
2. Accesses `client_payload.source` (string) and `client_payload.force` (boolean).
3. Prints the source and whether force sync was requested.
4. Includes a validation step that fails if `source` is empty.

<details>
<summary>Solution</summary>

```yaml
name: External Sync Handler

on:
  repository_dispatch:
    types: [sync_requested]

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Validate source
        run: |
          if [ -z "${{ github.event.client_payload.source }}" ]; then
            echo "Error: source is required"
            exit 1
          fi

      - name: Perform sync
        run: |
          echo "Syncing from: ${{ github.event.client_payload.source }}"
          echo "Force mode: ${{ github.event.client_payload.force }}"
```

**Trigger via curl:**

```bash
curl -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/myorg/myrepo/dispatches \
  -d '{
    "event_type": "sync_requested",
    "client_payload": {
      "source": "external-data-source",
      "force": true
    }
  }'
```
</details>

---

### 1.1.4 Repository events



## Overview

Repository events are the heartbeat of GitHub Actions. They allow workflows to respond automatically to activities happening within a repository—code pushes, pull requests, issues, releases, and more. Unlike scheduled workflows that run on a timer or manual workflows that require human intervention, repository events make your automation **event-driven**, reacting instantly to changes in your project. This is the most common and powerful category of triggers in GitHub Actions.

---

## 1. What Are Repository Events?

Repository events are **specific activities** that occur in a GitHub repository—such as pushing code, opening a pull request, creating an issue, or publishing a release . When these activities happen, GitHub generates an event that can trigger workflows if configured to listen for it.

**Key characteristics:**

- Events are defined using the `on:` clause in workflow YAML .
- Most repository events have **activity types** that let you narrow the trigger to specific actions .
- Many events support **filters** (branches, tags, paths) for fine-grained control .
- Workflows triggered by repository events run on the **branch or commit** associated with the event.

**Common repository events:**

| Event | Trigger | Common Use Case |
|-------|---------|-----------------|
| `push` | Code pushed to a branch | CI/CD, automated testing  |
| `pull_request` | PR opened, updated, or merged | Code review automation, testing  |
| `release` | Release published | Deploy to production  |
| `create` | Branch or tag created | Initialize environments  |
| `delete` | Branch or tag deleted | Cleanup resources  |
| `issues` | Issue created or modified | Triage automation  |
| `issue_comment` | Comment on issue/PR | ChatOps, bot commands  |
| `workflow_run` | Another workflow completes | Chained workflows  |

---

## 2. Basic Syntax

To trigger a workflow on repository events, add the event name to the `on:` section:

```yaml
name: Repository Event Workflow

on:
  push:
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Triggered by ${{ github.event_name }}"
```

You can also use list syntax for multiple events:

```yaml
on: [push, pull_request]
```

When **any** of the specified events occurs, the workflow runs .

---

## 3. Activity Types: Narrowing the Trigger

Many repository events have multiple **activity types**—different actions that can occur for the same event category . For example, a pull request can be `opened`, `closed`, `synchronize`d (updated), `reopened`, and more.

Use the `types` keyword to specify which activity types should trigger the workflow:

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened]
```

This workflow runs when a PR is opened, updated, or reopened—but **not** when it is merely labeled or assigned .

**Important:** If you specify `types`, only those activity types trigger the workflow. If you omit `types`, the workflow runs on the default activity types for that event .

### Common Activity Types by Event

| Event | Common Activity Types |
|-------|----------------------|
| `pull_request` | `opened`, `synchronize`, `reopened`, `closed`, `labeled` |
| `issues` | `opened`, `edited`, `closed`, `labeled`, `assigned`  |
| `issue_comment` | `created`, `edited`, `deleted`  |
| `release` | `published`, `created`, `edited`, `deleted` |
| `workflow_run` | `completed`, `requested`, `in_progress`  |

---

## 4. Filters: Controlling When Workflows Run

Filters allow you to constrain workflows to specific branches, tags, or file paths. This is essential for avoiding unnecessary runs and targeting the right code.

### 4.1 Branch Filters

Use `branches` or `branches-ignore` to control which branches trigger the workflow:

```yaml
on:
  push:
    branches:
      - main
      - 'releases/**'
```

This workflow runs only when pushing to `main` or branches starting with `releases/` .

**Key rules:**
- You **cannot** use both `branches` and `branches-ignore` for the same event .
- To include and exclude patterns, use `!` for exclusions within `branches`:

```yaml
branches:
  - 'releases/**'
  - '!releases/**-alpha'
```

Pattern order matters: a negative pattern after a positive match excludes the ref; a positive pattern after a negative match re-includes it .

### 4.2 Path Filters

Use `paths` or `paths-ignore` to trigger workflows only when specific files change:

```yaml
on:
  push:
    paths:
      - 'src/**'
      - '!src/docs/**'
```

This runs only when files in `src/` change, but **not** when only documentation files change .

**Important:** If both `branches` and `paths` are defined, the workflow runs only when **both** filters are satisfied .

**Path comparison behavior:**
- **Pull requests:** Uses three-dot diff comparing the topic branch to the merge base .
- **Push to existing branch:** Uses two-dot diff comparing head and base SHAs .
- **Push to new branch:** Compares against the parent of the deepest pushed commit .

**Diff limitation:** The file diff is limited to **300 files**. If changes beyond the first 300 don't match, the workflow won't run .

### 4.3 Tag Filters

For `push` events, you can also filter by tags:

```yaml
on:
  push:
    tags:
      - 'v1.*'
      - 'v2.*'
```

This runs only when pushing tags matching `v1.*` or `v2.*` .

---

## 5. Common Repository Events in Depth

### 5.1 `push`

The most fundamental event—triggers when commits are pushed to a branch .

```yaml
on:
  push:
    branches: [main]
    paths: ['src/**']
```

**Context available:** `github.ref`, `github.sha`, `github.actor`, commit details.

**Use cases:** CI pipelines, linting, testing, deployments to staging.

### 5.2 `pull_request`

Triggers when PR activity occurs. Default activity types are `opened`, `synchronize`, and `reopened` .

```yaml
on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
```

**Security note:** For PRs from forks, the `GITHUB_TOKEN` is read-only, and secrets are not available. Use `pull_request_target` with caution for privileged operations .

**Use cases:** Automated testing, code review bots, labeling, preview deployments.

### 5.3 `issues` and `issue_comment`

Trigger on issue creation, modification, and comments .

```yaml
on:
  issues:
    types: [opened, labeled]
  issue_comment:
    types: [created]
```

**Tip:** The `issue_comment` event fires for both issues and pull requests. Use `github.event.issue.pull_request` to distinguish :

```yaml
jobs:
  pr_comment:
    if: ${{ github.event.issue.pull_request }}
    runs-on: ubuntu-latest
```

**Use cases:** Issue triage, ChatOps commands, automated responses.

### 5.4 `workflow_run`

Triggers when **another workflow** completes or is requested .

```yaml
on:
  workflow_run:
    workflows: ["Build"]
    types: [completed]
```

**Critical security note:** Workflows triggered by `workflow_run` have access to secrets and write tokens **even if the triggering workflow did not**. This is powerful but dangerous if running untrusted code .

**Chaining limit:** You cannot chain more than **three levels** of workflows via `workflow_run` .

**Use cases:** Post-processing, privileged operations after untrusted builds, artifact deployment.

---

## 6. Real-World Examples

### 6.1 CI Pipeline on Push and PR

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test
```

### 6.2 Deploy on Release

```yaml
name: Deploy to Production

on:
  release:
    types: [published]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh ${{ github.event.release.tag_name }}
```

### 6.3 Issue Triage Bot

```yaml
name: Issue Triage

on:
  issues:
    types: [opened]

jobs:
  triage:
    runs-on: ubuntu-latest
    steps:
      - name: Label new issue
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.addLabels({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              labels: ['needs-triage']
            })
```

---

## 7. Security Considerations

### 7.1 Fork PR Security

For `pull_request` events from forks:
- `GITHUB_TOKEN` is **read-only**.
- Secrets are **not available**.
- This prevents malicious PRs from stealing credentials .

For privileged operations on PRs, use `pull_request_target`, but **never checkout and run untrusted code** with this trigger.

### 7.2 `workflow_run` Privilege Escalation

Workflows triggered by `workflow_run` have **write access and secrets** even if the triggering workflow was unprivileged. This enables secure patterns (build unprivileged → deploy privileged) but requires careful handling of artifacts .

### 7.3 Path Filter Bypass

Path filters only evaluate the **first 300 changed files** in a diff. A PR could theoretically hide malicious changes beyond this limit . Be aware of this when relying on path filters for security.

---

## 8. Hands-On Exercise

**Task:** Create a workflow named `Smart CI` that:

1. Runs on `push` to `main` and on `pull_request` targeting `main`.
2. Only triggers when files in `src/` or `package.json` change.
3. On pull requests, runs only when opened, synchronized, or reopened.
4. Prints the event name and the branch/ref.

<details>
<summary>Solution</summary>

```yaml
name: Smart CI

on:
  push:
    branches: [main]
    paths:
      - 'src/**'
      - 'package.json'
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
    paths:
      - 'src/**'
      - 'package.json'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Show trigger info
        run: |
          echo "Event: ${{ github.event_name }}"
          echo "Ref: ${{ github.ref }}"
          echo "SHA: ${{ github.sha }}"
```
</details>

---

## 1.2 Choose the appropriate scope, permissions, and events for workflow automation.

## 1.3 Define and validate 
### 1.3.1 workflow_dispatch inputs (types, requirements, defaults) 
### 1.3.2 and pass this data to reusable workflows via workflow_call with input mapping and secrets.

# 2. Design and implement workflow structure

## 2.1 Use tasks, steps, and conditional logic.
## 2.2 Implement dependencies between tasks.
## 2.3 Use workflow commands and environment variables.

## 2.4 Use service containers (services:) 
### 2.4.1 for dependent services (databases, queues); 
### 2.4.2 configure ports, health checks, and container options.

## 2.5 Use strategy and matrix
### 2.5.1 to generate job variations (operating system, language/runtime versions); 
### 2.5.2 apply include/exclude; 
### 2.5.3 control fail-fast and max-parallel; 
### 2.5.4 optimize matrix size for cost and performance; 
### 2.5.5 consider changes in the runner image (Ubuntu 20.04 decommissioning, migration to windows-latest with Windows Server 2025).

## 2.6 Implement anchors and YAML aliases (&, * and merge <<) to reuse repeated mappings/steps in a single workflow file.

## 2.7 Use predefined contexts (github, runner, env, vars, secrets, inputs, matrix, needs, strategy, job, steps, github.event, github.ref) 
### 2.7.1 to access workflow, repository, and runtime metadata; 
### 2.7.2 understand the behavior of immutable actions and the requirements for version pinning.

## 2.8 Evaluate expressions with reference contexts ${{ }}; 
### 2.8.1 distinguish between static workflow processing versus runtime evaluation; 
### 2.8.2 prevent secret leaks in logs and expressions.

## 2.9 Leverage editor tools (GitHub Actions extension/YAML schema completion, IntelliSense metadata, validation) to efficiently create and maintain workflows.

# 3. Manage workflow execution and outputs

## 3.1 Configure caching and artifact management; 
### 3.1.1 apply retention policies via REST APIs (logs, artifacts, workflow executions) at the organization/repository level.

## 3.2 Pass data between jobs and steps (artifacts, outputs, environment files via GITHUB_ENV and GITHUB_OUTPUT, reusable workflow outputs).

## 3.3 Generate job summaries using GITHUB_STEP_SUMMARY for advanced Markdown reporting (test results, coverage, links).

## 3.4 Add workflow status badges and environment protections.

