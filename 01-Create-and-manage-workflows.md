# 1. Configure Workflow Triggers and Events

## 1.1 Configure Workflows to Run
## 1.2 scope, permissions, and events
## 1.3 `workflow_dispatch` and `workflow_call` 

# 2. Design and Implement Workflow Structure

## 2.1 Use jobs, steps, and conditional logic
## 2.2 Implement dependencies between jobs
## 2.3 Use workflow commands and environment variables
## 2.4 Use Service Containers (services:)
## 2.5 Use strategy and matrix to Generate Job Variations
## 2.6 Implement YAML Anchors and Aliases (`&`, `*`, `<<`)
## 2.7 Use predefined contexts
## 2.8 Evaluate Expressions with ${{ }}
## 2.9 Leverage Editor Tooling to Author and Maintain Workflows

# 3. Manage Workflow Execution and Outputs

## 3.1 Caching, artifact management, and retention via REST APIs
## 3.2 Pass data between jobs and steps 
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

## 1.2 Scope, permissions, and events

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

## 1.3 `workflow_dispatch` and `workflow_call` 

Define and validate `workflow_dispatch` inputs (types, required status, defaults) and pass that data to reusable workflows through `workflow_call` with input and secret mapping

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

# 2. Design and Implement Workflow Structure

## 2.1 Use jobs, steps, and conditional logic

### A. Workflow hierarchy

```
Workflow (.github/workflows/*.yml)
 └── Job(s)      → run on a runner; parallel by default
      └── Step(s) → run sequentially inside one job, sharing the runner's filesystem
```

| Level | Runs on | Isolation | Default execution |
|---|---|---|---|
| Job | Its own fresh runner (VM or container) | Fully isolated from other jobs | Parallel |
| Step | The job's runner | Shares filesystem and `$GITHUB_ENV` with other steps in the job | Sequential |

Jobs don't share files or environment variables. To pass data between them, use job `outputs`, artifacts, or cache (covered in 2.2).

### B. Jobs

Each job is a key under `jobs:`. The key is the **job ID**, which may contain letters, digits, `-` and `_` and must start with a letter or `_`.

```yaml
jobs:
  build:                         # job ID (used in `needs`)
    name: Build and test         # optional display name
    runs-on: ubuntu-latest       # required (unless using a reusable workflow)
    timeout-minutes: 15          # default is 360
    permissions:
      contents: read
    env:
      NODE_ENV: test
    defaults:
      run:
        shell: bash
        working-directory: ./app
    outputs:
      version: ${{ steps.ver.outputs.version }}
    steps:
      - ...
```

**Commonly tested job-level keys**

| Key | Purpose |
|---|---|
| `runs-on` | Runner label(s): GitHub-hosted, self-hosted, or a runner group |
| `name` | Display name in the UI |
| `needs` | Dependencies (see 2.2) |
| `if` | Conditionally run the whole job |
| `timeout-minutes` | Cancel the job if it runs too long (default 360) |
| `continue-on-error` | Job failure doesn't fail the workflow run |
| `env` | Environment variables for all steps in the job |
| `defaults.run` | Default `shell` and `working-directory` for `run` steps |
| `outputs` | Values exposed to dependent jobs |
| `permissions` | `GITHUB_TOKEN` scopes for this job |
| `concurrency` | Serialize or cancel overlapping runs |
| `container` / `services` | Run the job in a container, with sidecars (see 2.4) |
| `strategy` | Matrix and fail-fast (see 2.5) |

### C. Steps

A step is either an **action** (`uses`) or a **shell command** (`run`). It can't be both.

```yaml
steps:
  - name: Check out code
    uses: actions/checkout@v4           # action step
    with:
      fetch-depth: 0                    # inputs to the action

  - name: Install deps
    id: install                         # needed to reference steps.install.*
    run: npm ci                         # shell step
    shell: bash
    working-directory: ./app
    env:
      CI: true
    timeout-minutes: 5
    continue-on-error: false
```

**Step-level keys**

| Key | Notes |
|---|---|
| `name` | Display name |
| `id` | Required to reference `steps.<id>.outputs/outcome/conclusion` |
| `uses` | `owner/repo@ref`, a local path (`./.github/actions/x`), or `docker://image` |
| `with` | Input parameters for `uses` |
| `run` | Command(s); use `\|` for multi-line scripts |
| `shell` | `bash`, `pwsh`, `python`, `sh`, `cmd`, `powershell`, or a custom template |
| `working-directory` | Directory the command runs in |
| `env` | Step-scoped environment variables |
| `if` | Conditional execution |
| `continue-on-error` | Step failure doesn't fail the job |
| `timeout-minutes` | Per-step timeout |

**Shell defaults:** Linux and macOS use `bash -e {0}` if `bash` is available (otherwise `sh -e {0}`). With an explicit `shell: bash`, it becomes `bash --noprofile --norc -eo pipefail {0}`, which also fails on pipe errors. Windows defaults to `pwsh`.

### D. Conditional logic with `if`

`if` works at both **job** and **step** level.

```yaml
jobs:
  deploy:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - name: Only on PRs
        if: github.event_name == 'pull_request'
        run: echo "PR build"
```

#### Rules and gotchas

- **`${{ }}` is optional in `if`.** GitHub evaluates the value as an expression automatically.
- **If the expression starts with `!`, you must wrap it**, because `!` is a YAML tag indicator:
  ```yaml
  if: ${{ !cancelled() }}      # correct
  # if: !cancelled()           # YAML error
  ```
- **Implicit `success()`:** a step or job with no status function in its `if` behaves as if `success() &&` were prepended. If an earlier step failed, it is skipped.
- A status function such as `always()`, `failure()` or `cancelled()` removes that implicit check.

#### Status check functions

| Function | True when |
|---|---|
| `success()` | All previous steps (or `needs` jobs) succeeded. This is the default. |
| `failure()` | Any previous step (or `needs` job) failed |
| `always()` | Always, even when cancelled. Prefer `!cancelled()` for most cleanup, because `always()` can keep running after a cancel. |
| `cancelled()` | The workflow run was cancelled |

```yaml
- name: Upload logs on failure
  if: failure()
  uses: actions/upload-artifact@v4
  with:
    name: logs
    path: logs/

- name: Cleanup
  if: ${{ always() }}
  run: ./cleanup.sh
```

#### Useful operators and functions

- **Operators:** `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`, `!`, `( )`. String comparisons are **case-insensitive**.
- **Functions:** `contains()`, `startsWith()`, `endsWith()`, `format()`, `join()`, `toJSON()`, `fromJSON()`, `hashFiles()`.

```yaml
if: contains(github.event.head_commit.message, '[skip ci]') == false
if: startsWith(github.ref, 'refs/tags/v')
if: contains(fromJSON('["push","workflow_dispatch"]'), github.event_name)
```

#### Contexts available in `if`

| Location | Available contexts (key ones) |
|---|---|
| `jobs.<job_id>.if` | `github`, `needs`, `vars`, `inputs` |
| `jobs.<job_id>.steps[*].if` | `github`, `needs`, `strategy`, `matrix`, `job`, `runner`, `env`, `vars`, `steps`, `inputs` |

- The `steps` context is **not** available at job-level `if`, because no steps have run yet.
- The `secrets` context is **not** available in `if`. Map the secret to an env var first and test that:
  ```yaml
  env:
    HAS_TOKEN: ${{ secrets.MY_TOKEN != '' }}
  steps:
    - if: env.HAS_TOKEN == 'true'
      run: ./use-token.sh
  ```

#### `outcome` vs `conclusion` (for steps using `continue-on-error`)

| Property | Meaning |
|---|---|
| `steps.<id>.outcome` | Result **before** `continue-on-error` is applied |
| `steps.<id>.conclusion` | Result **after** `continue-on-error` is applied |

```yaml
- id: lint
  run: npm run lint
  continue-on-error: true       # outcome=failure, conclusion=success

- if: steps.lint.outcome == 'failure'
  run: echo "Lint failed but the job continues"
```

#### Conditions on dependent jobs

If a job in `needs` is skipped or fails, the dependent job is skipped by default. Override that with a status function:

```yaml
notify:
  needs: [build, test]
  if: ${{ always() }}            # runs regardless of build/test result
  runs-on: ubuntu-latest
  steps:
    - run: echo "Build result: ${{ needs.build.result }}"
```

`needs.<id>.result` can be `success`, `failure`, `cancelled`, or `skipped`.

### Complete example

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm ci
      - id: unit
        run: npm test
        continue-on-error: true

      - name: Upload coverage on failure
        if: steps.unit.outcome == 'failure'
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

      - name: Fail the job if tests failed
        if: steps.unit.outcome == 'failure'
        run: exit 1

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying..."

  cleanup:
    needs: [test, deploy]
    if: ${{ always() }}
    runs-on: ubuntu-latest
    steps:
      - run: echo "Cleanup regardless of result"
```

## 2.2 Implement dependencies between jobs



### A. Default behavior

Jobs run **in parallel** unless you declare a dependency with `needs`. A job with `needs` waits until every listed job has finished.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps: [...]

  test:
    needs: build              # waits for build
    runs-on: ubuntu-latest
    steps: [...]

  deploy:
    needs: [build, test]      # waits for both
    runs-on: ubuntu-latest
    steps: [...]
```

```
build ──► test ──► deploy
  └──────────────────▲
```

### B. `needs` syntax

| Form | Example |
|---|---|
| Single job | `needs: build` |
| Multiple jobs (array) | `needs: [build, test]` |
| Multiple jobs (list) | `needs:` followed by `- build` and `- test` |

- Values are **job IDs** (the key under `jobs:`), not display `name`s.
- **Circular dependencies** (A needs B, B needs A) make the workflow invalid.
- A `needs` reference to a non-existent job ID is a validation error.
- The dependency graph can fan out (one job feeds many) and fan in (many feed one).

### C. What happens when a needed job fails or is skipped

| Needed job result | Dependent job (default) |
|---|---|
| `success` | Runs |
| `failure` | **Skipped** |
| `cancelled` | **Skipped** |
| `skipped` | **Skipped** |

A skipped job propagates down the chain: if `B` needs `A`, and `C` needs `B`, a failure in `A` skips both `B` and `C`.

#### Overriding the default

Use a status function in the job-level `if`:

```yaml
notify:
  needs: [build, test]
  if: ${{ always() }}                  # run regardless of outcome
  runs-on: ubuntu-latest
  steps:
    - run: echo "Done"

rollback:
  needs: deploy
  if: ${{ failure() }}                 # only if a needed job failed
  runs-on: ubuntu-latest
  steps:
    - run: ./rollback.sh
```

A status function removes the implicit `success()` check. Without one, `if` is combined with `success()`.

**Tip:** if you want "run unless cancelled", use `!cancelled()`.

### D. The `needs` context

Inside a dependent job you can read data from the jobs listed in its `needs`:

| Property | Meaning |
|---|---|
| `needs.<job_id>.result` | `success`, `failure`, `cancelled`, or `skipped` |
| `needs.<job_id>.outputs.<name>` | Output values the job declared |

Only **direct** dependencies are in the `needs` context. If `C` needs `B` and `B` needs `A`, `C` cannot read `needs.A` unless it also lists `A`.

```yaml
deploy:
  needs: [build, test]
  if: needs.build.result == 'success' && needs.test.result == 'success'
```

The `needs` context is available at job-level `if`, `runs-on`, `strategy`, `env` and `with` (for reusable workflow calls), and in step-level expressions.

### E. Passing data between jobs

Jobs run on separate runners, so the filesystem and environment variables are **not shared**. There are three mechanisms.

#### Job outputs (small string values)

1. A step writes to `$GITHUB_OUTPUT`.
2. The job maps the step output to a job output.
3. A dependent job reads `needs.<job>.outputs.<name>`.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.ver.outputs.version }}
      image_tag: ${{ steps.ver.outputs.tag }}
    steps:
      - id: ver
        run: |
          echo "version=1.4.2" >> "$GITHUB_OUTPUT"
          echo "tag=myapp:1.4.2" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying ${{ needs.build.outputs.version }}"
