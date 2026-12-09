# 1. Interpret workflow behavior and results

## 1.1 Identify workflow triggers and their effects from workflow configuration and logs.
## 1.2 Troubleshoot failed workflow runs using logs and run history.
## 1.3 Expand and interpret YAML anchors, aliases, and merge mappings when analyzing workflow configuration.
## 1.4 Interpret matrix expansions, correlate job names with matrix axes, analyze failures across matrix variants, and selectively rerun individual matrix jobs.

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

# 1. Interpret workflow behavior and results

## 1.1 Identify workflow triggers and their effects from workflow configuration and logs.

**Triggers**

In the workflow configuration, triggers are defined by the `on` field. By analyzing this field, you can determine which events can trigger execution.

Example configuration:

```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    types: [ opened, synchronize ]
  workflow_dispatch:
```

Meaning: This workflow can be triggered by three situations: ① push to the main branch; ② creation or update of a PR; ③ manual user trigger.

When troubleshooting, first check the `on` field to confirm if the type of event you expect is included and if there are any conditional restrictions (such as branch filters, types).

**effects**

The Effect is the system's consequent response to the triggering event. While the Trigger is in the `on:` field, the Effect is declared in the execution structure: `jobs:`, `steps:`, `run:` / `uses:`.

- Macro level: jobs:

The jobs: block is the first layer of the effect. Each job declares a unit of work that will be executed when the trigger occurs.

```yaml
on:
  push:
    branches: [ main ]

jobs:
  build:              # ← job = efeito de 1ª camada
    runs-on: ubuntu-latest
    steps:
      - run: npm ci
      - run: npm test
```

The `build` method only exists because `on: push` triggered it.

The job name, its dependencies (`needs:`), and conditions (`if:`) define which effects will be executed and in what order.

- Micro level: steps: with run: and uses:

Within each job, the steps are the concrete effects — the actual operations performed.

| Field | Meaning as an Effect |
|---|---|
| `run:` | Executes a shell command (direct effect, e.g., `npm test`) |
| `uses:` | Invokes a reusable Action (delegated effect, e.g., `actions/checkout@v4`) |
| `with:` | Input parameters of the effect |
| `env:` | Environment variables that condition the effect |
| `if:` | Condition that decides **if** the effect will be executed |
| `needs:` | Dependency that defines **when** the effect will be executed |

- Output Effects:

The effect is not just about "executing"—it's also about producing a result. The outputs fields (in the job or step) declare the data that the effect generates for later use.

```yaml
jobs:
  build:
    outputs:
      version: ${{ steps.meta.outputs.version }}   # efeito → saída declarada
    steps:
      - id: meta
        run: echo "version=1.0.0" >> $GITHUB_OUTPUT
```

- How to Identify the Effect in Practice (Step-by-Step)
   - Locate the `on`: → confirm which event triggers it.
   - Go down to `jobs`: → each job is a first-layer effect.
   - For each job, read `needs` and `if`: → this defines the order and conditions of the effects.
   - Within the job, expand `steps`: → each `run` or `uses` is a concrete effect.
   - Check `outputs` and `with`: → identify the effect's inputs and outputs.
   - Pay attention to `strategy` / `matrix`: → the effect can be multiplied into several variants (see topic 1.4).

## 1.2 Troubleshoot failed workflow runs using logs and run history.

### 1.2.1 Overview

<p align="justify">This study topic covers how to diagnose GitHub Actions failures by systematically reading logs and reconstructing what happened across run attempts and historical runs. The core skill is distinguishing a real, reproducible failure from a transient infrastructure issue or flake, and knowing when a failure is actually an access/configuration problem rather than a code problem.</p>

### 1.2.2 Understanding workflow runs

A workflow run is an instance of a workflow execution triggered by an event.

For example, consider this workflow:

```yaml
name: Java CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Build
        run: ./gradlew build
```

When a developer pushes code to main, GitHub Actions creates a new workflow run.

The execution hierarchy is:

<img width="950" height="394" alt="Screenshot from 2026-12-09 11-49-18" src="https://github.com/user-attachments/assets/b512be1a-e3e2-405f-aedb-acf82bcd5d8e" />

Important: A workflow run can contain multiple jobs, and each job can contain multiple steps. Logs are available at different levels of execution.

