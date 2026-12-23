# Repository Guidelines

## TypeSafe Skill

Use the project-local [TypeSafe skill](.agents/skills/typesafe-ai/SKILL.md) when working on this project. Follow its guidance for TypeSafe integrations. The skill is installed under `.agents/skills/typesafe-ai/`.

`TYPESAFE_API_KEY` is stored in `~/.config/ai-secrets/jev.env`. Keep its value secret. Never print or commit it. Obtain permission before sending live API test requests, including a description of the data and experimentation budget.

## Project Structure

This repository currently contains planning material for the Enfatiza7 DevSecOps skill. `docs/base-prompt.md` describes the intended workflow and constraints. `docs/add-in_requirements_signature.md` records additional requirements. No executable implementation or test suite is present yet.

Keep new design decisions in `docs/`. Place future skill instructions in clearly named Markdown files, organized by SDLC phase or capability. Link supporting documents from the main skill so they can be loaded on demand.

## Development Workflow

Review the requirements before changing the skill design. Identify dependencies between capabilities and implement prerequisites first. Keep human control over phase invocation and distinguish skill capabilities from repository-specific agent configuration.

Use `git diff --check` to check whitespace in a Git checkout and `git diff` to review changes. There is currently no build, installation, or test command defined in the repository.

## Documentation Style

Create or update `README.md` whenever the project skill is created, maintained, or updated. Keep installation, capabilities, and invocation instructions aligned with the current skill.

Write new skill documentation in English by default. Portuguese is also permitted when explicitly requested. Use Markdown headings, short paragraphs, and descriptive filenames such as `base-prompt.md`. Preserve existing requirements and avoid duplicating guidance across files.

## Document Length and On-Demand Loading

Keep each document at or below 200 lines. When more content is needed, create supporting documents and link them from the parent document. State when each supporting document should be loaded so agents read it only when relevant.

## Validation

Review links, terminology, and phase dependencies after each change. Check that security considerations appear early and that proposed risk analysis accounts for STRIDE and DREAD. When adding automation, document its invocation and include tests appropriate to the implementation. No coverage threshold is established.

## Commits and Pull Requests

Git history was unavailable when this guide was written, so no existing commit convention could be verified. Use concise, descriptive commit messages. In pull requests, summarize the change, identify affected capabilities, and describe validation performed. Link related issues when available.
