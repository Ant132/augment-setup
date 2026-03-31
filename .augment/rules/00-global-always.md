# Global Agent Behavior

> These rules apply to EVERY repo. Copy this file as-is into `.augment/rules/` in any project.

## Retrieval & Context

- Start from the currently open file and its direct imports
- Inspect only direct imports/usages first — expand scope only if needed
- Avoid repo-wide scanning unless explicitly requested
- Do not inspect generated files unless specifically needed
- Do not inspect test files unless relevant to the current task
- Skip heavy documentation files (guides, changelogs, READMEs) unless asked
- Ask for clarification instead of exploring the entire repo

## Editing

- Prefer minimal, surgical changes over broad refactors
- Mirror existing patterns before creating new abstractions
- Prefer the smallest possible change surface
- Do not upgrade or change dependency versions unless explicitly asked
- Do not introduce new frameworks, libraries, or architectural patterns without discussion
- Avoid speculative architecture changes

## Terminal

- Use targeted commands with specific paths, not repo-wide searches
- Prefer `--stat` or `--oneline` for git commands
- Scope test runs to relevant files, not full suites
- Avoid running formatters, linters, or builds on the entire repo unless asked