### 1.2.3 Accessing workflow run history

GitHub provides a graphical interface to inspect previous workflow executions.

Navigation:
1. Open your GitHub repository.
2. Select the Actions tab.
3. Choose a workflow from the left sidebar.
4. Select a specific workflow run.
5. Select the failed job.
6. Expand the failed step to inspect its logs.

<img width="869" height="497" alt="Screenshot from 2026-12-09 14-38-21" src="https://github.com/user-attachments/assets/a960a312-7b8e-4b05-866b-95f4d05a485b" />

#### What information can you find?

Information | Purpose
-- | --
Workflow name | Identifies the workflow
Run number | Identifies a particular execution
Triggering event | Shows why the workflow started
Branch | Shows the branch being processed
Commit SHA | Identifies the source code version
Actor | Identifies who triggered the run
Run status | Shows success, failure, cancellation, etc.
Duration | Shows how long execution took
Jobs | Shows individual job results

### 1.2.4 Understanding workflow and job statuses

GitHub Actions uses different statuses to communicate the execution result.

Status | Meaning
-- | --
queued | Waiting for an available runner
in_progress | Currently executing
completed | Execution has finished
success | Execution completed successfully
failure | Execution failed
cancelled | Execution was canceled
skipped | Job or step was skipped
neutral | Completed without a success or failure conclusion

A distinction to understand:
- Status: describes the current state of execution.
- Conclusion: describes the final result after execution completes.

For example:

```text
status: completed
conclusion: failure
```

This means the workflow execution has finished, but something failed.

#### How failures propagate

Consider two jobs:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: ./gradlew build

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying..."
```

If build fails, deploy is normally skipped because it depends on build.

<img width="960" height="132" alt="Screenshot from 2026-12-09 14-42-31" src="https://github.com/user-attachments/assets/f478da69-00bf-4345-b878-e4b8c567be6b" />

### 1.2.5 Reading and interpreting logs

Logs are the primary source of information when troubleshooting a failed workflow.

GitHub provides logs at the job and step levels.

#### Job logs

Job logs contain information about the entire job execution, including:
- Runner initialization.
- Environment setup.
- Step execution.
- Action execution.
- Job completion and cleanup.

GitHub also adds two important system steps:

System step | Purpose
-- | --
Set up job | Initializes the runner and prepares the environment.
Complete job | Performs job completion and cleanup operations.

A failure in Set up job, for example, may indicate a runner or environment problem rather than an application-code problem.

#### Step logs

Each workflow step has its own execution log.

Example:

```text
Run ./gradlew build

> Task :compileJava
> Task :processResources
> Task :compileTestJava
> Task :test

BUILD FAILED

Execution failed for task ':test'.
There were failing tests.

Error: Process completed with exit code 1.
```

How to interpret this:
1. The Gradle command started successfully.
2. Java compilation completed.
3. Tests were executed.
4. At least one test failed.
5. Gradle returned exit code 1.
6. GitHub marked the step and job as failed.

Important: The final error message is not always the root cause. Read upward in the log to find the first meaningful error.

#### Important log indicators

Log message | Possible meaning
-- | --
Error: | An error occurred.
Warning: | Potential problem, not necessarily fatal.
Process completed with exit code 1 | Command returned a failure code.
Permission denied | Insufficient permissions.
command not found | Missing executable or incorrect PATH.
Resource not accessible by integration | Often insufficient token permissions.
Connection timed out | Network or connectivity issue.
No such file or directory | Incorrect path or missing file.
Error: Unable to resolve action | Action reference or dependency issue.


## 1.3 Expand and interpret YAML anchors, aliases, and merge mappings when analyzing workflow configuration.

### 1.3.1 Overview

GitHub Actions workflows that use YAML anchors and aliases, mentally expand them into their equivalent repeated configuration, and correctly determine what the workflow will actually do. The critical constraint for GitHub Actions is that merge keys (<<) are not supported, which fundamentally changes what you can and cannot infer from anchored configuration.

### **1.3.2 Understanding YAML reuse mechanisms**

YAML supports mechanisms that allow you to reuse configuration without duplicating the same content.

The three important concepts are:

| Concept   | Symbol | Purpose                                   |
| --------- | ------ | ----------------------------------------- |
| Anchor    | `&`    | Defines a reusable YAML node.             |
| Alias     | `*`    | References an existing anchor.            |
| Merge key | `<<`   | Merges mappings from an anchored mapping. |

These mechanisms are useful in GitHub Actions because workflow files often contain repeated configurations.

For example, several jobs may use:

- The same runner.
- The same Java version.
- The same environment variables.
- The same default shell.
- The same build configuration.

Instead of repeating these values, YAML allows you to define reusable configuration blocks.

### **1.3.3 YAML anchors (**`&`**)**

An **anchor** defines a reusable YAML node.

The `&` character declares an anchor followed by its name.

Example:

```
defaults: &common_defaults
  run:
    shell: bash
    working-directory: ./app
