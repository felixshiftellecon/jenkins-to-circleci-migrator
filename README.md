# Jenkins to CircleCI Migrator

A repeatable toolkit for guiding AI agents through Jenkins-to-CircleCI migrations. Instead of building a custom parser, this approach uses an `AGENTS.md` file and a carefully crafted prompt to steer AI agents toward accurate, faithful translations of Jenkinsfiles into CircleCI configs.

## The Problem

When AI coding agents generate CircleCI configs from Jenkinsfiles, they tend to:

- **Hallucinate** jobs, credentials, and workflows not present in the Jenkinsfile
- **Silently drop** Jenkins plugin behavior without flagging it
- **Reimagine** the pipeline instead of faithfully translating it

## The Solution

Three files placed in the target repository give the AI agent explicit mapping rules and behavioral constraints:

| File | Purpose |
|------|---------|
| `AGENTS.md` | Orchestrator -- tells the AI what to read and in what order |
| `JENKINS_TO_CIRCLECI.md` | Source-specific conversion rules: structural mapping, plugin equivalents, credential handling, deploy stubs |
| `CIRCLECI_BEST_PRACTICES.md` | Target platform rules: checkout patterns, workspace, caching, orbs, reusable config |

Together, these files ensure the AI agent:
- Only translates what exists in the Jenkinsfile (no invention)
- Flags untranslatable constructs with actionable `# TODO` comments
- Preserves workflow structure and ordering
- Uses CircleCI orbs for known Jenkins plugin equivalents
- Translates deploy stages as fully-written commented-out stubs

## How to Use

### Setup

1. Copy these three files into the target repo's root:
   - `AGENTS.md`
   - `JENKINS_TO_CIRCLECI.md`
   - `CIRCLECI_BEST_PRACTICES.md`
2. Ensure the Jenkinsfile is present in the repo
3. Commit and push all files

### With CircleCI Chunk

Open Chunk in the CircleCI UI for the target repo and paste this prompt:

```
Read AGENTS.md in this repository and follow its instructions exactly.
```

That's it. The minimal wording is intentional -- see [Why This Prompt](#why-this-prompt) below.

### With Other AI Agents (Cursor, Copilot, etc.)

Point the agent at the repo and use a prompt like:

```
Read AGENTS.md in this repository and follow its instructions exactly.
```

Or, if the agent doesn't automatically read repo files:

```
Read the AGENTS.md, JENKINS_TO_CIRCLECI.md, and CIRCLECI_BEST_PRACTICES.md files in this
repository, then translate the Jenkinsfile into a .circleci/config.yml following the rules
in those documents.
```

## File Architecture

When set up in a target repo, the structure looks like:

```
repo/
  Jenkinsfile                    # Source of truth
  AGENTS.md                      # Orchestrator -- tells AI what to read
  CIRCLECI_BEST_PRACTICES.md     # Target platform rules
  JENKINS_TO_CIRCLECI.md         # Source-specific conversion rules
  .circleci/config.yml           # Generated output
```

`AGENTS.md` is the orchestrator. It tells the AI to read the best practices file, then the conversion rules file, then the Jenkinsfile. All CI-specific terminology is confined to these files, which the agent reads after skill routing.

## Why This Prompt

Chunk has two internal skills that can handle a prompt:

1. **`generate_circleci_config`** -- triggered when the prompt looks like a request to generate or create a CI configuration. Uses a hardcoded prompt with constraints ("no deploy jobs", "CI only") and discards the user's prompt entirely.
2. **`general_coding_agent`** -- triggered for generic coding tasks. Passes the user's prompt through and reads `AGENTS.md` via its context file mechanism.

The skill router is an LLM classifier. Any mention of "CircleCI", "config", "pipeline", "Jenkins", or output paths like `.circleci/config.yml` increases the likelihood of routing to skill 1, which is wrong for migration.

The ultra-minimal prompt ("Read AGENTS.md in this repository and follow its instructions exactly") avoids all CI-specific language. It routes cleanly to `general_coding_agent`, and all the migration specifics execute after skill routing has already happened.

| Prompt style | CI-specific terms | Routed to | Result |
|---|---|---|---|
| "Read the Jenkinsfile and AGENTS.md... Write a .circleci/config.yml that translates..." | 3 | general_coding_agent | Correct |
| "Read the Jenkinsfile, AGENTS.md, CIRCLECI_BEST_PRACTICES.md... Write a .circleci/config.yml... translates the Jenkins pipeline to CircleCI..." | 7+ | generate_circleci_config | Wrong (discards prompt) |
| "Read AGENTS.md... follow its instructions exactly." | 0 | general_coding_agent | Correct |

This prompt design applies specifically to CircleCI Chunk. Other AI agents don't have this routing constraint, but the minimal prompt still works well because it defers all instructions to the files.

## What to Look For in the Output

After the AI generates a config:

- Every Jenkinsfile stage has a corresponding job (or commented-out deploy stub)
- No invented jobs, credentials, or workflows that aren't in the Jenkinsfile
- `# TODO` comments for untranslatable Jenkins constructs
- Deploy/publish/promote stages as fully-written commented-out YAML at the end
- No `echo "TODO:..."` run steps anywhere
- Orbs used for tool integrations (check the plugin equivalents table in `JENKINS_TO_CIRCLECI.md`)
- No `workflows: version: 2` (legacy syntax)
- Every job starts with `- checkout`
- Dependency caching with `restore_cache`/`save_cache`
- Reusable `executors:` and `commands:` for repeated patterns

## Coverage

The conversion rules cover:

- **Declarative pipelines** (`pipeline { stages { } }`)
- **Scripted pipelines** (`node { }` / `podTemplate`)
- **40+ Jenkins plugin equivalents** with orb recommendations
- **Branch filters and conditions** (including scripted if/else patterns)
- **Docker builds** (socket mounts, setup_remote_docker, layer caching)
- **Service containers** (multi-image Docker executor)
- **Matrix builds** (declarative and scripted patterns)
- **Manual approvals** (input message to approval jobs)
- **Credential handling** (withCredentials, credentials(), contexts)
- **Error handling** (try/catch/finally, catchError, post blocks)
- **Triggers** (cron, SCM polling, upstream)
- **Shared libraries** (@Library to commands/orbs)
- **Security scanning** (rejects obfuscated/malicious pipelines)

## License

MIT
