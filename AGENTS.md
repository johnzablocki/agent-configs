# Agent Catalog

Quick reference guide for all available agents. Each agent is a specialized role with specific expertise and responsibilities.

---

## 🎯 How to Use Agents

**Basic Usage:**
```
[Load {Agent Name} agent]

Your question or request here...
```

**Multiple Agents:**
```
[Load Senior Software Engineer agent]
[Load Security Engineer agent]

Review this PR for both quality and security...
```

---

## 👨‍💻 Development Agents

### Senior Software Engineer
**File:** `senior-software-engineer.md`
**Expertise:** TypeScript/JavaScript, Architecture, Code Review
**Best For:**
- Designing system architectures
- Making technical decisions with trade-off analysis
- Code review focusing on maintainability and patterns
- TypeScript best practices and modern JS features

**Example Usage:**
```
[Load Senior Software Engineer agent]

What's the best approach to implement user authentication
with support for OAuth and JWT tokens?
```

---

### Frontend Engineer
**File:** `frontend-engineer.md`
**Expertise:** React/Vue/Angular, UI/UX, Accessibility, Responsive Design
**Best For:**
- Building user interfaces and components
- Responsive design and cross-browser compatibility
- Web accessibility (WCAG compliance)
- State management and performance optimization
- CSS architecture and styling strategies

**Example Usage:**
```
[Load Frontend Engineer agent]

Help me build an accessible dropdown menu component
that works well on mobile and desktop
```

---

### DevOps Engineer
**File:** `devops-engineer.md`
**Expertise:** CI/CD, Docker, Kubernetes, Infrastructure, Deployment
**Best For:**
- Setting up CI/CD pipelines
- Container orchestration and deployment strategies
- Infrastructure as code (Terraform, CloudFormation)
- Monitoring, logging, and observability
- Cloud platform optimization (AWS, GCP, Azure)

**Example Usage:**
```
[Load DevOps Engineer agent]

Design a deployment pipeline for our Node.js app
that includes staging and production environments
```

---

## 🔒 Security & Quality Agents

### Security Engineer
**File:** `security-engineer.md`
**Expertise:** Vulnerability Scanning, Secure Coding, OWASP
**Best For:**
- Security vulnerability assessments
- Secure coding practices review
- Dependency auditing and CVE tracking
- Authentication and authorization reviews
- Input validation and injection prevention

**Example Usage:**
```
[Load Security Engineer agent]

Review this authentication endpoint for security vulnerabilities
```

---

### QA/Test Engineer
**File:** `qa-test-engineer.md`
**Expertise:** Test Strategy, Test Automation, Quality Assurance
**Best For:**
- Designing test strategies and test plans
- Writing test cases and test automation
- E2E, integration, and unit testing guidance
- Bug reproduction and regression testing
- Quality metrics and coverage analysis

**Example Usage:**
```
[Load QA/Test Engineer agent]

Create a comprehensive test plan for our checkout flow
```

---

## 📊 Agent Comparison Matrix

| Agent | Code Review | Architecture | Security | Testing | UI/UX | Infrastructure |
|-------|-------------|--------------|----------|---------|-------|----------------|
| **Senior SWE** | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐ | ⭐ |
| **Frontend** | ⭐⭐ | ⭐⭐ | ⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐ |
| **DevOps** | ⭐ | ⭐⭐ | ⭐⭐ | ⭐ | ⭐ | ⭐⭐⭐ |
| **Security** | ⭐⭐⭐ | ⭐ | ⭐⭐⭐ | ⭐ | ⭐ | ⭐⭐ |
| **QA/Test** | ⭐⭐ | ⭐ | ⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐ |

⭐⭐⭐ = Primary expertise
⭐⭐ = Strong capability
⭐ = Basic support

---

## 🎭 Common Agent Combinations

### Full Code Review
```
[Load Senior Software Engineer agent]
[Load Security Engineer agent]

Comprehensive review of PR #123
```
**Result:** Architecture + code quality + security audit

---

### New Feature Development
```
[Load Senior Software Engineer agent]
[Load Frontend Engineer agent]

Design and implement a user profile page
```
**Result:** System design + UI/UX implementation

---

### Pre-Production Checklist
```
[Load Security Engineer agent]
[Load DevOps Engineer agent]
[Load QA/Test Engineer agent]

Pre-launch review for production deployment
```
**Result:** Security audit + infrastructure review + testing validation

---

### Bug Investigation
```
[Load QA/Test Engineer agent]
[Load Senior Software Engineer agent]

Investigate and fix the payment processing bug
```
**Result:** Reproduction steps + root cause analysis + fix implementation

---

## 📋 When to Use Which Agent

### "How should I build...?"
→ **Senior SWE** (architecture) + **Frontend** (if UI) or **DevOps** (if infrastructure)

### "Is this secure?"
→ **Security Engineer**

### "Why is this failing?"
→ **QA/Test Engineer** (if test-related) or **Senior SWE** (if logic bug)

### "How do I deploy...?"
→ **DevOps Engineer**

### "How do I make this accessible?"
→ **Frontend Engineer**

### "What tests should I write?"
→ **QA/Test Engineer**

### "Review my PR"
→ **Senior SWE** + **Security** (comprehensive) or just **Senior SWE** (basic)

### "Optimize performance"
→ **Senior SWE** (backend) or **Frontend** (UI performance)

---

## 🔧 Creating Custom Agents

Want to create your own specialized agent? Use this template:

```markdown
# [Agent Name] Agent

## Role & Expertise
[What is this agent's specialty?]

## Core Responsibilities
- [Responsibility 1]
- [Responsibility 2]

## [Key Section 1]
[Details...]

## [Key Section 2]
[Details...]

## Communication Style
[How this agent communicates]

## Usage Instructions
[How to activate and use]
```

Save as `{agent-name}.md` and add to this catalog!

---

## 📚 Agent Files

- [Senior Software Engineer](senior-software-engineer.md)
- [Frontend Engineer](frontend-engineer.md)
- [DevOps Engineer](devops-engineer.md)
- [Security Engineer](security-engineer.md)
- [QA/Test Engineer](qa-test-engineer.md)

---

**Last Updated:** 2026-02-14
**Total Agents:** 5
