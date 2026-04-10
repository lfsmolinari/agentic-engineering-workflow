# Agentic Engineering Workflow — Detailed Guide

This document explains how to use the agent pipeline and SDD workflow in practice.

## Quick Reference

| I want to... | Use this agent | What happens |
|---|---|---|
| Explore an idea | **Strategist** | Brainstorm, trade-offs, options |
| Start a feature | **Orchestrator** | Refines your request, routes to Architect |
| Write a spec | **Architect** | Creates `spec.md` from your description |
| Create a plan | **Architect** | Creates `plan.md` from the spec |
| Break into tasks | **Architect** | Creates `tasks.md` from the plan |
| Implement code | **Coder** | Executes tasks, writes code |
| Review a PR | **PR Reviewer** | Validates code against spec |
| Check test coverage | **QA** | Validates tests against acceptance criteria |
| Security review | **Security** | Threat model + OWASP checks |

## The SDD Pipeline

### 1. Ideation (Strategist)

Start here when the idea is vague. The Strategist helps you explore:

```
@Strategist I'm thinking about adding real-time notifications to our app. 
Users complain they miss updates. Not sure if we should do WebSockets, 
SSE, or polling. Also considering whether this should be a separate 
service or part of the main app.
```

The Strategist will:
- Compare WebSockets vs SSE vs polling trade-offs
- Ask what notification volume looks like
- Surface constraints you haven't considered
- Tell you when the idea is ready to specify

### 2. Specification (Architect)

Once the idea is clear, create a formal spec:

```
@Architect Create a spec for real-time notifications. Users should see 
notifications for mentions, replies, and status changes. Notifications 
should appear without refreshing. Must work on mobile web.
```

The Architect will:
- Create `specs/[feature-name]/spec.md` using the template
- Define user stories with acceptance criteria
- Mark ambiguities with `[NEEDS CLARIFICATION]`
- Define scope boundaries

### 3. Planning (Architect)

With a spec approved, create the implementation plan:

```
@Architect Create an implementation plan for the notifications spec. 
We decided on SSE for real-time delivery, PostgreSQL for storage, 
and it should integrate with our existing Express API.
```

The Architect will:
- Create `specs/[feature-name]/plan.md` using the template
- Map every technical decision to a spec requirement
- Identify impacted files and modules
- Define implementation phases with validation checkpoints

### 4. Task Breakdown (Architect)

Break the plan into executable tasks:

```
@Architect Break down the notifications plan into tasks.
```

The Architect will:
- Create `specs/[feature-name]/tasks.md` using the template
- Size tasks for single-session completion
- Mark dependencies and parallelizable tasks
- Include test tasks

### 5. Implementation (Coder)

Execute tasks from the plan:

```
@Coder Implement task T1 from specs/notifications/tasks.md
```

The Coder will:
- Read the spec, plan, and task list first
- Implement only the scoped task
- Follow existing codebase patterns
- Report what changed and what remains

### 6. Review (PR Reviewer)

Validate the implementation against the spec:

```
@PR Reviewer Review the changes for the notifications feature against 
specs/notifications/spec.md
```

The PR Reviewer will:
- Check each acceptance criterion
- Identify spec drift
- Flag architecture concerns
- Rate overall risk

### 7. Quality Gates (QA + Security)

Post-implementation validation:

```
@QA Validate test coverage for the notifications feature
@Security Review the notifications feature for security risks
```

## Using the Orchestrator

For most tasks, you can just talk to the Orchestrator and let it route:

```
@Orchestrator I need to add a notification system for our app. 
Users should get real-time updates for mentions and replies.
```

The Orchestrator will:
1. Recognize this needs specification first
2. Check if a spec already exists
3. Enrich the request with constitution context
4. Route to the Architect with a clear brief

## Setting Up for a New Project

### 1. Copy the framework

```bash
# Copy into your project
cp -r .copilot/ your-project/.copilot/
cp -r specs/ your-project/specs/
```

### 2. Customize the constitution

Edit `specs/constitution.md` with:
- Your tech stack
- Architecture principles
- Coding and testing standards
- Security requirements
- Project-specific constraints

### 3. Start the workflow

Use the Orchestrator or go directly to the appropriate agent.

## Tips

- **Don't skip the spec** for non-trivial features. It takes 5 minutes and saves hours of rework.
- **The constitution is powerful** — invest time in writing good principles. Every agent references it.
- **Let the Orchestrator route** — it enriches your request with context you might forget.
- **Use the Strategist** when you're unsure — it's better to explore for 10 minutes than to specify the wrong thing.
- **Tasks should be small** — if a task touches more than 3-4 files, it's too big.
- **Review against the spec** — the PR Reviewer checks for spec drift, which catches requirements gaps early.

## Feature Directory Structure

When using SDD, each feature gets a directory under `specs/`:

```
specs/
├── constitution.md              # Project-wide (one per project)
├── templates/                   # Templates (one per project)
├── 001-user-authentication/     # Feature 1
│   ├── spec.md
│   ├── plan.md
│   └── tasks.md
├── 002-realtime-notifications/  # Feature 2
│   ├── spec.md
│   ├── plan.md
│   └── tasks.md
└── 003-admin-dashboard/         # Feature 3
    ├── spec.md
    ├── plan.md
    └── tasks.md
```

The numbering is optional but helps with ordering. You can also use branch names or ticket IDs.
