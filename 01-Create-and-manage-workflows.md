# 1. Configure Workflow Triggers and Events

## 1.1 Configure workflows to run on scheduled, manual, webhook, and repository events
## 1.2 Choose the appropriate scope, permissions, and events for workflow automation
## 1.3 Define and validate `workflow_dispatch` inputs (types, required status, defaults) and pass that data to reusable workflows through `workflow_call` with input and secret mapping

# 2. Design and Implement Workflow Structure

## 2.1 Use jobs, steps, and conditional logic
## 2.2 Implement dependencies between jobs
* Use workflow commands and environment variables
* Use service containers (`services:`) for dependent services (databases, queues); configure ports, health checks, and container options
* Use `strategy` and `matrix` to generate job variations (operating system, language/runtime versions); apply `include`/`exclude`; control `fail-fast` and `max-parallel`; optimize matrix size for cost and performance; consider runner image changes (Ubuntu 20.04 deprecation, migration of `windows-latest` to Windows Server 2025)
* Implement YAML anchors and aliases (`&`, `*`, and merge `<<`) to reuse repeated mappings/steps within a single workflow file
* Use predefined contexts (`github`, `runner`, `env`, `vars`, `secrets`, `inputs`, `matrix`, `needs`, `strategy`, `job`, `steps`, `github.event`, `github.ref`) to access workflow, repository, and runtime metadata; understand immutable action behavior and the requirements for version pinning
* Evaluate expressions with `${{ }}` reference contexts; distinguish static workflow processing from runtime evaluation; prevent secrets from leaking into logs and expressions
* Leverage editor tooling (the GitHub Actions VS Code extension, YAML schema completion, IntelliSense metadata, validation) to author and maintain workflows efficiently

## Manage Workflow Execution and Outputs

* Configure caching and artifact management; apply retention policies through REST APIs (logs, artifacts, workflow runs) at the organization/repository level
* Pass data between jobs and steps (artifacts, outputs, environment files via `GITHUB_ENV` and `GITHUB_OUTPUT`, reusable workflow outputs)
* Generate job summaries using `GITHUB_STEP_SUMMARY` for rich Markdown reports (test results, coverage, links)
* Add workflow status badges and environment protections

---

.\
.\
.\
.\
.

---

# 1. Configure workflow triggers and events

## 1.1 Configure workflows

