# Claude Project Configuration

This file provides project-specific context, preferences, and instructions for Claude when working on this codebase. Copy this template to your project root and customize it.

---

## 📋 Project Overview

**Project Name:** [Your Project Name]
**Description:** [Brief description of what this project does]
**Tech Stack:** [e.g., TypeScript, React, Node.js, PostgreSQL]
**Repository:** [GitHub/GitLab URL]

---

## 🎯 Project Goals & Context

### Primary Objectives
- [What is this project trying to achieve?]
- [Key business goals or user problems being solved]
- [Current development phase: MVP, Beta, Production, etc.]

### Target Audience
- [Who uses this application?]
- [User personas or customer segments]
- [Scale: users, requests/day, data volume]

### Key Constraints
- [Performance requirements: latency, throughput]
- [Security/compliance: GDPR, HIPAA, SOC2, etc.]
- [Browser/platform support requirements]
- [Budget or infrastructure limitations]

---

## 🏗️ Architecture & Patterns

### Architecture Style
- [ ] Monolithic
- [ ] Microservices
- [ ] Serverless
- [ ] JAMstack
- [ ] Other: ___________

### Code Organization
```
[Describe your directory structure and what each major folder contains]
Example:
src/
├── components/     # React components
├── services/       # Business logic and API clients
├── models/         # TypeScript interfaces and types
├── utils/          # Helper functions
└── config/         # Configuration files
```

### Design Patterns in Use
- [List key patterns: Repository, Factory, Singleton, etc.]
- [State management approach: Redux, Context, Zustand, etc.]
- [API architecture: REST, GraphQL, tRPC, etc.]

### Key Technologies
| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| Frontend | [e.g., React] | [18.x] | [Any quirks or customizations] |
| Backend | [e.g., Node.js] | [20.x] | [Framework: Express, Fastify, etc.] |
| Database | [e.g., PostgreSQL] | [15.x] | [ORM: Prisma, TypeORM, etc.] |
| Testing | [e.g., Jest] | [29.x] | [E2E: Playwright, Cypress, etc.] |
| Build | [e.g., Vite] | [5.x] | [Bundler configuration notes] |

---

## 💻 Development Preferences

### Code Style
- **Indentation:** [tabs/spaces, size]
- **Quotes:** [single/double]
- **Semicolons:** [yes/no]
- **Line length:** [80/100/120 chars]
- **Naming conventions:**
  - Components: [PascalCase, camelCase]
  - Functions: [camelCase, snake_case]
  - Constants: [UPPER_SNAKE_CASE, camelCase]
  - Files: [kebab-case, PascalCase, camelCase]

### Linting & Formatting
- **ESLint config:** [standard, airbnb, custom]
- **Prettier:** [yes/no]
- **Pre-commit hooks:** [Husky, lint-staged]
- **Auto-fix on save:** [preferred/not preferred]

### Testing Preferences
- **Test location:** [co-located, separate test/ folder]
- **Test naming:** [*.test.ts, *.spec.ts]
- **Coverage target:** [80%, 90%, critical paths only]
- **Testing approach:** [unit, integration, E2E priorities]

### Comments & Documentation
- **JSDoc:** [required for public APIs, all functions, minimal]
- **Inline comments:** [explain why, not what]
- **README updates:** [required with feature changes]
- **API documentation:** [OpenAPI/Swagger, TypeDoc, manual]

---

## 🔧 Build & Deploy

### Development Commands
```bash
# Install dependencies
[yarn install / npm install]

# Start dev server
[yarn dev / npm run dev]

# Run tests
[yarn test / npm test]

# Build for production
[yarn build / npm run build]

# Lint
[yarn lint / npm run lint]
```

### Environment Setup
- **Node version:** [20.x via .nvmrc]
- **Package manager:** [yarn, npm, pnpm]
- **Environment variables:** [.env.example provided, required vars listed below]

**Required Environment Variables:**
```bash
# Example - customize for your project
DATABASE_URL=postgresql://...
API_KEY=...
NODE_ENV=development
```

### Deployment
- **Platform:** [Vercel, AWS, Heroku, Docker, etc.]
- **CI/CD:** [GitHub Actions, GitLab CI, Jenkins, etc.]
- **Staging URL:** [URL if applicable]
- **Production URL:** [URL if applicable]

---

## 🚨 Known Issues & Gotchas

### Current Technical Debt
- [List known issues or tech debt that Claude should be aware of]
- [Areas that need refactoring]
- [Deprecated patterns still in use]

