# Codex SDD

Software-engineering-focused specification-driven development (SDD) workflow for code.

Codex SDD provides reusable project instructions, engineering standards, and workflow skills for planning, implementing, reviewing, and validating code changes. It applies the standards defined in the workflow while remaining language-, framework-, and platform-agnostic.

## Why use it?

The configuration keeps product intent, technical design, implementation tasks, code changes, review, and QA traceable. It promotes deliberate engineering decisions without forcing a specific programming language, architecture, build tool, or deployment platform.

## Workflow

```text
PRD → TechSpec → Tasks → Execute → Review / QA
```

1. `create-prd` defines the problem, users, goals, requirements, and acceptance criteria.
2. `create-tech-spec` defines architecture, contracts, data, integrations, risks, and tests.
3. `create-tasks` decomposes the specification into incremental implementation tasks.
4. `execute-task` implements the next incomplete task and runs the required verification.
5. `execute-review` checks architecture, requirements traceability, rules, tests, and documentation.
6. `execute-qa` validates acceptance criteria and mapped test cases.

The planning artifacts use consistent identifiers:

- `FR-*` — functional requirements
- `CA-*` — acceptance criteria
- `TU-*` — unit test cases
- `TI-*` — integration or contract test cases
- `E2E-*` — end-to-end test cases

## Installation

Copy `.codex/` and `AGENTS.md` into the root of an existing project:

```bash
cp -R .codex /path/to/project/.codex
cp AGENTS.md /path/to/project/AGENTS.md
```

Review the copied instructions before use. Add project-specific rules under `.codex/rules/`, and update `AGENTS.md` when the project has stricter requirements.

For a local checkout, run Codex from the project root so it can read `AGENTS.md` and `.codex/`.

## Repository layout

```text
.
├── AGENTS.md                 # Project entry point for Codex
├── .codex/
│   ├── rules/                # Engineering and quality rules
│   └── skills/               # SDD workflow skills and templates
└── README.md
```

## Included rules

- Engineering standards and maintainability practices
- Technology-neutral project structure guidance
- Testing and verification standards
- Security and operational practices

The rules are defaults. Existing project conventions and explicit user requirements remain authoritative when they are compatible with the workflow.

## Design principles

- Keep business rules independent from delivery and infrastructure concerns.
- Prefer the simplest architecture that satisfies current requirements and likely evolution.
- Make interfaces, failure modes, security controls, and operational needs explicit.
- Use the repository's existing tools and conventions. Do not assume a language, framework, build tool, or deployment platform.
- Treat specifications as maintained engineering artifacts. Update them when approved behaviour changes.
- Do not claim verification results without executing the relevant checks.

## Customization

This repository is a starting point. Projects MAY add rules for their language, framework, compliance obligations, security model, deployment environment, or team conventions. Keep additions focused and document why they are needed.

## License

This project is licensed under the [Apache License 2.0](LICENSE).

## Contributing

1. Create a focused branch.
2. Keep changes small and technology-neutral unless a project-specific rule is intentional.
3. Update affected instructions or templates.
4. Run documentation and whitespace checks.
5. Create a focused [Conventional Commit](https://www.conventionalcommits.org/).

## License

No license file is currently included. Add an appropriate open-source license before distributing this repository for public reuse.
