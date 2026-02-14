# Reusable Claude Agents & Skills

This repository contains reusable agent prompts and skills that can be copied into other projects where Claude or Claude Code will work.

## 📁 Structure

```
.
├── README.md                           # This file
├── CLAUDE.md                           # Project-specific Claude configuration template
├── AGENTS.md                           # Quick reference catalog of all agents
├── QUICK_REFERENCE.md                  # Cheat sheet and one-liners
│
├── Agents/
│   ├── senior-software-engineer.md     # TypeScript/JS + Architecture
│   ├── frontend-engineer.md            # React/Vue/Angular + UI/UX
│   ├── devops-engineer.md              # CI/CD + Docker + K8s
│   ├── security-engineer.md            # Security + Vulnerabilities
│   └── qa-test-engineer.md             # Testing + QA
│
└── Skills/
    ├── yarn-build/                     # Auto-fix TypeScript build errors
    ├── lint-fix/                       # Auto-fix linting issues
    ├── git-smart-commit/               # Generate semantic commit messages
    ├── dependency-audit/               # Check & update dependencies
    └── test-runner/                    # Run & fix failing tests
```

## 🤖 Agents

Agents are system prompt files that define roles, expertise, and behavior patterns for Claude. Load these at the beginning of a conversation to set context.

### Senior Software Engineer
**File:** `senior-software-engineer.md`

**Specialization:**
- TypeScript/JavaScript expertise
- Software architecture and design
- Code review and quality standards
- Technical decision-making

**Usage:**
```
Copy the contents of senior-software-engineer.md into your conversation or prepend it to your prompt.

Example:
[Load Senior Software Engineer agent]

I need to design an API for user authentication with OAuth support.
What architecture would you recommend?
```

### Security Engineer
**File:** `security-engineer.md`

**Specialization:**
- Vulnerability scanning and assessment
- Secure coding practices
- OWASP security frameworks
- Dependency auditing

**Usage:**
```
[Load Security Engineer agent]

Review this authentication endpoint for security vulnerabilities:
[paste code]
```

### Frontend Engineer
**File:** `frontend-engineer.md`

**Specialization:**
- React, Vue, Angular ecosystems
- UI/UX and responsive design
- Web accessibility (WCAG)
- Frontend performance optimization
- State management and component architecture

**Usage:**
```
[Load Frontend Engineer agent]

Build an accessible dropdown menu component that works well
on mobile and supports keyboard navigation
```

### DevOps Engineer
**File:** `devops-engineer.md`

**Specialization:**
- CI/CD pipelines (GitHub Actions, GitLab CI)
- Container orchestration (Docker, Kubernetes)
- Cloud platforms (AWS, GCP, Azure)
- Infrastructure as code (Terraform)
- Monitoring and observability

**Usage:**
```
[Load DevOps Engineer agent]

Design a CI/CD pipeline for our Node.js app with staging
and production environments on AWS EKS
```

### QA/Test Engineer
**File:** `qa-test-engineer.md`

**Specialization:**
- Test strategy and planning
- Test automation (Jest, Playwright, Cypress)
- Quality assurance best practices
- E2E, integration, and unit testing
- Bug reporting and quality metrics

**Usage:**
```
[Load QA/Test Engineer agent]

Create a comprehensive test plan for our checkout flow
```

## 🛠️ Skills

Skills are executable task definitions that Claude can run autonomously. They include detailed instructions, success criteria, and constraints.

### yarn-build
**Directory:** `yarn-build/`

**Description:** Automatically runs `yarn build`, detects TypeScript compilation errors, and fixes them.

**Triggers:**
- "run yarn build"
- "fix build errors"
- "typescript errors"
- "fix the build"

**What it does:**
1. Runs `yarn build`
2. Parses TypeScript error output
3. Identifies error types (TS2322, TS2304, etc.)
4. Reads and analyzes problematic files
5. Applies appropriate fixes (type annotations, imports, null checks)
6. Verifies fixes by re-running build
7. Iterates until build succeeds

**Usage in Claude Code:**
```bash
# Copy the skill directory to your project's skills location
cp -r yarn-build /path/to/your/project/.claude/skills/

# Then in conversation:
"Run the yarn-build skill to fix our compilation errors"
```

**Usage in Cowork:**
```bash
# Copy to Cowork skills directory
cp -r yarn-build ~/.claude/skills/

# Invoke via conversation:
"Use yarn-build to fix the TypeScript errors"
```

### lint-fix
**Directory:** `lint-fix/`

**Description:** Runs ESLint/Prettier, identifies code quality and formatting issues, and automatically fixes them.

**Triggers:** "lint", "fix formatting", "code style", "eslint"

**What it does:**
1. Detects project linting configuration
2. Runs linter in check mode
3. Applies automatic fixes (formatting, imports)
4. Manually fixes remaining issues (unused vars, console statements)
5. Verifies all checks pass

**Usage:** `"Run lint-fix to clean up the code style"`

### git-smart-commit
**Directory:** `git-smart-commit/`

**Description:** Analyzes git changes and generates semantic, meaningful commit messages following Conventional Commits.

**Triggers:** "commit", "commit message", "semantic commit"

**What it does:**
1. Analyzes staged/unstaged changes
2. Determines commit type (feat, fix, docs, etc.)
3. Identifies scope and breaking changes
4. Generates descriptive commit message
5. Creates commit with proper formatting

**Usage:** `"Generate a smart commit message for my changes"`

