# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is newly initialized and currently empty. This file will be updated as the project evolves with actual codebase structure, workflows, and conventions.

## Git Workflow

### Branch Conventions
- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-assisted work: `claude/<task-id>`
- Never push directly to `main` or `master`

### Commit Messages
Use the conventional commits format:
```
<type>(<scope>): <short summary>

<optional body>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### Push Protocol
- Always use `git push -u origin <branch-name>`
- Branch names for AI sessions must match the pattern `claude/<session-id>`

## AI Assistant Guidelines

### General Principles
- Read files before editing them
- Make minimal, focused changes — do not refactor beyond what is asked
- Do not add docstrings, comments, or type annotations to code you did not change
- Do not introduce unused variables, imports, or dead code
- Prefer editing existing files over creating new ones
- Delete unused code rather than commenting it out

### Security
- Never commit secrets, API keys, or credentials
- Do not introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities
- Validate input at system boundaries (user input, external APIs), not internally

### When the Codebase Grows
Update this file with:
1. **Project Overview** — what this project does and its primary purpose
2. **Directory Structure** — key directories and what they contain
3. **Dependencies** — how to install and manage them
4. **Development Setup** — how to get the project running locally
5. **Build Commands** — how to build the project
6. **Test Commands** — how to run the test suite
7. **Linting/Formatting** — code style tools and how to run them
8. **CI/CD** — pipeline overview and how checks work
9. **Key Conventions** — naming, file organization, architectural patterns

## Development Setup (Template)

Once the project is initialized, document the setup here. Example:

```bash
# Install dependencies
<install command>

# Run development server
<dev command>

# Run tests
<test command>

# Run linter
<lint command>
```

## File Organization (Template)

Document the directory structure here once established:

```
/
├── src/          # Source code
├── tests/        # Test files
├── docs/         # Documentation
└── ...
```

## Key Conventions (Template)

Document project-specific conventions here:
- Naming conventions (files, variables, functions, classes)
- Code style preferences
- Testing requirements
- PR/review process
