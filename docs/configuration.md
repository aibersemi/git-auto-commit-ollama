# Configuration

[Documentation index](../README.md#documentation)

## Config File Resolution

The CLI looks for `git-ai.conf` next to the executable path used to invoke it. If that file is absent and `readlink -f` resolves the executable, the CLI looks next to the resolved script. Use `git-ai --help` to see the selected path. The file is sourced as Bash before argument parsing, so use trusted code and keep credentials out of it.

File assignments override inherited values for the same variables. Bash fallbacks apply to unset or empty values where the script defines a fallback. Options such as `--model` and `--no-push` override the effective settings for one invocation. The tables show values shipped in [`git-ai.conf`](../git-ai.conf). In the absence of a config file or inherited values, the script enables structured final output and leaves both host settings empty before host resolution. It uses the same fallback values for the other listed settings.

## Model Provider

Set `MODEL_PROVIDER` to `ollama` or `openai` in `git-ai.conf`. The shipped value is `ollama`. `--model MODEL` overrides the selected provider's default for analysis, generation, and translation in one invocation. Ollama also uses the override for availability checks and model pulls.

| Setting | Shipped value | Contract |
| --- | --- | --- |
| `DEFAULT_OLLAMA_MODEL` | `gemma4:e4b` | Model used when `MODEL_PROVIDER=ollama`. |
| `DEFAULT_OPENAI_MODEL` | `gpt-6-luna` | Model ID used when `MODEL_PROVIDER=openai`. |
| `DEFAULT_DO_PUSH` | `1` | Push after committing. Set `0` to disable it. The script also recognizes `true`/`false`, `yes`/`no`, and `on`/`off` in all-lowercase or all-uppercase forms. |
| `USE_STRUCTURED_OUTPUT` | `0` | `1` requests JSON Schema for final generation. `0` uses plain text. |
| `MAX_COMMIT_MESSAGE_LENGTH` | `65536` | Maximum total message length in characters. Must be at least `24`. |

## Ollama Settings

| Setting | Shipped value | Contract |
| --- | --- | --- |
| `DEFAULT_OLLAMA_HOST` | `http://127.0.0.1:11434` | Primary endpoint. Empty value uses service discovery. |
| `FALLBACK_OLLAMA_HOST` | See `git-ai.conf` | Secondary endpoint. Set to an empty string to disable fallback. |
| `OLLAMA_TEMPERATURE` | `0.2` | Non-negative numeric request temperature. |
| `OLLAMA_THINK` | `false` | Accepts `false`, `true`, `low`, `medium`, or `high`. The first two are sent as JSON booleans. |
| `OLLAMA_NUM_PREDICT` | `512` | Non-negative output-token setting for generation and translation, capped by `OLLAMA_MAX_NUM_PREDICT`. |
| `OLLAMA_MAX_NUM_PREDICT` | `2048` | Positive upper bound for output tokens in Ollama requests. |
| `OLLAMA_FILE_ANALYSIS_NUM_PREDICT_PER_FILE` | `192` | Positive output-token limit for each file analysis, capped by `OLLAMA_MAX_NUM_PREDICT`. |

When the corresponding new setting is unset or empty, the CLI accepts `DEFAULT_MODEL`, `AI_TEMPERATURE`, `AI_THINK`, `AI_NUM_PREDICT`, `AI_MAX_NUM_PREDICT`, and `FILE_ANALYSIS_NUM_PREDICT_PER_FILE` as Ollama compatibility aliases before applying the built-in fallbacks.

## Ollama Host Resolution

1. Use `DEFAULT_OLLAMA_HOST` if set to a nonempty value.
2. Otherwise, read `OLLAMA_HOST` from `systemctl show ollama.service --property=Environment --value`, then from `/etc/systemd/system/ollama.service` if the service environment provides no match.
3. Use `http://localhost:11434` if no service value is available.

The CLI does not consult the caller's `OLLAMA_HOST` for primary endpoint selection. Host normalization defaults to HTTP, preserves explicit HTTPS, strips a trailing slash, and maps wildcard listeners `0.0.0.0` and `[::]` to `127.0.0.1`.

A nonempty, distinct `FALLBACK_OLLAMA_HOST` is tried only when the primary `/api/tags` request fails. The endpoint selected by that check stays active for the rest of the run. A successful tags request with a missing model, a readiness error, or a generation error does not switch hosts. An automatic pull invokes `ollama pull` with `OLLAMA_HOST` set to the active endpoint. See [Data Sent to Model Providers](../.github/SECURITY.md#data-sent-to-model-providers).

## OpenAI Settings

| Setting | Shipped value | Contract |
| --- | --- | --- |
| `OPENAI_REASONING_EFFORT` | `none` | Accepts `none`, `low`, `medium`, `high`, `xhigh`, or `max` for models that support the selected effort. `auto` uses the model's API default. |
| `OPENAI_MAX_OUTPUT_TOKENS` | `512` | Output-token limit for generation and translation. Must be an integer of at least `16`. |
| `OPENAI_FILE_ANALYSIS_MAX_OUTPUT_TOKENS` | `192` | Output-token limit for each file analysis. Must be an integer of at least `16`. |

Export `OPENAI_API_KEY` in the calling environment or set it in `.env` next to the actual `git-ai.conf` file. A nonempty environment value takes precedence. When installed through symlinks, the CLI uses the directory containing the configuration symlink's target. The `.env` reader accepts a literal `OPENAI_API_KEY` assignment with optional quotes, `export`, or an inline comment. It reads only that variable and evaluates no shell commands. Keep `.env` out of Git.

OpenAI requests go to `https://api.openai.com/v1/responses`. Choosing OpenAI allows the CLI to send screened staged context to that service, including during dry-run. See [Data Sent to Model Providers](../.github/SECURITY.md#data-sent-to-model-providers).

## Context and Analysis Limits

| Setting | Shipped value | Contract |
| --- | --- | --- |
| `MAX_PROMPT_CHARS` | `48000` | Combined system and user prompt budget, from `16384` to `65536` characters. Initial full-diff selection reserves `4096` characters for corrections. |
| `MAX_FILES_LIST` | `20` | Display limit for Git file status, statistics, summary, and priority-change entries in the prompt. |
| `TOP_FILES` | `4` | Maximum ranked references used for fallback excerpts. |
| `MAX_HUNK_CHARS` | `1000` | Maximum characters per fallback excerpt. |
| `MAX_TOTAL_HUNKS_CHARS` | `3500` | Total character budget for fallback excerpts, including file labels. |
| `FILE_ANALYSIS_LIMIT` | `6` | Non-negative maximum files analyzed during fallback, with [one file per directory group](commit-generation.md#per-file-analysis). `0` disables per-file requests. |
| `FILE_ANALYSIS_BATCH_SIZE` | `1` | Positive compatibility setting. The CLI handles one file per worker regardless of this value. |
| `FILE_ANALYSIS_MAX_BLOB_BYTES` | `1048576` | Positive staged blob size limit for detailed context and per-file requests. |

The prompt budget counts characters. It does not measure model tokens or change the model context window. See [Prompt Routing](commit-generation.md#prompt-routing) for how these limits interact.

## Worker Capacity

| Setting | Shipped value | Contract |
| --- | --- | --- |
| `NON_AI_PARALLELISM` | `auto` | Positive local worker limit, or `auto` to use the logical CPU count from `nproc` or `getconf` with a fallback of `1`. |
| `FILE_ANALYSIS_PARALLELISM` | `auto` | Positive limit for concurrent per-file AI workers, or `auto` for endpoint-aware detection. |
| `OLLAMA_PARALLELISM_HINT` | Empty | Optional positive capacity hint, useful for remote or containerized endpoints. |

AI capacity resolves after provider selection. A numeric `FILE_ANALYSIS_PARALLELISM` sets the limit for either provider. With `auto`, OpenAI uses `1`. Ollama checks `OLLAMA_PARALLELISM_HINT`, `OLLAMA_NUM_PARALLEL` from the local service lookup, and `OLLAMA_NUM_PARALLEL` from the process environment for a local endpoint, in that order, then falls back to `1`. The CLI recognizes `localhost`, IPv4 loopback, and `[::1]` as local.

Both limits cap ready work. A capacity of four allows at most four simultaneous file analyses, with remaining files filling slots as workers finish. Capacity one runs AI requests in the foreground while the terminal renderer may run in the background. Final results preserve reference order even when workers complete out of order. See [Per-File Analysis](commit-generation.md#per-file-analysis).
