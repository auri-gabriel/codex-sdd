# Codex specification-driven development configuration

This repository contains a reusable, language-agnostic Codex configuration for specification-driven software development.

Install these files in a project as `.codex/`, and use the root `AGENTS.md` as the project entry point. Adapt the rules to the project's language, framework, runtime, and delivery model.

## Workflow

`create-prd` → `create-tech-spec` → `create-tasks` → `execute-task` → `execute-review` / `execute-qa`

The workflow keeps product intent, technical design, implementation tasks, code changes, review, and QA traceable.

## Design principles

- Keep business rules independent from delivery and infrastructure concerns.
- Prefer the simplest architecture that satisfies current requirements and likely evolution.
- Make interfaces, failure modes, security controls, and operational needs explicit.
- Use the repository's existing tools and conventions. Do not assume a language, framework, build tool, or deployment platform.
- Treat specifications as maintained engineering artifacts. Update them when approved behaviour changes.
