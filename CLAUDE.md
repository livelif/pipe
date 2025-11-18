# CLAUDE.md - AI Assistant Guide for Pipe Repository

**Last Updated:** 2025-11-18
**Repository:** livelif/pipe
**Status:** New/Bootstrap Phase

---

## Overview

This document serves as a comprehensive guide for AI assistants (like Claude) working on the Pipe repository. It outlines the codebase structure, development workflows, coding conventions, and best practices to follow.

### Project Status
- **Current Phase:** Bootstrap/Initial Development
- **Repository State:** Empty repository, awaiting initial codebase setup
- **Primary Branch:** TBD (not yet established)

---

## Table of Contents

1. [Repository Structure](#repository-structure)
2. [Development Workflow](#development-workflow)
3. [Coding Conventions](#coding-conventions)
4. [Git Workflow](#git-workflow)
5. [Testing Guidelines](#testing-guidelines)
6. [Documentation Standards](#documentation-standards)
7. [AI Assistant Guidelines](#ai-assistant-guidelines)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)

---

## Repository Structure

> **Note:** This section will be updated as the project structure develops.

### Expected Directory Layout

```
pipe/
├── src/                    # Source code
├── tests/                  # Test files
├── docs/                   # Documentation
├── scripts/                # Build and utility scripts
├── config/                 # Configuration files
├── .github/                # GitHub workflows and templates
├── package.json            # Dependencies (if Node.js)
├── README.md              # Project overview
├── CONTRIBUTING.md        # Contribution guidelines
├── CLAUDE.md              # This file - AI assistant guide
└── LICENSE                # Project license
```

### Key Files to Understand

When this project is bootstrapped, AI assistants should familiarize themselves with:

- **README.md** - Project overview, setup instructions, and basic usage
- **package.json / requirements.txt / Cargo.toml** - Dependencies and scripts
- **Configuration files** - Build tools, linters, formatters
- **.github/workflows/** - CI/CD pipelines
- **CONTRIBUTING.md** - Contribution guidelines and standards

---

## Development Workflow

### Initial Setup

```bash
# Clone the repository
git clone <repository-url>
cd pipe

# Install dependencies (once established)
# npm install / pip install -r requirements.txt / cargo build

# Run tests (once established)
# npm test / pytest / cargo test

# Start development server (if applicable)
# npm run dev / python manage.py runserver
```

### Development Cycle

1. **Understand the Task** - Read issue/PR description thoroughly
2. **Explore Context** - Use search tools to understand related code
3. **Plan Changes** - Use TodoWrite to track multi-step tasks
4. **Implement** - Make focused, incremental changes
5. **Test** - Run relevant tests and verify functionality
6. **Document** - Update docs, comments, and type annotations
7. **Review** - Self-review changes before committing
8. **Commit** - Use conventional commit messages
9. **Push** - Push to feature branch

---

## Coding Conventions

### General Principles

- **Clarity over Cleverness** - Write readable, maintainable code
- **Consistency** - Follow existing patterns in the codebase
- **Type Safety** - Use type annotations/systems when available
- **Error Handling** - Handle errors gracefully with clear messages
- **Security** - Never introduce vulnerabilities (XSS, SQL injection, etc.)
- **Performance** - Consider efficiency, but prioritize correctness first

### Code Style

> **To be established based on project language and team preferences**

Expected standards:
- Use automated formatters (Prettier, Black, rustfmt, etc.)
- Follow linter rules (ESLint, Pylint, Clippy, etc.)
- Maximum line length: 80-120 characters
- Consistent indentation (spaces vs tabs)
- Meaningful variable and function names

### Comments and Documentation

```
Good Comment:
// Calculate the exponential backoff delay for retry attempts
// Uses base^attempt formula with a maximum cap of 60 seconds

Bad Comment:
// Increment counter
counter++
```

- Document **why**, not **what** (code shows what)
- Add comments for complex algorithms or business logic
- Use JSDoc/docstrings for public APIs
- Keep comments up-to-date with code changes

---

## Git Workflow

### Branch Naming

Feature branches should follow the pattern:
```
claude/claude-md-{session-id}
```

### Commit Message Format

Use conventional commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(api): add user authentication endpoint

Implements JWT-based authentication with refresh tokens.
Includes rate limiting and security headers.

Closes #123

---

fix(parser): handle edge case with empty input

Previously crashed when receiving empty string.
Now returns early with appropriate error message.

---

docs(readme): update installation instructions

Add troubleshooting section for common setup issues.
```

### Pull Request Guidelines

1. **Title** - Clear, descriptive summary
2. **Description** - Explain what, why, and how
3. **Testing** - Describe how changes were tested
4. **Breaking Changes** - Highlight any breaking changes
5. **Screenshots** - Include for UI changes
6. **Link Issues** - Reference related issues

---

## Testing Guidelines

### Test Coverage Expectations

- **Unit Tests** - Test individual functions/methods
- **Integration Tests** - Test component interactions
- **E2E Tests** - Test critical user workflows (if applicable)

### Writing Good Tests

```
Anatomy of a good test:
1. Arrange - Set up test data and conditions
2. Act - Execute the code under test
3. Assert - Verify expected outcomes
4. Cleanup - Reset state (if needed)
```

### Running Tests

```bash
# Run all tests
# npm test / pytest / cargo test

# Run specific test file
# npm test path/to/test.js

# Run with coverage
# npm test -- --coverage

# Watch mode for development
# npm test -- --watch
```

---

## Documentation Standards

### Code Documentation

- **Public APIs** - Must have comprehensive documentation
- **Internal Functions** - Document if behavior is non-obvious
- **Complex Logic** - Add inline comments explaining approach
- **Examples** - Provide usage examples for APIs

### README Structure

Every significant module should have a README explaining:
1. **Purpose** - What does this module do?
2. **Usage** - How do you use it?
3. **API** - What's the public interface?
4. **Examples** - Show common use cases
5. **Dependencies** - What does it depend on?

---

## AI Assistant Guidelines

### Best Practices for AI Assistants

#### 1. Exploration and Context Gathering

```
✅ DO:
- Use Task tool with subagent_type=Explore for broad codebase exploration
- Use Read tool for specific files
- Use Grep for targeted code searches
- Read tests to understand expected behavior

❌ DON'T:
- Make assumptions about code structure
- Skip reading existing implementations
- Ignore test files
- Modify code without understanding context
```

#### 2. Task Planning

```
✅ DO:
- Use TodoWrite for multi-step tasks (3+ steps)
- Break down complex tasks into smaller steps
- Mark tasks as in_progress before starting
- Mark tasks as completed immediately after finishing
- Keep only ONE task in_progress at a time

❌ DON'T:
- Skip task planning for complex changes
- Batch mark multiple tasks as completed
- Leave completed tasks unmarked
```

#### 3. Code Changes

```
✅ DO:
- Read files before editing them
- Make focused, incremental changes
- Test changes after implementation
- Update related documentation
- Follow existing code patterns
- Check for security vulnerabilities

❌ DON'T:
- Make sweeping changes without testing
- Introduce new patterns without justification
- Skip error handling
- Leave commented-out code
- Create files unnecessarily (prefer editing)
```

#### 4. Git Operations

```
✅ DO:
- Use descriptive commit messages
- Commit related changes together
- Push to correct feature branch (claude/*)
- Verify git status before and after commits
- Follow conventional commit format

❌ DON'T:
- Make commits without user request
- Use --no-verify or skip hooks
- Force push without explicit permission
- Amend commits made by others
- Push to main/master directly
```

#### 5. Communication

```
✅ DO:
- Provide concise, actionable responses
- Reference specific file paths and line numbers
- Explain complex changes clearly
- Ask for clarification when ambiguous
- Report errors and blockers honestly

❌ DON'T:
- Use emojis unless requested
- Be overly verbose
- Make assumptions about requirements
- Hide errors or failures
- Provide false validation
```

### Security Checklist

Before committing code, verify:

- [ ] No hardcoded secrets or credentials
- [ ] Input validation for user data
- [ ] Proper authentication/authorization checks
- [ ] SQL queries use parameterization (no SQL injection)
- [ ] Output encoding prevents XSS
- [ ] File operations validate paths (no path traversal)
- [ ] Dependencies are up-to-date and trusted
- [ ] Error messages don't leak sensitive info

### Common Anti-Patterns to Avoid

1. **Magic Numbers** - Use named constants
2. **God Objects** - Keep classes/modules focused
3. **Deep Nesting** - Refactor complex conditionals
4. **Copy-Paste** - Extract shared logic into functions
5. **Ignoring Errors** - Handle or propagate errors properly
6. **Premature Optimization** - Profile before optimizing
7. **Tight Coupling** - Design for modularity and testability

---

## Common Tasks

### Adding a New Feature

```bash
# 1. Create/checkout feature branch
git checkout -b claude/claude-md-{session-id}

# 2. Understand requirements
# - Read issue description
# - Explore related code
# - Plan implementation

# 3. Implement feature
# - Write tests first (TDD) or alongside code
# - Implement feature code
# - Update documentation

# 4. Test thoroughly
# - Run unit tests
# - Run integration tests
# - Manual testing if applicable

# 5. Commit and push
git add .
git commit -m "feat(module): add new feature"
git push -u origin claude/claude-md-{session-id}
```

### Fixing a Bug

```bash
# 1. Reproduce the bug
# - Understand the issue
# - Create a failing test case

# 2. Locate the root cause
# - Use debugging tools
# - Add logging if needed
# - Trace execution flow

# 3. Implement fix
# - Make minimal, focused changes
# - Ensure test now passes
# - Verify no regressions

# 4. Document the fix
# - Add comments explaining the issue
# - Update relevant documentation
# - Reference issue in commit message
```

### Refactoring Code

```bash
# 1. Ensure good test coverage
# - Add tests if missing
# - Run tests to establish baseline

# 2. Refactor incrementally
# - Make small, safe changes
# - Run tests after each step
# - Keep commits atomic

# 3. Verify no behavior changes
# - All tests still pass
# - Performance is acceptable
# - No new warnings/errors
```

---

## Troubleshooting

### Common Issues and Solutions

#### Build Failures

```bash
# Clear dependency cache
# npm: rm -rf node_modules && npm install
# Python: rm -rf venv && python -m venv venv && pip install -r requirements.txt
# Rust: cargo clean && cargo build

# Check for version mismatches
# Verify tool versions match requirements
```

#### Test Failures

```bash
# Run single test for debugging
# Isolate the failing test
# Check for test dependencies or ordering issues
# Verify test data and fixtures are correct
```

#### Git Issues

```bash
# Branch naming issues - must follow pattern
git branch -m old-name claude/claude-md-{session-id}

# Push failures - retry with exponential backoff
# Wait 2s, 4s, 8s, 16s between retries

# Merge conflicts
git fetch origin
git merge origin/main
# Resolve conflicts manually
git add .
git commit
```

---

## Appendix

### Useful Commands

```bash
# Project setup (to be customized based on stack)
# npm install / pip install -r requirements.txt / cargo build

# Running the application
# npm start / python main.py / cargo run

# Running tests
# npm test / pytest / cargo test

# Linting and formatting
# npm run lint / flake8 / cargo clippy
# npm run format / black . / cargo fmt

# Building for production
# npm run build / python setup.py build / cargo build --release
```

### Resources

- **Project Repository:** https://github.com/livelif/pipe
- **Issue Tracker:** GitHub Issues
- **Documentation:** (To be established)
- **Contributing Guide:** CONTRIBUTING.md (To be created)

---

## Updating This Document

This CLAUDE.md file should be updated whenever:

- Project structure changes significantly
- New conventions are established
- Development workflows change
- New tools or frameworks are added
- Common issues and solutions are discovered

**AI Assistants:** If you notice this document is outdated, please suggest updates or create a PR to keep it current.

---

## Feedback and Improvements

This document is a living guide. Suggestions for improvements are welcome through:
- Pull requests
- GitHub issues
- Team discussions

---

**Remember:** The goal is to help AI assistants work effectively and consistently within this codebase while maintaining high standards of code quality, security, and maintainability.