```

**Limits and rules**

- Outputs are **strings** only. Use `toJSON()` and `fromJSON()` for structured data.
- Each output is limited to **1 MB**, and total outputs per workflow run to **50 MB**.
- Outputs that contain **secrets** are redacted and not passed.
- With matrix jobs, outputs from different legs can overwrite one another, so use unique output names or artifacts.

Multi-line outputs use a delimiter:

```yaml
run: |
  {
    echo "notes<<EOF"
    cat CHANGELOG.md
    echo "EOF"
  } >> "$GITHUB_OUTPUT"
```

#### Artifacts (files)

```yaml
build:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - run: npm ci && npm run build
    - uses: actions/upload-artifact@v4
      with:
        name: dist
        path: dist/

deploy:
  needs: build
  runs-on: ubuntu-latest
  steps:
    - uses: actions/download-artifact@v4
      with:
        name: dist
        path: dist/
    - run: ./deploy.sh dist/
```

- In `upload-artifact@v4`, artifact names must be **unique per workflow run** (no overwriting by default).
- Artifacts are the right choice for build outputs, test reports and binaries.

#### Cache (dependencies, not handoff)

`actions/cache` speeds up repeated installs but is **not guaranteed** to be present, so don't use it as the reliable way to pass build results.

| Need | Use |
|---|---|
| Small string/flag/version | Job `outputs` |
| Files, binaries, reports | Artifacts |
| Speed up dependency installs | Cache |

### Common dependency patterns

#### Sequential pipeline

```yaml
lint:   {runs-on: ubuntu-latest, steps: [...]}
test:   {needs: lint,  runs-on: ubuntu-latest, steps: [...]}
build:  {needs: test,  runs-on: ubuntu-latest, steps: [...]}
deploy: {needs: build, runs-on: ubuntu-latest, steps: [...]}
```

#### Fan-out / fan-in

```yaml
jobs:
  setup:
    runs-on: ubuntu-latest
    steps: [...]
  unit:
    needs: setup
    runs-on: ubuntu-latest
    steps: [...]
  integration:
    needs: setup
    runs-on: ubuntu-latest
    steps: [...]
  package:
    needs: [unit, integration]     # waits for both parallel jobs
    runs-on: ubuntu-latest
    steps: [...]
```

```
        ┌─► unit ───────┐
setup ──┤               ├──► package
        └─► integration ┘
```

- Always-run notification

```yaml
notify:
  needs: [build, test, deploy]
  if: ${{ always() }}
  runs-on: ubuntu-latest
  steps:
    - run: |
        echo "build:  ${{ needs.build.result }}"
        echo "test:   ${{ needs.test.result }}"
        echo "deploy: ${{ needs.deploy.result }}"
```

- Dynamic matrix from an earlier job

```yaml
jobs:
  discover:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.set.outputs.matrix }}
    steps:
      - id: set
        run: echo 'matrix=["18","20","22"]' >> "$GITHUB_OUTPUT"

  test:
    needs: discover
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node: ${{ fromJSON(needs.discover.outputs.matrix) }}
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
```

#### Complete example

```yaml
name: Pipeline

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.ver.outputs.version }}
    steps:
      - uses: actions/checkout@v4
      - id: ver
        run: echo "version=$(cat VERSION)" >> "$GITHUB_OUTPUT"
      - run: npm ci && npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test

  deploy:
    needs: [build, test]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
          path: dist/
      - run: ./deploy.sh "${{ needs.build.outputs.version }}"

  notify:
    needs: [build, test, deploy]
    if: ${{ always() }}
    runs-on: ubuntu-latest
    steps:
      - run: echo "Pipeline finished"
```

## 2.3 Use workflow commands and environment variables



### A. Overview

| Mechanism | Purpose | How it's used |
|---|---|---|
| **Workflow commands** | Talk to the runner: annotations, log grouping, masking | `echo "::command::message"` written to stdout |
| **Environment files** | Set env vars, outputs, PATH, summaries | Append to `$GITHUB_ENV`, `$GITHUB_OUTPUT`, `$GITHUB_PATH`, `$GITHUB_STEP_SUMMARY` |
| **Environment variables** | Pass config to steps | `env:` at workflow, job or step level, plus defaults set by GitHub |

### B. Workflow commands (stdout syntax)

```
::command parameter1={data},parameter2={data}::{command value}
```

#### Logging and annotation commands

| Command | Effect |
|---|---|
| `::debug::msg` | Debug message, shown only when step debug logging is enabled (`ACTIONS_STEP_DEBUG=true`) |
| `::notice::msg` | Notice annotation |
| `::warning::msg` | Warning annotation |
| `::error::msg` | Error annotation (does **not** fail the step by itself) |
| `::group::title` and `::endgroup::` | Collapsible log section |
| `::add-mask::value` | Redacts a value in all later logs |
| `::stop-commands::token` and `::token::` | Pauses and resumes command processing |

**Annotation parameters** (optional): `title`, `file`, `line`, `endLine`, `col`, `endColumn`.

```yaml
steps:
  - name: Annotate
    run: |
      echo "::notice title=Build::Build started"
      echo "::warning file=app.js,line=10,col=5::Deprecated API"
      echo "::error file=app.js,line=42::Null pointer"

  - name: Grouped logs
    run: |
      echo "::group::Install dependencies"
      npm ci
      echo "::endgroup::"

  - name: Mask a runtime value
    run: |
      TOKEN=$(./get-token.sh)
      echo "::add-mask::$TOKEN"
      echo "TOKEN=$TOKEN" >> "$GITHUB_ENV"
```

**Key points**

- `::error::` only creates an annotation. To fail the step, exit non-zero (`exit 1`).
- `::add-mask::` only works for values emitted **after** the command runs.
- `::stop-commands::` prevents untrusted log output from being interpreted as commands. Use a random token.
- Workflow commands work from any shell, since they are plain text on stdout.

### C. Environment files

Append `NAME=value` lines to the file whose path is held in the variable.

| File variable | Effect | Scope |
|---|---|---|
| `$GITHUB_ENV` | Sets an env var | **Subsequent** steps in the same job |
| `$GITHUB_OUTPUT` | Sets a step output | Read via `steps.<id>.outputs.<name>`; job outputs go to other jobs |
| `$GITHUB_PATH` | Prepends a directory to `PATH` | Subsequent steps in the job |
| `$GITHUB_STEP_SUMMARY` | Adds Markdown to the run summary page | Per step (1 MiB limit) |
| `$GITHUB_STATE` | Passes data from an action's `pre`/`main` to `post` | Used inside actions |

```yaml
steps:
  - id: meta
    run: |
      echo "VERSION=1.2.3" >> "$GITHUB_ENV"        # env var for later steps
      echo "sha_short=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"   # step output
      echo "$HOME/.local/bin" >> "$GITHUB_PATH"    # extend PATH
      echo "### Build OK :rocket:" >> "$GITHUB_STEP_SUMMARY"

  - run: echo "Version $VERSION / ${{ steps.meta.outputs.sha_short }}"
```

#### Multi-line values (delimiter syntax)

```yaml
run: |
  {
    echo "CHANGELOG<<EOF"
    cat CHANGELOG.md
    echo "EOF"
  } >> "$GITHUB_ENV"
```

Use a delimiter that can't appear in the content. A random one is safest against injection.

#### PowerShell on Windows

```yaml
- shell: pwsh
  run: |
    "VERSION=1.2.3" | Out-File -FilePath $env:GITHUB_ENV -Append
    "key=value"     | Out-File -FilePath $env:GITHUB_OUTPUT -Append
```

#### Deprecated commands

| Old | Replacement |
|---|---|
| `::set-output name=x::v` | `echo "x=v" >> $GITHUB_OUTPUT` |
| `::save-state name=x::v` | `echo "x=v" >> $GITHUB_STATE` |
| `::set-env name=x::v` | `echo "x=v" >> $GITHUB_ENV` (disabled) |
| `::add-path::dir` | `echo "dir" >> $GITHUB_PATH` (disabled) |

### D. Environment variables

#### Scopes (most specific wins)

```yaml
env:                       # workflow level: all jobs
  APP_ENV: ci
  LOG_LEVEL: info

jobs:
  build:
    runs-on: ubuntu-latest
    env:                   # job level: all steps in this job
      LOG_LEVEL: debug
    steps:
      - run: echo "$APP_ENV $LOG_LEVEL"      # ci debug
      - env:               # step level: this step only
          LOG_LEVEL: trace
        run: echo "$LOG_LEVEL"               # trace
```

Precedence: **step > job > workflow**.

#### Default environment variables

Set automatically on every runner:

| Variable | Value |
|---|---|
| `CI`, `GITHUB_ACTIONS` | `true` |
| `GITHUB_REPOSITORY` | `owner/repo` |
| `GITHUB_SHA` | Commit SHA that triggered the run |
| `GITHUB_REF`, `GITHUB_REF_NAME`, `GITHUB_REF_TYPE` | Full ref, short name, `branch`/`tag` |
| `GITHUB_EVENT_NAME`, `GITHUB_EVENT_PATH` | Trigger name, path to event JSON payload |
| `GITHUB_ACTOR` | User who triggered the run |
| `GITHUB_WORKFLOW`, `GITHUB_JOB` | Workflow name, job ID |
| `GITHUB_RUN_ID`, `GITHUB_RUN_NUMBER`, `GITHUB_RUN_ATTEMPT` | Run identifiers |
| `GITHUB_WORKSPACE` | Checkout directory |
| `RUNNER_OS`, `RUNNER_ARCH` | `Linux`/`Windows`/`macOS`, `X64`/`ARM64` |
| `RUNNER_TEMP`, `RUNNER_TOOL_CACHE` | Temp dir (cleaned per job), tool cache |

**Rule:** you can't override `GITHUB_*` and `RUNNER_*` variables (via `env` or `$GITHUB_ENV`). `CI` is an exception.

#### Two ways to read a variable: they evaluate at different times

| Syntax | Evaluated by | When |
|---|---|---|
| `${{ env.NAME }}` | GitHub Actions | Before the step is sent to the runner |
| `$NAME` (bash) / `$env:NAME` (pwsh) / `%NAME%` (cmd) | The shell | At runtime on the runner |

```yaml
- run: echo "${{ env.APP_ENV }}"   # text substituted into the script
- run: echo "$APP_ENV"             # shell reads the real variable
```

Variables written to `$GITHUB_ENV` are **not** available in `${{ env.* }}` within the same step. They apply to later steps only.

#### Where the `env` context is available

| Location | `env` context? |
|---|---|
| Step `run`, `with`, `env`, `if`, `name` | Yes |
| `jobs.<id>.runs-on` | No |
| `jobs.<id>.if` | No |
| Workflow-level `env` itself | No (use `github`, `secrets`, `vars`, `inputs`) |

#### `env` vs `vars` vs `secrets`

| | `env` | `vars` | `secrets` |
|---|---|---|---|
| Defined in | Workflow file | Repo, environment or org settings | Repo, environment or org settings |
| Purpose | Local, per-run config | Non-sensitive shared config | Sensitive values |
| Log masking | No | No | Yes |
| Access | `env.X` / `$X` | `vars.X` | `secrets.X` |

### E. Security: avoid script injection

Don't interpolate untrusted input (PR titles, branch names, issue bodies) directly into `run`. GitHub substitutes it **before** the shell parses the script.

```yaml
# VULNERABLE
- run: echo "${{ github.event.pull_request.title }}"

# SAFE: pass through an env var; the shell treats it as data
- env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: echo "$PR_TITLE"
```

### Complete example

```yaml
name: Commands and Env

on: [push]

env:
  APP_ENV: ci

