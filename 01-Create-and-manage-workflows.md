# 1. Configure Workflow Triggers and Events

## 1.1 Configure Workflows to Run on Scheduled, Manual, Webhook, and Repository Events
## 1.2 Choose the appropriate scope, permissions, and events for workflow automation
## 1.3 Define and validate `workflow_dispatch` inputs (types, required status, defaults) and pass that data to reusable workflows through `workflow_call` with input and secret mapping

# 2. Design and Implement Workflow Structure

## 2.1 Use jobs, steps, and conditional logic
## 2.2 Implement dependencies between jobs
## 2.3 Use workflow commands and environment variables
## 2.4 Use service containers (`services:`) for dependent services (databases, queues); configure ports, health checks, and container options
## 2.5 Use `strategy` and `matrix` to generate job variations (operating system, language/runtime versions); apply `include`/`exclude`; control `fail-fast` and `max-parallel`; optimize matrix size for cost and performance; consider runner image changes (Ubuntu 20.04 deprecation, migration of `windows-latest` to Windows Server 2025)
## 2.6 Implement YAML anchors and aliases (`&`, `*`, and merge `<<`) to reuse repeated mappings/steps within a single workflow file
## 2.7 Use predefined contexts (`github`, `runner`, `env`, `vars`, `secrets`, `inputs`, `matrix`, `needs`, `strategy`, `job`, `steps`, `github.event`, `github.ref`) to access workflow, repository, and runtime metadata; understand immutable action behavior and the requirements for version pinning
## 2.8 Evaluate expressions with `${{ }}` reference contexts; distinguish static workflow processing from runtime evaluation; prevent secrets from leaking into logs and expressions
## 2.9 Leverage editor tooling (the GitHub Actions VS Code extension, YAML schema completion, IntelliSense metadata, validation) to author and maintain workflows efficiently

# 3. Manage Workflow Execution and Outputs

## 3.1 Configure caching and artifact management; apply retention policies through REST APIs (logs, artifacts, workflow runs) at the organization/repository level
## 3.2 Pass data between jobs and steps (artifacts, outputs, environment files via `GITHUB_ENV` and `GITHUB_OUTPUT`, reusable workflow outputs)
## 3.3 Generate job summaries using `GITHUB_STEP_SUMMARY` for rich Markdown reports (test results, coverage, links)
## 3.4 Add workflow status badges and environment protections

---

.\
.\
.\
.\
.

---

# 1. Configure workflow triggers and events

## 1.1 Configure workflows

Configure Workflows to Run on Scheduled, Manual, Webhook, and Repository Events

Everything is configured with the `on:` key at the top of the workflow file. It defines which events trigger the workflow, and you can combine several in one file.

```yaml
on:
  push:
  schedule:
  workflow_dispatch:
  repository_dispatch:
```

---

### A. Repository events

These fire when something happens in the repository: a push, a pull request, an issue, a release, and so on.

```yaml
on:
  push:
    branches: [main, 'releases/**']
    tags: ['v*']
    paths: ['src/**', '!docs/**']
  pull_request:
    types: [opened, synchronize, reopened]
    branches: [main]
```

**Key points:**
- **Activity types** (`types:`) narrow the trigger. For example, `pull_request` defaults to `opened`, `synchronize`, and `reopened`, but you can add `labeled`, `closed`, etc.
- **Filters** include `branches`, `branches-ignore`, `tags`, `paths`, and `paths-ignore`. You can't use `branches` and `branches-ignore` together for the same event, and the same applies to `paths` and `paths-ignore`. Use `!` patterns to exclude within one list.
- **Common events:** `push`, `pull_request`, `pull_request_target`, `issues`, `issue_comment`, `release`, `create`, `delete`, `fork`, `workflow_run`.
- **`pull_request` vs `pull_request_target`:** `pull_request` from a fork runs with a read-only token and no secrets. `pull_request_target` runs in the context of the base branch with access to secrets, so it is riskier. Never check out and run untrusted PR code there.
- The workflow file used is the one from the commit or ref that triggered the event. For most events, `GITHUB_SHA` and `GITHUB_REF` point to that commit or ref.

---

### B. Scheduled events

Run the workflow on a cron schedule.

```yaml
on:
  schedule:
    - cron: '30 5 * * 1-5'   # 05:30 UTC, Monday to Friday
    - cron: '0 0 * * 0'      # Sundays at midnight UTC
```

Cron fields: `minute hour day-of-month month day-of-week`.

**Key points:**
- Times are always in **UTC**.
- The **shortest interval is 5 minutes**.
- Scheduled workflows run **only on the default branch** (the latest commit).
- Runs can be **delayed** during periods of high load, especially at the start of the hour. Avoid `:00` if timing matters.
- In **public repositories**, scheduled workflows are automatically **disabled after 60 days without repository activity**.
- You can use `github.event.schedule` to know which cron entry triggered the run, and branch your logic on it.