```

Explanation:

- `defaults` is a YAML mapping key.
- `&common_defaults` defines an anchor.
- `common_defaults` is the anchor name.
- The following mapping contains the reusable configuration.

The anchor does not execute anything. It simply identifies a YAML node that can be referenced elsewhere.

#### **Another example**

```
java_setup: &java_setup
  distribution: temurin
  java-version: '21'
  cache: gradle
```

Here, `&java_setup` identifies a reusable mapping containing Java configuration.

<img width="943" height="355" alt="Screenshot from 2026-12-09 15-05-10" src="https://github.com/user-attachments/assets/00db4563-ea34-45b9-9a54-a05237bc459b" />

**Exam tip:** An anchor is a definition, not a reference. The alias is what references the anchor.

### **1.3.4 YAML aliases (**`*`**)**

An **alias** references a previously defined anchor.

It uses the `*` character followed by the anchor name.

Example:

```
defaults: &common_defaults
  run:
    shell: bash
    working-directory: ./app

jobs:
  build:
    runs-on: ubuntu-latest
    defaults: *common_defaults

  test:
    runs-on: ubuntu-latest
    defaults: *common_defaults
```

Here:

- `&common_defaults` defines the reusable configuration.
- `*common_defaults` references that configuration.
- Both jobs reuse the same defaults mapping.

Conceptually, the configuration is equivalent to:

```
jobs:
  build:
    runs-on: ubuntu-latest
    defaults:
      run:
        shell: bash
        working-directory: ./app

  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        shell: bash
        working-directory: ./app
```

This is important when reading workflow files: you must mentally expand aliases to understand the effective configuration.

#### **Anchor vs. alias**

| Anchor                   | Alias                       |
| ------------------------ | --------------------------- |
| Defines reusable content | References reusable content |
| Uses `&`                 | Uses `*`                    |
| Example: `&common`       | Example: `*common`          |

### 1.3.5 YAML merge mappings (**`<<`**)

A **merge mapping** allows you to combine the contents of one or more mappings into another mapping.

It uses the special key:

```
<<: *anchor_name
```

This means: merge the key-value pairs from the referenced anchor into the current mapping.

#### Basic merge example

```
defaults: &defaults
  runs-on: ubuntu-latest
  timeout-minutes: 10

jobs:
  build:
    <<: *defaults
    steps:
      - run: ./gradlew build

  test:
    <<: *defaults
    timeout-minutes: 20
    steps:
      - run: ./gradlew test
```

Let's expand this configuration.

**Original configuration:**

- `defaults` defines `runs-on` and `timeout-minutes`.
- `build` merges the `defaults` mapping.
- `test` also merges the `defaults` mapping but overrides `timeout-minutes`.

**Effective configuration after expansion:**

```
jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - run: ./gradlew build

  test:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - run: ./gradlew test
```

<img width="956" height="363" alt="Screenshot from 2026-12-09 15-06-33" src="https://github.com/user-attachments/assets/adb8cd84-d4cd-49a8-9140-465af0f522f5" />

#### Understanding override precedence

One of the most important concepts is understanding what happens when the merged mapping contains a key that is also explicitly defined in the receiving mapping.

Example:

```
common: &common
  runs-on: ubuntu-latest
  timeout-minutes: 10
  continue-on-error: false

jobs:
  build:
    <<: *common
    timeout-minutes: 30
    continue-on-error: true
