# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Additional Project Roles

These roles make ownership explicit for work that may otherwise fall between teams. Assign them when a project's scale, risk, or operational needs justify dedicated ownership. In smaller teams, one person may hold multiple roles, but each responsibility and decision owner should still be named.

### Release Managers

#### Role Summary
Release Managers coordinate release readiness and deployment across product, engineering, QA, and operations. They make the release process and its go/no-go inputs visible; they do not replace the people authorized to approve a release under team policy.

#### Responsibilities
- Maintain the release schedule, readiness checklist, and stakeholder coordination
- Confirm acceptance criteria, CI and security results, release notes, smoke tests, and rollback plans are available
- Coordinate staging validation, production deployment, and post-deployment verification
- Coordinate incident response and rollback with the on-call owner when a deployment fails or causes a critical issue

#### Goals
- Make release readiness and ownership clear
- Reduce avoidable deployment failures and incomplete handoffs
- Ensure stakeholders know release status and follow-up actions

#### Typical Communication
- Release readiness updates with PM, PdM, developers, QA, and operations
- Deployment and verification status to stakeholders and support
- Escalations for unmet release criteria or unresolved operational risks

#### Collaboration and Decision-Making
- The PM aligns release timing and dependencies with the project plan; the PdM confirms product scope and acceptance priorities.
- Developers and QA provide implementation status and validation evidence; the Security Lead advises on security findings, and the Data/Observability Owner confirms monitoring and success signals.
- The Release Manager coordinates the readiness decision and records open risks. Go/no-go approval follows the team's defined policy; rollback authority and the on-call decision path are agreed before deployment.

---

### Support / Customer Success Representatives

#### Role Summary
Support / Customer Success Representatives bring customer-facing needs and operational support readiness into planning, release, and follow-up.

#### Responsibilities
- Summarize customer feedback, common questions, known issues, and support impact
- Identify customer communication, enablement, and documentation needs for a release
- Prepare support teams with release notes, troubleshooting guidance, and escalation paths
- Relay post-release issues and adoption feedback to the project team

#### Goals
- Help customers adopt changes with clear and timely support
- Surface customer impact early enough to inform priorities and release plans
- Close the feedback loop between customers and delivery teams

#### Typical Communication
- Customer themes and support risks to the PdM during discovery and prioritization
- Readiness and enablement needs to the PM and Release Manager before launch
- Incident and adoption feedback to developers, QA, and product after release

#### Collaboration and Decision-Making
- The PdM uses customer insights to inform outcomes and backlog priorities; the PM tracks resulting actions and dependencies.
- Developers and QA use reproducible customer issues to clarify acceptance criteria and validate fixes.
- The Release Manager coordinates launch timing and support readiness. The representative advises on customer impact and communications, while product and release approvals remain with their designated owners.

---

### Scrum Masters / Delivery Facilitators

#### Role Summary
Scrum Masters / Delivery Facilitators help the delivery team improve its working rhythm and resolve team-level impediments. This role facilitates the team's process rather than owning project scope, schedule, or stakeholder commitments.

#### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Help make team-level blockers and dependencies visible and support their resolution
- Encourage continuous improvement and clear working agreements
- Escalate impediments that require decisions or action outside the team's authority

#### Goals
- Enable focused, predictable delivery and healthy team collaboration
- Shorten the time blockers remain unresolved
- Turn retrospective actions into tracked improvements

#### Typical Communication
- Daily coordination with developers and QA on progress and impediments
- Blocker and dependency updates to the PM and relevant teams
- Retrospective outcomes and improvement actions with the delivery team

#### Collaboration and Decision-Making
- The PM remains accountable for the integrated plan, schedule, risks, and stakeholder communication; the facilitator owns meeting facilitation and team-level process support, not those project commitments.
- The PdM owns product outcomes and prioritization. The facilitator helps the team understand and plan prioritized work without changing scope or priority.
- The facilitator raises cross-team or sponsor-level blockers to the PM, who coordinates escalation with the Product Lead or sponsor.

---

### Security Leads

#### Role Summary
Security Leads guide security requirements and risk management throughout delivery, working with the team to identify and address security concerns.

#### Responsibilities
- Identify applicable security requirements and review security risks during planning and delivery
- Help teams interpret security scan findings and coordinate remediation or documented mitigation
- Advise on secure design, testing, and release readiness
- Coordinate with Security on-call and the incident process when a security incident is suspected

#### Goals
- Surface security risks early and make their ownership and disposition explicit
- Support timely remediation without losing visibility of residual risk
- Ensure security concerns are included in release and incident decisions

#### Typical Communication
- Security requirements and risk updates with the PM, PdM, and developers
- Findings and remediation status with developers and QA
- Release-risk advice to the Release Manager and incident escalation to Security on-call

#### Collaboration and Decision-Making
- The PM tracks security risks, owners, and dependencies in project reporting; the PdM helps prioritize security work against product outcomes.
- Developers implement mitigations, and QA helps validate relevant acceptance criteria and fixes.
- The Security Lead advises on severity and readiness and escalates unresolved security risks through the security process. Risk acceptance and release approval remain with the designated organizational decision-makers.

---

### Data / Observability Owners

#### Role Summary
Data / Observability Owners define how the team will measure outcomes and detect operational changes before and after release.

#### Responsibilities
- Translate success metrics into measurable events, dashboards, and reporting needs
- Coordinate instrumentation, alerting, and data-quality expectations with developers and QA
- Confirm that monitoring and post-release verification are ready for launch
- Review post-release signals and share anomalies or outcome trends with the team

#### Goals
- Make product outcomes and operational health visible
- Detect regressions and incidents promptly
- Enable evidence-based decisions after release

#### Typical Communication
- Metric definitions and measurement plans with the PdM
- Instrumentation and dashboard requirements with developers and QA
- Readiness and post-deployment signal updates with the PM and Release Manager

#### Collaboration and Decision-Making
- The PdM owns the definition and interpretation of product success metrics; the Data / Observability Owner advises on measurement quality and implements or coordinates the instrumentation plan.
- Developers and QA ensure signals are emitted and verified; the Release Manager uses agreed dashboards and alerts for release verification.
- The PM tracks observability dependencies and follow-up actions. The owner raises data gaps and operational anomalies but does not independently redefine product goals.

---

### Role Assignment and Accountability

- Name an accountable owner for each critical responsibility, even when the owner holds multiple roles.
- In small teams, roles may be combined (for example, a developer may also own instrumentation, or the PM may coordinate releases). Record the combination and ensure required review or approval is not silently omitted.
- Keep decision rights explicit: facilitators coordinate, specialists advise and own their domain work, and product, project, security-risk acceptance, and release approvals follow the team's established authority.
- If an owner is unavailable or a responsibility is unassigned, the PM identifies the gap and agrees an interim owner with the Product Lead before the work or release depends on it.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