---

### C. Manual events

#### `workflow_dispatch`

Lets you start the workflow manually from the Actions tab, the GitHub CLI, or the REST API.

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        default: 'staging'
        type: choice
        options: [staging, production]
      debug:
        description: 'Enable debug mode'
        type: boolean
        default: false
```

Access the values with `${{ inputs.environment }}` (or `github.event.inputs.environment`).

Ways to trigger it:
```bash
gh workflow run deploy.yml -f environment=production -f debug=true
```
```
POST /repos/{owner}/{repo}/actions/workflows/{workflow_id}/dispatches
```

**Key points:**
- The workflow file must exist on the **default branch** for the "Run workflow" button to appear. You can then pick which branch/ref to run it on.
- Input types: `string`, `boolean`, `choice`, `number`, `environment`.
- Limits: up to 25 inputs.

---

### D. Webhook events

### `repository_dispatch`
Lets an **external system** trigger a workflow by sending a webhook-style HTTP request to the GitHub API.

```yaml
on:
  repository_dispatch:
    types: [deploy-request, rebuild]
```

Trigger it:
```bash
curl -X POST \
  -H "Accept: application/vnd.github+json" \
  -H "Authorization: Bearer <TOKEN>" \
  https://api.github.com/repos/OWNER/REPO/dispatches \
  -d '{"event_type":"deploy-request","client_payload":{"version":"1.2.3"}}'
