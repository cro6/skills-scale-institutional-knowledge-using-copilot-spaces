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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and execution. They reduce deployment risk by aligning technical readiness, operational preparation, rollback plans, and stakeholder communication.

### Responsibilities
- Confirm that release criteria and rollout conditions are met
- Coordinate deployment windows, environments, and release sequencing
- Maintain rollback and mitigation plans
- Run post-deployment checks and communicate release status
- Capture release evidence and communicate known issues

### Goals
- Deliver predictable, low-risk releases
- Minimize deployment-related outages and recovery time
- Ensure teams and stakeholders have clear release information

### Interactions with Existing Roles
- Partners with Project Managers on schedule, dependencies, and stakeholder announcements
- Coordinates with Developers on implementation readiness, deployment steps, and rollback support
- Works with QA Leads on smoke-test and acceptance readiness
- Aligns with Product Managers on the approved release scope and customer impact

### Typical Communication
- Release readiness reviews
- Deployment plans and rollback runbooks
- Release status updates and incident escalations

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators improve team flow and effective collaboration. They help teams identify and remove delivery obstacles while preserving team ownership of the work.

### Responsibilities
- Facilitate sprint or iteration ceremonies
- Help the team manage work-in-progress and remove impediments
- Encourage adoption of agreed delivery practices
- Surface systemic blockers and dependencies
- Support continuous improvement actions from retrospectives

### Goals
- Improve predictability and flow
- Reduce avoidable interruptions and coordination delays
- Strengthen team ownership and learning

### Interactions with Existing Roles
- Works with Project Managers to align plans, dependencies, and escalations; the Scrum Master facilitates team delivery ceremonies, while the Project Manager retains project-level planning, stakeholder retrospectives, and cross-team risk follow-up
- Supports Developers in maintaining a healthy backlog and delivery cadence
- Collaborates with Product Managers on backlog readiness and expectation setting
- Partners with QA Leads to address quality bottlenecks

### Typical Communication
- Daily standups and sprint ceremonies
- Impediment and dependency tracking
- Retrospective action follow-up

---

## UX / Design Leads

### Role Summary
UX / Design Leads own the coherent user experience and usability approach for a project. They turn customer and stakeholder insights into clear, testable design decisions.

### Responsibilities
- Define interaction patterns, workflows, and usability requirements
- Validate concepts and solutions with users or representative feedback
- Communicate design rationale and accessibility considerations
- Review implementations for fidelity and usability
- Manage design dependencies and reusable patterns

### Goals
- Improve usability and accessibility
- Reduce rework caused by unclear or late design decisions
- Create consistent experiences across the product

### Interactions with Existing Roles
- Works with Product Managers to translate customer needs into experience requirements
- Collaborates with Developers on feasibility, implementation details, and design review
- Partners with QA Leads on usability acceptance criteria
- Coordinates with Project Managers to identify design milestones and dependencies

### Typical Communication
- Product and design reviews
- Design specifications and prototypes
- Usability findings and implementation feedback

---

## QA Leads

### Role Summary
QA Leads define and coordinate quality strategy for a project. They ensure acceptance criteria are testable and that risk-based verification is planned throughout delivery.

### Responsibilities
- Develop test strategies and risk-based coverage plans
- Define acceptance testing and quality gates
- Coordinate manual and automated verification
- Report quality status, defects, and exit criteria
- Improve testability and release confidence with the delivery team

### Goals
- Detect defects early and reduce escaped issues
- Maintain clear and measurable acceptance criteria
- Provide consistent quality evidence before release

### Interactions with Existing Roles
- Partners with Product Managers to clarify outcomes and acceptance criteria
- Works with Developers on test design, automation, observability, and defect resolution
- Coordinates with Project Managers on test timelines and release blockers
- Works with Release Managers on smoke tests and release verification

### Typical Communication
- Test plans and quality reports
- Defect triage and acceptance reviews
- Sprint demos and release go/no-go readiness

---

## Security Leads

### Role Summary
Security Leads provide security guidance and oversight for project risks. They help the team incorporate secure design and operational practices into delivery rather than addressing security only at release.

### Responsibilities
- Identify security requirements and threat scenarios
- Review architecture and implementation for security risks
- Coordinate security testing and incident preparation
- Track remediation plans and security exceptions
- Advise teams on secure development and operational practices

### Goals
- Reduce exploitable vulnerabilities and security debt
- Improve incident preparedness and response
- Embed security requirements into normal delivery decisions

### Interactions with Existing Roles
- Advises Product Managers on security implications and required scope
- Reviews designs and implementation with Developers
- Coordinates with Project Managers on security risks, mitigations, and deadlines
- Partners with QA Leads on security test coverage and Release Managers on secure release conditions

### Typical Communication
- Threat models and security reviews
- Risk and remediation updates
- Security release gates and incident escalation

---

## Business Analysts

### Role Summary
Business Analysts clarify requirements and operational constraints so teams can turn stakeholder needs into actionable work. They improve traceability from business context to delivery and validation.

### Responsibilities
- Gather and refine functional and operational requirements
- Model workflows, rules, data needs, and dependencies
- Validate assumptions and confirm stakeholder intent
- Support backlog decomposition and acceptance criteria
- Trace requirements through implementation and testing

### Goals
- Improve requirement clarity and traceability
- Reduce scope ambiguity and rework
- Ensure delivered work reflects business needs

### Interactions with Existing Roles
- Supports Product Managers with discovery, prioritization context, and requirement analysis
- Works with Developers to resolve ambiguities and document dependencies
- Partners with QA Leads to establish measurable acceptance criteria
- Coordinates with Project Managers on scope changes and cross-team dependencies

### Typical Communication
- Requirement workshops and process models
- Backlog refinement and acceptance discussions
- Decision logs and stakeholder clarification

---

## Stakeholder Liaisons / Change Managers

### Role Summary
Stakeholder Liaisons or Change Managers help affected groups understand and adopt project outcomes. They connect delivery plans to communication, readiness, training, and operational transition needs.

### Responsibilities
- Identify stakeholder groups and their change impacts
- Plan communications and adoption activities
- Coordinate training, documentation, and readiness evidence
- Collect stakeholder feedback and adoption risks
- Support post-release stabilization and issue routing

### Goals
- Improve stakeholder preparedness and adoption
- Reduce operational disruption during change
- Increase confidence and feedback from affected teams

### Interactions with Existing Roles
- Aligns with Project Managers on stakeholder plans, timing, and communications
- Works with Product Managers to explain outcomes, scope, and customer benefits
- Coordinates with Developers and UX / Design Leads on migration guidance and help content
- Partners with Release Managers on readiness and stakeholder announcements

### Typical Communication
- Stakeholder and change-impact assessments
- Communications, training plans, and readiness reviews
- Adoption metrics and post-release feedback

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

