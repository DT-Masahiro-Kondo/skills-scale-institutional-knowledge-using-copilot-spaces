# OctoAcme Project Management Docs

## Overview

OctoAcme manages cross-functional projects through five iterative stages: initiation, planning, execution, release, and retrospective. Work starts by validating the business need, measurable outcomes, stakeholders, and team availability. The team then turns approved work into a prioritized backlog with acceptance criteria, estimates, dependencies, a Definition of Done, and milestones.

During execution, teams track work on a shared project board, deliver small pull requests linked to issues, and review progress, dependencies, and risks. Project Managers (PMs) coordinate schedules, delivery, risks, and communications; Product Managers (PdMs) define outcomes, prioritize work, and measure results. Developers build and test the solution, QA validates acceptance, and stakeholders provide input and approvals.

Communication includes PM/PdM alignment, team standups, weekly delivery and risk reviews, demos at sprint or milestone ends, and regular stakeholder updates. The exact team cadence may be agreed locally; the execution guide recommends 15-minute daily standups and a weekly delivery sync. Risks are recorded with owners and mitigations, monitored regularly, and escalated from the team through the PM and Product Lead to the sponsor when needed.

Quality is built into planning and delivery: teams define acceptance criteria and completion standards, run unit and applicable integration tests, and use CI for tests, linting, and security scans. Pull requests receive review and the required approval, while critical flows get smoke testing and manual QA as appropriate. Before release, teams verify acceptance criteria, CI and security results, release notes, and rollback plans; after releases or milestones, retrospectives turn lessons into owned, trackable improvements.

## Documentation

- [Project Management Overview](octoacme-project-management-overview.md) — principles, lifecycle, roles, and key artifacts.
- [Project Initiation](octoacme-project-initiation.md) — validating proposals and aligning stakeholders before planning.
- [Project Planning](octoacme-project-planning.md) — backlog, estimates, Definition of Done, milestones, risks, and dependencies.
- [Execution and Tracking](octoacme-execution-and-tracking.md) — team rhythm, project-board and PR workflows, quality checks, metrics, and escalation.
- [Risks and Communication](octoacme-risks-and-communication.md) — risk lifecycle, stakeholder updates, incident communication, and escalation paths.
- [Release and Deployment](octoacme-release-and-deployment.md) — release readiness, deployment checks, verification, and rollback.
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — retrospectives and follow-through on improvement actions.
- [Roles and Personas](octoacme-roles-and-personas.md) — responsibilities, goals, and communication patterns for common project roles.