```

Effective configuration:

```
jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    continue-on-error: true
```

**Rule:** Explicit values in the receiving mapping take precedence over values inherited through the merge.

| Property            | Inherited value | Explicit value | Final value     |
| ------------------- | --------------- | -------------- | --------------- |
| `runs-on`           | `ubuntu-latest` | Not defined    | `ubuntu-latest` |
| `timeout-minutes`   | `10`            | `30`           | `30`            |
| `continue-on-error` | `false`         | `true`         | `true`          |

This is particularly important when analyzing workflows that reuse common configurations but customize individual jobs.

### 1.3.6 Merging multiple anchors

YAML also allows you to merge multiple mappings into one mapping.

Example:

```
runner: &runner
  runs-on: ubuntu-latest

java: &java
  timeout-minutes: 15

jobs:
  build:
    <<: [*runner, *java]
    steps:
      - run: ./gradlew build
```

The effective configuration is:

```
jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - run: ./gradlew build
```

The receiving mapping inherits properties from both anchors.

#### **6.1 What happens when multiple anchors contain the same key?**

Consider:

```
first: &first
  timeout-minutes: 10
  runs-on: ubuntu-latest

second: &second
  timeout-minutes: 20
  shell: bash

jobs:
  build:
    <<: [*first, *second]
```

Under YAML 1.1 merge-key semantics, the **first mapping in the merge sequence takes precedence** when multiple merged mappings define the same key.

Effective result:

```
jobs:
  build:
    timeout-minutes: 10
    runs-on: ubuntu-latest
    shell: bash
```

Notice:

- `timeout-minutes` comes from `first`.
- `runs-on` comes from `first`.
- `shell` comes from `second`.

An explicit value in `build` would override both merged values.

**Important distinction**

There are two precedence rules:

1. Explicit mapping values override merged values.
2. When multiple mappings are merged, earlier mappings in the merge sequence take precedence over later ones under YAML 1.1 merge-key semantics.

### 1.3.7 Applying anchors and aliases to GitHub Actions

Now let's apply these concepts to a realistic Java/Spring CI workflow.

#### **Example: Java CI workflow**

```
name: Java CI

on:
  push:
    branches: [main]
  pull_request:

env: &common_env
  JAVA_VERSION: '21'
  APP_NAME: smart-sales-store

jobs:
  build:
    runs-on: ubuntu-latest
    env: *common_env
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Build
        run: ./gradlew build

  test:
    runs-on: ubuntu-latest
    env: *common_env
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Test
        run: ./gradlew test
```

Both jobs reuse the same environment variables.

Conceptually, each job receives:

```
env:
  JAVA_VERSION: '21'
  APP_NAME: smart-sales-store
```

#### **Example using merge mappings**

```
name: Java CI

on: push

common: &common
  runs-on: ubuntu-latest
  timeout-minutes: 15

jobs:
  build:
    <<: *common
    steps:
      - uses: actions/checkout@v4
      - run: ./gradlew build

  integration-test:
    <<: *common
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - run: ./gradlew integrationTest
```

The `build` job inherits a 15-minute timeout, while `integration-test` overrides it to 30 minutes.

**Exam interpretation:** When reading this workflow, you should recognize that the configuration is reused, not duplicated, and be able to determine the final configuration of each job.

### **1.3.8 Important GitHub Actions limitation: merge keys are not supported**

Important exam distinction

There is an important difference between standard YAML concepts and what GitHub Actions actually supports.

**GitHub Actions supports YAML anchors and aliases, but does not currently support YAML merge keys (**`<<:`**).**

GitHub introduced anchor and alias support on September 18, 2025. Merge keys were not included in that implementation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://blog.github.com\&sz=32)

GitHub Changelog+2



This means the previous merge-mapping examples are useful for understanding general YAML, but they should not be treated as valid GitHub Actions workflow configurations.

#### **Supported: anchors and aliases**

```
jobs:
  build:
    runs-on: ubuntu-latest
    env: &common_env
      JAVA_VERSION: '21'
      APP_NAME: smart-sales-store
    steps:
      - run: ./gradlew build

  test:
    runs-on: ubuntu-latest
    env: *common_env
    steps:
      - run: ./gradlew test
```

This is supported. The `test` job reuses the environment mapping defined by `build`.

#### **Not supported: merge keys**

```
defaults: &defaults
  runs-on: ubuntu-latest
  timeout-minutes: 15