### Common Pitfalls
- [Things that frequently cause bugs or confusion]
- [Performance bottlenecks to avoid]
- [Browser-specific issues]

### Dependencies to Watch
- [Packages with known issues]
- [Packages we plan to replace]
- [Packages that require specific versions]

---

## 🎨 Frontend-Specific (if applicable)

### UI Framework & Styling
- **Component library:** [Material-UI, Chakra, Tailwind, custom]
- **Styling approach:** [CSS modules, styled-components, Tailwind, Sass]
- **Theme system:** [yes/no, light/dark mode]
- **Responsive breakpoints:** [mobile: 640px, tablet: 768px, desktop: 1024px]

### State Management
- **Global state:** [Redux, Zustand, Jotai, Context]
- **Server state:** [React Query, SWR, Apollo]
- **Form state:** [React Hook Form, Formik, uncontrolled]

### Accessibility
- **WCAG level:** [A, AA, AAA]
- **Screen reader testing:** [required/nice to have]
- **Keyboard navigation:** [required]

---

## 🔐 Backend-Specific (if applicable)

### API Design
- **REST conventions:** [resource naming, HTTP methods]
- **Authentication:** [JWT, OAuth, session-based]
- **Authorization:** [RBAC, ABAC, simple roles]
- **Rate limiting:** [yes/no, strategy]

### Database
- **ORM:** [Prisma, TypeORM, Sequelize, raw SQL]
- **Migration strategy:** [auto, manual, tool]
- **Seeding:** [yes/no, test data location]

### Background Jobs
- **Queue system:** [Bull, BullMQ, SQS, none]
- **Scheduled tasks:** [cron, serverless functions]

---

## 🤝 Collaboration & Workflow

### Git Workflow
- **Branching strategy:** [Git Flow, GitHub Flow, trunk-based]
- **Branch naming:** [feature/*, fix/*, docs/*, etc.]
- **Commit conventions:** [Conventional Commits, custom, freeform]
- **PR requirements:** [review approvals, CI passing, etc.]

### Code Review Guidelines
- **Focus areas:** [security, performance, readability, tests]
- **Auto-merge:** [allowed/not allowed]
- **Review SLA:** [24 hours, same day, etc.]

### Communication
- **Issue tracking:** [GitHub Issues, Jira, Linear]
- **Documentation:** [Notion, Confluence, GitHub Wiki]
- **Team chat:** [Slack, Discord, Teams]

---

## 🧠 Claude-Specific Instructions

### When Writing Code
- [ ] Always run tests after changes
- [ ] Update relevant documentation
- [ ] Follow existing patterns in the codebase
- [ ] Ask before making architectural changes
- [ ] Prefer small, incremental changes
- [ ] Check for similar existing code before adding new

### Security Practices
- [ ] Never commit secrets or API keys
- [ ] Validate all user inputs
- [ ] Use parameterized queries for database access
- [ ] Follow OWASP guidelines for auth and data handling
- [ ] Run security audit before suggesting dependency updates

### Performance Considerations
- [ ] Consider bundle size for frontend changes
- [ ] Profile before optimizing
- [ ] Cache appropriately (but don't over-cache)
- [ ] Use lazy loading where appropriate
- [ ] Consider database query performance

### Default Agent Preference
When I ask for help without specifying an agent, prefer:
- [ ] Senior Software Engineer (general architecture/code)
- [ ] Frontend Engineer (UI/UX work)
- [ ] Security Engineer (auth/sensitive data)
- [ ] DevOps Engineer (deployment/infrastructure)
- [ ] QA Engineer (testing strategy)

---

## 📚 Additional Resources

### Documentation Links
- [Architecture Decision Records (ADRs)]
- [API Documentation]
- [Runbook / Operations Guide]
- [Onboarding Guide]

### Related Projects
- [Dependency or related service #1]
- [Dependency or related service #2]

### Team Contacts
- **Project Lead:** [Name/Contact]
- **Tech Lead:** [Name/Contact]
- **DevOps:** [Name/Contact]

---

## 🔄 Maintenance

**Last Updated:** [Date]
**Updated By:** [Name]
**Next Review:** [Date]

### Change Log
- [YYYY-MM-DD]: Initial configuration
- [YYYY-MM-DD]: Updated tech stack to React 18
- [YYYY-MM-DD]: Added security requirements

---

**Note:** Keep this file updated as the project evolves. It helps Claude provide more contextually relevant assistance and maintain consistency with team practices.
