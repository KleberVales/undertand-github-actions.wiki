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

### 1.1.1 Introduction

One of the most important skills when working with CI/CD pipelines is the ability to identify why a workflow failed, determine where the failure occurred, and understand how to fix it.

In GitHub Actions, a workflow execution can fail for several reasons:

- An incorrect workflow configuration.
- A failed command or script.
- A missing dependency.
- An authentication or permission problem.
- An unavailable external service.
- A failed test.
- An incorrect environment variable or secret.
- A job that depends on another failed job.

To diagnose these problems, you need to understand two primary sources of information:

1. Workflow logs: Detailed records of what happened during workflow execution.  
2. Execution history: Information about previous and current workflow runs, including their status, jobs, duration, and failure details.

### Understanding workflow execution history

GitHub Actions stores information about every workflow execution.

You can access this information through:

1. Open your GitHub repository.
2. Select the Actions tab.
3. Choose the workflow you want to investigate.
4. Select a specific workflow run.

<img width="953" height="505" alt="Screenshot from 2026-11-28 17-30-17" src="https://github.com/user-attachments/assets/9c87c027-b19b-40c5-b7a2-d5fbc725c879" />

#### 1.1.2 Workflow run information

A workflow run provides information such as:

Information | Description
-- | --
Workflow name | Name defined in the YAML configuration
Run ID | Unique identifier of the execution
Status | Success, failure, cancelled, etc.
Trigger event | push, pull_request, schedule, workflow_dispatch
Branch | Branch associated with the execution
Commit | Commit SHA that triggered the workflow
Actor | User or application that initiated the run
Duration | Total execution time
Jobs | Jobs executed within the workflow

Why is this important?

Suppose your CI/CD pipeline fails after a new commit.

By examining execution history, you can compare:

- The last successful execution.
- The first failed execution.
- The commit that introduced the failure.
- Whether the failure happens consistently or intermittently.

This helps narrow down the possible cause.

#### 1.1.3 Workflow run statuses

You should recognize the following statuses:

Status | Meaning
-- | --
success | Workflow completed successfully
failure | At least one required job or step failed
cancelled | Execution was cancelled
skipped | Workflow, job, or step was skipped
in_progress | Workflow is currently running
queued | Workflow is waiting to execute
timed_out | Execution exceeded its allowed time

Important distinction: A skipped job does not necessarily indicate an error. It may have been skipped because its condition evaluated to false or because a dependency did not succeed.

### Understanding workflow logs

Logs are records generated during workflow execution.

They allow you to inspect what happened inside each job and step.

## 1.3 Expand and interpret YAML anchors, aliases, and merged mappings when analyzing workflow configuration.

## 1.4 Interpret matrix expansions, correlate job names to matrix axes, analyze failures across variants, and selectively re-execute individual matrix jobs.