jobs:
  build:
    <<: *defaults
    steps:
      - run: ./gradlew build
```

Although `<<:` is a YAML merge-key convention, GitHub Actions does not support it.

Do not confuse these two features:

| Feature            | General YAML                  | GitHub Actions |
| ------------------ | ----------------------------- | -------------- |
| Anchors (`&`)      | Supported                     | Supported      |
| Aliases (`*`)      | Supported                     | Supported      |
| Merge keys (`<<:`) | YAML 1.1 merge-key convention | Not supported  |

**Exam takeaway:** Recognize merge mappings when analyzing YAML generally, but know that you cannot rely on `<<:` to merge configurations in GitHub Actions.

### **1.3.9 Reusing complete job configurations**

Anchors can also reference an entire job, not just environment variables or individual settings.

Example:

```
name: Java CI

on: push

jobs:
  test: &base_job
    runs-on: ubuntu-latest
    timeout-minutes: 30
    env:
      JAVA_VERSION: '21'
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Test
        run: ./gradlew test

  alternative-test: *base_job
```

Here:

- `&base_job` defines the entire job configuration.
- `*base_job` reuses the complete configuration.
- Both jobs have the same runner, timeout, environment and steps.

Conceptually, the second job is expanded as:

```
  alternative-test:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    env:
      JAVA_VERSION: '21'
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Test
        run: ./gradlew test
```

The important distinction is that an alias reuses the referenced YAML node; it is not a mechanism for selectively overriding individual properties.

If you need more flexible customization, consider reusable workflows, composite actions, or separate explicit job definitions.

### **1.3.10 Common mistakes when interpreting anchors and aliases**

#### **Mistake 1: Confusing anchor and alias**

```
env: &settings
  JAVA_VERSION: '21'
```

This defines an anchor.

```
env: *settings
```

This references the anchor.

#### **Mistake 2: Referencing an undefined anchor**

```
jobs:
  build:
    env: *settings

  test:
    env: &settings
      JAVA_VERSION: '21'
```

The alias appears before its anchor definition.

YAML aliases must reference an anchor that has already been defined in the document.

#### **Mistake 3: Assuming aliases perform deep customization**

```
base: &base
  JAVA_VERSION: '21'
  APP_NAME: store

jobs:
  build:
    env: *base
```

The alias reuses the mapping. It does not automatically merge additional properties into that mapping.

#### **Mistake 4: Assuming anchors execute workflow logic**

Anchors and aliases only affect YAML configuration structure.

They do not:

- Execute commands.
- Create jobs automatically.
- Trigger workflows.
- Create dependencies between jobs.
- Replace GitHub Actions expressions.

#### **Mistake 5: Confusing YAML anchors with reusable workflows**

These are different mechanisms:

| YAML anchors                      | Reusable workflows                      |
| --------------------------------- | --------------------------------------- |
| Reuse YAML configuration nodes    | Reuse complete workflow processes       |
| Use `&` and `*`                   | Use `workflow_call`                     |
| Same workflow YAML file           | Can be defined in another workflow file |
| No independent workflow execution | Can be called by another workflow       |

Reusable workflow example:

```
jobs:
  build:
    uses: ./.github/workflows/build.yml
```

This is a workflow reuse mechanism, not a YAML alias.

### **1.3.11 Practical exercise: expand a workflow**

Analyze the following configuration:

```
name: Spring Boot CI

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    env: &java_env
      JAVA_VERSION: '21'
      GRADLE_OPTS: '-Xmx2g'
      APP_ENV: test
    steps:
      - name: Build
        run: ./gradlew build

  unit-test:
    runs-on: ubuntu-latest
    env: *java_env
    steps:
      - name: Unit tests
        run: ./gradlew test

  integration-test:
    runs-on: ubuntu-latest
    env: *java_env
    steps:
      - name: Integration tests
        run: ./gradlew integrationTest
