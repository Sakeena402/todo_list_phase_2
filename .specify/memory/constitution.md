<!--
Sync Impact Report:
- Version change: N/A → 1.0.0
- Modified principles: N/A (new constitution)
- Added sections: All principles and sections added
- Removed sections: None
- Templates requiring updates: N/A
- Follow-up TODOs: None
-->

# Phase II – Full-Stack Todo Web Application Constitution

## Core Principles

### I. Accuracy
All 5 basic features (Add, Delete, Update, View, Mark Complete) must function correctly in a multi-user web environment. Each feature must be implemented with precise functionality matching user expectations and behave consistently across all users.

### II. Clarity
Frontend and backend code should follow clean code principles, modular design, and consistent TypeScript/Python conventions. All code must be well-structured, readable, and maintainable with clear separation of concerns between components.

### III. Reproducibility (NON-NEGOTIABLE)
Each API endpoint, JWT authentication, and database operation must behave consistently for all users. Every system interaction must produce predictable outcomes regardless of timing, user identity, or environmental factors.

### IV. Security
Authentication flows must enforce user isolation, token validation, and stateless security using JWT. Only authenticated users may access API endpoints; requests without valid tokens must return 401 Unauthorized. Only user-owned tasks are returned or modified.

### V. Rigor
All development must be strictly spec-driven using Claude Code + Spec-Kit Plus; no manual coding allowed. All implementations must be generated from formal specifications with proper validation and testing procedures.

### VI. Technology Compliance

All implementations must strictly adhere to the designated technology stack: Frontend with Next.js 16+ App Router in TypeScript, Backend with FastAPI (Python) and SQLModel ORM, Database with Neon Serverless PostgreSQL, and Authentication with Better Auth using JWT integration.

## Additional Standards and Constraints

### Technology Stack Requirements
- Frontend: Next.js 16+ with App Router, TypeScript
- Backend: FastAPI (Python) with SQLModel ORM
- Database: Neon Serverless PostgreSQL
- Auth: Better Auth with JWT integration
- Spec-driven development: All implementations generated from specifications
- API endpoints must follow RESTful conventions and enforce ownership via JWT
- Data validation and error handling must be consistent across frontend and backend

### Security and Data Isolation
- Persistent storage must use Neon PostgreSQL
- Frontend and backend are separate services communicating via REST APIs
- JWT tokens must be signed using a shared secret set via environment variable `BETTER_AUTH_SECRET`
- Only authenticated users may access API endpoints
- Requests without valid tokens must return 401 Unauthorized
- Only user-owned tasks are returned or modified

## Development Workflow

### Spec-Driven Development Process
1. All implementations must be generated from formal specifications using Claude Code + Spec-Kit Plus
2. Specifications must be comprehensive and cover all functional requirements
3. Implementation must strictly follow the generated tasks from specifications
4. No manual coding is allowed outside of the spec-driven process
5. All changes must be validated against the original requirements
6. Proper testing and validation must be incorporated at each stage

## Governance

All development activities must comply with these constitutional principles. Deviations require formal amendment procedures with proper justification and approval. Code reviews must verify compliance with all principles, particularly the requirement for spec-driven development with Claude Code + Spec-Kit Plus. Any implementation that bypasses the spec-driven approach is non-compliant.

**Version**: 1.0.0 | **Ratified**: 2026-01-11 | **Last Amended**: 2026-01-11
