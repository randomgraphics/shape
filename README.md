# SHAPE: Software Harness for Autonomous Project Engineering

This directory contains the codebase-agnostic SHAPE framework: orchestration
concepts, task contracts, lifecycle rules, and initialization procedures. It
must not contain project-specific coding rules, module maps, or task state.

## Framework documents

- [`shape-design.md`](shape-design.md) — runtime-topology-neutral
  coordination, bounded assignments, context management, dynamic task graphs,
  evidence-based completion, and skill lifecycle.
- [`initialization.shape.md`](initialization.shape.md) — the bootstrap
  process for checking and initializing required CodeGraph tooling, analyzing
  a host codebase, and producing its first knowledge base and reusable skills.
- [`requirement-refinement.shape.md`](requirement-refinement.shape.md) —
  how to explore incomplete goals and evolve requirements with the human.
- [`roles/README.md`](roles/README.md) — role routing index. Dispatch an agent
  with the single role playbook that matches its assignment; the playbook
  contains its responsibility, bounded workflow, and handoff contract.
- [`task-workspace.shape.md`](task-workspace.shape.md) — shared task charter
  and per-assignment file boundaries for keeping each invocation's context
  focused.
- [`knowledge-skill-boundary.shape.md`](knowledge-skill-boundary.shape.md)
  — the distinction between codebase facts (knowledge) and reusable methods
  (skills), including how to link them.

## Host repository integration

Each host repository configures separate roots for:

- the generic harness framework;
- shared repository-specific skills;
- shared repository-specific knowledge;
- active task workspaces;
- completed task archives.

The framework refers to these as configured roots rather than assuming a
particular repository layout. The host repository owns its path mapping, local
policies, initial knowledge, and skills, and documents that mapping in its own
integration guide.

## Repository-local skill storage

For each host repository, the standard skill root is `agent/skills/` relative to that repository's root (`${SKILL_ROOT}`). Keep repository-specific reusable skills there, outside the SHAPE framework directory, with the host repository's version control and review process. Do not create or maintain repository-specific skills in user-global or runtime-global skill directories (such as `~/.codex/skills/`).

SHAPE itself contains only repository-independent framework rules, orchestration guidance, and role prompts. It specifies how skills are stored, discovered, maintained, and validated but does not contain any host-specific skill implementation. Runtime-provided general-purpose skills may remain in their native locations and be used as dependencies; do not copy them into the host repository merely because a task uses them.

Agents must discover relevant repository-local skills and consult them on demand. New or updated repository-specific skills must be written to the host's `agent/skills/`, with a human-readable entry point, applicability, procedure, validation criteria, and links to authoritative repository knowledge.

## Task contract

Every dispatched agent task is a bounded assignment that should fit one
invocation's effective context window. Store shared task context in `TASK.md`
and each subagent's bounded context, instructions, status, and progress in its
own Markdown file under `assignments/`. Each worker resumes from `TASK.md` plus
its own assignment file, without depending on sibling working notes. Each
subagent updates only its own progress file to reduce write conflicts. See
[`task-workspace.shape.md`](task-workspace.shape.md) for the full contract.
At minimum, `TASK.md` should contain:

- the desired outcome and current requirement revision;
- scope, exclusions, ownership, prerequisites, and interface versions;
- relevant assumptions, decisions, and evidence links;
- a focused expected output and acceptance evidence;
- progress, unresolved risks, and the next useful action.

If the assignment will not fit one context window, split it before dispatch.
Long tasks continue as dependency-linked assignments whose state survives
runtime exit and session changes. See the host's task tracking guidance for the
concrete file template and archive policy.

## Content boundary

Keep reusable orchestration rules here. Put project-specific skills and code
knowledge in the host's configured shared roots, and task-specific findings in
the task workspace. When a generic rule needs a project example, keep the
example with the host repository's knowledge rather than hard-coding that
project into this framework.
