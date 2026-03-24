# CircleCI Configuration Best Practices

This document defines how to write correct, efficient CircleCI `.circleci/config.yml` files. It is target-platform guidance -- not specific to any source CI system.

When unsure about any syntax, step behavior, or available options, consult the official Configuration Reference: https://circleci.com/docs/reference/configuration-reference/

## Terminology

| Concept | CircleCI Term | Notes |
|---|---|---|
| Pipeline definition | `config.yml` | Lives in `.circleci/config.yml` |
| Execution unit | Job | Runs in its own container/VM |
| Reusable step sequence | Command | Defined under `commands:` |
| Reusable environment | Executor | Defined under `executors:` |
| Reusable config package | Orb | Imported under `orbs:` |
| Job orchestration | Workflow | Defined under `workflows:` |
| Manual gate | Approval job | `type: approval` in workflow |
| Shared secrets | Context | Configured in CircleCI UI, referenced in workflow |
| Build variable | Pipeline parameter | Defined under `parameters:` |

## [config-version] Use Version 2.1

Always use `version: 2.1`. Do NOT include `workflows: version: 2` -- that is legacy syntax for config version 2.0.

## [checkout-every-job] Every Job Starts with checkout

`checkout` is a fast git clone and costs nothing. Each job must start with `- checkout` to get source code. Do not create a dedicated "checkout job" that persists the full workspace downstream -- this wastes storage credits.

```yaml
jobs:
  build:
    executor: default
    steps:
      - checkout                    # free git clone
      - restore_cache: ...
      - run: mvn clean install -DskipTests
      - save_cache: ...
      - persist_to_workspace:       # persist ONLY build output
          root: .
          paths: [target/]
  test:
    executor: default
    steps:
      - checkout                    # free git clone (not attach_workspace)
      - attach_workspace:           # only for compiled artifacts
          at: .
      - restore_cache: ...
      - run: mvn test
```

Never skip `checkout` in favor of `attach_workspace` for source code. Never persist `paths: [.]`.

## [workspace-selective] Only Persist Build Outputs

Use `persist_to_workspace` only for files expensive to recreate: compiled artifacts (`target/`, `build/`, `dist/`), generated configs, or security scan databases. Never persist the entire repo.

```yaml
# WRONG -- persists everything including source, .git, etc.
- persist_to_workspace:
    root: .
    paths: [.]

# RIGHT -- persists only the compiled output
- persist_to_workspace:
    root: .
    paths:
      - target/
      - codeql-runner/
```

## [dependency-caching] Cache Dependencies Explicitly

CircleCI uses fresh environments every run. Dependencies must be explicitly cached.

- Use `restore_cache` before the install step and `save_cache` after
- Key caches on lockfile checksums with a version prefix: `v1-deps-{{ checksum "package-lock.json" }}`
- Common patterns:
  - **Gradle:** cache `~/.gradle/caches` keyed on `{{ checksum "build.gradle" }}`
  - **Maven:** cache `~/.m2` keyed on `{{ checksum "pom.xml" }}`
  - **npm:** cache `node_modules/` keyed on `{{ checksum "package-lock.json" }}`
  - **pip:** cache `~/.cache/pip` keyed on `{{ checksum "requirements.txt" }}`
- Use fallback keys for partial cache hits: `keys: [v1-deps-{{ checksum "lockfile" }}, v1-deps-]`

## [store-steps-native] store_test_results and store_artifacts Run After Failure

These steps already execute even after a previous step failure -- they have `when: always` behavior natively. Do NOT add explicit `when: always` on them. Reserve `when: always` and `when: on_fail` for custom `run` steps.

`store_test_results` and `store_artifacts` expect **directory paths**, not glob patterns. Use `path: target/surefire-reports` not `path: "**/target/surefire-reports"`. If results are in multiple directories, add multiple steps.

## [reusable-executors] Use Reusable Executors

When multiple jobs share the same Docker image, define a named executor and reference it instead of repeating the image:

```yaml
executors:
  default:
    docker:
      - image: cimg/openjdk:17.0
jobs:
  build:
    executor: default
    steps: ...
  test:
    executor: default
    steps: ...
```