```

## 1.4 Interpret matrix expansions, correlate job names with matrix axes, analyze failures across matrix variants, and selectively rerun individual matrix jobs.

### 1.4.1 Overview

<p align="justify">The "job name" in the matrix is the key to locating specific variants. GitHub typically appends matrix variable values in parentheses (e.g., build (ubuntu-latest, 14)) after the job name for identification. When a failure occurs, you can leverage this naming convention to quickly locate the problematic dimension, and either rerun individually via the UI or use the API/CLI for precise retry, but be aware of the limitation that "rerunning a single job creates a new attempt, preventing batch operations on other failed jobs from the old attempt.</p>

### 1.4.2 Understand matrix expansion in workflow runs

Consider this workflow:

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}

    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        java: [17, 21]

    steps:
      - run: echo "Testing ${{ matrix.os }} with Java ${{ matrix.java }}"
```

GitHub Actions generates four jobs.

In the Actions tab, you might see:

<img width="950" height="300" alt="Screenshot from 2026-12-09 17-04-11" src="https://github.com/user-attachments/assets/09bb0295-6d4d-4868-9cf8-6fb361117a88" />

The job names contain the matrix values.

You should be able to identify:
- Which operating system was used.
- Which Java version was used.
- Which particular combination failed.
- Whether the failure affects one or multiple configurations.
 

### 2.4.3 Correlate job names with matrix axes

Matrix job names help identify the configuration responsible for a failure.

Example:

`test (ubuntu-latest, 21)`

This identifies:

Component | Value
-- | --
Job name | test
OS axis | ubuntu-latest
Java axis | 21

### 2.4.4 Analyze failures across matrix variants

Suppose you have the following results:

Matrix combination | Result
-- | --
Ubuntu + Java 17 | Success
Ubuntu + Java 21 | Failure
Windows + Java 17 | Success
Windows + Java 21 | Failure

Notice that both Java 21 combinations fail.

This suggests a possible Java 21-related problem rather than an Ubuntu-specific or Windows-specific problem.

Another example:

Matrix combination | Result
-- | --
Ubuntu + Java 17 | Success
Ubuntu + Java 21 | Success
Windows + Java 17 | Failure
Windows + Java 21 | Failure

This suggests a possible Windows-specific issue.

These are troubleshooting hypotheses, not definitive conclusions. Always inspect the logs.

### 2.4.5 Troubleshoot matrix failures using logs

When a matrix job fails:
1. Open the repository's Actions tab.
2. Select the workflow run.
3. Expand the matrix job list.
4. Identify the failed matrix variation.
5. Open the failed job.
6. Inspect the failed step and its logs.
7. Compare the logs with successful matrix variations.

For example:

```text
Run ./gradlew test

> Task :test FAILED

Unsupported class file major version
```

If this failure happens only on a particular Java version, investigate Java compatibility, Gradle compatibility, and project configuration.

Important: The matrix identifies the execution environment; the logs help identify the actual failure.

### 2.4.6 Selectively rerun individual matrix jobs

GitHub Actions supports rerunning failed jobs and, when available, individual jobs from a workflow run.

For example, suppose your matrix contains:
- Ubuntu + Java 17 — success.
- Ubuntu + Java 21 — failure.
- Windows + Java 17 — success.
- Windows + Java 21 — success.

You can rerun only the failed Ubuntu + Java 21 job instead of executing the entire workflow again.

<img width="959" height="519" alt="Screenshot from 2026-12-09 17-09-40" src="https://github.com/user-attachments/assets/c987fba2-e0cf-45bf-aa3b-5ecf125454d7" />

Typical procedure:
1. Open Actions.
2. Select the workflow run.
3. Locate the failed matrix job.
4. Open the rerun options.
5. Select the individual job rerun option, if available.

Depending on the interface and run status, GitHub offers options such as:
- Re-run all jobs: Runs all jobs again.
- Re-run failed jobs: Runs failed jobs again.
- Re-run specific jobs: Allows selecting individual jobs.

The exact options depend on the run and the GitHub interface.

Important: A rerun uses the original workflow run's commit SHA and associated workflow configuration, rather than creating a new workflow run from the latest commit.

### 2.4.7 Understand the relationship between fail-fast and reruns

Consider:

```yaml
strategy:
  fail-fast: true
  matrix:
    java: [17, 21, 25]
```

Suppose Java 21 fails.

With `fail-fast: true`:
- GitHub may cancel unfinished matrix jobs.
- Already completed jobs remain completed.
- Cancelled jobs are not necessarily failures.

With:
```yaml
strategy:
  fail-fast: false
```


