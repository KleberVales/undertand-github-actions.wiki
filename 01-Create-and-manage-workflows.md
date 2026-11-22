# 1. Configure Workflow Triggers and Events

## 1.1 Configure workflows
## 1.2 Scope, permissions, and events for workflow automation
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

