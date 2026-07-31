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

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

---

## Additional Personas (recommended additions)

The following personas are commonly involved in cross-functional delivery but are not yet described in this document. Adding them clarifies responsibilities, improves handoffs, and increases accountability.

### Release Engineer

#### Role Summary
Release Engineers own the reliability and safety of deployment pipelines and release processes. They ensure deployments are automated, repeatable, observable, and have tested rollback paths.

#### Responsibilities
- Maintain CI/CD pipelines and release automation
- Define and enforce release checklists and gating criteria
- Coordinate deployments, rollbacks, and post-deploy verifications
- Work with SRE/Platform teams to ensure environment stability

#### Interaction with existing roles
- Developers: collaborate on pipeline changes and build artifacts
- QA: ensure pre-release smoke and integration tests are executed
- PM/PdM: coordinate release windows and communicate deployment plans
- Security Lead: ensure security approvals and scans are completed before release

#### Typical Communication
- Release notes and deployment plans
- Incident coordination during failed deployments

---

### Design Lead (UX Lead)

#### Role Summary
Design Leads own product design, usability, and accessibility decisions. They ensure solutions meet user needs and are consistent with product design standards.

#### Responsibilities
- Provide design direction and assets for features
- Define accessibility and usability acceptance criteria
- Run or coordinate usability testing and design reviews
- Maintain design system and component guidelines

#### Interaction with existing roles
- Product Managers: collaborate on requirements, user research, and acceptance criteria
- Developers: hand off designs and clarify interaction behaviors
- QA: help define UX acceptance tests and accessibility checks

#### Typical Communication
- Design briefs, prototypes, and review sessions
- Accessibility guidance and design handoffs

---

### Data Analyst / Measurement Lead

#### Role Summary
The Data Analyst defines how success will be measured, ensures proper instrumentation, and interprets data to inform product decisions.

#### Responsibilities
- Define metrics and required instrumentation to measure success
- Create dashboards and run analyses to evaluate outcomes
- Validate implementation of telemetry and events
- Support experiments and A/B testing analyses

#### Interaction with existing roles
- Product Managers: collaborate on success metrics and experiment design
- Developers: provide instrumentation specs and verify event implementations
- PM: inform planning with data-driven insights

#### Typical Communication
- Dashboards, metric definitions, and analysis reports
- Measurement acceptance criteria for feature rollouts

---

### Security Lead / AppSec Representative

#### Role Summary
Security Leads ensure that features and releases meet organizational security standards and that potential vulnerabilities are addressed before production.

#### Responsibilities
- Conduct threat modeling and security reviews for high-risk changes
- Define security acceptance criteria and required scans
- Review pull requests for security implications and sensitive data handling
- Coordinate incident response with on-call teams when needed

#### Interaction with existing roles
- Developers: review code and suggest mitigations
- Release Engineer: ensure security checks are included in pipelines
- PM/PdM: advise on security-related trade-offs and timelines

#### Typical Communication
- Security review findings and remediation guidance
- Approval or gating notices for releases requiring elevated scrutiny

---

### Customer Success Liaison

#### Role Summary
The Customer Success Liaison brings customer context into planning and coordinates communications and support for customer-impacting work.

#### Responsibilities
- Communicate customer needs, feedback, and priority issues
- Coordinate customer-facing communications for releases and incidents
- Help prioritize bug fixes and customer-critical features

#### Interaction with existing roles
- Product Managers: provide customer insights and prioritization input
- PM/Delivery Lead: coordinate timing and communications for customer-impacting changes
- Support/Operations: help draft runbooks and customer messaging

#### Typical Communication
- Customer impact summaries, release notes, and targeted communications

---

### Delivery Lead (Technical Delivery Owner)

#### Role Summary
Delivery Leads focus on the technical delivery execution, ensuring the team has clear priorities, realistic commitments, and reduced impediments.

#### Responsibilities
- Oversee sprint/iteration delivery and technical coordination
- Monitor capacity and facilitate task sequencing for efficient flow
- Remove technical blockers and escalate risks appropriately

#### Interaction with existing roles
- Project Manager: align on timelines and risk mitigation
- Developers/QA: ensure tasks are well defined and ready for implementation
- PM/PdM: clarify acceptance criteria and trade-off decisions

#### Typical Communication
- Daily delivery status, impediment reports, and capacity planning notes

---

### Change Manager (for regulated or large organizations)

#### Role Summary
Change Managers handle organizational change approvals, compliance checks, and scheduling for changes that have wide-reaching impact.

#### Responsibilities
- Manage change approval boards and ensure required documentation is present
- Coordinate cross-organizational scheduling and communication
- Ensure compliance and audit trails for changes when required

#### Interaction with existing roles
- PM/Project Manager: provide evidence and approvals for changes
- Release Engineer: schedule and authorize deployment windows
- Security Lead and Legal/Compliance: ensure regulatory requirements are met

#### Typical Communication
- Change requests, approval statuses, and compliance reports

---

## How to add these personas to our docs
- For each persona: include a short Role Summary, Responsibilities, Interaction guidance, and Typical Communication examples.
- Add mapping examples that show common handoffs (e.g., how a release is scheduled and who approves it; how security reviews are triggered during planning).
- Link to any team-level runbooks or checklists (e.g., release checklist, security review template).

Adding these personas to docs/octoacme-roles-and-personas.md will help new team members understand who to contact for specific concerns, reduce ambiguity, and speed up decision-making during planning, delivery, and incidents.
