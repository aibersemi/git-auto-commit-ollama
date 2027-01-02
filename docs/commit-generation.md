# Commit Message Generation

[Documentation index](../README.md#documentation)

## Prompt Routing

Generation reads staged changes from the selected index, including the temporary index in dry-run. The CLI collects Git status entries, statistics, summaries, and change classifications. Detailed references exclude generated or ephemeral paths, binary diffs, oversized staged blobs, and sensitive file diffs subject to the [security policy](../.github/SECURITY.md#security-controls). Excluded files can still affect metadata and classification. The prompt lists selected reference paths separately from the Git entries capped by `MAX_FILES_LIST`.

| Condition | Context sent to final generation |
| --- | --- |
| Safe mode is off and the complete eligible diff fits | Full eligible diffs with file headers, hunk order, additions, deletions, and unchanged diff context. The fast path skips per-file analysis and ignores fallback excerpt and file-selection limits. |
| Safe mode is off and the complete diff does not fit | Ranked excerpts and optional per-file summaries. If analysis is unavailable, usable excerpts remain. |
| Safe mode is active | Git metadata and any eligible per-file summaries. Detailed diffs and diff-derived terms are omitted from the final prompt. |
| No eligible detail is available | Git metadata. Missing eligible runtime evidence is reported as limited context. |

The full-diff check includes system instructions, metadata, and user prompt plus the correction reserve defined in [Configuration](configuration.md#context-and-analysis-limits). Each chat request also checks the actual prompt length before transmission, including correction text. If the prompt exceeds the limit, the request fails locally.

## Reference Ranking and Change Classification

Classification checks documentation, CI, and tests before runtime keywords such as `security`, `api`, or `schema`. Runtime source may include templates, stylesheets, executable code, and runtime configuration. A JavaScript or TypeScript change can count as documentation when only Markdown paths or anchors change inside the first plain module JSDoc block and the rest of the file is identical. This narrow check can recognize a block after simple directives or single-line imports and requires an existing regular file with unchanged mode.

Generic `route` and `routes` path markers count as API evidence only for paths outside the frontend classification. Explicit `api`, `apis`, `endpoint`, and `endpoints` markers count as API evidence even in frontend paths.

The informative Markdown ranking applies to staged `.md` files regardless of extension case. It scores the eligible diff before trimming excerpts. It ignores diff headers, headings, fence delimiters, and URL-only or link-only lines. After normalizing case and punctuation, Markdown qualifies with at least 12 added words and 8 net-new word occurrences. The score sums positive increases in per-word occurrence counts. Runtime files are ranked by added plus removed lines. Path order breaks ties.

When both runtime and informative Markdown are available, the first two reference slots contain the highest-ranked runtime file and the highest-ranked Markdown file. Remaining runtime files come next, followed by remaining informative Markdown and then supporting files. With `TOP_FILES=1`, runtime gets the first excerpt. Short documentation edits, deletions, and renames can provide context when informative Markdown is unavailable.

Fallback excerpts rank complete hunks by informative text changes for qualified Markdown and changed-line count otherwise. They compact up to four hunks per file, place additions before removals, and retain up to three unchanged source lines such as conditions, returns, or declarations per compacted hunk. Unchanged context keeps the diff space prefix. Long prose changes trim repeated prefixes and suffixes, and long source hunks sample changed lines across the beginning, middle, and end. File labels and excerpts share the total budget, with space reserved across the selected files. Limits preserve Unicode character boundaries.

The prompt asks the model to describe completed changes, lead with implemented behavior when runtime work is present, and use informative Markdown, tests, and CI as supporting evidence. When classification identifies documentation work, it requests a concrete guidance topic and type `docs`. Without runtime work, CI takes precedence over tests, and test work uses type `test` when CI is absent. Classification and quality checks are heuristic. Review the message against the actual changes.

## Per-File Analysis

Fallback analysis groups eligible staged files by the first three directory components from the repository root. Deeper paths such as `.agents/skills/docx/scripts/example.py` share the `.agents/skills/docx` group. Shallower paths use their full parent directory, and root-level files share the root group. For renames, grouping uses the destination path.

The CLI shuffles the groups and randomly selects one eligible file from each group it visits, up to `FILE_ANALYSIS_LIMIT`. It sends fewer requests when fewer groups have an eligible file. Each worker sends one request per selected file from the same index. The request includes the complete screened diff when it fits within 3,000 characters. Larger diffs use ranked hunks with leading and representative changed lines, bounded at Unicode character boundaries.

Per-file analysis requests JSON Schema output with the exact file name and a one-sentence English analysis of at most 30 words. Timeouts and results with no usable summary for the expected file fall back locally. If safe mode permits detailed excerpts, the local excerpt remains available. `--no-file-analysis` and `FILE_ANALYSIS_LIMIT=0` skip these requests while preserving full-diff generation and eligible local excerpts. See [Worker Capacity](configuration.md#worker-capacity) for scheduling and [Terminal Output](usage.md#terminal-output) for progress behavior.

## Ollama Request Contract

| Request | Purpose | Total timeout |
| --- | --- | --- |
| `GET /api/tags` | Select a reachable endpoint and match the requested model against listed names. | 10 seconds |
| `GET /api/ps` | Check whether the selected model is loaded. A failed check proceeds to warm-up. | 10 seconds |
| `POST /api/chat` with empty `messages` | Check readiness of a loaded model or warm up an unloaded model. Requires `done: true` and a nonempty string `model`. | None set by `git-ai` |
| `POST /api/chat` for per-file analysis | Summarize one selected file. | 60 seconds |
| `POST /api/chat` for final generation | Generate or correct the commit message. | 120 seconds |
| `POST /api/chat` for Indonesian translation | Translate the validated subject summary and bullet text when `--id` or `-id` is set. | 120 seconds |

Each request uses a five-second connection timeout. Readiness sends the selected `model`, an empty `messages` array, and `stream: false`. Ollama reports when loading completes. A missing model is pulled on the [active endpoint](configuration.md#ollama-host-resolution) before the readiness request when automatic pulling is enabled and the local `ollama` executable is available.

Analysis, generation, and translation send non-streaming chat requests with the selected model and the task's system and user messages. Structured requests include a JSON Schema in `format`. Per-file analysis sends the top-level JSON field `"think": false` when [`OLLAMA_FILE_ANALYSIS_THINK`](configuration.md#ollama-settings) is `false`. If the server rejects the request, the affected file uses the local fallback. All other requests use the default thinking behavior of the selected model. Ollama determines the context length, keep-alive, sampling parameters, and output-token limit. The CLI expects a successful HTTP response with JSON containing nonempty `message.content`. It reports token counts from `prompt_eval_count` and `eval_count` when provided.

## OpenAI Request Contract

Analysis, generation, and translation use non-streaming `POST /v1/responses` requests with the selected model, system and user input, an output-token limit, and `store: false`. Structured requests send a JSON Schema in `text.format`. Per-file requests have a 60-second timeout. Generation and translation requests have a 120-second timeout. Each request uses a five-second connection timeout. [OpenAI Responses API](https://developers.openai.com/api/reference/resources/responses/methods/create)

The CLI reads assistant text from completed `output[].content[]` entries and adds the reported `usage.total_tokens` to the run summary. Analysis failures can use local summaries. Credential, access, model, and quota errors stop final generation or translation before commit. Transient errors and unavailable structured responses use the existing retry or plain-text fallback paths. See [OpenAI Settings](configuration.md#openai-settings) and [Troubleshooting](troubleshooting.md).

## Commit Message Format

The emitted subject uses `<type>: <summary>` without a scope. The summary must have at least eight characters and end without a period. A single staged file produces a subject only. Multiple staged files require a blank line and one to six distinct `- ` bullets, each ending in a period. The prompt requests imperative English and groups related changes by the behavior they implement. `MAX_COMMIT_MESSAGE_LENGTH` caps the entire normalized message. There is no separate subject-length maximum.

| Type | Primary change |
| --- | --- |
| `build` | Build system, packaging, or build tooling. |
| `chore` | Routine maintenance without a more specific type. |
| `ci` | CI or release automation. |
| `deps` | Dependencies or lockfiles. |
| `docs` | Documentation and guidance. |
| `feat` | New domain, user-facing, or API capability. |
| `fix` | Bug fix or correction of unintended behavior. |
| `perf` | Performance improvement. |
| `refactor` | Code restructuring without a feature or fix. |
| `revert` | Reversal of earlier work. |
| `style` | Non-behavioral formatting changes. |
| `test` | Test coverage or fixture maintenance. |

Use the type that describes the primary change. For example, tests and dependency updates supporting a feature belong under the feature's `feat` message. The quality checks can reject supporting themes in the subject or first bullet when runtime changes are present, generic subjects, or specific unsupported themes. Runtime behavior involving test inputs is classified from source changes rather than from the mention of tests alone.

The structured path requests `type`, `summary`, and `bullets` before composing plain commit text. Both structured and plain parsing normalize paired single-backtick inline code, ampersands, and punctuation. Scopes, unmatched backticks, code fences, control characters, unsupported formatting, and invalid or duplicate bodies can trigger rejection. Plain parsing can convert additional scope-free candidate subjects into bullets when multiple files are staged.

## Indonesian Translation

With `--id` or `-id`, generation and quality checks run in English, then the CLI sends the validated subject summary and bullet text to the same provider and model. The translation prompt is in English and asks for Indonesian prose while preserving technical terms, commands, names, titles, and identifiers. The plain-text response supplies one translated line per source item in the same order. Before validation, the CLI strips a trailing period from the translated subject summary if present. It restores the original Conventional Commit type and bullet layout and validates the format and length. Recognizable literals such as URLs, paths, and CLI flags must remain exact in each line. Translation may capitalize a name or acronym that already appears as a standalone word in the same source line. The validator compares standalone uppercase acronyms by their base spelling, so `SKUs` can appear as `SKU` in Indonesian. Review the wording for translation accuracy.

The CLI rejects any subject or body line that repeats its source prose after ignoring recognizable technical literals, capitalization, and punctuation. It includes the validation error in the correction prompt. Translation can make up to two attempts. If both fail, the invocation exits before commit or push. Prompt limits and provider settings apply as they do for generation. A successful translation becomes the message used for preview, review, and commit.

## Fallbacks and Retries

The CLI stops after 10 generation attempts or three invalid commit-message responses, whichever is reached first. An unavailable request uses attempt time without counting as an invalid message. When structured output is enabled, a valid plain commit message returned to a structured request can be accepted. A structured request failure falls back to plain text within the same attempt. A response that fails structured composition or plain parsing counts toward the invalid-response limit before fallback. A format-valid response rejected by quality checks receives a corrective retry in the active response format.

Retry waits start at one second and increase by one second per attempt, capped at 10 seconds. Rejection reasons appear without `--debug` and may identify the subject, first bullet, or invalid field. Corrective prompts include the rejected content and reason. When a response exceeds six bullets, the correction asks the model to merge related changes and omit minor details to produce two or three bullets. Exhaustion exits before committing or pushing and preserves staged changes in a regular run.
