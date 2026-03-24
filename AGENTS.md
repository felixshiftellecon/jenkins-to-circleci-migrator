# Jenkins to CircleCI Migration

This repository is being migrated from Jenkins to CircleCI. The Jenkinsfile in this repo is the single source of truth for what the CI/CD pipeline should do. The goal is a faithful translation to a CircleCI `.circleci/config.yml`, not a reimagining of the pipeline.

## Instructions

Before generating the config, read and follow these documents in order:

1. **CIRCLECI_BEST_PRACTICES.md** -- How to write correct, efficient CircleCI configs. Covers checkout patterns, workspace, caching, orbs, reusable config, and validation.
2. **JENKINS_TO_CIRCLECI.md** -- How to translate Jenkins-specific constructs. Covers structural mapping, plugin equivalents, credential handling, error handling, deploy stubs, and unsupported feature templates.
3. **The Jenkinsfile** in this repository -- The source of truth for what to translate.

All three documents must be consulted. The best practices file defines the target platform rules. The conversion file defines how to map Jenkins features. Together they produce a correct migration.

## Validation

After generating `.circleci/config.yml`, validate it:

```
circleci config validate .circleci/config.yml
```

If the config references private orbs, add `--org-slug github/<org-name>`.

Fix any errors before presenting the config to the user.

## Output

After writing the config, provide a summary listing:

1. Each Jenkins stage and the CircleCI job it became
2. Any `# TODO` items that need manual review
3. Any Jenkins plugins or steps that were dropped or partially translated
4. Dependency caching added (what is cached and what checksum key)
5. Deploy stubs that were commented out and what credentials they need
6. Any patterns flagged for complex migration referral
