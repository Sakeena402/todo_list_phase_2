---
id: 1
title: Create Project Constitution
stage: constitution
date: 2026-01-11
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: master
user: user
command: sp.constitution
labels: [constitution, setup, governance]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - none
---

## Prompt

Project: Phase II – Full-Stack Todo Web Application

Core principles:
- Accuracy: All 5 basic features (Add, Delete, Update, View, Mark Complete) must function correctly in a multi-user web environment
- Clarity: Frontend and backend code should follow clean code principles, modular design, and consistent TypeScript/Python conventions
- Reproducibility: Each API endpoint, JWT authentication, and database operation must behave consistently for all users
- Security: Authentication flows must enforce user isolation, token validation, and stateless security using JWT
- Rigor: All development must be strictly spec-driven using Claude Code + Spec-Kit Plus; no manual coding allowed

Key standards:
- Frontend: Next.js 16+ with App Router, TypeScript
- Backend: FastAPI (Python) with SQLModel ORM
- Database: Neon Serverless PostgreSQL
- Auth: Better Auth with JWT integration
- Spec-driven development: All implementations generated from specifications
- API endpoints must follow RESTful conventions and enforce ownership via JWT
- Data validation and error handling must be consistent across frontend and backend

Constraints:
- Persistent storage must use Neon PostgreSQL
- Frontend and backend are separate services communicating via REST APIs
- JWT tokens must be signed using a shared secret set via environment variable `BETTER_AUTH_SECRET`
- Only authenticated users may access API endpoints
- Requests without valid tokens must return 401 Unauthorized
- Only user-owned tasks are returned or modified

Success criteria:
- All basic todo features work correctly for multiple users
- JWT-based authentication enforces ownership and security
- Frontend is responsive and communicates correctly with backend APIs
- Backend APIs are secure, validated, and filter data by user
- No manual code; full implementation via Claude Code + Spec-Kit Plus

## Response snapshot

Created the project constitution file (.specify/memory/constitution.md) for the Phase II Full-Stack Todo Web Application with the following sections:
- Core Principles (Accuracy, Clarity, Reproducibility, Security, Rigor, Technology Compliance)
- Additional Standards and Constraints (Technology Stack Requirements, Security and Data Isolation)
- Development Workflow (Spec-Driven Development Process)
- Governance

The constitution enforces all specified requirements and constraints, including the technology stack, security requirements, and the mandate for spec-driven development using Claude Code + Spec-Kit Plus.

## Outcome

- ✅ Impact: Created project constitution with 6 core principles and governance structure
- 🧪 Tests: none
- 📁 Files: Updated .specify/memory/constitution.md with complete constitution
- 🔁 Next prompts: Plan generation, specification creation, task breakdown
- 🧠 Reflection: Constitution successfully captures all project requirements and constraints

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Generate project specification based on constitution