jobs:
  demo:
    runs-on: ubuntu-latest
    env:
      LOG_LEVEL: info
    steps:
      - uses: actions/checkout@v4

      - id: meta
        name: Compute metadata
        run: |
          echo "BUILD_ID=${GITHUB_RUN_ID}-${GITHUB_RUN_ATTEMPT}" >> "$GITHUB_ENV"
          echo "short_sha=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"
          echo "$GITHUB_WORKSPACE/bin" >> "$GITHUB_PATH"

      - name: Use values
        run: |
          echo "::group::Details"
          echo "Env: $APP_ENV, Build: $BUILD_ID"
          echo "SHA: ${{ steps.meta.outputs.short_sha }}"
          echo "::endgroup::"
          echo "::notice title=Info::OS is $RUNNER_OS"

      - name: Summary
        if: ${{ always() }}
        run: |
          echo "### Result" >> "$GITHUB_STEP_SUMMARY"
          echo "- Build \`$BUILD_ID\` on **$RUNNER_OS**" >> "$GITHUB_STEP_SUMMARY"
```

## 2.4 Use Service Containers (services:)

Use service containers (`services:`) for dependent services (databases, queues); configure ports, health checks, and container options

### A. Overview

A **service container** is a Docker container that runs alongside a job as a sidecar. It provides a dependent service (database, cache, message queue) that your tests or app need. GitHub creates the container before the job's steps start and destroys it when the job finishes.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:                      # service ID (also the hostname in container jobs)
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - run: psql -h localhost -U postgres -c "select 1"
        env:
          PGPASSWORD: postgres
```

**Requirements and limits**

- Service containers are supported **only on Linux runners** (GitHub-hosted `ubuntu-*` or self-hosted Linux with Docker). Windows and macOS runners don't support `services:` or `container:`.
- Defined at **job level** (`jobs.<job_id>.services`), never at workflow or step level.
- One service per key. Each service must specify `image`.
- Each job gets its own fresh services. Jobs don't share them.
- Services start **before** any step, including `actions/checkout`.

### B. `services.<service_id>` keys

| Key | Purpose |
|---|---|
| `image` | Docker image (required), such as `redis:7`, `postgres:16` |
| `credentials` | `username` and `password` for a private registry |
| `env` | Environment variables inside the service container |
| `ports` | Ports to map to the host |
| `volumes` | Volumes to mount (`name:/path`, `/host:/container`) |
| `options` | Extra `docker create` flags (health checks, resources, etc.) |

```yaml
services:
  private-db:
    image: ghcr.io/my-org/custom-db:1.0
    credentials:
      username: ${{ github.actor }}
      password: ${{ secrets.GITHUB_TOKEN }}
```

### C. Networking: two scenarios

How you reach the service depends on whether the **job itself** runs in a container.

#### Job runs directly on the runner VM (no `container:`)

- The service runs in a container; the job runs on the host.
- You **must map ports** with `ports:`.
- Connect through **`localhost`** (or `127.0.0.1`) on the **host port**.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      redis:
        image: redis:7
        ports:
          - 6379:6379          # host:container
    steps:
      - run: redis-cli -h localhost -p 6379 ping
```

#### Job runs in a container (`container:`)

- The job and services share a user-defined Docker network.
- Connect using the **service ID as the hostname** (for example `redis`, `postgres`).
- **Port mapping isn't needed** to reach the service from the job. All container ports are accessible within the network.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container: node:20
    services:
      redis:
        image: redis:7
    steps:
      - run: redis-cli -h redis -p 6379 ping    # hostname = service ID
```

| | Job on host | Job in `container:` |
|---|---|---|
| Hostname | `localhost` | Service ID (e.g. `redis`) |
| `ports:` required | **Yes** | No |
| Port used | The mapped host port | The container's own port |

### D. Port mapping syntax

| Syntax | Meaning |
|---|---|
| `8080:80` | Map host port 8080 to container port 80 |
| `6379` | Map container port 6379 to a **random** free host port |
| `127.0.0.1:5432:5432` | Bind only to the loopback interface |

When you use a random host port, read it from the `job.services` context:

```yaml
services:
  redis:
    image: redis:7
    ports:
      - 6379/tcp          # random host port

steps:
  - run: redis-cli -h localhost -p ${{ job.services.redis.ports['6379'] }} ping
```

The `job.services.<service_id>` context exposes:

| Property | Meaning |
|---|---|
| `id` | The container ID |
| `network` | The container network ID |
| `ports` | Map of container port to host port |

### E. Health checks

The job's first step might run before the service is actually ready to accept connections. Health checks tell the runner to **wait until the service is healthy**.

Health checks are configured through `options:` using Docker flags:

| Flag | Meaning |
|---|---|
| `--health-cmd` | Command to run inside the container |
| `--health-interval` | Time between checks (e.g. `10s`) |
| `--health-timeout` | Max time a single check may take |
| `--health-retries` | Consecutive failures before "unhealthy" |
| `--health-start-period` | Grace period before failures count |

```yaml
services:
  postgres:
    image: postgres:16
    env:
      POSTGRES_PASSWORD: postgres
    options: >-
      --health-cmd "pg_isready -U postgres"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5

  redis:
    image: redis:7
    options: >-
      --health-cmd "redis-cli ping"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5

  mysql:
    image: mysql:8
    env:
      MYSQL_ROOT_PASSWORD: root
    options: >-
      --health-cmd "mysqladmin ping -h 127.0.0.1"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

**Behavior:** the runner waits for the service to report healthy before starting the job's steps. If the service never becomes healthy, the job fails during setup.

### F. Container options (`options`)

`options` passes extra flags to `docker create`. Use it for health checks and resource or capability settings.

```yaml
services:
  elasticsearch:
    image: elasticsearch:8.13.0
    env:
      discovery.type: single-node
      xpack.security.enabled: "false"
    ports:
      - 9200:9200
    options: >-
      --health-cmd "curl -fs http://localhost:9200/_cluster/health"
      --health-interval 10s
      --health-retries 10
      --memory 2g
      --cpus 1
```

**Not allowed in `options`:** flags that GitHub sets itself, namely `--network` and `--entrypoint` (the latter can't be overridden through `options`). Use `ports`, `volumes`, and `env` for those concerns where possible.

Use YAML folded scalar `>-` to keep long options readable.

### Overriding command or entrypoint

Services don't have a `command:` key. To pass arguments to the image's entrypoint, use `options` (limited) or choose an image or tag that already has the behavior you need. To run a custom setup, use a step after the service is healthy (migrations, seed scripts).

### Service containers vs. alternatives

| Approach | When to use |
|---|---|
| `services:` | Databases, caches, queues needed during tests; lifecycle managed by Actions |
| `docker run` or `docker compose` in a step | Windows/macOS runners, or full control over lifecycle and complex multi-container setups |
| Action-based setup (e.g. `ankane/setup-postgres`) | Install a native service on the runner |

### Complete example: Postgres and Redis with a container job

```yaml
name: Integration Tests

on: [push, pull_request]

jobs:
  integration:
    runs-on: ubuntu-latest
    container: node:20            # job runs in a container

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: secret
          POSTGRES_DB: appdb
        options: >-
          --health-cmd "pg_isready -U app -d appdb"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      redis:
        image: redis:7
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    env:
      DATABASE_URL: postgres://app:secret@postgres:5432/appdb   # hostname = service ID
      REDIS_URL: redis://redis:6379

    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run migrate
      - run: npm test
```

#### Same job directly on the runner (host)

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: secret
          POSTGRES_DB: appdb
        ports:
          - 5432:5432                 # required on host
        options: >-
          --health-cmd "pg_isready -U app -d appdb"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    env:
      DATABASE_URL: postgres://app:secret@localhost:5432/appdb   # localhost
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test
```

## 2.5 Use strategy and matrix to Generate Job Variations

Use `strategy` and `matrix` to generate job variations (operating system, language/runtime versions); apply `include`/`exclude`; control `fail-fast` and `max-parallel`; optimize matrix size for cost and performance; consider runner image changes (Ubuntu 20.04 deprecation, migration of `windows-latest` to Windows Server 2025)


### A. Overview

