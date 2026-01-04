# explainwhy

A minimal CLI that explains *why* a piece of code exists, focusing on intent, assumptions, and consequences rather than implementation details.

## Installation

```bash
# From the project root
chmod +x ./explainwhy
```

Optionally add it to your PATH:

```bash
export PATH="$PWD:$PATH"
```

## Quickstart (with local LLM)

```bash
# 1) Install Ollama (https://ollama.com) and start a model
ollama run llama3.1

# 2) Run explainwhy with LLM mode
./explainwhy --llm path/to/project
```

## Usage

```bash
# Analyze a single file
./explainwhy path/to/file.py

# Analyze a directory (recursively, with limits)
./explainwhy path/to/project

# Best-effort symbol search
./explainwhy SomeSymbolName
```

## Optional LLM mode (local only)

If you have a local LLM runtime (e.g., Ollama or LM Studio), you can enable a higher-level summary.
The tool calls a local OpenAI-compatible endpoint and never makes network calls outside your machine.

```bash
# Default: http://localhost:11434 with model "llama3.1"
./explainwhy --llm path/to/project

# Custom endpoint/model
./explainwhy --llm --llm-url http://localhost:1234 --llm-model mistral path/to/project
```

Environment variables:

```bash
export EXPLAINWHY_LLM_URL="http://localhost:11434"
export EXPLAINWHY_LLM_MODEL="llama3.1"
export EXPLAINWHY_LLM_TIMEOUT="30"
```

Recommendations:

- Use `--llm` for project-level summaries or multi-module codebases.
- Point the target at the most relevant folder to avoid unrelated modules skewing the summary.
- Keep a short, clear README description; the LLM uses it to anchor purpose.
- If output feels off, re-run with a narrower path or a single file for a tighter context.

LLM endpoint requirements:

- The LLM must be local and expose an OpenAI-compatible `POST /v1/chat/completions` endpoint.
- The response should include `choices[0].message.content`.

## What explainwhy looks for (holistic view)

The tool combines light heuristics with optional LLM summarization. It focuses on signals such as:

- Project metadata (README and common manifest files like `package.json`, `pyproject.toml`).
- Names of modules, functions, and classes to infer intent.
- Comments and documentation hints for stated purpose or constraints.
- Import and call patterns to infer dependencies and coupling.
- Scope and footprint (number of files, lines, and extension mix) to infer impact.

## Output format

The CLI prints human-readable sections:

- Purpose
- Hidden assumptions
- Dependencies & coupling
- Failure / removal impact
- Change safety notes

## Example output

```
Purpose
- This code appears to focus on cli, explain, output within symbol 'ExplainWhy'. Comments hint at: explain why this exists.

Hidden assumptions
- Assumes access to the local filesystem and stable paths.
- Assumptions are not explicit; treat input contracts and runtime environment as uncertain.

Dependencies & coupling
- Uses or references modules like os, sys; these form its primary dependencies.
- Contained to a single file, suggesting lower coupling.
- Symbol appears in 1 files, implying cross-reference usage.

Failure / removal impact
- Likely involved in startup or CLI flow; removal could break user-facing execution.
- Smaller footprint suggests impact might be localized, but verify call sites.

Change safety notes
- Small surface area; changes are likely safe if inputs/outputs remain consistent.
- Comments provide context; align edits to stated intent for safer changes.
```

## Known limitations

- Heuristic analysis only; results may be uncertain.
- Limited to a bounded number of files and bytes per file.
- Language-agnostic parsing; no AST-level insight.

## Notes

- No network calls are made.
- Output intentionally avoids code snippets.
- Progress bars render on stderr; disable with `--no-progress` or set `EXPLAINWHY_NO_PROGRESS=1`.