## [reusable-commands] Extract Repeated Steps into Commands

If the same steps appear in multiple jobs, define them once as a named command:

```yaml
commands:
  restore-maven-cache:
    steps:
      - restore_cache:
          keys:
            - v1-maven-deps-{{ checksum "pom.xml" }}
            - v1-maven-deps-
```

Commands can accept parameters for flexibility. When commands are complex or likely reused across repositories, consider packaging them as a private orb.

## [orbs-for-integrations] Use Orbs for Tool Integrations

Prefer CircleCI-authored and certified partner orbs over raw shell commands for common integrations. If you import an orb, use at least one of its commands or jobs -- never add a dead import.

## [approval-workflow-only] Approval Jobs Are Workflow-Only

`type: approval` jobs should NOT be defined in the `jobs:` section. Just reference the name in the workflow:

```yaml
workflows:
  deploy:
    jobs:
      - build
      - hold:
          type: approval
          requires: [build]
      - deploy:
          requires: [hold]
```

## [dedup-jobs] Deduplicate Jobs Across Workflows

The same job definition can be referenced from multiple workflows. Define it once and reuse:

```yaml
jobs:
  unit-test:
    executor: default
    steps:
      - checkout
      - attach_workspace:
          at: .
      - run: mvn test
workflows:
  branch-build:
    jobs:
      - build
      - unit-test:
          requires: [build]
  pr-build:
    jobs:
      - build-with-codeql
      - unit-test:
          requires: [build-with-codeql]
```

For jobs that are mostly identical but differ in one or two steps, extract the common steps into a reusable `command` and keep only the unique steps in each job. See [flag-to-command] in the conversion rules for the full pattern.

## [matrix-jobs] Matrix Jobs for Multi-Dimension Testing

Use `matrix:` on workflow jobs with `parameters:` to run the same job across multiple configurations:

```yaml
workflows:
  test-all:
    jobs:
      - test:
          matrix:
            parameters:
              platform: ["linux", "macos"]
              version: ["17", "21"]
            exclude:
              - platform: macos
                version: "17"
```

Use `alias:` on the matrix and reference it from `requires:` in downstream jobs. Use `<< matrix.param >>` for templated dependencies.

## [setup-remote-docker] Docker Builds Need setup_remote_docker

In the Docker executor, add `- setup_remote_docker` (with `docker_layer_caching: true`) before any `docker build` / `docker push` commands. In the machine executor, Docker is natively available.

## [service-containers] Service Containers via Multi-Image Executor

List multiple Docker images in a job. The first is the primary container; the rest are services accessible on `localhost`:

```yaml
docker:
  - image: cimg/openjdk:17.0
  - image: postgres:14
    environment:
      POSTGRES_USER: test
```

## [serial-group] Use serial-group for Concurrency Control

For Jenkins `lock()` / `milestone()` patterns, use `serial-group` on workflow jobs to ensure only one runs at a time.

## [no-unnecessary-filters] Do Not Add Unnecessary Workflow Filters

If there are no branch or tag conditions, jobs should not have `filters:` blocks. Matching all branches is the default.

## [scheduled-pipelines] Cron Triggers Use Scheduled Pipelines

Configure scheduled pipelines via the CircleCI API, not in config.yml. Do NOT use the legacy `workflows: triggers: schedule:` syntax.

## [private-registry-auth] Authenticate Private Docker Registries

```yaml
docker:
  - image: private-registry.example.com/my-image:tag
    auth:
      username: $DOCKER_USER
      password: $DOCKER_PASS
```

## [validate-config] Validate Before Committing

Run `circleci config validate .circleci/config.yml` locally before pushing. For configs with private orbs, add `--org-slug github/your-org`. This catches YAML syntax errors, schema violations, and incorrect references before they reach CI.

## [suggest-private-orbs] Suggest Private Orbs for Complex Reusable Config

When `commands:` or `executors:` are complex or general-purpose (e.g., CodeQL setup, GitHub Deployment API calls, Heroku deploy), add a note suggesting private orbs for cross-repo reuse.