`strategy.matrix` creates **multiple job runs from one job definition**. Each combination of matrix values becomes its own job on its own runner.

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: [18, 20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm ci && npm test
```

This produces **2 × 3 = 6 jobs** (the Cartesian product of all variables).

| Key | Purpose |
|---|---|
| `strategy.matrix` | Defines the variables and their values |
| `strategy.matrix.include` | Adds extra combinations or extra keys |
| `strategy.matrix.exclude` | Removes specific combinations |
| `strategy.fail-fast` | Cancel the other matrix jobs when one fails (default `true`) |
| `strategy.max-parallel` | Cap on concurrently running matrix jobs |

**Limits**

- A matrix can generate at most **256 jobs per workflow run**.
- Matrix jobs are independent jobs and follow the same runner concurrency limits as any other job.
- The `matrix` context is available in `runs-on`, `name`, `if`, `env`, `steps`, `container`, `services`, `timeout-minutes` and `continue-on-error`. It is not available in `strategy.matrix` itself.

### B. The `matrix` and `strategy` contexts

| Context | Property | Meaning |
|---|---|---|
| `matrix` | `matrix.<key>` | Value of that variable in the current job |
| `strategy` | `strategy.fail-fast` | Whether fail-fast is on |
| `strategy` | `strategy.job-index` | Zero-based index of this matrix job |
| `strategy` | `strategy.job-total` | Total number of matrix jobs |
| `strategy` | `strategy.max-parallel` | Configured parallel limit |

Matrix jobs are named automatically as `jobname (value1, value2, ...)`, for example `test (ubuntu-latest, 20)`. Override with `name: Test on ${{ matrix.os }} / Node ${{ matrix.node }}`.

### C. Variations: OS and language/runtime versions

#### Operating system

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
runs-on: ${{ matrix.os }}
```

#### Runtime versions

```yaml
strategy:
  matrix:
    python: ["3.10", "3.11", "3.12", "3.13"]
steps:
  - uses: actions/setup-python@v5
    with:
      python-version: ${{ matrix.python }}
```

**Quote versions that look like numbers.** In YAML, `3.10` is parsed as the float `3.1`, so write `"3.10"`.

#### Non-scalar values (objects)

```yaml
strategy:
  matrix:
    target:
      - {name: linux,   os: ubuntu-latest,  arch: x64}
      - {name: windows, os: windows-latest, arch: x64}
      - {name: mac,     os: macos-latest,   arch: arm64}
runs-on: ${{ matrix.target.os }}
```

#### Dynamic matrix from JSON

```yaml
strategy:
  matrix:
    version: ${{ fromJSON(needs.discover.outputs.versions) }}
```

### D. `include`

`include` has two uses.

#### Add a new combination

```yaml
strategy:
  matrix:
    os: [ubuntu-latest]
    node: [18, 20]
    include:
      - os: windows-latest      # new combo that doesn't exist in the product
        node: 22
```

Result: 3 jobs (ubuntu/18, ubuntu/20, windows/22).

#### Add extra keys to existing combinations

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [18, 20]
    include:
      - os: ubuntu-latest
        node: 20
        experimental: true      # added to the matching combination
      - os: windows-latest
        npm_cmd: npm.cmd        # added to ALL windows combos
```

#### Rules for `include`

| Rule | Detail |
|---|---|
| Processed **after** `exclude` | An include can re-add something that was excluded |
| Matching | An include entry is merged into every original combination for which **all of its original-matrix keys match** |
| No overwriting | An include **cannot overwrite** a value that came from the original matrix. If it would, it becomes a **new** combination instead |
| New keys | Added keys may be overwritten by later includes |
| No match | If nothing matches, a **new job** is created |

```yaml
matrix:
  fruit: [apple, pear]
  animal: [cat, dog]
  include:
    - color: green                       # no original keys: added to ALL 4 jobs
    - color: pink
      animal: cat                        # added to apple/cat and pear/cat
    - fruit: apple
      shape: circle                      # added to apple/cat and apple/dog
    - fruit: banana                      # no match: NEW job (banana only)
    - fruit: banana
      animal: cat                        # no match: NEW job (banana/cat)
```

Note on the `color` entries: the second `color: pink` include overwrites the first `color: green` on the cat jobs, because `color` is an added key, not an original one.

### E. `exclude`

Removes combinations from the generated product. A partial entry excludes **every** combination that matches it.

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
    node: [18, 20, 22]
    exclude:
      - os: macos-latest          # removes ALL macOS jobs with node 18
        node: 18
      - os: windows-latest
        node: 22
```

Result: 9 − 2 = 7 jobs.

**Rules for `exclude`**

- Processed **before** `include`.
- Can only match **original matrix values**, not keys added by `include`.
- A partial match is enough. `exclude: [{os: macos-latest}]` removes every macOS job.
- Excluding something that doesn't exist is **not** an error.

### F. `fail-fast`

```yaml
strategy:
  fail-fast: false
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [18, 20]
```

| Value | Behavior |
|---|---|
| `true` (**default**) | The first failing matrix job **cancels** all in-progress and queued jobs of that matrix |
| `false` | Every matrix job runs to completion regardless of others |

Notes:

- `fail-fast` applies to the **single matrix** of that job only.
- It can be an expression: `fail-fast: ${{ github.event_name == 'pull_request' }}`.
- Use `false` when you want the complete compatibility report across all combinations. Use `true` to save minutes when any failure blocks merging anyway.

#### `continue-on-error` with an experimental leg

```yaml
strategy:
  fail-fast: true
  matrix:
    node: [20, 22]
    experimental: [false]
    include:
      - node: 24
        experimental: true
continue-on-error: ${{ matrix.experimental }}
```

A failing experimental job doesn't fail the workflow or trigger `fail-fast` cancellation of the others.

### G. `max-parallel`

```yaml
strategy:
  max-parallel: 2
  matrix:
    env: [dev, staging, prod]
```

- Limits how many matrix jobs run **at the same time**.
- Default: as many as the runner pool and your plan's concurrency limits allow.
- Useful to avoid overwhelming a shared resource (a test database, a rate-limited API, a deployment target) or to control cost spikes.
- `max-parallel: 1` runs matrix jobs sequentially.

### H. Optimizing matrix size for cost and performance

#### Cost basics

| Runner | Minute multiplier (private repos) |
|---|---|
| Linux (x64) | 1× |
| Windows | 2× |
| macOS | 10× |

Standard GitHub-hosted runners are **free for public repositories**. Larger runners are billed separately per minute. Check current pricing before sizing a matrix.

#### Strategies

| Technique | How |
|---|---|
| **Test the full matrix only where it matters** | Run Linux across all versions. Run Windows and macOS on only the oldest and newest |
| **Use `exclude`** | Drop low-value combinations |
| **Use `include` instead of a full product** | List only the exact combos you need |
| **Gate the expensive legs** | `if: github.event_name == 'push'` or on `main` only |
| **Fail fast on PRs** | `fail-fast: true` stops wasted minutes |
| **Cache dependencies** | `actions/setup-*` with `cache:`, or `actions/cache` |
| **Set `timeout-minutes`** | Prevent hung matrix legs from burning 360 minutes |
| **Use `concurrency` with `cancel-in-progress`** | Cancel stale runs for superseded commits |
| **Use `paths` filters** | Skip the matrix when irrelevant files changed |
| **Split smoke from full** | A fast single-config job first, then the wide matrix via `needs` |
| **Limit `max-parallel`** | Control shared-resource contention |

#### Lean example: wide on Linux, narrow elsewhere

```yaml
strategy:
  fail-fast: true
  matrix:
    os: [ubuntu-latest]
    node: [18, 20, 22]
    include:
      - os: windows-latest
        node: 22               # one Windows leg
      - os: macos-latest
        node: 22               # one macOS leg
```

Total: 5 jobs, instead of 9 with a full product.

#### Conditional step per leg

```yaml
- name: Run slow e2e only on one leg
  if: matrix.os == 'ubuntu-latest' && matrix.node == 22
  run: npm run test:e2e
```

### Runner image changes to consider

Runner labels such as `*-latest` **move over time**, and old images are **retired**, which can break matrices.

| Change | What to know |
|---|---|
| **Ubuntu 20.04 (`ubuntu-20.04`) retired** | GitHub deprecated it and finished removal in **April 2025**, with scheduled brownouts first (jobs fail during those windows). Any matrix entry still using `ubuntu-20.04` **fails or never gets a runner**. Move to `ubuntu-22.04` or `ubuntu-24.04` |
| **`ubuntu-latest`** | Now points to **Ubuntu 24.04** |
| **`windows-latest` → Windows Server 2025** | Migrated from Windows Server 2022 starting **September 2025**. `windows-2019` was retired in mid-2025 |
| **`macos-latest`** | Points to a recent Apple-silicon (arm64) image. Older Intel images such as `macos-13` have been retired. Use a specific label if you need a particular version or architecture |

**Practical guidance**

- **`*-latest` is convenient but unpinned.** The OS version, preinstalled tool versions, and default shells can change under you. For stable builds, pin explicitly, for example `ubuntu-24.04`, `windows-2025`, `macos-15`.
- **Test both during migrations.** Add both the old and new image to the matrix while verifying:
  ```yaml
  matrix:
    os: [windows-2022, windows-2025]
  ```
- **Preinstalled software changes.** Newer images update default toolchain versions (compilers, SDKs, Visual Studio, Python, Node). Pin toolchains with `actions/setup-*`.
- **Architecture matters.** Use `ubuntu-24.04-arm` or `windows-11-arm` for Arm builds, and check that your dependencies support it.
- **Check the source of truth.** The `actions/runner-images` repository publishes the image lists, announcements and deprecation notices. Verify the current labels there, since images are added and retired regularly.
- **Audit workflows.** Search for hard-coded retired labels, and watch for deprecation warnings in the run annotations.

### Complete example

```yaml
name: CI Matrix

on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    name: Node ${{ matrix.node }} on ${{ matrix.os }}
    runs-on: ${{ matrix.os }}
    timeout-minutes: 15
    continue-on-error: ${{ matrix.experimental }}

    strategy:
      fail-fast: false
      max-parallel: 4
      matrix:
        os: [ubuntu-24.04, windows-2025]
        node: [18, 20, 22]
        experimental: [false]
        exclude:
          - os: windows-2025
            node: 18                  # skip old Node on Windows
        include:
          - os: ubuntu-24.04
            node: 24
            experimental: true        # new combo, allowed to fail
          - os: macos-15
            node: 22
            experimental: false       # single macOS leg

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
          cache: npm

      - run: npm ci
      - run: npm test

      - name: E2E (one leg only)
        if: matrix.os == 'ubuntu-24.04' && matrix.node == 22
        run: npm run test:e2e
```

## 2.6 Implement YAML Anchors and Aliases (`&`, `*`, `<<`)

Implement YAML anchors and aliases (`&`, `*`, and merge `<<`) to reuse repeated mappings/steps within a single workflow file

### 1. Overview

YAML lets you **define a value once and reuse it** within the same file:

| Symbol | Name | Purpose |
|---|---|---|
| `&name` | **Anchor** | Labels a node (scalar, mapping or sequence) so it can be reused |
| `*name` | **Alias** | Inserts a copy of the anchored node |
| `<<: *name` | **Merge key** | Merges an anchored mapping's keys into the current mapping, letting you override some |

GitHub Actions added anchor and alias support in **September 2025**. Before that, a workflow using `&` or `*` failed validation.

**Scope is a single file.** Anchors can't be referenced across files, composite actions or reusable workflows. For cross-file reuse, use reusable workflows or composite actions (outside this topic).

> **Merge key caveat:** `<<` comes from YAML 1.1, while GitHub's workflow parser follows YAML 1.2 rules. At the time of writing, GitHub's documentation says merge keys are **not supported** in workflow files. Because this changes over time, verify against the current "Workflow syntax" docs, and don't rely on `<<` in production workflows without testing it. If a question mentions `<<`, know the YAML semantics (below), but also know it may be rejected by Actions.

### 2. Anchors and aliases: syntax

```yaml
defaults: &default_env        # anchor a mapping
  NODE_ENV: test
  CI: "true"

other: *default_env           # alias: an identical copy of the mapping
```

Rules:

| Rule | Detail |
|---|---|
| Define before use | An anchor must appear **earlier** in the file than any alias that references it |
| Names | Letters, digits, `-` and `_`. Names are **case-sensitive** |
| Reusable node types | Scalars, mappings, sequences |
| Alias = whole node | An alias is replaced by the **entire** anchored node |
| No partial override | Using `*name` alone cannot change any key inside the node (that is what `<<` is for) |
| Re-anchoring | Redefining an anchor name later is allowed, and later aliases use the newer definition |
| Resolved at parse time | The expanded result is what Actions processes. Aliases are not a runtime feature |

### 3. Reusing a scalar

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: &node_version 20
      - run: echo "Node ${{ env.NODE }}"

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: *node_version
```

### 4. Reusing a mapping (env, defaults, `with`)

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    env: &common_env
      NODE_ENV: test
      LOG_LEVEL: info
    steps:
      - run: npm run build

  test:
    runs-on: ubuntu-latest
    env: *common_env              # same env mapping
    steps:
      - run: npm test
```

#### Reusing `defaults`

```yaml
jobs:
  a:
    runs-on: ubuntu-latest
    defaults: &run_defaults
      run:
        shell: bash
        working-directory: ./app
    steps:
      - run: ls

  b:
    runs-on: ubuntu-latest
    defaults: *run_defaults
    steps:
      - run: ls
```

### 5. Reusing a step

An anchor can label a whole step (a mapping inside a sequence). The alias then **replaces the whole list item**.

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - &checkout
        name: Check out code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - *checkout                 # identical step, reused
      - run: npm test
```

#### Reusing a block of steps (sequence)

You can anchor an entire `steps` list when jobs share the same steps:

```yaml
jobs:
  linux:
    runs-on: ubuntu-latest
    steps: &common_steps
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test

  mac:
    runs-on: macos-latest
    steps: *common_steps
```

An alias can't **append to** an anchored sequence. `steps: [*common_steps, ...]` would **nest** a list inside a list, which is invalid for `steps`. To share a prefix and add steps, anchor individual steps instead and alias each one:

```yaml
steps:
  - *checkout
  - *install
  - run: npm run e2e              # job-specific step
```

### 6. Merge key `<<` (YAML semantics)

In standard YAML 1.1, `<<` merges one or more mappings into the current one. **Keys written explicitly in the current mapping win** over merged keys.

```yaml
base: &base
  timeout-minutes: 10
  runs-on: ubuntu-latest

job_a:
  <<: *base                       # inherits both keys
  timeout-minutes: 30             # local key overrides merged key
```

Merge several mappings (earlier ones take precedence):

```yaml
<<: [*base, *extras]
```

**In GitHub Actions:** since merge keys aren't supported by the workflow parser (see the caveat in section 1), the usual alternatives are:

| Need | Alternative |
|---|---|
| Same value in many places | Plain alias `*name` |
| Shared env with overrides | Layer scopes: workflow-level `env` plus job or step `env` (step > job > workflow) |
| Shared step with a variable part | A `matrix` value, or an `env`/`with` expression |
| Large-scale reuse | Reusable workflow (`workflow_call`) or composite action |

### 7. Anchors and `strategy.matrix`

Anchors work well to share matrix definitions:

```yaml
jobs:
  unit:
    runs-on: ${{ matrix.os }}
    strategy: &matrix_strategy
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: [20, 22]
    steps:
      - run: npm test

  lint:
    runs-on: ${{ matrix.os }}
    strategy: *matrix_strategy
    steps:
      - run: npm run lint
```

### 8. Complete example

```yaml
name: CI

on: [push, pull_request]

env: &base_env
  CI: "true"
  NODE_ENV: test

jobs:
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: &default_timeout 15
    env: *base_env
    steps:
      - &checkout
        uses: actions/checkout@v4
      - &setup_node
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    timeout-minutes: *default_timeout
    env: *base_env
    steps:
      - *checkout
      - *setup_node
      - run: npm ci
      - run: npm test
```

Here `base_env`, `default_timeout`, `checkout` and `setup_node` are each defined once.

### 9. Pitfalls and good practice

| Pitfall | Detail |
|---|---|
| Alias before anchor | Parse error: the anchor must come first |
| Cross-file alias | Not possible. Anchors don't leave the file |
| Expressions inside anchors | `${{ }}` in an anchored node is evaluated **per use**, in the context of where the alias appears. For example `${{ matrix.os }}` resolves in whichever job uses it |
| Aliasing something that depends on `id` | Reusing a step with `id: x` in the same job twice creates **duplicate step IDs**, which is a validation error. Aliasing it in different jobs is fine |
| Over-use | Heavy aliasing hurts readability. Prefer reusable workflows or composite actions for substantial reuse |
| Old tooling | Linters, editors and third-party parsers may not yet understand anchors. Check your tooling versions |
| Verifying output | Anchors are resolved at parse time, so debug by checking the job graph in the UI or the validation errors in the Actions tab |
| Debugging merges | A parse error mentioning `<<` or "merge" points to the unsupported merge key |


## 2.7 Use Predefined Contexts

Use predefined contexts (`github`, `runner`, `env`, `vars`, `secrets`, `inputs`, `matrix`, `needs`, `strategy`, `job`, `steps`, `github.event`, `github.ref`) to access workflow, repository, and runtime metadata; understand immutable action behavior and the requirements for version pinning

### 1. Overview

**Contexts** are objects that hold information about the workflow run, the runner, jobs, steps, and secrets. You read them with expression syntax: `${{ <context>.<property> }}`.

| Context | Holds | Typical use |
|---|---|---|
| `github` | Run, repo, actor, event, ref | Branch/tag logic, SHAs, event payload |
| `runner` | The runner executing the job | OS, arch, temp dir, cache paths |
| `env` | Env vars set via `env:` | Read workflow, job or step variables in expressions |
| `vars` | Configuration variables (org, repo or environment) | Non-sensitive shared config |
| `secrets` | Secrets available to the run | Tokens and credentials |
| `inputs` | Inputs of `workflow_dispatch` or `workflow_call` | Parameterize manual or reusable workflows |
| `matrix` | Current matrix combination | `runs-on: ${{ matrix.os }}` |
| `needs` | Results and outputs of direct dependencies | Cross-job data |
| `strategy` | Matrix execution settings | `fail-fast`, `job-index`, `job-total`, `max-parallel` |
| `job` | The current job | `job.status`, `job.container`, `job.services` |
| `steps` | Earlier steps in this job | `steps.<id>.outputs`, `outcome`, `conclusion` |

Related: `jobs` (reusable workflows only, for outputs) and `job`/`runner` are available only at runtime, within steps.

### 2. The `github` context

```yaml
- run: |
    echo "repo:   ${{ github.repository }}"
    echo "actor:  ${{ github.actor }}"
    echo "event:  ${{ github.event_name }}"
    echo "ref:    ${{ github.ref }}"
    echo "sha:    ${{ github.sha }}"
```

| Property | Value |
|---|---|
| `github.repository` | `owner/repo` |
| `github.repository_owner` | Owner name |
| `github.actor` | User who initiated the run |
| `github.triggering_actor` | User who triggered this attempt (differs on re-runs) |
| `github.event_name` | `push`, `pull_request`, `workflow_dispatch`, `schedule`, ... |
| `github.event` | Full webhook payload (see §3) |
| `github.sha` | Commit SHA that triggered the run |
| `github.ref` | Full ref (see §3) |
| `github.ref_name` | Short ref name (`main`, `v1.0.0`, `42/merge`) |
| `github.ref_type` | `branch` or `tag` |
| `github.base_ref` / `github.head_ref` | **PR events only**: target and source branch |
| `github.run_id` / `run_number` / `run_attempt` | Run identifiers |
| `github.workflow` | Workflow name |
| `github.job` | Current job ID |
| `github.workspace` | Checkout directory |
| `github.token` | The `GITHUB_TOKEN` (same as `secrets.GITHUB_TOKEN`) |
| `github.server_url` / `api_url` | GitHub host URLs (useful on GHES) |

### 3. `github.event` and `github.ref`

#### `github.event`

The webhook payload for the triggering event. Its shape depends on the event.

```yaml
if: github.event.pull_request.draft == false
run: echo "${{ github.event.head_commit.message }}"
run: echo "${{ github.event.inputs.environment }}"     # workflow_dispatch (strings)
```

Examples of payload paths: `github.event.pull_request.number`, `github.event.pull_request.head.sha`, `github.event.release.tag_name`, `github.event.issue.labels.*.name`, `github.event.action`.

The same payload is on disk at `$GITHUB_EVENT_PATH`. Many fields are **user-controlled** (titles, branch names, bodies), so treat them as untrusted (see 2.3 and §8 here).

#### `github.ref` by event

| Event | `github.ref` |
|---|---|
| `push` to branch | `refs/heads/<branch>` |
| `push` of tag | `refs/tags/<tag>` |
| `pull_request` | `refs/pull/<number>/merge` |
| `release` | `refs/tags/<tag>` |
| `schedule` | Default branch (`refs/heads/main`) |
| `workflow_dispatch` | Branch or tag the run was started on |

```yaml
if: github.ref == 'refs/heads/main'
if: startsWith(github.ref, 'refs/tags/v')
if: github.ref_type == 'tag'
```

For `pull_request`, `github.sha` is the **merge commit**, not the PR head. Use `github.event.pull_request.head.sha` for the head.

### 4. `runner`, `job`, `steps`, `needs`, `strategy`

| Context | Properties |
|---|---|
| `runner` | `name`, `os` (`Linux`/`Windows`/`macOS`), `arch` (`X86`/`X64`/`ARM`/`ARM64`), `temp`, `tool_cache`, `debug` (`1` if debug logging), `environment` (`github-hosted`/`self-hosted`) |
| `job` | `status` (`success`/`failure`/`cancelled`), `container.id`/`network`, `services.<id>.id`/`network`/`ports` |
| `steps` | `steps.<id>.outputs.<name>`, `.outcome`, `.conclusion` (needs the step `id`) |
| `needs` | `needs.<job_id>.result`, `needs.<job_id>.outputs.<name>` (direct dependencies only) |
| `strategy` | `fail-fast`, `job-index`, `job-total`, `max-parallel` |
| `matrix` | `matrix.<key>` for the current combination |

```yaml
- id: build
  run: echo "artifact=app.zip" >> "$GITHUB_OUTPUT"
- run: echo "${{ steps.build.outputs.artifact }} on ${{ runner.os }}"
- if: job.status == 'failure'
  run: echo "Something failed earlier in this job"
```

### 5. `env`, `vars`, `secrets`, `inputs`

#### `vars` (configuration variables)

- Defined in **org, repo or environment** settings. Precedence: **environment > repository > organization**.
- **Not masked.** Don't store sensitive data here.
- Available in expressions as `${{ vars.NAME }}`, and also usable in `runs-on` and job `if`, which `env` is not.

#### `secrets`

```yaml
env:
  API_TOKEN: ${{ secrets.API_TOKEN }}
steps:
  - run: ./deploy.sh        # reads $API_TOKEN
```

- `secrets.GITHUB_TOKEN` is always present. Its permissions are set by `permissions:`.
- Secrets are **not passed to workflows triggered by pull requests from forks** (and `GITHUB_TOKEN` is read-only there).
- Unavailable in `if` conditions. Map to `env` first (see 2.1).
- Reusable workflows get secrets only if the caller passes them explicitly or uses `secrets: inherit`.

#### `inputs`

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [dev, staging, prod]
        required: true
      dry_run:
        type: boolean
        default: false
jobs:
  deploy:
    if: ${{ !inputs.dry_run }}
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying to ${{ inputs.environment }}"
```

- `inputs.*` **keeps types** (boolean, number, string). `github.event.inputs.*` is **always strings**.
- Works for both `workflow_dispatch` and `workflow_call`.

#### `env`

Reads variables defined with `env:` (workflow, job or step scope). It does **not** include variables added through `$GITHUB_ENV` within the current step, and isn't available in `runs-on` or job-level `if`.

### 6. Where each context is available

The most-tested rows:

| Workflow key | Available contexts |
|---|---|
| `env` (workflow level) | `github`, `secrets`, `inputs`, `vars` |
| `jobs.<id>.if` | `github`, `needs`, `vars`, `inputs` |
| `jobs.<id>.runs-on` | `github`, `needs`, `strategy`, `matrix`, `vars`, `inputs` |
| `jobs.<id>.strategy` | `github`, `needs`, `vars`, `inputs` |
| `jobs.<id>.env` | `github`, `needs`, `strategy`, `matrix`, `vars`, `secrets`, `inputs` |
| `jobs.<id>.outputs` | + `job`, `runner`, `env`, `steps` |
| `jobs.<id>.steps.if` | `github`, `needs`, `strategy`, `matrix`, `job`, `runner`, `env`, `vars`, `steps`, `inputs` (**no `secrets`**) |
| `jobs.<id>.steps.run` / `with` / `env` | All of the above **including `secrets`** |

Mnemonics:

- Nothing step-related (`steps`, `job`, `runner`, `env`) exists before the job starts, so it's absent from `runs-on` and job `if`.
- `secrets` is blocked from `if` everywhere, and from the top-level `jobs.<id>.if`/`runs-on`.
- If you use a context where it isn't allowed, the workflow **fails validation**.

### 7. Immutable actions and version pinning

#### Ways to reference an action

```yaml
- uses: actions/checkout@v4                 # major tag (moves)
- uses: actions/checkout@v4.2.2             # exact tag (can be moved)
- uses: actions/checkout@main               # branch (moves constantly)
- uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683   # full commit SHA
- uses: ./.github/actions/my-action         # local action (uses the checked-out code)
- uses: docker://alpine@sha256:<digest>     # Docker image pinned by digest
```

| Reference | Mutable? | Risk |
|---|---|---|
| Branch | Yes, on every push | Highest |
| Tag (`v4`, `v4.2.2`) | **Yes**, tags can be deleted and re-pushed, or force-moved | A compromised or retagged action runs in your pipeline |
| **Full-length commit SHA** | **No** | Lowest. The content is fixed |
| Docker image tag | Yes | Pin by `@sha256:` digest instead |

#### Immutable behavior

- A **commit SHA** is inherently immutable, and is the **only** way to be certain of the exact code of an action that isn't published as an immutable release.
- GitHub has added **immutable releases** (tags and assets locked once published) and **immutable actions** (versions published as immutable packages). Where an action's publisher uses these, its tag can't be changed or reused. Support depends on the publisher, so **verify each action** rather than assuming.
- Supply-chain incidents (for example the March 2025 compromise of a widely used action whose tags were repointed to malicious code) are the reason SHA pinning is recommended.

#### Pinning requirements and practice

| Requirement | Detail |
|---|---|
| **Full 40-character SHA** | Short SHAs are not accepted for pinning |
| SHA must belong to the action's **own repository** | Verify it isn't from a fork or an unmerged branch |
| Keep a readable comment | `uses: actions/checkout@<sha>  # v4.2.2` |
| Automate updates | **Dependabot** (`github-actions` ecosystem) updates SHA pins and the version comment |
| Enforce by policy | Repo, org or enterprise **allowed-actions** settings can require full-SHA pinning, so unpinned actions fail. Verify the current setting names in the docs |
| Reusable workflows | `uses: org/repo/.github/workflows/x.yml@<sha>` can also be pinned |
| Local actions | Not versioned separately. They run the code in the checked-out ref |
| Third-party vs first-party | Pin **third-party** actions at minimum. `actions/*` and `github/*` are lower risk but still benefit |

```yaml
steps:
  - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4.2.2
  - uses: actions/setup-node@39370e3970a6d050c480ffad4ff0ed4d3fdee5af  # v4.1.0
    with:
      node-version: 20
```

### 8. Security notes

- **Script injection:** never interpolate `github.event.*` text fields (`pull_request.title`, `head_ref`, `issue.body`, `head_commit.message`) straight into `run`. Pass them through `env` (see 2.3).
- **Don't dump secrets.** `toJSON(github)` is fine for debugging, but never `toJSON(secrets)`, and remember `github.token` is inside `github`.
- Contexts are **evaluated before the step runs** (see 2.8). `${{ }}` in `run` is textual substitution.
- Limit blast radius with `permissions:` for `GITHUB_TOKEN`.

Debug snippet:

```yaml
- name: Dump github context
  env:
    GITHUB_CONTEXT: ${{ toJSON(github) }}
  run: echo "$GITHUB_CONTEXT"
```

### 9. Complete example

```yaml
name: Release

on:
  push:
    tags: ["v*"]
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, prod]
        default: staging

permissions:
  contents: read

env:
  REGISTRY: ${{ vars.REGISTRY }}

jobs:
  build:
    runs-on: ${{ vars.RUNNER_LABEL || 'ubuntu-24.04' }}
    outputs:
      version: ${{ steps.ver.outputs.version }}
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4.2.2
      - id: ver
        env:
          REF_NAME: ${{ github.ref_name }}
        run: echo "version=${REF_NAME#v}" >> "$GITHUB_OUTPUT"
      - run: echo "Built on ${{ runner.os }}/${{ runner.arch }}"

  deploy:
    needs: build
    if: github.ref_type == 'tag' || inputs.environment == 'prod'
    runs-on: ubuntu-24.04
    environment: ${{ inputs.environment || 'prod' }}
    steps:
      - name: Deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
          VERSION: ${{ needs.build.outputs.version }}
        run: |
          echo "Deploying $VERSION for ${{ github.actor }}"
          ./deploy.sh
      - if: failure()
        run: echo "Job status: ${{ job.status }}"
```

## 2.8 Evaluate Expressions with ${{ }}

Evaluate expressions with `${{ }}` reference contexts; distinguish static workflow processing from runtime evaluation; prevent secrets from leaking into logs and expressions

### 1. Overview

An **expression** reads contexts, calls functions and compares values. You write it as `${{ <expression> }}`.

```yaml
env:
  IS_MAIN: ${{ github.ref == 'refs/heads/main' }}
  SHORT_SHA: ${{ substr(github.sha, 0, 7) }}
```

| Where | `${{ }}` required? |
|---|---|
| `if:` (job or step) | **Optional**. Required if the expression starts with `!` |
| Any other key (`env`, `with`, `run`, `name`, `runs-on`, ...) | **Required** |

**Literals**

| Type | Examples |
|---|---|
| Boolean | `true`, `false` |
| Null | `null` |
| Number | `711`, `-9.2`, `0xff`, `2.99e-2` |
| String | `'hello'` (**single quotes only**; escape a quote by doubling it: `'It''s'`) |

### 2. Operators

| Operator | Meaning |
|---|---|
| `( )` | Grouping |
| `[ ]` | Index access |
| `.` | Property access |
| `!` | Not |
| `<` `<=` `>` `>=` | Comparison |
| `==` `!=` | Equality |
| `&&` | And |
| `\|\|` | Or |

**Type coercion rules** (a common source of bugs):

| Rule | Detail |
|---|---|
| Loose equality | Types are coerced to **numbers** when they differ |
| `null` → `0`, `true` → `1`, `false` → `0` | |
| String → number | Valid number strings convert, otherwise `NaN` |
| `NaN` | Never equal to anything, including itself |
| String comparison | **Case-insensitive** (`'Main' == 'main'` is true) |
| Objects/arrays | Equal only if they are the same instance |
| Falsy values | `false`, `0`, `-0`, `""`, `''`, `null` |
| `&&` / `\|\|` | Return one of the operands (not a strict boolean), so `${{ vars.X \|\| 'default' }}` gives a default |

### 3. Functions

| Function | Purpose | Example |
|---|---|---|
| `contains(search, item)` | String contains or array has item | `contains(github.event.pull_request.labels.*.name, 'ship')` |
| `startsWith` / `endsWith` | Prefix or suffix, case-insensitive | `startsWith(github.ref, 'refs/tags/')` |
| `format(str, ...)` | `{0}`-style substitution (escape braces `{{` `}}`) | `format('v{0}.{1}', 1, 2)` |
| `join(array, sep)` | Join array into string | `join(matrix.os, ', ')` |
| `toJSON(value)` | Pretty-printed JSON | `toJSON(github.event)` |
| `fromJSON(string)` | Parse JSON into object, array, number, bool | `fromJSON(needs.x.outputs.matrix)` |
| `hashFiles(patterns)` | SHA-256 of matching files (workspace only) | `hashFiles('**/package-lock.json')` |
| `substr` | Not a native function. Use bash, or `format`/`fromJSON` tricks | |

**Status check functions** (only meaningful in `if`): `success()`, `failure()`, `always()`, `cancelled()`.

`fromJSON` also converts string booleans:

```yaml
if: fromJSON(inputs.dry_run) == false      # when the value is the string 'false'
```

> `substr` is **not** an Actions expression function. Use shell parameter expansion instead, for example `${GITHUB_SHA::7}`.

#### Object filters

`*` selects a property across array items:

```yaml
if: contains(github.event.issue.labels.*.name, 'bug')
```

### 4. Static processing vs runtime evaluation

This is the key concept in this topic.

#### Two phases

| Phase | Where | What happens |
|---|---|---|
| **1. Workflow processing (GitHub-side)** | GitHub's servers, before or as each job is dispatched | `${{ }}` expressions are **evaluated and replaced** with their values. YAML anchors are expanded. Matrix is expanded. Validation runs |
| **2. Runtime (runner-side)** | On the runner, inside the step | The shell executes the **already-substituted** text. Shell variables (`$VAR`) are expanded by the shell |

```yaml
- run: echo "${{ github.actor }}"   # GitHub replaces the expression, then bash sees: echo "octocat"
- run: echo "$GITHUB_ACTOR"         # bash expands the variable at runtime
```

#### What this means

| Behavior | Consequence |
|---|---|
| Expressions are **textual substitution** | The script text itself changes before the shell parses it, hence **script injection** risk |
| `${{ env.X }}` is resolved **before the step starts** | Values written to `$GITHUB_ENV` **in the same step** aren't seen |
| Expressions are evaluated **when the key is reached** | A job's `if` is evaluated at job scheduling, so it can't see `steps`. A step's `if` is evaluated just before that step |
| Context availability is **per key** | `runner`, `steps`, `job` don't exist at `runs-on` time. Using a disallowed context is a **validation error** |
| `if` with `${{ }}` inside a larger string | `if: "${{ github.ref }} == 'main'"` becomes a **non-empty string**, which is always **truthy**. Never mix literal text around the expression in `if` |
| Evaluated **per job/leg** | Matrix legs and aliased YAML nodes each get their own evaluation |
| Expressions in `run` can't use **shell** features | `${{ }}` has no loops or command substitution. Use shell logic in the script |

#### Timeline of one job

```
Workflow parsed (YAML, anchors, validation)
  └─ Matrix expanded; job-level expressions evaluated (runs-on, if, strategy, env...)
       └─ Job dispatched to runner
            └─ For each step: step-level expressions (if, with, env, run) evaluated just before it runs
                 └─ Shell runs the substituted script; $VARs expanded at runtime
```

#### Examples of the trap

```yaml
# Same-step: does NOT work
- run: |
    echo "FOO=bar" >> "$GITHUB_ENV"
    echo "${{ env.FOO }}"          # empty: resolved before the step ran

# Fix: read it in the next step
- run: echo "${{ env.FOO }} / $FOO"
```

```yaml
# Always true (non-empty string)
if: ${{ github.event_name }} == 'push'
# Correct
if: github.event_name == 'push'
```

### 5. Preventing secrets from leaking

#### How GitHub protects secrets

- Registered secrets are **masked** (`***`) in logs when the exact value is printed.
- Masking is **string-based**. It can't catch transformed values (base64, reversed, split, URL-encoded, with characters inserted).
- Secrets are **not** passed to fork PR workflows (except `GITHUB_TOKEN`, read-only).
- `secrets` isn't available in `if`.

#### Rules

| Do | Don't |
|---|---|
| Reference a secret **only in the step that needs it**, via `env:` | Put secrets in workflow-level `env` when only one step needs them |
| Pass through `env` and read `$VAR` | Interpolate `${{ secrets.X }}` directly into `run` (it lands in the script text, so quoting characters can break or inject) |
| Register generated sensitive values with `::add-mask::` | Print derived or transformed secrets |
| Use **`permissions:`** with least privilege on `GITHUB_TOKEN` | Use `toJSON(secrets)` or `toJSON(github)` in logs (contains `github.token`) |
| Keep secrets **unstructured** (one value per secret) | Store JSON/YAML/XML blobs as one secret (masking fails on parts) |
| Use **OIDC** for cloud auth (short-lived tokens) | Hold long-lived cloud keys in secrets |
| Use **environments** with required reviewers and environment secrets | Echo secrets for debugging |
| **Pin actions to full SHAs** so no third-party code is swapped in | Pass secrets to untrusted actions |
| Pass secrets to reusable workflows explicitly (or `secrets: inherit`) | Use `pull_request_target` carelessly with PR code checkout |
| Rotate any secret that appeared in a log | Assume deleting a log removes exposure |

```yaml
# Good
- name: Deploy
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
  run: ./deploy.sh              # script reads $DEPLOY_TOKEN

# Bad: value is substituted into script text
- run: ./deploy.sh ${{ secrets.DEPLOY_TOKEN }}
```

#### Masking a runtime-generated secret

```yaml
- id: token
  run: |
    TOKEN=$(./fetch-token.sh)
    echo "::add-mask::$TOKEN"          # mask BEFORE any output
    echo "TOKEN=$TOKEN" >> "$GITHUB_ENV"
```

> **Job outputs and secrets:** an output containing a secret is **redacted and not passed** to dependent jobs. Pass a reference or fetch the secret again in the consuming job.

#### Preventing leaks through expressions

- **Don't use secrets as the condition** (`if: secrets.X`). Use an `env` flag: `env: HAS_X: ${{ secrets.X != '' }}`.
- **Avoid dynamic secret lookup** such as `secrets[format('X_{0}', inputs.name)]` from untrusted input. It lets a caller pick which secret is read.
- **Don't echo `${{ }}` that contains secrets** in `name:` or annotations (they show in the UI).
- **Command-line arguments** may appear in process lists and some logs. Prefer env vars or stdin.
- **Artifacts and caches** can contain secrets (a `.env` file, a config). Exclude them from upload paths.
- **Debug logging** (`ACTIONS_STEP_DEBUG`) can reveal more output. Treat re-runs with debug on carefully.

#### Script injection (expression-based attacks)

```yaml
# VULNERABLE: title containing "; curl evil | sh" executes
- run: echo "${{ github.event.pull_request.title }}"

# SAFE
- env:
    TITLE: ${{ github.event.pull_request.title }}
  run: echo "$TITLE"
```

Other safe options: use an action that takes the value as an input, or validate with an `if` first. Treat `head_ref`, `issue.body`, `comment.body`, `head_commit.message` and `author.email` as hostile.

### 6. Complete example

```yaml
name: Safe expressions

on:
  pull_request:
  workflow_dispatch:
    inputs:
      dry_run:
        type: boolean
        default: true

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-24.04
    outputs:
      short: ${{ steps.meta.outputs.short }}
    env:
      HAS_DEPLOY_KEY: ${{ secrets.DEPLOY_KEY != '' }}   # flag, not the secret
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4.2.2

      - id: meta
        env:
          PR_TITLE: ${{ github.event.pull_request.title }}   # untrusted, via env
        run: |
          echo "short=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"
          echo "Title: $PR_TITLE"

      - name: Cache key
        run: echo "key=${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}"

      - name: Deploy
        if: env.HAS_DEPLOY_KEY == 'true' && !inputs.dry_run
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
        run: ./deploy.sh

      - name: Always report
        if: ${{ !cancelled() }}
        run: echo "Status ${{ job.status }}"
```

## 2.9 Leverage Editor Tooling to Author and Maintain Workflows

Leverage editor tooling (the GitHub Actions VS Code extension, YAML schema completion, IntelliSense metadata, validation) to author and maintain workflows efficiently


### 1. Overview

Workflow files are YAML with a strict structure, many context rules (see 2.7) and expression syntax (see 2.8). Editor tooling catches mistakes **before you push**, instead of at run time.

| Layer | Tool | What it gives you |
|---|---|---|
| Generic YAML | **YAML language server** (Red Hat *YAML* extension) with a JSON schema | Syntax errors, structural validation, key completion |
| Schema source | **SchemaStore** `github-workflow.json` | The generic workflow schema, which many editors apply automatically to `.github/workflows/*.yml` |
| Actions-aware | **GitHub Actions extension for VS Code** (`github.vscode-github-actions`) | Workflow-aware validation, IntelliSense for contexts and action inputs, run management |
| Linting | **actionlint** (CLI, also in CI) | Deeper static checks, including shell scripts via ShellCheck |
| Automation | **Dependabot**, Copilot | Keep pinned actions fresh, generate and explain workflows |

> Features and settings names change between releases. Treat the details below as a map, and verify against the extension's Marketplace page and the GitHub docs.

### 2. The GitHub Actions VS Code extension

**Extension ID:** `github.vscode-github-actions` (published by GitHub).

#### Activation and sign-in

- Activates for workflow files under **`.github/workflows/`** (`.yml` or `.yaml`).
- To use repository-aware features, **sign in with GitHub** through VS Code's account system. It requests the scopes **`repo`** and **`workflow`**.
- The workspace needs a **Git remote** that points to a GitHub repository, because the extension reads the repo's secrets, variables, environments and runs through the API.
- GitHub Enterprise Server is supported through settings (`github-enterprise.uri` and `github-actions.use-enterprise`). Verify the exact names in the docs.

#### What it provides

| Capability | Description |
|---|---|
| **Syntax and structure validation** | Flags unknown keys, wrong types, missing required keys (`runs-on`, `steps`) |
| **Expression and context validation** | Flags contexts used where they're not allowed (for example `steps` in `runs-on`, `secrets` in `if`) |
| **IntelliSense completion** | Suggests keys, event names, runner labels, context properties and functions |
| **Hover documentation** | Shows docs for keys, contexts and functions, plus the description of an action's inputs |
| **Action metadata awareness** | Reads the action's `action.yml` to validate `with:` inputs |
| **Go to definition** | Jumps from `uses: ./.github/actions/x` to the local action |
| **Repo-aware completion** | Suggests **secrets**, **variables** and **environments** that exist in the repository |
| **Workflow runs view** | Lists workflows and runs, shows status, logs, and lets you re-run or cancel |
| **Pinned workflows** | Lets you pin chosen workflows in the sidebar and auto-refresh them |
| **Trigger from the editor** | Starts `workflow_dispatch` workflows from VS Code |
| **Secrets and variables management** | View, add and edit repo and environment secrets and variables |

Pinning and refresh behavior is configured through settings such as `github-actions.workflows.pinned.workflows` and `github-actions.workflows.pinned.refresh.enabled`.

#### How IntelliSense gets action metadata

For `uses: owner/repo@ref`, the extension fetches the action's **`action.yml`** (the metadata file defining `inputs`, `outputs`, `runs`) at that ref.

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20      # input names, descriptions and defaults come from action.yml
    cache: npm            # an unknown input here produces a warning
```

| Metadata item | Editor benefit |
|---|---|
| `inputs.<name>` | Completion and validation of `with:` keys, `required: true` flagged if missing |
| `inputs.<name>.description` and `default` | Shown on hover |
| `outputs.<name>` | Completion of `steps.<id>.outputs.<name>` |
| `runs.using` | Distinguishes JavaScript, composite and Docker actions |

Limits: resolution requires network access and the right repository permissions. A **private action** the signed-in account can't read **won't get IntelliSense**. A mutable ref such as `@v4` resolves to whatever it points to **now**, while a SHA-pinned ref gives metadata fixed to that exact version.

### 3. YAML schema completion

The schema defines legal keys, value types and enums. It powers completion, red squiggles and hover text.

#### Default association

The VS Code YAML extension uses SchemaStore, which maps `github-workflow.json` to `.github/workflows/*.{yml,yaml}`. When the GitHub Actions extension is installed, its **workflow-aware language service** supplements this with richer checks.

#### Manual association (settings)

```jsonc
// .vscode/settings.json
{
  "yaml.schemas": {
    "https://json.schemastore.org/github-workflow.json": ".github/workflows/*.{yml,yaml}",
    "https://json.schemastore.org/github-action.json": "**/action.{yml,yaml}"
  }
}
```

| Schema | Applies to |
|---|---|
| `github-workflow.json` | Workflow files |
| `github-action.json` | Action metadata files (`action.yml`) |

#### Inline schema modeline

```yaml
# yaml-language-server: $schema=https://json.schemastore.org/github-workflow.json
name: CI
```

#### What schema validation can and cannot do

| Schema catches | Schema can't catch (needs the Actions language service or actionlint) |
|---|---|
| Unknown or misspelled keys (`runs_on`) | Whether a **context is allowed** at that location |
| Wrong type (`timeout-minutes: abc`) | Whether a `needs` target job exists |
| Missing required keys | Whether an action's **inputs** are valid |
| Invalid enum values | Expression syntax and type errors inside `${{ }}` |
| Indentation and syntax errors | Shell script bugs inside `run:` |

### 4. Validation: layers and what each finds

| Layer | When | Typical findings |
|---|---|---|
| **Editor (live)** | While typing | Schema errors, context availability, unknown action inputs, undefined secrets and vars |
| **actionlint (local or pre-commit)** | Before commit | Expression type checks, `needs` cycles and missing IDs, matrix reference errors, shell issues via ShellCheck, deprecated runner labels, and outdated `set-output` use |
| **Server-side on push** | When the file reaches GitHub | The "Invalid workflow file" error shown in the Actions tab, with line and column |
| **Runtime** | During the run | Logic errors, failing commands, missing permissions |

#### actionlint

```bash
# install options: brew install actionlint | go install ... | download binary | Docker
actionlint                          # lints every file in .github/workflows
actionlint .github/workflows/ci.yml # one file
```

```yaml
# Run actionlint in CI
- uses: actions/checkout@<full-sha>
- name: Lint workflows
  run: actionlint
