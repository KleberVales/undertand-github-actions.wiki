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

