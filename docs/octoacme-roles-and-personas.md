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

## UX/UI Designer or UX Researcher

### Role Summary
UX practitioners understand user needs and help shape accessible, usable experiences. Depending on the project, research and design may be performed by one person or by separate specialists.

### Responsibilities
- Plan and conduct user research, and share findings with the team
- Map user journeys and identify usability and accessibility needs
- Create and validate concepts, prototypes, and interaction designs
- Translate findings into design artifacts and testable experience requirements

### Goals
- Ensure solutions address validated user needs
- Find usability issues early, before they become expensive to change
- Support consistent, accessible experiences

### Typical Communication
- Research findings, journey maps, prototypes, and design reviews
- Usability feedback and design decisions shared with the delivery team

### Collaboration
- Partners with the Product Manager to connect user evidence to product outcomes and priorities
- Works with Developers to refine designs against technical constraints and implementation details
- Coordinates research and design milestones with the Project Manager
- Shares usability findings and acceptance needs with QA / Test Engineers

---

## QA / Test Engineer

### Role Summary
QA / Test Engineers help the team prevent defects and verify that the product meets acceptance, quality, and release criteria.

### Responsibilities
- Define a risk-based test approach with the team
- Design and maintain automated and manual test coverage
- Validate acceptance criteria, integrations, accessibility, and critical user flows as applicable
- Report defects clearly, verify fixes, and communicate remaining quality risks

### Goals
- Detect defects early and provide reliable evidence of product quality
- Make acceptance and release readiness visible to the team
- Improve testability and reduce avoidable regressions

### Typical Communication
- Test plans, test results, defect reports, and release-readiness updates
- Collaboration during refinement, development, review, and QA

### Collaboration
- Works with the Product Manager to clarify acceptance criteria and edge cases
- Plans coverage with Developers, who remain responsible for testing their changes and fixing defects
- Coordinates test timing, dependencies, and quality risks with the Project Manager
- Uses designs from UX practitioners and operational requirements from DevOps / SRE and Security / Privacy specialists to guide relevant validation

---

## DevOps / Site Reliability Engineer (SRE)

### Role Summary
DevOps / SRE practitioners help teams build, deploy, and operate services reliably. The role may be shared with Developers or provided by an operations team.

### Responsibilities
- Support deployment automation, infrastructure, and environment readiness
- Advise on reliability, capacity, observability, and operational requirements
- Define or improve service health signals, alerts, and runbooks
- Prepare rollback and mitigation options and support incident response

### Goals
- Make releases repeatable and recoverable
- Detect and diagnose service issues quickly
- Meet agreed reliability and operational needs

### Typical Communication
- Deployment plans, dashboards, alerts, runbooks, and incident updates
- Operational readiness and release-risk reviews

### Collaboration
- Works with Developers to design for operability and maintain deployment pipelines
- Coordinates environments and performance or reliability testing with QA / Test Engineers
- Advises the Project Manager on operational dependencies, release timing, and risks
- Shares service-health data with the Data / Analytics Specialist and product team

---

## Security / Privacy Specialist

### Role Summary
Security / Privacy specialists help teams identify and address security, privacy, and data-handling risks throughout the project lifecycle.

### Responsibilities
- Identify applicable security and privacy requirements and risks
- Advise on secure design, access control, data minimization, retention, and handling
- Support threat modeling, security reviews, and interpretation of scan findings
- Help define security validation and incident-readiness needs

### Goals
- Address security and privacy concerns early in design and delivery
- Make risks, mitigations, and unresolved decisions visible
- Help the team meet applicable organizational and regulatory requirements

### Typical Communication
- Risk-register entries, design-review findings, security guidance, and incident escalation
- Security requirements and validation results shared with the delivery team

### Collaboration
- Partners with the Product Manager to include security and privacy needs in scope and acceptance criteria
- Advises Developers on secure implementation and data handling
- Coordinates relevant test coverage with QA / Test Engineers
- Works with the Project Manager to track mitigations and escalate material risks through the appropriate security process
- Coordinates with DevOps / SRE on infrastructure, monitoring, and incident readiness

---

## Data / Analytics Specialist

### Role Summary
Data / Analytics specialists help teams define, collect, and interpret trustworthy evidence about product outcomes and service performance.

### Responsibilities
- Translate success metrics into measurement plans and data requirements
- Advise on event instrumentation, data quality, and dashboard needs
- Establish baselines and analyze usage, reliability, or experiment results
- Explain findings, caveats, and trends to inform product and delivery decisions

### Goals
- Make project outcomes measurable and understandable
- Improve confidence in decisions by surfacing data quality and limitations
- Help teams learn and iterate after delivery

### Typical Communication
- Metric definitions, instrumentation plans, dashboards, and analysis summaries
- Findings reviewed with product, engineering, and project leads

### Collaboration
- Works with the Product Manager to define outcome measures and interpret results against goals
- Partners with Developers on instrumentation and with DevOps / SRE on service-health signals
- Coordinates data dependencies and reporting milestones with the Project Manager
- Shares data-quality and validation needs with QA / Test Engineers

---

## Role Assignment and Handoffs

- Confirm the roles and named owners needed for the project's scope, risk, and delivery model during initiation and planning.
- A specialist role may be dedicated, shared across teams, or combined with another role when appropriate; document who is covering the responsibilities and any capacity or expertise gaps.
- Specialists advise and perform their areas of work in collaboration with the delivery team. The Product Manager remains accountable for product outcomes and priorities, the Project Manager coordinates delivery, and Developers remain responsible for implementation quality. Approval authority follows the team's documented policies.
- Record cross-role decisions, dependencies, and unresolved risks in the project backlog, plan, or risk register, and revisit them at delivery and release checkpoints.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Adapt role assignments to project size and risk while keeping ownership for each responsibility explicit.