```

Common actionlint catches: a `${{ }}` expression with the wrong type, using `matrix.foo` that isn't defined, `runs-on` labels it doesn't recognize, and unquoted shell variables.

#### Reading server-side validation errors

```
Invalid workflow file: .github/workflows/ci.yml#L12
The workflow is not valid. .github/workflows/ci.yml (Line: 12, Col: 14):
Unrecognized named-value: 'steps'. Located at position 1 within expression: steps.build.outputs.x
```

The error tells you the **file, line and column**, and the failing expression. A workflow with a validation error **does not run**, and shows as a failed workflow file in the Actions tab with no jobs.

### 5. Efficient authoring workflow

1. **Install** the GitHub Actions extension (and the Red Hat YAML extension if you need generic YAML features).
2. **Sign in** and open a repo that has a GitHub remote.
3. **Write** with completion: type `on:`, `jobs:`, `runs-on:`, and use the suggested values.
4. **Resolve squiggles** before committing, hovering for the explanation.
5. **Run actionlint** (pre-commit hook or CI).
6. **Push to a branch** and watch the run from the VS Code runs view.
7. **Iterate** with `workflow_dispatch` plus `inputs` for quick manual re-runs.
8. **Maintain**: Dependabot for action updates (`package-ecosystem: github-actions`), and re-lint after changes.

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

#### Tips for maintainable workflows

| Practice | Why |
|---|---|
| Add `workflow_dispatch` to every workflow | Test without a commit |
| Give every step a `name` | Easier log reading |
| Give steps an `id` only when referenced | Avoids noise |
| Keep a version comment next to SHA pins (`# v4.2.2`) | Readability and Dependabot updates |
| Add a schema modeline when auto-association fails | Restores completion |
| Keep YAML formatting consistent (2-space indent) | Fewer diff and parse errors |
| Use Copilot Chat to explain or draft workflows, then **validate** the output | AI output can contain invalid keys |

