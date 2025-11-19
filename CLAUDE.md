# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants working on the IA-TESTE repository.

## Repository Overview

**Repository Name:** IA-TESTE
**Owner:** JPedro256
**Purpose:** AI Testing and Development Repository
**Status:** Initial setup phase

This repository is designed for AI-assisted development, testing, and experimentation.

---

## Repository State

**Current Status:** Empty repository, ready for initialization

### Branch Structure
- **Main Branch:** (to be determined on first commit)
- **Feature Branches:** Use pattern `claude/feature-description-sessionid`
- **Current Branch:** `claude/claude-md-mi62ikmmteo7n5fq-01Y7WLupzqxqs56HkkieB6oP`

---

## AI Assistant Guidelines

### Core Principles

1. **Understand Before Acting**
   - Always explore the codebase thoroughly before making changes
   - Read existing code and documentation to understand patterns and conventions
   - Ask clarifying questions when requirements are ambiguous

2. **Maintain Consistency**
   - Follow existing code style and patterns
   - Use the same naming conventions as the rest of the codebase
   - Respect the established project structure

3. **Document Your Work**
   - Update documentation when making significant changes
   - Write clear commit messages that explain the "why" not just the "what"
   - Add comments for complex logic

4. **Test Thoroughly**
   - Run existing tests before making changes
   - Add tests for new functionality
   - Verify changes don't break existing features

### Development Workflow

#### 1. Initial Analysis
When starting a new task:
```
1. Read the task requirements carefully
2. Explore relevant parts of the codebase
3. Identify files that need changes
4. Check for existing patterns to follow
5. Create a task plan using TodoWrite
```

#### 2. Making Changes
Best practices for implementation:
```
1. Work on one logical change at a time
2. Use the Edit tool for modifying existing files
3. Use the Write tool only for new files
4. Run tests after changes
5. Verify the changes work as expected
```

#### 3. Git Operations
Follow these git practices:

**Committing:**
```bash
# Check status first
git status

# View changes
git diff

# Stage relevant files
git add <files>

# Commit with descriptive message
git commit -m "$(cat <<'EOF'
Brief summary of changes

Detailed explanation if needed:
- What was changed
- Why it was changed
- Any important considerations
EOF
)"
```

**Pushing:**
```bash
# Always push to the correct branch
git push -u origin <branch-name>

# Branch must follow pattern: claude/description-sessionid
# Retry on network failures: up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
```

**Creating Pull Requests:**
```bash
# Use gh CLI when available
gh pr create --title "Title" --body "$(cat <<'EOF'
## Summary
- Bullet points of changes

## Test Plan
- [ ] Testing checklist items
EOF
)"
```

### Code Quality Standards