### dependency-audit
**Directory:** `dependency-audit/`

**Description:** Checks dependencies for security vulnerabilities and outdated packages, suggests safe updates.

**Triggers:** "dependencies", "npm audit", "security vulnerabilities", "update deps"

**What it does:**
1. Runs security audit (npm/yarn/pnpm)
2. Checks for outdated packages
3. Categorizes by risk (critical/high/moderate/low)
4. Applies safe updates automatically
5. Provides migration guidance for major updates

**Usage:** `"Run dependency audit and fix vulnerabilities"`

### test-runner
**Directory:** `test-runner/`

**Description:** Runs test suite, identifies failures, analyzes root causes, and fixes or suggests fixes.

**Triggers:** "run tests", "test failures", "fix tests"

**What it does:**
1. Identifies test framework (Jest, Vitest, Playwright, etc.)
2. Runs test suite
3. Analyzes failures (assertions, mocks, async, etc.)
4. Diagnoses root causes
5. Applies fixes and verifies
6. Generates test report

**Usage:** `"Run the test suite and fix any failures"`

## 🚀 Quick Setup

### For a New Project

1. **Clone this repo:**
   ```bash
   git clone <your-repo-url> claude-agents
   ```

2. **Copy agents to your project:**
   ```bash
   # Create a docs or agents directory in your project
   mkdir -p my-project/docs/agents

   # Copy the agent prompts
   cp claude-agents/senior-software-engineer.md my-project/docs/agents/
   cp claude-agents/security-engineer.md my-project/docs/agents/
   ```

3. **Copy skills to your project:**
   ```bash
   # For Claude Code projects
   mkdir -p my-project/.claude/skills
   cp -r claude-agents/yarn-build my-project/.claude/skills/

   # For Cowork (global)
   cp -r claude-agents/yarn-build ~/.claude/skills/
   ```

4. **Commit to your project:**
   ```bash
   cd my-project
   git add docs/agents/ .claude/skills/
   git commit -m "Add reusable Claude agents and skills"
   ```

## 📋 Using Agents in Practice

### Starting a Code Review
```
[Load Senior Software Engineer agent]

Please review the changes in src/api/users.ts and provide feedback on:
- Architecture decisions
- TypeScript usage
- Error handling
- Testability
```

### Security Assessment
```
[Load Security Engineer agent]

Run a security audit on our authentication system:
- src/auth/
- src/middleware/auth.ts
- Check for common vulnerabilities and dependency issues
```

### Combining Agents
```
[Load Senior Software Engineer agent]
[Load Security Engineer agent]

Review this PR with both architectural quality and security in mind:
- Check design patterns and TypeScript best practices
- Scan for security vulnerabilities
- Review dependency changes for CVEs
```

## 🔄 Updating Agents & Skills

### In Your Projects
When you update agents or skills in this repository:

```bash
# Pull latest changes
cd claude-agents
git pull

# Update in your project
cd my-project
cp ../claude-agents/senior-software-engineer.md docs/agents/
cp -r ../claude-agents/yarn-build .claude/skills/

# Commit the updates
git add docs/agents/ .claude/skills/
git commit -m "Update Claude agents and skills to latest version"
```

### Version Control
Consider tagging versions in this repo:

```bash
git tag -a v1.0.0 -m "Initial release: SSE, Security Engineer, yarn-build"
git push --tags
```

## 🎯 Creating New Skills

To add a new skill to this repository:

1. **Create skill directory:**
   ```bash
   mkdir -p new-skill-name
   ```

2. **Create SKILL.md:**
   ```bash
   touch new-skill-name/SKILL.md
   ```

3. **Follow the template:**
   ```markdown
   ---
   name: skill-name
   description: "Brief description"
   trigger: ["keyword1", "keyword2"]
   ---

   # Skill Name

   ## Objective
   Clear statement of what this skill accomplishes

   ## Execution Steps
   Detailed step-by-step instructions

   ## Success Criteria
   How to know when the task is complete

   ## Constraints & Best Practices
   Do's and don'ts

   ## Usage
   Examples of how to invoke
   ```

4. **Test the skill:**
   - Copy to `.claude/skills/`
   - Test with Claude Code or Cowork
   - Iterate on the instructions

5. **Document in README:**
   - Add to the skills section above
   - Include usage examples
   - Note any dependencies

## 📚 Best Practices

### For Agents
- **Be specific:** Include concrete examples and code patterns
- **Be comprehensive:** Cover common scenarios and edge cases
- **Be opinionated:** Make clear recommendations with rationale
- **Update regularly:** Keep up with new TypeScript features, security practices

### For Skills
- **Self-contained:** Skills should work without conversation context
- **Idempotent:** Running twice should be safe
- **Clear success criteria:** Define what "done" looks like
- **Error handling:** Explain what to do when things go wrong
- **Constraints:** Clearly state what NOT to do

## 🤝 Contributing

When adding new agents or skills:

1. Follow the existing structure and format
2. Test thoroughly in real projects
3. Document usage examples
4. Update this README
5. Commit with clear messages

## 📄 License

Choose an appropriate license for your use case (MIT, Apache 2.0, etc.)

## 🔗 Related Resources

- [Claude Code Documentation](https://docs.claude.com)
- [Claude Agent SDK](https://github.com/anthropics/anthropic-sdk-typescript)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

**Maintained by:** [Your Team/Name]
**Last Updated:** 2026-02-14