#### Combining with anchors (see 2.6)

Anchor and alias support is newer than most editor tooling. If the editor shows errors on `&` or `*` that GitHub accepts, update the extension, or note that the **server-side result is authoritative**.

### 6. Troubleshooting

| Symptom | Likely cause |
|---|---|
| No completion or validation | File isn't in `.github/workflows/`, wrong language mode (set to YAML), or the extension is disabled |
| No secrets or variables suggestions | Not signed in, no GitHub remote, or the token lacks permission |
| Action inputs not suggested | Private action, no network, or the ref doesn't resolve |
| Editor says valid, GitHub says invalid | Editor tooling lags the service, or the error is runtime-contextual |
| Editor flags a valid new feature | Outdated extension or schema |
| Generic schema complains, extension doesn't (or reverse) | Two language services are active. Check which one reported the diagnostic |
| Settings ignored | Workspace vs user settings. Check `.vscode/settings.json` |

### 7. Complete example

```yaml
# yaml-language-server: $schema=https://json.schemastore.org/github-workflow.json
name: CI

on:
  pull_request:
  workflow_dispatch:                 # lets you run it from the VS Code runs view

permissions:
  contents: read

jobs:
  lint-workflows:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4.2.2
      - name: Lint workflow files
        run: |
          bash <(curl -s https://raw.githubusercontent.com/rhysd/actionlint/main/scripts/download-actionlint.bash)
          ./actionlint -color

  test:
    needs: lint-workflows            # editor validates that this job ID exists
    runs-on: ${{ matrix.os }}        # matrix is allowed in runs-on; steps/runner would be flagged
    strategy:
      matrix:
        os: [ubuntu-24.04, windows-2025]
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4.2.2
      - uses: actions/setup-node@39370e3970a6d050c480ffad4ff0ed4d3fdee5af  # v4.1.0
        with:
          node-version: 20           # validated against setup-node's action.yml inputs
          cache: npm
      - run: npm ci && npm test
```

