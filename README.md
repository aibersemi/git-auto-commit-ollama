<div align="center">

# Git Auto Commit Ollama

[![CI](https://github.com/aibersemi/git-auto-commit-ollama/actions/workflows/ci.yml/badge.svg)](https://github.com/aibersemi/git-auto-commit-ollama/actions/workflows/ci.yml) ![Bash](https://img.shields.io/badge/Bash-CLI-4EAA25?logo=gnubash&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-local_AI-111827) [![Saweria](https://img.shields.io/badge/Support-Saweria-F97316)](https://saweria.co/aibersemi)

</div>

`git-ai` is a Bash CLI that generates scope-free Conventional Commit messages using Ollama or OpenAI. By default it stages repository changes with `git add -A`, scans staged additions with Gitleaks, generates an English message with Ollama, creates the commit, and pushes.

## Table of Contents

- [Features](#features)
- [How It Works](#how-it-works)
- [Quick Start](#quick-start)
- [Documentation](#documentation)
- [Contributing and Support](#contributing-and-support)
- [Support](#support)
- [License](#license)

## Features

- **Model providers.** Use Ollama by default or enable OpenAI with GPT-6 Luna. [Model provider](docs/configuration.md#model-provider)
- **Flexible staging.** Stage all changes, select hunks interactively, or reuse the existing index. [Staging and commit review](docs/usage.md#staging-and-commit-review)
- **Context-aware generation.** Use complete eligible diffs when they fit the prompt budget, with ranked excerpts and optional analysis that samples one file per directory group for larger changes. [Prompt routing](docs/commit-generation.md#prompt-routing)
- **Message validation.** Validate plain-text or structured responses against the commit format and request corrections when a response is rejected. [Fallbacks and retries](docs/commit-generation.md#fallbacks-and-retries)
- **Indonesian commit messages.** Use `--id` or `-id` to translate the subject and every body bullet while preserving the Conventional Commit type and technical literals. The CLI retries if a line copies the English prose. [Indonesian translation](docs/commit-generation.md#indonesian-translation)
- **Secret protection.** Gitleaks can block commits with potential secrets, while safe mode limits the diff context sent to the active provider. [Security controls](.github/SECURITY.md#security-controls)
- **Isolated previews.** Use a temporary index and object database to preview a message while preserving the original index, refs, and stored Git objects. [Dry run](docs/usage.md#dry-run)
- **Commit and push controls.** Review or edit the message before committing and use `--no-push` to keep the commit local. [CLI options](docs/usage.md#options)

## How It Works

```mermaid
flowchart TD
  start(["Acquire the lock in a Git working tree"]) --> prepare["Use a temporary index and object database for dry-run"]
  prepare --> preflight["Check configuration, tools, and provider requirements"]
  preflight --> stage["Stage changes or reuse the index"]
  stage -->|Staged changes available| secretGuard["Apply the Gitleaks commit policy"]
  stage -->|No staged changes| noChanges(["Exit before generation"])
  secretGuard -->|Blocked or scan failed| scanStopped(["Stop before generation"])
  secretGuard -->|Continue| context["Check safe mode and collect staged context"]
  context --> fullDiff{"Safe mode off and a complete eligible diff fits?"}
  fullDiff -->|Yes| complete["Use complete eligible diffs"]
  fullDiff -->|No| fallback["Use Git metadata and any permitted excerpts or per-file summaries"]
  complete --> generate["Generate and validate the commit message"]
  fallback --> generate
  generate -->|Message validated| translateRequested{"Indonesian translation requested?"}
  generate -->|Generation failed| messageFailed(["Stop before commit"])
  translateRequested -->|Yes| translate["Translate and validate the message"]
  translateRequested -->|No| preview{"Dry-run?"}
  translate -->|Translation validated| preview
  translate -->|Translation failed| messageFailed
  preview -->|Yes| showMessage(["Display the preview"])
  preview -->|No| review["Review the message if requested"]
  review -->|Proceed| commit["Create the commit"]
  review -->|Cancelled| cancelled(["Exit before commit"])
  commit -->|Success| push{"Push enabled with an upstream or remote?"}
  push -->|Yes| pushCommit(["Run git push or git push -u"])
  push -->|No| localCommit(["Keep the commit local"])
```

Ollama preflight uses `ollama pull` to download the selected model when it is missing from the active server and automatic pulling is enabled. Before staging, the CLI checks readiness and loads the model as needed. All Ollama requests use the active server and model defaults for inference. [Ollama request contract](docs/commit-generation.md#ollama-request-contract)

The default staging command is `git add -A`. Use `--patch` for `git add -p`. `--no-stage` takes precedence and reuses staged changes. In dry-run, the CLI copies the index if it exists and writes new Git objects to a temporary object database. [Staging](docs/usage.md#staging-and-commit-review) · [Dry run](docs/usage.md#dry-run)

Gitleaks findings and the built-in diff matcher can activate safe mode, which limits the final prompt to Git metadata and any summaries from eligible per-file analyses. The full-diff path requires safe mode to be off and the complete prompt to fit the character budget, including the reserve for corrections. Fallback analysis uses one time-limited request per selected file and samples large diffs. [Security overrides](.github/SECURITY.md#overrides) · [Prompt routing](docs/commit-generation.md#prompt-routing) · [Per-file analysis](docs/commit-generation.md#per-file-analysis)

The terminal estimates AI progress using the number of staged files, shows at least 90% when per-file analysis finishes, and reaches 100% once the commit message passes validation. [Terminal output](docs/usage.md#terminal-output)

Generation stops after three invalid responses or ten attempts. Use `--interactive` to accept the generated message, edit it, or cancel the commit. With push enabled, a branch with an upstream uses plain `git push`. A branch without an upstream uses `git push -u` with `origin` or the first listed remote, if available. [Generation retries](docs/commit-generation.md#fallbacks-and-retries) · [Push behavior](docs/usage.md#push-behavior-and-hooks)

The generated message starts with a scope-free Conventional Commit subject.

```text
<type>: <summary>
```

For exactly one staged file, the message contains only the subject. For more than one staged file, the message must contain one blank line followed by one to six important bullet points. Accepted types are `build`, `chore`, `ci`, `deps`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, and `test`.

Paired single-backtick inline code around commands or identifiers is normalized to plain text in both the subject and bullets, for plain-text and structured responses. Unmatched backticks, code fences, other unsupported Markdown, scopes, and invalid bodies still fail validation.

Choose the type that describes the primary change:

| Type | Use when the primary change... |
| --- | --- |
| `build` | Changes the build system, build scripts, compilers, bundlers, packaging, or other build tooling. |
| `chore` | Performs routine maintenance that does not fit another type and does not change product behavior. |
| `ci` | Changes CI/CD workflows, pipeline configuration, or automation scripts used by CI/CD. |
| `deps` | Adds, removes, or updates dependencies or their lockfiles. |
| `docs` | Changes documentation only. |
| `feat` | Adds a new user-facing, API, or domain capability. |
| `fix` | Corrects a bug or unintended behavior. |
| `perf` | Improves performance without changing the intended behavior. |
| `refactor` | Restructures production code without adding a feature or fixing a bug. |
| `revert` | Undoes a previous commit or change. |
| `style` | Changes code formatting, whitespace, or other non-behavioral style details only. |
| `test` | Adds, corrects, or improves tests without changing production behavior. |

If dependency, test, documentation, generated artifact, or configuration changes only support a more important feature or fix, use `feat` or `fix` for the primary change instead of the supporting type.

## Quick Start

Install the [runtime prerequisites](docs/installation.md#prerequisites) and clone this project. For the Ollama preview below, install `DEFAULT_OLLAMA_MODEL` on the [configured server](docs/configuration.md#ollama-host-resolution) first. For OpenAI, set `MODEL_PROVIDER="openai"` in `git-ai.conf` and provide `OPENAI_API_KEY`. The shipped `DEFAULT_OPENAI_MODEL` is `gpt-6-luna`. [OpenAI setup](docs/installation.md#prepare-openai)

Change to the Git repository whose changes you want to preview.

```bash
/path/to/git-auto-commit-ollama/git-ai.sh --dry-run --no-pull
```

The preview preserves the original index, refs, and stored Git objects. It sends eligible staged context to the selected provider, then displays the message without committing or pushing. Add `--id` to preview the message in Indonesian. See [Dry Run](docs/usage.md#dry-run) for details. Once the command is [installed](docs/installation.md#install-the-git-ai-command), use `git-ai --interactive --no-push` to review the message before committing locally.

## Documentation

| Guide | Contents |
| --- | --- |
| [Installation](docs/installation.md) | Linux prerequisites, provider setup, direct execution, install, and uninstall. |
| [CLI Usage](docs/usage.md) | Commands, flags, staging, dry-run, message review, and push behavior. |
| [Configuration](docs/configuration.md) | Config file precedence, provider settings, and worker capacity. |
| [Commit Message Generation](docs/commit-generation.md) | Reference selection, prompt budgets, file analysis, message format, and retries. |
| [Security Policy](.github/SECURITY.md) | Vulnerability reporting, data sent to providers, Gitleaks, safe mode, overrides, and debug output. |
| [Troubleshooting](docs/troubleshooting.md) | Diagnose installation, provider, staging, scanner, generation, and Git failures. |
| [Architecture](docs/architecture.md) | Runtime flow, components, integration boundaries, and documentation ownership. |
| [Verification](docs/verification.md) | Documentation checks, Bash regression suites, and isolated smoke tests. |
| [Repository Automation](docs/automation.md) | CI, release validation, workflow permissions, and stale issue handling. |

## Contributing and Support

- Follow the [Contributing Guide](.github/CONTRIBUTING.md) and [repository instructions](AGENTS.md) when changing the project.
- Use the [Support Guide](.github/SUPPORT.md) for usage questions, bug reports, and feature requests.
- Report vulnerabilities privately through the [Security Policy](.github/SECURITY.md).

## Support

If this project helps your workflow, you can support it through [Saweria](https://saweria.co/aibersemi). For general usage questions, follow the [Support Guide](.github/SUPPORT.md).

## License

This project uses the [MIT License](LICENSE).
