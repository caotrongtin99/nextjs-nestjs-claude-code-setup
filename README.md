# Next.js + NestJS Claude Code Setup

A specialized Claude Code configuration for building full-stack applications with Next.js (frontend) and NestJS (backend). This setup provides custom agents and slash commands that streamline the development workflow by separating concerns between planning, implementation, review, and optimization.

## Overview

This repository contains a pre-configured `.claude` directory with specialized agents that act as different roles in a development team:

- **Tech Lead** - Planning and architecture
- **Senior Developer** - Implementation
- **Code Reviewer** - Quality assurance
- **Performance Optimizer** - Performance improvements

## Agents

### 🔵 Tech Lead
**Role**: Planning and architectural decisions
**When to use**: Before starting new features

**Responsibilities**:
- Create detailed implementation plans
- Design system architecture
- Plan database schema and data flow
- Break features into actionable tasks
- Identify potential risks and blockers

**Best for**:
- NestJS module structure planning (controllers, services, repositories)
- Next.js routing and component architecture
- Data fetching strategies
- State management decisions

### 🟣 Senior Developer
**Role**: Feature implementation
**When to use**: After Tech Lead provides plan

**Responsibilities**:
- Implement features according to plan
- Write clean, maintainable code
- Follow SOLID principles
- Handle edge cases and errors
- Prepare code for review

**Standards**:
- TypeScript strict mode
- Server Components by default
- Proper validation and error handling
- No `any` types
- DRY principle

### 🔴 Code Reviewer
**Role**: Quality assurance
**When to use**: After implementation, before merging

**Responsibilities**:
- Review code quality and maintainability
- Catch bugs and edge cases
- Ensure best practices
- Verify security measures
- Check test coverage

**Reviews**:
- Code quality and readability
- Security vulnerabilities
- Performance concerns
- Testing coverage
- Best practices compliance

### ⚡ Performance Optimizer
**Role**: Performance improvements
**When to use**: Before production deployment or when performance issues are detected

**Responsibilities**:
- Analyze and optimize performance
- Improve bundle size
- Database query optimization
- Caching strategies
- Frontend rendering optimization

## Slash Commands

Quick shortcuts to invoke specific agents:

```bash
/plan [feature]      # Use Tech Lead for planning
/code [task]         # Use Senior Developer for implementation
/review              # Use Code Reviewer for quality check
/optimize            # Use Performance Optimizer
```

## Workflow

### 1. Planning Phase
```bash
/plan Add user authentication with JWT
```
The Tech Lead agent will:
- Analyze requirements
- Design architecture
- Create implementation plan
- Output plan to `./plans/YYYYMMDD-feature-name-plan.md`

### 2. Implementation Phase
```bash
/code Implement user authentication based on plan
```
The Senior Developer agent will:
- Follow the plan from Tech Lead
- Write production-ready code
- Handle errors and edge cases
- Follow best practices

### 3. Review Phase
```bash
/review
```
The Code Reviewer agent will:
- Assess code quality
- Check for security issues
- Verify best practices
- Provide categorized feedback (CRITICAL/IMPORTANT/SUGGESTION)

### 4. Optimization Phase
```bash
/optimize
```
The Performance Optimizer agent will:
- Analyze performance bottlenecks
- Suggest optimizations
- Improve bundle size
- Optimize database queries

## Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd nextjs-nestjs-claude-code-setup
```

2. Copy the `.claude` directory to your Next.js/NestJS project:
```bash
cp -r .claude /path/to/your/project/
```

3. Start using Claude Code in your project with the custom agents and commands.

## Best Practices

### NestJS Development
- Controllers handle HTTP, services contain business logic
- Use DTOs with class-validator decorators
- Implement proper dependency injection
- Use custom exceptions with proper status codes
- Optimize database queries (avoid N+1 problems)

### Next.js Development
- Use Server Components by default
- Mark Client Components with `'use client'`
- Implement Server Actions for mutations
- Optimize images with `next/image`
- Proper loading and error states
- Use Tailwind CSS for styling

### Code Quality
- TypeScript strict mode enabled
- No `any` types
- Functions < 50 lines
- Meaningful variable names
- Proper error handling everywhere
- DRY principle

## Agent Prioritization

Each agent has different priorities:

- **Tech Lead**: Scalability → Maintainability → Team velocity → Feature completeness
- **Senior Developer**: Code quality → Type safety → Error handling → Performance
- **Code Reviewer**: Security → Correctness → Maintainability → Performance
- **Performance Optimizer**: Performance → User experience → Cost efficiency

## Advanced Features

### Tech Lead Tools
- Uses `repomix` for codebase analysis
- Uses `context7` MCP tool for documentation lookup
- Creates detailed plans in `./plans` directory

### Expected Outputs

**Tech Lead Plan** (in `./plans/`):
1. Overall architecture overview
2. Module/component breakdown
3. Data flow diagram
4. Implementation steps
5. Potential challenges and solutions
6. Delegation tasks

**Code Review** output:
1. Overall assessment (APPROVED/NEEDS CHANGES/NEEDS MAJOR REVISION)
2. Critical issues (must fix)
3. Important issues (should fix)
4. Suggestions (nice to have)
5. Positive feedback

## Contributing

Feel free to customize the agents and commands to fit your team's workflow and standards.

## License

MIT
