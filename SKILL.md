---
name: readingpro
description: Use when a user asks to deeply read a codebase, map code logic, call flows, inputs and outputs, and generate or update AGENTS.md, AI_CODE_INDEX.md, and per-ID files under AI_CODE_DETAILS for fast future AI onboarding. Trigger phrases include readingpro, project code index, AI resource library, code map, and AI onboarding docs.
---

# ReadingPro

## Purpose

ReadingPro builds a durable AI navigation layer for a software project:

- `AGENTS.md`: project-level operating rules for future AI agents.
- `AI_CODE_INDEX.md`: concise index of stable project modules and document IDs.
- `AI_CODE_DETAILS/<ID>.md`: focused detail documents mapped from the index.

The goal is fast recovery after context compression or memory loss. These files are a code-reading aid, not a troubleshooting diary.

## Activation

Use this skill when the user asks to:

- fully read or understand a project before future work;
- clarify code structure, module responsibilities, call chains, inputs, outputs, configuration, data structures, UI flows, build/run surfaces, or dependencies;
- create or refresh `AGENTS.md`, `AI_CODE_INDEX.md`, and `AI_CODE_DETAILS/<ID>.md`;
- migrate a single large AI code-detail document into many smaller indexed detail files.

If the user only asks a question, answer the question without editing files. If the user explicitly asks to create or update these AI resource files, proceed within the requested project root.

## Operating Rules

- Read existing project rules first: `AGENTS.md`, README files, architecture notes, design docs, and any existing AI index/detail files.
- If an existing `AGENTS.md` is present, preserve user-specific rules unless the user asks to replace them.
- Do not infer implementation details from memory. Verify important facts in source code.
- Keep changes scoped to documentation unless the user separately requests source changes.
- Ask before deleting existing AI docs, replacing user-written rules, or making broad changes outside the requested project root.
- Use `rg` or equivalent fast search tools to inventory files and follow references.
- Prefer stable project facts over temporary observations.

## Project Reading Workflow

1. Establish scope.
   - Identify the project root.
   - Note user-supplied architecture documents or key entry files.
   - Detect languages, build systems, runtime directories, generated folders, and third-party/vendor folders.

2. Inventory the codebase.
   - List top-level directories and important project files.
   - Separate source, configuration, resources, tests, build outputs, generated files, logs, model/data artifacts, and third-party binaries.
   - Exclude logs, terminal output, error dumps, cache folders, object files, debug symbols, generated build metadata, and temporary troubleshooting notes from the AI resource documents.

3. Understand implementation.
   - Read true entry points first.
   - Trace major user-facing workflows and background workflows.
   - For each important module, capture responsibilities, key files/classes/functions, inbound calls, outbound calls, inputs, outputs, data ownership, and configuration dependencies.
   - For UI projects, capture windows/pages/components, user actions, signals/events/callbacks, data refresh paths, and rendering responsibilities.
   - For backend/data projects, capture routes/jobs/services, request/response shapes, database/schema access, external services, queues, and configuration.

4. Design stable IDs.
   - Use short uppercase IDs such as `ROOT`, `APP`, `UI-MAIN`, `API-AUTH`, `DB-SCHEMA`, `RUN-REL`, or `CFG`.
   - One ID should represent a stable module, layer, workflow, or runtime concern, not every individual file.
   - Keep IDs stable across later edits so old references remain useful.

5. Generate or update `AGENTS.md`.
   - Include project scope and priority.
   - Define when to answer only, when to review only, and when edits are authorized.
   - Require minimal, user-scoped source changes.
   - Require confirmation before unrequested additions/deletions, high-impact design choices, dependency installs, migrations, or destructive operations.
   - Define the context recovery flow: read `AI_CODE_INDEX.md`, then the relevant `AI_CODE_DETAILS/<ID>.md`, then the original source code.
   - Require AI resource updates after source changes.
   - State that AI resource files only record stable code structure, responsibilities, entry points, call chains, data structures, and configuration meaning; they must not contain logs, terminal output, error stacks, or temporary troubleshooting process.

6. Generate or update `AI_CODE_INDEX.md`.
   - Keep it short enough to scan quickly.
   - Include project snapshot, key entry points, major flows, ID map, and update rules.
   - Every row in the ID map must link directly to `AI_CODE_DETAILS/<ID>.md`.
   - Include enough keywords and file paths for fast search.
   - Do not store detailed explanations that belong in detail files.

7. Generate or update `AI_CODE_DETAILS/<ID>.md`.
   - Create one detail file per stable ID.
   - Each file should focus on one module, workflow, or runtime concern.
   - Include source paths, responsibilities, key APIs/classes/functions, inputs, outputs, call chains, data/config dependencies, and update notes.
   - Keep each file readable and fact-dense.
   - Do not paste large source code blocks unless essential; prefer file references and concise summaries.
   - Do not include logs, terminal output, error stacks, temporary experiments, or transient debugging notes.

8. Validate.
   - Check that every index link exists.
   - Check that every detail file is referenced by the index unless intentionally marked auxiliary.
   - Sample important claims against the original source files.
   - Search for accidental old monolithic anchors such as `AI_CODE_DETAILS.md#` after migrating to per-ID detail files.
   - Search for obvious log/error-dump content before finishing.

9. Report.
   - Summarize files created or modified.
   - State what was validated.
   - Note important limitations, skipped areas, or places where source code was unavailable.
   - If the user must choose between alternatives, list only the concrete decision points.

## Recommended Document Shape

`AI_CODE_INDEX.md` should usually contain:

- project snapshot;
- high-value entry files;
- stable ID table with links to `AI_CODE_DETAILS/<ID>.md`;
- major workflows and where to read next;
- maintenance rules.

Each `AI_CODE_DETAILS/<ID>.md` should usually contain:

- stable ID and purpose;
- source files covered;
- responsibilities;
- main classes/functions/components;
- inbound and outbound calls;
- inputs and outputs;
- data structures or configuration used;
- update rules for future changes.

`AGENTS.md` should be written as project policy, not as a summary of one session.