```

Read the data in the workflow:
```yaml
- run: echo "Version ${{ github.event.client_payload.version }}"
```

**Key points:**
- `event_type` must match one of the `types:` listed (if you specify any).
- Custom data goes in `client_payload`.
- Runs on the **default branch**.
- The token needs write access (for example `repo` scope for a PAT, or `contents: write` for fine-grained or app tokens).
- In a broader sense, every GitHub event is delivered as a webhook payload, which is why `github.event` holds the full webhook payload for any trigger.

---

## 1.2 Choose the appropriate scope, permissions, and events for workflow automation

Choose the Appropriate Scope, Permissions, and Events for Workflow Automation

This topic is about the **principle of least privilege**: give each workflow only the events, access level, and reach it actually needs.

---

### A. Scope

"Scope" covers **where** a workflow runs and **what** it can reach.

**Where workflows live and apply:**
- **Repository level:** `.github/workflows/*.yml`. This is the default and most common.
- **Organization level:** *Required workflows* / *repository rulesets* can enforce workflows across many repositories. Starter workflows can be shared from the org's `.github` repository.
- **Reusable workflows:** a workflow with `on: workflow_call` can be called from other repositories (if the repo's Actions access settings allow it).

**Scope of secrets and variables:** choose the narrowest level that works.

| Level | Available to |
|---|---|
| Organization | Selected or all repositories |
| Repository | All workflows in that repo |
| Environment | Only jobs that reference that environment (and can require approvals) |

**Scope of what a workflow can access:**
- `GITHUB_TOKEN` is limited to **the repository where the workflow runs**. It cannot access other repositories.
- To reach other repos, use a **fine-grained PAT** or a **GitHub App installation token**, scoped only to the repos needed.

---

### B. Permissions (`GITHUB_TOKEN`)

Every run gets an automatic `GITHUB_TOKEN`. You control what it can do with the `permissions:` key.

```yaml
permissions:
  contents: read
  pull-requests: write
```

**Available permission scopes include:** `actions`, `attestations`, `checks`, `contents`, `deployments`, `id-token`, `issues`, `discussions`, `packages`, `pages`, `pull-requests`, `repository-projects`, `security-events`, `statuses`.

**Access levels:** `read`, `write`, or `none`.

**Key rules:**
- When you specify **any** permission, all the ones you **don't list are set to `none`**.
- Shortcuts: `permissions: read-all`, `permissions: write-all`, or `permissions: {}` (disables all).
- You can set permissions at **workflow level** (applies to all jobs) or **job level** (overrides the workflow level for that job). Prefer job level for fine control.

```yaml
permissions: {}            # nothing by default

jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read       # only what this job needs
    steps:
      - uses: actions/checkout@v4

  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write      # create release
      id-token: write      # OIDC auth to cloud
    steps:
      - run: echo "release"
```

**Default permissions:**
- Set in **Settings → Actions → General → Workflow permissions**. Options are *read repository contents and packages* (restricted, recommended) or *read and write*.
- New repositories and organizations default to the **restricted (read-only)** setting.
- Always declare `permissions:` explicitly instead of relying on defaults.

**Special cases:**
- **Forked pull requests:** with `pull_request`, the token is **read-only** and secrets are **not** available.
- **Dependabot-triggered runs:** treated like forks (read-only token, only Dependabot secrets).
- **`id-token: write`** is needed for **OIDC**, which lets the workflow get short-lived cloud credentials without storing long-lived secrets.

---

### C. Choosing events

Pick the event that matches the automation goal, and **narrow it** with filters.

| Goal | Suitable event |
|---|---|
| Run CI on code changes | `push`, `pull_request` |
| Label or triage issues | `issues`, `issue_comment`, `pull_request_target` |
| Publish a release or package | `release` (`types: [published]`), `push` with `tags` |
| Nightly or periodic jobs | `schedule` |
| Manual deploy with parameters | `workflow_dispatch` |
| Called by another workflow | `workflow_call` |
| React to another workflow finishing | `workflow_run` |
| Triggered by an external system | `repository_dispatch` |

**Narrow the trigger to save cost and reduce risk:**
```yaml
on:
  pull_request:
    types: [opened, synchronize]
    branches: [main]
    paths: ['src/**']
```

**Security-driven event choices:**
- `pull_request` is the **safe default** for untrusted contributions.
- `pull_request_target` has secrets and a write token, so **never check out and execute PR head code** with it.
- `workflow_run` also runs with privileges from the default branch. Treat artifacts from the triggering run as **untrusted**.
- Avoid injecting untrusted values (like `github.event.pull_request.title`) directly into `run:` scripts. Pass them through `env:` instead.

---

### Putting it together

A secure, least-privilege example:

```yaml
name: CI

on:
  pull_request:
    branches: [main]
    paths: ['src/**']

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test

  comment:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write    # only this job can comment
    steps:
      - run: gh pr comment ${{ github.event.number }} --body "Tests passed"
        env:
          GH_TOKEN: ${{ github.token }}
```

---

## 1.3 Define and validate `workflow_dispatch` inputs (types, required status, defaults) and pass that data to reusable workflows through `workflow_call` with input and secret mapping

This topic is about **creating workflows that accept parameters when manually executed and passing those parameters to another reusable workflow.**

It involves two important GitHub Actions concepts:

- `workflow_dispatch`: allows you to manually execute a workflow with inputs.
- `workflow_call`: allows one workflow to be called by another workflow, receiving inputs and secrets.

Let's understand each one.

### **1.&#x20;**`workflow_dispatch`**: Manual execution with inputs**

The `workflow_dispatch` event allows you to run a workflow manually from GitHub Actions.

You can define inputs that the user must provide when starting the workflow.

Example:

```
name: Deploy Application

on:
  workflow_dispatch:
    inputs:
      environment:
        description: "Deployment environment"
        type: choice
        required: true
        options:
          - development
          - staging
          - production

      version:
        description: "Application version"
        type: string
        required: true
        default: "1.0.0"

      run_tests:
        description: "Run tests before deployment"
        type: boolean
        required: false
        default: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Show inputs
        run: |
          echo "Environment: ${{ inputs.environment }}"
          echo "Version: ${{ inputs.version }}"
          echo "Run tests: ${{ inputs.run_tests }}"
```

#### **Understanding the input properties**

| Property      | Purpose                                       |
| ------------- | --------------------------------------------- |
| `description` | Explains what the input is for                |
| `type`        | Defines the input data type                   |
| `required`    | Determines whether the input must be supplied |
| `default`     | Defines the default value                     |
| `options`     | Defines allowed choices for `choice` inputs   |

#### **Supported input types**

GitHub Actions supports five input types for `workflow_dispatch`:

| Type          | Description                       | Example      |
| ------------- | --------------------------------- | ------------ |
| `string`      | Text                              | `"1.0.0"`    |
| `boolean`     | True or false                     | `true`       |
| `choice`      | Selection from predefined options | `production` |
| `number`      | Numeric value                     | `3`          |
| `environment` | GitHub deployment environment     | `production` |

**Important:** `options` is used with `choice`, not with `string` or `number`.

#### **Accessing input values**

There are two ways to access the values:

```
${{ inputs.environment }}
```

Or:

```
${{ github.event.inputs.environment }}
```

Prefer `inputs` because it preserves the Boolean type.

For example:

```
if: ${{ inputs.run_tests }}
```

This evaluates the Boolean value directly.

**Exam tip:** `github.event.inputs` converts Boolean values to strings, whereas the `inputs` context preserves them as Booleans.

### **2. How are inputs validated?**

GitHub Actions provides some automatic validation:

- `required: true`: requires the user to supply a value.
- `type: boolean`: accepts Boolean values.
- `type: number`: accepts numeric values.
- `type: choice`: restricts selection to the listed options.
- `default`: supplies a value when no value is provided.

However, GitHub does not automatically validate arbitrary business rules.

For example, if the version must follow a specific format, you need additional validation:

```
- name: Validate version
  run: |
    if [[ ! "$VERSION" =~ ^[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
      echo "Invalid version"
      exit 1
    fi
  env:
    VERSION: ${{ inputs.version }}
```

This validates that the version follows the `MAJOR.MINOR.PATCH` format.

### **3.&#x20;**`workflow_call`**: Reusable workflows**

Now imagine you have three applications:

- User Service
- Product Service
- Customer Service

All three need the same deployment process.

Instead of duplicating deployment steps in three workflow files, you can create one reusable workflow.

This is where `workflow_call` comes in.

It allows one workflow to be called by another workflow.

**Caller Workflow**

deploy-user.yml

Passes inputs and secrets

**Reusable Workflow**

reusable-deploy.yml

**Deployment**

Executes the shared deployment logic

#### **3.1 Define the reusable workflow**

Create `.github/workflows/reusable-deploy.yml`:

```
name: Reusable Deployment

on:
  workflow_call:
    inputs:
      environment:
        description: "Deployment environment"
        type: string
        required: true

      version:
        description: "Application version"
        type: string
        required: true
        default: "1.0.0"

      run_tests:
        description: "Run tests"
        type: boolean
        required: false
        default: true

    secrets:
      DEPLOY_TOKEN:
        description: "Deployment authentication token"
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Show configuration
        run: |
          echo "Environment: ${{ inputs.environment }}"
          echo "Version: ${{ inputs.version }}"
          echo "Tests: ${{ inputs.run_tests }}"

      - name: Deploy
        run: echo "Deploying application..."
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Notice that `workflow_call` also defines inputs, but its supported types are only:

- `string`
- `number`
- `boolean`

Unlike `workflow_dispatch`, it does not support `choice` or `environment` as input types.

The reusable workflow also declares its expected secrets.

#### **3.2 Call the reusable workflow**

Now create `.github/workflows/deploy-user.yml`:

```
name: Deploy User Service

on:
  workflow_dispatch:
    inputs:
      environment:
        description: "Deployment environment"
        type: choice
        required: true
        options:
          - development
          - staging
          - production

      version:
        description: "Application version"
        type: string
        required: true
        default: "1.0.0"

jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml

    with:
      environment: ${{ inputs.environment }}
      version: ${{ inputs.version }}
      run_tests: true

    secrets:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Here is what happens:

1. A developer manually starts `deploy-user.yml`.
2. GitHub asks for the environment and version.
3. The caller workflow receives the inputs.
4. The `uses` instruction calls `reusable-deploy.yml`.
5. The `with` section passes regular inputs.
6. The `secrets` section passes sensitive information.
7. The reusable workflow executes the deployment.

### **4. Input mapping vs. secret mapping**

This distinction is particularly important for the certification exam.

| Feature                     | `with`                              | `secrets`                  |
| --------------------------- | ----------------------------------- | -------------------------- |
| Purpose                     | Pass regular input values           | Pass sensitive values      |
| Examples                    | Version, environment, configuration | API tokens, passwords      |
| Access in reusable workflow | `inputs.variable`                   | `secrets.VARIABLE`         |
| Declaration                 | `on.workflow_call.inputs`           | `on.workflow_call.secrets` |

**Example:**

```
jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml

    with:
      version: "2.0.0"

    secrets:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Do not pass secrets through `with`. Use the `secrets` mapping.

#### **4.1 Passing all secrets with&#x20;**`secrets: inherit`

There is also another option:

```
jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      version: "2.0.0"
    secrets: inherit
```

`inherit` passes the caller's available secrets to the called workflow, subject to the applicable repository, organization, and enterprise access boundaries.

This is useful when several secrets need to be shared.

However, explicit secret mapping is preferable when you want to control exactly which secrets are passed.

### **5. Important rules for the exam**

Memorize these distinctions:

| Question                                         | Correct answer      |
| ------------------------------------------------ | ------------------- |
| Which event starts a manual workflow?            | `workflow_dispatch` |
| Which event enables reusable workflows?          | `workflow_call`     |
| Which keyword calls another workflow?            | `uses`              |
| Which keyword passes regular inputs?             | `with`              |
| Which keyword passes secrets?                    | `secrets`           |
| Which context accesses reusable workflow inputs? | `inputs`            |
| Which context accesses secrets?                  | `secrets`           |
| Can `workflow_call` use `choice`?                | No                  |
| Can `workflow_dispatch` use `boolean`?           | Yes                 |
| Can secrets be passed through `with`?            | No                  |

**Additional details:**

- A reusable workflow must be called at the job level, using `jobs.<job_id>.uses`, not inside a step.
- When using another repository, reference the workflow with `owner/repository/.github/workflows/file.yml@ref`.
- If an optional `workflow_call` input has no default, its default value is `false`, `0`, or an empty string, depending on its type.
- A reusable workflow can itself call another reusable workflow.