# 3. Manage Workflow Execution and Outputs

## 3.1 Caching, artifact management, and retention via REST APIs

Configure caching and artifact management; apply retention policies through REST APIs (logs, artifacts, workflow runs) at the organization/repository level

### 1. Caching (`actions/cache`)

Caches speed up workflows by reusing files that rarely change, such as dependencies and build outputs, across runs.

To avoid having to download every time, the files are kept in the cache.

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-npm-
```

- **`key`**: an exact-match lookup. On a hit, the cache is restored. On a miss, the job runs and a new cache is saved in a post-step if the job succeeds. Using `hashFiles()` on a lockfile invalidates the cache when dependencies change.
- **`restore-keys`**: ordered prefix fallbacks used on a miss. A partial match restores the cache but still saves a new one under the exact key.
- **`cache-hit` output**: `true` only on an exact key match.
- **Split actions**: `actions/cache/restore` and `actions/cache/save` let you restore and save at different points.
- **Setup action shortcuts**: `setup-node`, `setup-python`, and `setup-java` have a built-in `cache:` input.

**Scope and limits (commonly tested):**
- A workflow can restore caches from its **current branch** and the **default branch**. A PR can also restore from its **base branch**. Sibling branches cannot see each other's caches.
- Default repo cache limit is **10 GB**. When exceeded, the **least recently used** caches are evicted.
- Caches not accessed for **7 days** are evicted.
- Caches are for **dependencies and build outputs**. They are not for passing results between jobs; use artifacts for that.

### 2. Artifact management (`upload-artifact` / `download-artifact`)

Artifacts persist files **produced by a workflow run**, such as test reports, binaries, and logs. They are also the way to share files between jobs.

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: test-results
    path: reports/
    retention-days: 14
    if-no-files-found: error

# in another job
- uses: actions/download-artifact@v4
  with:
    name: test-results
```

- **`retention-days`**: per-artifact override. It can only be **lower than or equal to** the repo/org maximum, never higher.
- **v4 behavior**: artifact names must be **unique within a run** (no more silently merging into the same name). Use `merge-multiple` on download to combine matrix artifacts.
- Artifacts count against storage quota, so keep retention short for large or disposable files.

**Cache vs. artifact:** a cache is keyed and reused *across* runs to save time. An artifact belongs to *one* run and is for sharing or preserving outputs.

### 3. Retention policies

**Default retention is 90 days** for artifacts, logs, and workflow runs. It can be changed at several levels, with the lower level limited by the higher one:

