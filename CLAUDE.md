# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status: not a codebase

`True-Line` currently contains no source code, build tooling, or dependency
manifests — there is nothing to build, lint, or test. It holds exactly two
files:

- **`Lein Waiver.pdf`** — a blank, single-page construction lien waiver legal
  form template (fields for state, county, undersigned party, lien amount,
  property description, dates, signature, and address are all unfilled).
- **`Memory.md`** — benchmark writeup and results for a project called
  "MemPal" (an AI conversational-memory retrieval system). It references a
  separate GitHub repository (`aya-thekeeper/mempal`), Python benchmark
  scripts (e.g. `benchmarks/longmemeval_bench.py`), and result JSONL files —
  **none of which exist in this repository**. The content does not mention
  "True-Line" anywhere and does not correspond to anything else in this repo.
  Treat it as reference/notes content only, not as documentation of code that
  lives here.

## Working in this repository

- Do not assume a build system, package manager, test suite, or source
  layout exists — there is none to discover.
- If asked to run or reproduce anything described in `Memory.md` (e.g. the
  `longmemeval_bench.py` commands), note that the referenced code is not
  present in this repository; it would need to be cloned separately from
  `https://github.com/aya-thekeeper/mempal` before any of those commands
  could work here.
- If future work adds actual source code to this repository, update this
  file with real build/lint/test commands and an architecture overview at
  that point — don't leave this section stale.
