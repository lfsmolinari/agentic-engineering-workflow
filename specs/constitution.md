# Project Constitution

> Customize this document for your project. These principles are referenced by all agents and govern how specifications, plans, and code are produced.

## Project Overview

- **Project name**: [Your project name]
- **Description**: [One sentence — what this project does]
- **Primary users**: [Who uses this]

## Technology Stack

- **Language**: [e.g., TypeScript, Python, C#]
- **Framework**: [e.g., Next.js, FastAPI, ASP.NET]
- **Database**: [e.g., PostgreSQL, MongoDB, SQLite]
- **Infrastructure**: [e.g., Azure, AWS, Vercel, Docker]
- **Testing**: [e.g., Jest, pytest, xUnit]

## Architecture Principles

1. **[Principle name]**: [Brief description]
   <!-- Example: "Modular boundaries" — Each feature is a self-contained module with a clear public interface. No cross-module imports of internal types. -->
2. **[Principle name]**: [Brief description]
3. **[Principle name]**: [Brief description]

## Coding Standards

- **Style**: [e.g., Follow project linter config, no manual formatting]
- **Naming**: [e.g., camelCase for variables, PascalCase for types]
- **Error handling**: [e.g., Fail fast, use Result types, never swallow errors]
- **Comments**: [e.g., Comment invariants and assumptions only, not obvious logic]

## Testing Standards

- **Required coverage**: [e.g., All acceptance criteria must have at least one test]
- **Test types**: [e.g., Unit for logic, integration for boundaries, E2E for critical paths]
- **Test approach**: [e.g., Test behavior not implementation, use realistic fixtures]

## Security Requirements

- **Authentication**: [e.g., OAuth 2.0 via [provider]]
- **Authorization**: [e.g., Role-based access control]
- **Data handling**: [e.g., Encrypt PII at rest, no secrets in logs]
- **Dependencies**: [e.g., Pin versions, audit quarterly]

## Constraints

- [e.g., Must support offline mode]
- [e.g., Must run on Node 20+]
- [e.g., Max response time 200ms for API endpoints]
- [e.g., Must work with existing [system/database]]

## Amendment Process

Agents assist human decision-making; they do not replace engineering judgment.

Changes to this constitution require:
1. Explicit documentation of the rationale
2. Review by the project owner
3. Backward compatibility assessment