| Level | Where it's set |
|---|---|
| Enterprise | Enterprise policies (sets the ceiling) |
| Organization | Org Settings → Actions → General |
| Repository | Repo Settings → Actions → General |
| Per artifact | `retention-days` in the workflow |

Public repos allow 1 to 90 days. Private repos can go higher, up to the maximum their org or enterprise allows.

### 4. REST API operations

This section of the topic discusses how to use the GitHub REST API to automatically and programmatically manage the lifecycle of logs, artifacts, and workflow executions, applying retention policies at the organization or repository level.

The central idea is to move away from manual management (clicking on the web interface) and start using scripts or tools that call API endpoints to: query existing data, change the default retention time, and delete items before they expire, freeing up storage space and reducing costs.

When the topic says "apply retention policies through REST APIs," the flow is:

- You (or a scheduled script, a cron job, a governance tool) initiate the call.
- You perform a GET /repos/{owner}/{repo}/actions/artifacts to list what exists.
- You analyze the expiration dates.
- You perform a DELETE to remove what is no longer needed.

In other words: you pull the information and act on demand. GitHub doesn't notify you of anything; you just go there and do it.


Authenticate with a token that has appropriate permissions: classic PATs need `repo` (and `admin:org` for org settings), or use fine-grained "Actions" and "Administration" permissions. `GITHUB_TOKEN` can manage artifacts and caches in its own repo if `actions: write` is granted.

**Retention settings** (confirmed in the current GitHub docs):

```bash
# Get org artifact & log retention
gh api /orgs/{org}/actions/permissions/artifact-and-log-retention
# → { "days": 90, "maximum_allowed_days": 365 }

# Set it
gh api -X PUT /orgs/{org}/actions/permissions/artifact-and-log-retention \
  -F days=30

# Repository level (same path pattern)
gh api -X PUT /repos/{owner}/{repo}/actions/permissions/artifact-and-log-retention \
  -F days=30
```

**Artifacts:**

```bash
GET    /repos/{owner}/{repo}/actions/artifacts                 # list
GET    /repos/{owner}/{repo}/actions/runs/{run_id}/artifacts   # per run
DELETE /repos/{owner}/{repo}/actions/artifacts/{artifact_id}   # delete one
```

**Workflow runs and logs:**

```bash
GET    /repos/{owner}/{repo}/actions/runs                      # list runs
DELETE /repos/{owner}/{repo}/actions/runs/{run_id}             # delete a run
DELETE /repos/{owner}/{repo}/actions/runs/{run_id}/logs        # delete only its logs
```

**Caches:**

```bash
GET    /repos/{owner}/{repo}/actions/cache/usage               # repo usage
GET    /orgs/{org}/actions/cache/usage                         # org usage
GET    /repos/{owner}/{repo}/actions/caches                    # list caches
DELETE /repos/{owner}/{repo}/actions/caches/{cache_id}         # delete by ID
DELETE /repos/{owner}/{repo}/actions/caches?key={key}          # delete by key
```

Newer endpoints also let you get and set a repo's **cache retention limit** and **storage limit**, and there are enterprise-level equivalents.

**Example cleanup: delete old runs with the CLI:**

```bash
gh api repos/{owner}/{repo}/actions/runs --paginate \
  --jq '.workflow_runs[] | select(.created_at < "2026-08-01") | .id' |
  xargs -I{} gh api -X DELETE repos/{owner}/{repo}/actions/runs/{}
```

## 3.2 Pass data between jobs and steps 

Pass data between jobs and steps (artifacts, outputs, environment files via `GITHUB_ENV` and `GITHUB_OUTPUT`, reusable workflow outputs)

### Steps

Data is passed between steps of the same job, and the two mechanisms for this are GITHUB_OUTPUT (point value via steps.<id>.outputs) and GITHUB_ENV (environment variable for subsequent steps).

**GITHUB_OUTPUT: Output of a step**

The $GITHUB_OUTPUT file is used by a step to declare a value that can be consumed by subsequent steps within the same job.

Writing is done by appending the key=value pair to the file, and reading is done using the reference steps.<step_id>.outputs.<key>.

Practical example:

``ỳaml
steps:
  - name: Definir versão
    id: versao
    run: echo "numero=1.2.3" >> "$GITHUB_OUTPUT"

  - name: Usar versão
    run: echo "A versão é ${{ steps.versao.outputs.numero }}"
```

It's important to note that $GITHUB_OUTPUT is emptied after the step finishes, so don't try to read it directly in a later step; use the steps...outputs reference to retrieve the value.

**GITHUB_ENV: Environment variable for subsequent steps**

When the goal is to define an environment variable that is available for all subsequent steps of the job, $GITHUB_ENV is used. The difference compared to output is subtle, but practical: while output is accessed via the steps context, the environment variable is accessed via env or directly in the shell.

```yaml
steps:
  - name: Configurar ambiente
    run: echo "MINHA_VAR=valor" >> "$GITHUB_ENV"

  - name: Ler ambiente
    run: echo "O valor é ${{ env.MINHA_VAR }}"
```

The $GITHUB_ENV is useful for configurations that need to be read as traditional environment variables in later scripts. It's important to remember that it only affects subsequent steps, not the current step that wrote it.

**GITHUB_ENV: environment variable for subsequent steps**

When the goal is to define an environment variable that is available to all subsequent steps of the job, $GITHUB_ENV is used. The difference compared to output is subtle, but practical: while output is accessed via the steps context, the environment variable is accessed via env or directly in the shell.

```yaml
steps:
  - name: Configurar ambiente
    run: echo "MINHA_VAR=valor" >> "$GITHUB_ENV"

  - name: Ler ambiente
    run: echo "O valor é ${{ env.MINHA_VAR }}"
```

The $GITHUB_ENV is useful for configurations that need to be read as traditional environment variables in later scripts. It's important to remember that it only affects subsequent steps, not the current step that wrote it.

### Jobs

**Job Outputs: transitioning between different jobs**

To transfer data from one job to another, the approach is to declare outputs at the source job level and reference them in the destination job using the needs dependency.

In the original job:

```yaml
jobs:
  job_origem:
    runs-on: ubuntu-latest
    outputs:
      caminho_artefato: ${{ steps.build.outputs.caminho }}
    steps:
      - id: build
        run: echo "caminho=./dist/app.zip" >> "$GITHUB_OUTPUT"
```

Destination job:

```yaml
  job_destino:
    needs: job_origem
    runs-on: ubuntu-latest
    steps:
      - run: echo "O caminho é ${{ needs.job_origem.outputs.caminho_artefato }}"
```

The syntax `needs.<job_id>.outputs.<name>` is the official way to access these values.

**Artifacts: bulky files and data**

When the data to be passed consists of files (logs, binaries, reports), the best practice is to use artifacts instead of trying to serialize content into variables. The source job uploads the file using actions/upload-artifact, and the destination job (or a later step) downloads it using actions/download-artifact.

### Workflows

Reusable workflows (called via `uses:`) can also expose outputs to the calling workflow. The structure is similar to that of jobs: outputs are declared in the `workflow_call` trigger, mapping to the outputs of the internal job.

In the reusable workflow:

```yaml
on:
  workflow_call:
    outputs:
      resultado:
        value: ${{ jobs.build.outputs.resultado_final }}
```

In the calling workflow:

```yaml
jobs:
  chamar_build:
    uses: org/repo/.github/workflows/build.yml@main

  usar_resultado:
    needs: chamar_build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Resultado: ${{ needs.chamar_build.outputs.resultado }}"
```


## 3.3 Generate job summaries using `GITHUB_STEP_SUMMARY`

Generate job summaries using `GITHUB_STEP_SUMMARY` for rich Markdown reports (test results, coverage, links)

GITHUB_STEP_SUMMARY is the native, dependency-free way to transform the workflow execution page into a readable results dashboard, reducing the need to delve into logs and speeding up fault diagnosis.

This allows you to generate rich Markdown reports directly on the workflow execution summary page, without having to open logs or download artifacts. This solves a common practical problem: when tests fail, the developer needs to sift through extensive logs or download files to understand what happened. With GITHUB_STEP_SUMMARY, information such as test results, coverage, and links are immediately visible in the GitHub interface.

**How GITHUB_STEP_SUMMARY Works**

Each step in a job receives an environment variable called GITHUB_STEP_SUMMARY, which contains the path to a file unique to that step. Everything you write in this file will be interpreted as GitHub Flavored Markdown (including tables, titles, lists, emojis, code blocks, and even Mermaid diagrams) and rendered in the "Summary" tab of the execution, after the step finishes.

The writing is done with simple redirection:

```bash
echo "## Resultados dos Testes" >> "$GITHUB_STEP_SUMMARY"
echo "- ✅ 42 passaram" >> "$GITHUB_STEP_SUMMARY"
echo "- ❌ 2 falharam" >> "$GITHUB_STEP_SUMMARY"
```

When a job finishes, GitHub groups the summaries of all steps into a single Job Summary, ordered by the completion time of each job. If multiple jobs generate summaries, they appear sequentially on the page.

Key features and limitations

| Feature | Detail |
| :--- | :--- |
| **Step Isolation** | Each step has its own summary file. Malformed Markdown in one step does not break the rendering of the others. |
| **Size Limit** | Maximum of **1 MiB per step**. If exceeded, the upload fails and an error note is created, but the step/job does not fail because of this. |
| **Display Limit** | A maximum of **20 step summaries** are displayed per job. If you need more sections, group everything into a single step. |
| **Replacement and Removal** | Use `>` to overwrite the content of the current step (instead of `>>` to append) or delete the file to remove the summary. |
| **Secret Masking** | Logged secrets are automatically masked in the summary, as well as in the logs. |


## 3.4 Add workflow status badges and environment protections

### Workflow Status Badges

A badge is an SVG image generated by GitHub that shows the result of the last execution of a workflow (passing, failing, no status). It is commonly used in the repository's README.

The basic structure of a URL is:

```text
https://github.com/OWNER/REPOSITORY/actions/workflows/WORKFLOW-FILE/badge.svg
```

To insert it into the README via Markdown:

```markdown
![CI](https://github.com/OWNER/REPOSITORY/actions/workflows/ci.yml/badge.svg)
```

It's possible to customize the badge with query parameters:

- `?branch=BRANCH-NAME` to display the status of a specific branch (e.g., feature-1).
- `?event=push` to show only the status of executions triggered by a specific event.

GitHub also offers a graphical interface to generate the badge's Markdown: simply access the Actions tab, select the desired workflow, and click Create status badge.

### Environment protections

Environments are named deployment targets (e.g., dev, staging, production) that allow you to apply specific protection rules, secrets, and variables. They serve to prevent any commit from going directly to production.

How to use it in workflow

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - run: echo "Deploying to staging"

  deploy-prod:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://meuapp.com
    steps:
      - run: echo "Deploying to production"
```

When a job references the production environment, GitHub evaluates the protection rules before executing the job. If any rule is not met, the job is put on hold or fails.

Key protection rules

- Required reviewers: Up to 6 people or teams need to manually approve before the job runs. Only 1 approval is needed. Widely used for production.
- Wait timer: Mandatory delay (from 1 to 43,200 minutes, or 30 days) before the job starts.
- Deployment branches and tags: Restricts which branches/tags can be deployed to the environment (e.g., only main or release/*).
- Custom deployment protection rules: Third-party integrations (GitHub Apps) that approve or reject deployments, for example, by checking monitoring, change windows, or security tools.
- Prevent self-review: Prevents the person who triggered the deployment from approving their own execution.

Secrets and Variables by Environment

Environment secrets are only available to the job after the protections are met. This means that a malicious workflow or an unauthorized branch cannot access the production credentials.

```yaml
steps:
  - run: ./deploy.sh
    env:
      API_KEY: ${{ secrets.PROD_API_KEY }}   # secret do environment "production"
```

Onde configurar

Settings → Environments → New environment → defina as regras, secrets e variables.

Disponibilidade
- Repositórios públicos: disponível em todos os planos.
- Repositórios privados/internos: requer GitHub Pro, Team ou Enterprise (algumas regras, como required reviewers, dependem do plano).

