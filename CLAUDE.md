# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

Empty repository (`main`, no commits). This file records the design decisions made
before any code was written. The scaffold does not exist yet — build it from these
decisions rather than assuming any layout is already in place.

## What this is

`cv-taylor` is a Python CLI that tailors a CV to a specific job posting. Two commands:

- **index-cv** — read a CV as PDF, extract it into a structured master CV (JSON).
- **tailor** — take that master CV plus a job posting, produce a tailored CV and a
  cover letter as `.docx`.

The user brings their own Anthropic API key. Job postings arrive as text for now; URL
input is planned.

## Toolchain

uv, ruff, mypy (strict), pytest. Python ≥3.12.

## Decisions (settled — do not relitigate)

**PDF ingest.** Send the PDF to the Messages API as a native base64 `document` block.
No local text extraction (`pypdf`/`pdfplumber`) — it mangles multi-column CVs and
drops tables. API limits: 32 MB per request, 600 pages (100 on 200k-context models);
a CV that large is pathological, but the ceiling is not 5 pages.

**Master CV format.** A single Pydantic model is the source of truth for the master CV
— which fields exist, their types, what nests inside what. There is no separate schema
file: the JSON Schema handed to the API is generated from the model
(`model_json_schema()`), never hand-written and never kept in a YAML alongside it.

Every verifiable fact (employer, title, dates, institution) is its own field, never
free prose; the factuality check can only compare structure it can see. The model's
actual field list is not settled yet — work it out when the model is written.

**Extraction is a structured-output call.** `index-cv` sends the PDF `document` block
plus an extraction prompt and constrains the response to the model's JSON Schema —
`client.messages.parse()` with the Pydantic model (or `output_config={"format":
{"type": "json_schema", ...}}` if the raw shape is needed). The response comes back as
JSON matching the schema; no prose-to-structure parsing, no regex, no repair pass.
Note that structured outputs and citations are mutually exclusive — don't enable both.

**Master CV storage.** JSON on disk. Written to `master-cv.json` in the
current working directory, overridable if the user runs index-cv and decides to overridfe when prompted. It is gitignored — it holds real personal data and must never be committed.

Serialized with `indent=2` and stable key order. **The full shape is written, nulls and
empty collections included**.

**Overwriting the master.** If the target file already exists, `index-cv` prompts on
the terminal: overwrite, or cancel. Cancel is the default, and a non-interactive stdin
means cancel — never clobber a hand-edited master because nobody was there to answer.
Anything the user might have edited is theirs; add an explicit `--force` only if the
prompt turns out to be in the way.

**Document generation.** Claude generates the `.docx` files, via **Agent Skills in the
API** — not local `python-docx`, not `docxtpl`, not Pandoc:

```python
client.beta.messages.create(
    model=...,
    betas=["code-execution-2025-08-25", "skills-2025-10-02", "files-api-2025-04-14"],
    container={"skills": [{"type": "anthropic", "skill_id": "docx", "version": "latest"}]},
    tools=[{"type": "code_execution_20260521", "name": "code_execution"}],
    ...
)
```

**Layout is free-form by choice.** No reference `.docx`, no rigid style spec. Claude
picks the layout each run, constrained only by prose requirements in the prompt
(page limits, one consistent typographic system across both documents, render only
what is in the JSON). Output will vary between runs — that is accepted, not a bug.

**Tailoring is reorder-and-rephrase only.** Claude may drop, reorder, and reword
entries and choose which bullets to emphasize. It may not invent employers, dates,
titles, or skills absent from the master CV. This is enforced by a strict system
prompt.

**Config.** A single TOML file at `~/.config/cv-taylor/config.toml`, created with mode
0600 *before* the key is written (open with `os.open(..., 0o600)`, don't chmod after).
`--set-key` and `--set-model` write to it. `ANTHROPIC_API_KEY` always overrides the
stored key. `--set-model` accepts a fixed list; every option must support the code
execution tool, since docx generation depends on it.

## Way of work
You will follow the user instructions and only build what the user asks for. Step-by-step implementation.