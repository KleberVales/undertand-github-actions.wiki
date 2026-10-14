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

