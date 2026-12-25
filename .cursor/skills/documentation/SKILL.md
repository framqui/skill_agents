---
name: documentation
description: Write and maintain technical documentation. Trigger with "write docs for", "document this", "create a README", "write a runbook", "onboarding guide", or when the user needs help with any form of technical writing — API docs, architecture docs, or operational runbooks.
disable-model-invocation: true
---

# Technical Documentation

## Language

- Code, identifiers, file names, folder names, commands, config keys, tests, and project structure are in English.
- Skill names and skill instructions are in English.
- Informative or visual text shown to a person, such as messages, prompts, errors, labels, and user documentation, uses the language the user defines.
- If the user does not define that language, the default is Spanish.
- If the language of those visible texts is missing or unclear, ask before writing them.

Write clear, maintainable technical documentation for different audiences and purposes.

## README

When the user asks to document the README, write or update `README.md` at the repository root.

1. Read the repository: the current README if it exists, the code, the commands, the configuration, and any existing docs.
2. Document only what the project actually does. Do not invent features, commands, or setup steps.
3. If a fact needed for the README is missing or unclear, ask before writing it.
4. Write or replace `README.md` so a new reader can understand and use the project.
5. Keep commands and examples copied from the real project, and make sure those commands match the code.

The README must include:

- What this is and why it exists
- Quick start, so a reader can get a first successful result
- Installation or setup
- Configuration and usage
- The commands or entry points a user actually runs

Add a contributing section only when the repository already has a contribution path or the user asks for one.

If `README.md` already exists, update it to match the current project. Keep sections that are still true. Remove or rewrite sections that no longer match the code.

## Document Types

### README
- What this is and why it exists
- Quick start (< 5 minutes to first success)
- Installation or setup
- Configuration and usage
- Commands or entry points the user runs
- Contributing guide, only when the repository has a contribution path or the user asks for one

### API Documentation
- Endpoint reference with request/response examples
- Authentication and error codes
- Rate limits and pagination
- SDK examples

### Runbook
- When to use this runbook
- Prerequisites and access needed
- Step-by-step procedure
- Rollback steps
- Escalation path

### Architecture Doc
- Context and goals
- High-level design with diagrams
- Key decisions and trade-offs
- Data flow and integration points

### Onboarding Guide
- Environment setup
- Key systems and how they connect
- Common tasks with walkthroughs
- Who to ask for what

## Principles

1. **Write for the reader** — Who is reading this and what do they need?
2. **Start with the most useful information** — Don't bury the lede
3. **Show, don't tell** — Code examples, commands, screenshots
4. **Keep it current** — Outdated docs are worse than no docs
5. **Link, don't duplicate** — Reference other docs instead of copying
