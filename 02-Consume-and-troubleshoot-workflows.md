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

This section teaches you a systematic method to go from "the workflow is red" to a specific failing step, a classified root cause, and an evidence-backed decision. Diagnosis is not guessing—it is narrowing the search space using execution history and logs until only one explanation remains.

### Core Principle: Narrow Before You Read

Failed runs contain noise. Most runs fail in one job; the remaining jobs and steps are irrelevant . Your first task is not to read everything, but to **locate the first meaningful failure**. Later errors are often consequences of the first one, not independent problems .

The diagnostic sequence follows a strict narrowing order:

| Step | Action | Purpose |
|---|---|---|
| 1 | List runs on the relevant branch | Find the failed run and confirm it matches the code you care about  |
| 2 | Confirm the run's `head_sha` and `head_branch` | Avoid diagnosing a stale commit already fixed  |
| 3 | Identify failing jobs | Ignore successful jobs; focus on the earliest failure  |
| 4 | Locate the first failed step | This is where the root cause lives  |
| 5 | Read the log context around that step | Extract the actual error, not symptoms |
| 6 | Classify the failure | Decide whether a rerun is even meaningful  |

### Step 1: Locate the Failed Run

From the GitHub Actions UI, navigate to the workflow and select the failed run. Failed steps are automatically expanded on the run page .

From the CLI, list recent runs and filter for failures:

```bash
gh run list --branch "$(git rev-parse --abbrev-ref HEAD)" --limit 10
```

Look at the `status` and `conclusion` columns. Note the numeric run ID for failures .

**Critical distinction:** `status` describes lifecycle position (`queued`, `in_progress`, `completed`). `conclusion` describes outcome (`success`, `failure`, `cancelled`, `timed_out`) and only exists after completion . Reading `status: completed` as "it worked" is a common diagnostic error.

### Step 2: Narrow to the Failing Job and Step

On the run summary page, the visualization graph or Jobs list shows each job's conclusion. Click the failing job. Failed steps expand automatically .

From the CLI, retrieve only the failed logs—this is the most efficient starting point:

```bash
gh run view <run-id> --log-failed
```

If `--log-failed` returns no output, the step may have been **skipped** rather than failed. Use `--log` to see the full execution .

To identify the failing step structurally, inspect the job details:

```bash
gh run view <run-id> --json conclusion,jobs
```

This returns job-level conclusions. For step-level granularity, the API endpoint `GET /repos/{owner}/{repo}/actions/jobs/{job_id}` returns a `steps` array with per-step `conclusion` values . The **first** step with `conclusion: failure` is your target .

### Step 3: Extract the Error from Logs

Once you have the failing step's log section, search for the actual error, not the cascade. Useful filters:

```bash
gh run view <run-id> --log-failed 2>&1 | grep -E "FAIL|Error|error:|NOT_FOUND" | head -20
```

This surfaces the distinctive failure lines while suppressing noise .

**What to record from the log:** the failing job name, step name, primary error message, relevant file paths or line numbers, test names, and any version or timing information that appears in the error context .

### Step 4: Classify the Failure Before Acting

Classification determines whether a rerun is meaningful. Rerunning a configuration error or a genuine code failure wastes time and obscures evidence .

| Classification | Evidence Pattern | Rerun? |
|---|---|---|
| **Code failure** | Test assertion fails, compile error, lint violation | No—fix the code |
| **Infrastructure failure** | Runner lost, timeout, connection reset midway through a step | One rerun is reasonable  |
| **Configuration failure** | Missing secret, permission denied, bad ref, invalid YAML | No—fix configuration first |
| **Cancelled** | A person cancelled, or concurrency rule superseded | Not a failure—investigate why it was cancelled |
| **Flaky/timing-sensitive** | Test passes and fails intermittently without code changes | Address flakiness; reruns are a temporary workaround |

A workflow that goes green on the third identical rerun is a **finding about flakiness**, not a fix .

### Step 5: Correlate with Execution History

Logs alone do not reveal whether a failure is new or recurring. Execution history provides context that changes the diagnosis.

**Check the attempt number.** A rerun adds an `attempt` rather than replacing the original. An apparently new failure may be the third look at an old problem. Check before proposing another rerun .

**Compare with recent successful runs.** If the same job passed on the previous commit, inspect what changed between the two `head_sha` values. Changes in dependencies, environment variables, or workflow configuration are prime suspects .

**Search for the same error pattern in recent history.** Filtering by failure status and scanning several recent runs reveals whether the failure is isolated or systemic:

```bash
gh run list --status failure --limit 5
```

If multiple branches or PRs fail with the same error, the root cause is likely in shared configuration or a dependency, not in the changed code .

### Step 6: Verify Secrets and Environment Differences

Two failure patterns deserve specific attention because they are invisible in the code diff:

**Secrets misconfigured or empty.** Symptoms include all API tests failing with auth or not-found errors while unit tests pass. Verify secret names exist (values are masked):

```bash
gh secret list
```

A common pitfall: `gh secret set NAME --body -` sets the literal value `-`, not stdin. Omit `--body` to read from stdin .

**Tests pass locally but fail in CI.** Environment differences—whitespace in variables, missing values, different tool versions—cause this. Add diagnostic logging for variable lengths or trimmed values in a temporary step, then remove it after diagnosis .

### Step 7: Decide and Document

After classification and evidence gathering, make an explicit decision:

- If the failure is a **code or configuration** issue, report the failing step, the error evidence, and the specific file or setting to change. Do not rerun .
- If the failure is **infrastructure**, propose a **failed-jobs-only rerun** (`rerun_failed_jobs`) rather than rerunning the entire workflow. This preserves successful job logs and is cheaper .
- If the cause remains **uncertain**, state the confidence level and identify what evidence would confirm or refute each hypothesis. Do not present a guess as fact .

### Common Diagnostic Pitfalls

| Pitfall | Consequence | Correction |
|---|---|---|
| Reading `status` instead of `conclusion` | Treating a completed failure as success | Check `conclusion` field  |
| Diagnosing the latest error in the log | Treating a downstream symptom as the cause | Find the **first** failed step  |
| Rerunning without changing anything | Wastes resources; hides flakiness | Classify first; rerun only infrastructure failures  |
| Ignoring the attempt number | Re-diagnosing an old problem | Check `attempt` before acting  |
| Assuming `--log-failed` is empty means success | Skipped steps produce no failed logs | Use `--log` to see skipped steps  |

## 1.3 Expand and interpret YAML anchors, aliases, and merged mappings when analyzing workflow configuration.

## 1.4 Interpret matrix expansions, correlate job names to matrix axes, analyze failures across variants, and selectively re-execute individual matrix jobs.

