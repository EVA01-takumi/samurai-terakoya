# CLAUDE.md - AI Assistant Guide for Samurai Terakoya

**Last Updated**: 2025-11-14
**Repository**: samurai-terakoya
**Status**: Initial Setup

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflow](#development-workflow)
4. [Key Conventions](#key-conventions)
5. [Technology Stack](#technology-stack)
6. [Common Tasks](#common-tasks)
7. [Testing Guidelines](#testing-guidelines)
8. [Deployment](#deployment)
9. [Troubleshooting](#troubleshooting)
10. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## 🎯 Project Overview

### Project Name
**Samurai Terakoya** (侍寺子屋)

"Terakoya" refers to historical Japanese temple schools that provided education during the Edo period. This project embodies that educational spirit in a modern context.

### Purpose
[To be defined based on project development]

### Key Features
[To be added as features are implemented]

---

## 📁 Repository Structure

```
samurai-terakoya/
├── .git/                    # Git repository metadata
├── CLAUDE.md               # This file - AI assistant guide
├── README.md               # User-facing documentation (to be created)
├── LICENSE                 # Project license (to be added)
├── .gitignore              # Git ignore patterns (to be created)
├── docs/                   # Documentation (to be created)
├── src/                    # Source code (to be created)
├── tests/                  # Test files (to be created)
├── scripts/                # Build and utility scripts (to be created)
└── config/                 # Configuration files (to be created)
```

### Directory Guidelines

- **`src/`**: All production source code
- **`tests/`**: Test files mirroring the src/ structure
- **`docs/`**: Additional documentation, architecture diagrams, guides
- **`scripts/`**: Build, deployment, and utility scripts
- **`config/`**: Environment configurations, settings files

---

## 🔄 Development Workflow

### Git Branching Strategy

**Main Branches**:
- `main`: Production-ready code (to be created)
- `develop`: Integration branch for features (to be created)

**Feature Branches**:
- Pattern: `feature/<feature-name>`
- Example: `feature/user-authentication`

**Claude AI Branches**:
- Pattern: `claude/claude-md-<session-id>`
- All AI-generated changes must be committed to these branches
- **CRITICAL**: Branch names must start with `claude/` and include session ID
- Push using: `git push -u origin <branch-name>`

### Commit Message Format

Follow the Conventional Commits specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:
```
feat(auth): add user login functionality

Implement JWT-based authentication with email/password login.
Includes password hashing and token generation.

Closes #123
```

```
fix(api): resolve null pointer exception in user controller

Added null checks before accessing user properties.
```

### Pull Request Process

1. **Create Feature Branch**: Branch from `develop`
2. **Develop**: Make changes following conventions
3. **Test**: Ensure all tests pass
4. **Commit**: Use conventional commit messages
5. **Push**: Push to remote branch
6. **PR**: Create pull request with description
7. **Review**: Address review comments
8. **Merge**: Merge after approval

---

## 🎨 Key Conventions

### Code Style

**General Principles**:
- Write clean, readable, maintainable code
- Follow SOLID principles
- DRY (Don't Repeat Yourself)
- KISS (Keep It Simple, Stupid)
- Prefer composition over inheritance

### Naming Conventions

**Variables and Functions**:
- Use descriptive names
- camelCase for variables and functions
- PascalCase for classes and types
- UPPER_SNAKE_CASE for constants

**Files**:
- kebab-case for file names
- Match file name to primary export

**Example**:
```javascript
// Constants
const MAX_RETRY_ATTEMPTS = 3;

// Variables
const userName = 'samurai';

// Functions
function authenticateUser() { }

// Classes
class UserService { }
```

### Documentation

- **JSDoc/TSDoc**: Document all public APIs
- **Inline Comments**: Explain "why", not "what"
- **README**: Each major module should have its own README

### Error Handling

- Use try-catch blocks appropriately
- Provide meaningful error messages
- Log errors with context
- Never swallow errors silently

---

## 🛠️ Technology Stack

**Current Stack**: [To be defined]

### Potential Technologies

**Frontend** (if applicable):
- Framework: React, Vue, Svelte
- Styling: CSS Modules, Tailwind CSS, Styled Components
- State Management: Redux, Zustand, Context API

**Backend** (if applicable):
- Runtime: Node.js, Deno, Bun
- Framework: Express, Fastify, Hono
- Database: PostgreSQL, MongoDB, SQLite

**Testing**:
- Unit: Jest, Vitest
- E2E: Playwright, Cypress
- API: Supertest

**DevOps**:
- CI/CD: GitHub Actions
- Containerization: Docker
- Deployment: [TBD]

---

## ✅ Common Tasks

### Setting Up Development Environment

```bash
# Clone repository
git clone <repository-url>
cd samurai-terakoya

# Install dependencies (when available)
npm install
# or
yarn install
# or
pnpm install

# Set up environment variables
cp .env.example .env
# Edit .env with your settings

# Run development server
npm run dev
```

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage

# Run specific test file
npm test path/to/test-file
```

### Building for Production

```bash
# Build production bundle
npm run build

# Preview production build
npm run preview
```

### Code Quality Checks

```bash
# Lint code
npm run lint

# Format code
npm run format

# Type checking (if TypeScript)
npm run type-check
```

---

## 🧪 Testing Guidelines

### Test Structure

- **Unit Tests**: Test individual functions/components in isolation
- **Integration Tests**: Test interactions between modules
- **E2E Tests**: Test complete user workflows

### Test File Organization

```
src/
  components/
    Button.tsx
tests/
  components/
    Button.test.tsx
```

### Writing Tests

**Arrange-Act-Assert Pattern**:
```javascript
test('should calculate total price correctly', () => {
  // Arrange
  const items = [{ price: 10 }, { price: 20 }];

  // Act
  const total = calculateTotal(items);

  // Assert
  expect(total).toBe(30);
});
```

### Test Coverage Goals

- **Minimum**: 80% coverage for critical paths
- **Target**: 90%+ coverage for business logic
- Focus on meaningful tests, not just coverage numbers

---

## 🚀 Deployment

### Pre-deployment Checklist

- [ ] All tests passing
- [ ] Code reviewed and approved
- [ ] Documentation updated
- [ ] Environment variables configured
- [ ] Performance testing completed
- [ ] Security scan passed

### Deployment Process

[To be defined based on deployment strategy]

### Environments

- **Development**: Local development
- **Staging**: Pre-production testing
- **Production**: Live environment

---

## 🔧 Troubleshooting

### Common Issues

**Issue**: Dependencies not installing
```bash
# Solution: Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

**Issue**: Tests failing locally
```bash
# Solution: Ensure clean state
npm run test:clean
npm test
```

### Debug Mode

[To be added when applicable]

### Logging

[To be defined based on logging strategy]

---

## 🤖 AI Assistant Guidelines

### When Working on This Project

1. **Always Read First**: Before making changes, read relevant files to understand context
2. **Use TodoWrite**: For multi-step tasks, use the TodoWrite tool to track progress
3. **Follow Conventions**: Adhere to all conventions defined in this document
4. **Test Before Commit**: Ensure tests pass before committing
5. **Meaningful Commits**: Write clear, descriptive commit messages
6. **Ask When Uncertain**: If requirements are ambiguous, ask for clarification
7. **Security First**: Never commit secrets, always validate inputs, avoid common vulnerabilities

### Code Generation Guidelines

**DO**:
- ✅ Write clean, readable, well-documented code
- ✅ Follow established patterns in the codebase
- ✅ Include error handling
- ✅ Add tests for new functionality
- ✅ Update documentation when making changes
- ✅ Use type safety (if TypeScript/typed language)

**DON'T**:
- ❌ Commit sensitive data (API keys, passwords, tokens)
- ❌ Skip error handling
- ❌ Write code without tests
- ❌ Ignore existing patterns
- ❌ Make breaking changes without discussion
- ❌ Use deprecated or insecure dependencies

### Commit Workflow for AI Assistants

1. **Check Status**: Run `git status` to see changes
2. **Review Changes**: Run `git diff` to review modifications
3. **Stage Files**: Stage relevant files only (avoid .env, secrets)
4. **Commit**: Use conventional commit message format
5. **Push**: Push to the correct Claude branch with retry logic

**Example**:
```bash
git status
git diff
git add src/
git commit -m "feat(core): implement user authentication system"
git push -u origin claude/claude-md-<session-id>
```

### Security Considerations

- **Input Validation**: Always validate and sanitize user inputs
- **Authentication**: Use secure authentication methods (JWT, OAuth)
- **Authorization**: Implement proper access controls
- **Sensitive Data**: Never log or commit sensitive information
- **Dependencies**: Keep dependencies updated, scan for vulnerabilities
- **HTTPS**: Use HTTPS for all external communications
- **SQL Injection**: Use parameterized queries
- **XSS Prevention**: Sanitize output, use Content Security Policy
- **CSRF Protection**: Implement CSRF tokens for state-changing operations

### Performance Considerations

- Avoid N+1 queries
- Use caching appropriately
- Optimize bundle size
- Lazy load when possible
- Monitor memory usage
- Profile before optimizing

### Accessibility Guidelines

- Use semantic HTML
- Provide alt text for images
- Ensure keyboard navigation
- Maintain color contrast ratios
- Support screen readers
- Test with accessibility tools

---

## 📚 Additional Resources

### Internal Documentation

- [To be added as documentation is created]

### External Resources

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

## 📝 Notes for Future Updates

This CLAUDE.md file should be updated whenever:

- Project structure changes significantly
- New technologies are added to the stack
- Development workflows are modified
- New conventions are established
- Common issues are discovered and resolved
- Deployment process changes

### Maintenance Schedule

- **Review Quarterly**: Ensure all information is current
- **Update After Major Changes**: Keep in sync with codebase evolution
- **Incorporate Feedback**: Add commonly asked questions and solutions

---

## 🌟 Project Philosophy

**Education (寺子屋の精神 - Terakoya Spirit)**:
- Focus on learning and growth
- Share knowledge generously
- Support continuous improvement
- Value mentorship and guidance

**Excellence (侍の道 - Way of the Samurai)**:
- Maintain high standards
- Practice discipline in code quality
- Honor commitments
- Pursue mastery

---

## 📞 Contact & Support

[To be added with project team information]

---

**Remember**: This document is a living guide. Keep it updated, and it will serve as an invaluable resource for all contributors, both human and AI.
