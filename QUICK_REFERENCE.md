# Quick Reference Guide

## 🎯 One-Liners

### Load Agents
```
[Load Senior Software Engineer agent]
[Load Frontend Engineer agent]
[Load DevOps Engineer agent]
[Load Security Engineer agent]
[Load QA/Test Engineer agent]
```

### Run Skills
```
Use yarn-build to fix TypeScript errors
Use lint-fix to clean up code style
Use git-smart-commit to generate commit message
Use dependency-audit to check for vulnerabilities
Use test-runner to run and fix tests
```

## 📋 Agent Cheat Sheet

| Agent | Best For | Key Commands |
|-------|----------|--------------|
| **Senior SWE** | Architecture, TypeScript, Code Review | "Design an API", "Review this code", "Best approach for..." |
| **Frontend** | React/Vue, UI/UX, Accessibility | "Build component", "Responsive design", "Accessibility" |
| **DevOps** | CI/CD, Docker, K8s, Deployment | "Setup pipeline", "Deploy to AWS", "Configure K8s" |
| **Security** | Vulnerabilities, Secure coding | "Security audit", "Check for vulnerabilities", "Review auth" |
| **QA/Test** | Test strategy, Test automation | "Test plan", "Write tests", "Fix test failures" |

## 🛠️ Skill Cheat Sheet

| Skill | Purpose | Trigger Words |
|-------|---------|---------------|
| **yarn-build** | Auto-fix TypeScript build errors | "yarn build", "fix build errors", "typescript errors" |
| **lint-fix** | Auto-fix linting and formatting | "lint", "fix formatting", "code style" |
| **git-smart-commit** | Generate semantic commit messages | "commit", "commit message", "semantic commit" |
| **dependency-audit** | Check & update dependencies | "dependencies", "npm audit", "vulnerabilities" |
| **test-runner** | Run & fix failing tests | "run tests", "test failures", "fix tests" |

## 💡 Common Workflows

### New Feature Development
```
[Load Senior Software Engineer agent]

I need to implement [feature]. What's the best architectural approach?
```

### Pre-Commit Security Check
```
[Load Security Engineer agent]

Scan these changes for security issues before I commit:
- src/auth/login.ts
- src/api/users.ts
```

### Fix Broken Build
```
Use yarn-build to fix the TypeScript compilation errors
```

### Architecture Review
```
[Load Senior Software Engineer agent]

Review this module structure and suggest improvements:
src/
├── services/
├── models/
└── controllers/
```

### Dependency Audit
```
[Load Security Engineer agent]

Run a security audit on our dependencies and check for known CVEs
```

### Full Code Review (Combined)
```
[Load Senior Software Engineer agent]
[Load Security Engineer agent]

Comprehensive review of PR #123:
- Architecture and design patterns
- TypeScript best practices
- Security vulnerabilities
- Testing coverage
```

### Frontend Feature Development
```
[Load Frontend Engineer agent]

Build a responsive user profile component with:
- Avatar upload
- Editable fields
- Mobile-friendly layout
- WCAG accessibility
```

### Deployment Pipeline Setup
```
[Load DevOps Engineer agent]

Setup a CI/CD pipeline with:
- Automated tests
- Docker image building
- Deploy to staging and production
- Monitoring and rollback capabilities
```

### Before Release Checklist
```
Use test-runner to ensure all tests pass
Use lint-fix to clean up code style
Use dependency-audit to check for vulnerabilities

[Load Security Engineer agent]
Final security review before production release
```

## 🚨 Emergency Scenarios

### Build is broken before deployment
```
Use yarn-build to fix TypeScript errors immediately
```

### Security vulnerability reported
```
[Load Security Engineer agent]

Urgent: Check for [vulnerability type] in our codebase
```

### Need architectural decision quickly
```
[Load Senior Software Engineer agent]

Quick decision needed: Should we use [A] or [B] for [use case]?
Constraints: [list constraints]
```

## 🔍 Quick Checks

### Is this code secure?
```
[Load Security Engineer agent]

Quick security review: [paste code]
```

### Is this good TypeScript?
```
[Load Senior Software Engineer agent]

TypeScript review: [paste code]
```

### Will this build?
```
Use yarn-build to verify the build passes
```

## 📊 Decision Matrix

### Which agent to use?

| Question Type | Agent |
|---------------|-------|
| "How should I design...?" | Senior SWE |
| "Build this UI component" | Frontend |
| "Setup CI/CD pipeline" | DevOps |
| "Is this secure?" | Security |
| "Write tests for..." | QA/Test |
| "Make it responsive" | Frontend |
| "Deploy to production" | DevOps |
| "Fix accessibility issues" | Frontend |
| "Check for vulnerabilities" | Security |
| "Test strategy for..." | QA/Test |

### Which skill to use?

| Task | Skill |
|------|-------|
| Build is failing | yarn-build |
| TypeScript errors | yarn-build |
| Code formatting messy | lint-fix |
| Need commit message | git-smart-commit |
| Check for vulnerabilities | dependency-audit |
| Tests are failing | test-runner |
| Before pushing code | lint-fix + test-runner |
| Pre-deployment | All skills + Security agent |

## 🎓 Tips & Tricks

### Tip 1: Combine Agents
Load multiple agents for comprehensive reviews:
```
[Load Senior Software Engineer agent]
[Load Security Engineer agent]

Full review please
```

### Tip 2: Be Specific
Instead of:
```
Review this code
```

Do:
```
[Load Senior Software Engineer agent]

Review this code focusing on:
- Error handling
- Type safety
- Performance
```

### Tip 3: Provide Context
Give agents context for better responses:
```
[Load Security Engineer agent]

This is a payment processing endpoint handling sensitive financial data.
Check for security issues: [code]
```

### Tip 4: Ask for Alternatives
```
[Load Senior Software Engineer agent]

Show me 3 different architectural approaches for [problem],
with pros and cons of each
```

### Tip 5: Request Learning
```
[Load Senior Software Engineer agent]

Explain why [pattern] is better than [pattern] for [use case]
```

## 📁 File Paths Reference

```
Project Structure:
my-project/
├── docs/
│   └── agents/
│       ├── senior-software-engineer.md
│       ├── frontend-engineer.md
│       ├── devops-engineer.md
│       ├── security-engineer.md
│       └── qa-test-engineer.md
└── .claude/
    └── skills/
        ├── yarn-build/
        ├── lint-fix/
        ├── git-smart-commit/
        ├── dependency-audit/
        └── test-runner/
```

## 🔗 Quick Links

- Full Documentation: [README.md](README.md)
- Configuration: [CLAUDE.md](CLAUDE.md)
- Agent Catalog: [AGENTS.md](AGENTS.md)
- Agent Definitions:
  - [Senior Software Engineer](senior-software-engineer.md)
  - [Frontend Engineer](frontend-engineer.md)
  - [DevOps Engineer](devops-engineer.md)
  - [Security Engineer](security-engineer.md)
  - [QA/Test Engineer](qa-test-engineer.md)
- Skills:
  - [yarn-build](yarn-build/SKILL.md)
  - [lint-fix](lint-fix/SKILL.md)
  - [git-smart-commit](git-smart-commit/SKILL.md)
  - [dependency-audit](dependency-audit/SKILL.md)
  - [test-runner](test-runner/SKILL.md)

---

**💡 Pro Tip:** Bookmark this file for instant access to commands and workflows!