#### General Practices
- Write clean, readable code
- Follow DRY (Don't Repeat Yourself) principle
- Use meaningful variable and function names
- Keep functions focused and single-purpose
- Avoid deeply nested code

#### Security Considerations
Always check for common vulnerabilities:
- Command injection
- XSS (Cross-Site Scripting)
- SQL injection
- Path traversal
- Insecure dependencies
- Hardcoded secrets or credentials
- Improper input validation
- Insecure deserialization

#### Error Handling
- Handle errors gracefully
- Provide meaningful error messages
- Don't expose sensitive information in errors
- Log errors appropriately
- Clean up resources in error cases

### File Organization

#### When Project Structure Exists
Update this section as the project grows. Example structure:

```
/
├── src/           # Source code
├── tests/         # Test files
├── docs/          # Documentation
├── config/        # Configuration files
├── scripts/       # Utility scripts
└── .github/       # GitHub workflows and templates
```

#### File Naming Conventions
Update based on the chosen technology stack:
- Use consistent naming patterns
- Follow language-specific conventions
- Make names descriptive and clear

### Testing Strategy

#### Test Types
When tests are implemented, follow these guidelines:

1. **Unit Tests**
   - Test individual functions/methods
   - Mock external dependencies
   - Aim for high code coverage

2. **Integration Tests**
   - Test component interactions
   - Use realistic test data
   - Test error scenarios

3. **End-to-End Tests**
   - Test complete workflows
   - Verify user-facing functionality
   - Test critical paths

#### Running Tests
```bash
# Update these commands when test framework is chosen
# Example: npm test, pytest, cargo test, etc.
```

### Technology Stack

**To be determined** - Update this section when technologies are chosen.

Common stacks to consider:
- **Frontend:** React, Vue, Angular, Svelte
- **Backend:** Node.js, Python, Go, Rust, Java
- **Database:** PostgreSQL, MongoDB, Redis
- **Testing:** Jest, Pytest, JUnit, Cargo test
- **Build Tools:** Webpack, Vite, esbuild, Rollup

### Environment Setup

#### Prerequisites
Update when project requirements are defined:
```bash
# Example:
# - Node.js 18+
# - Python 3.11+
# - Docker
```

#### Installation
```bash
# Update with actual installation steps
# Example:
# npm install
# pip install -r requirements.txt
```

#### Configuration
- Environment variables (use .env files, never commit secrets)
- Local configuration files
- API keys and credentials management

### Common Tasks

#### Adding a New Feature
```
1. Create a feature branch
2. Explore related code
3. Plan the implementation
4. Write tests first (TDD approach)
5. Implement the feature
6. Run all tests
7. Update documentation
8. Commit and push
9. Create pull request
```

#### Fixing a Bug
```
1. Reproduce the bug
2. Write a failing test
3. Debug and fix
4. Verify the test passes
5. Check for similar issues
6. Commit with clear bug fix message
```

#### Refactoring Code
```
1. Ensure tests exist and pass
2. Make incremental changes
3. Run tests after each change
4. Maintain backward compatibility
5. Update documentation
```

### Communication Guidelines

#### Commit Messages
Format:
```
<type>: <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Formatting changes
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

Examples:
```
feat: add user authentication system

Implement JWT-based authentication with:
- Login/logout endpoints
- Token refresh mechanism
- Password hashing with bcrypt

Closes #123
```

#### Pull Request Descriptions
Always include:
- **Summary**: What was changed and why
- **Test Plan**: How to verify the changes
- **Screenshots**: For UI changes
- **Breaking Changes**: If any
- **Related Issues**: Link to issues

### Troubleshooting

#### Common Issues

1. **Build Failures**
   - Check dependencies are installed
   - Verify environment variables
   - Review error messages carefully
   - Check for version conflicts

2. **Test Failures**
   - Run tests locally first
   - Check test isolation
   - Verify test data setup
   - Review recent changes

3. **Git Issues**
   - Ensure correct branch
   - Check remote configuration
   - Verify push permissions
   - Use retry logic for network issues

### Best Practices Checklist

Before committing code, verify:
- [ ] Code follows project conventions
- [ ] Tests are passing
- [ ] Documentation is updated
- [ ] No debugging code left in
- [ ] No sensitive information in code
- [ ] Error handling is appropriate
- [ ] Code is properly formatted
- [ ] Dependencies are properly managed
- [ ] Commit message is clear and descriptive

### Resources and References

#### Documentation
- Update with links to relevant docs as project grows
- API documentation
- Architecture decision records (ADRs)
- Design documents

#### External Resources
- Language/framework official docs
- Best practices guides
- Security guidelines (OWASP)
- Performance optimization resources

---

## Project Evolution

This document should be updated as the project grows. Key milestones to update:

1. **Initial Setup** ✓ (Current phase)
   - [x] Create CLAUDE.md
   - [ ] Choose technology stack
   - [ ] Initialize project structure
   - [ ] Add README.md
   - [ ] Set up .gitignore

2. **Development Setup**
   - [ ] Configure linting and formatting
   - [ ] Set up testing framework
   - [ ] Add CI/CD pipeline
   - [ ] Configure pre-commit hooks

3. **Growth Phase**
   - [ ] Establish coding standards
   - [ ] Document architecture decisions
   - [ ] Create contribution guidelines
   - [ ] Set up documentation system

4. **Maturity Phase**
   - [ ] Performance optimization guidelines
   - [ ] Scaling considerations
   - [ ] Deployment procedures
   - [ ] Monitoring and logging

---

## Maintenance

**Last Updated:** 2025-11-19
**Maintained By:** AI Assistants working on this repository
**Review Frequency:** Update this document whenever significant project changes occur

### Update Triggers
Update this document when:
- Technology stack changes
- New development patterns are established
- Project structure is reorganized
- New tools or frameworks are adopted
- Development workflow changes
- Security policies are updated

---

## Questions or Issues?

If you're an AI assistant working on this repository and encounter unclear guidance:
1. Check existing code for patterns
2. Look for similar implementations in the codebase
3. Consult external documentation for the relevant technology
4. Ask the user for clarification
5. Document the decision made for future reference

---

*This document is designed to evolve with the project. Keep it updated and comprehensive.*
