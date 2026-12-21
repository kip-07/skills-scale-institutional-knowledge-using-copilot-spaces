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

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts clarify business needs and translate them into actionable requirements, workflows, and acceptance context. They help teams resolve ambiguity without taking ownership of product priorities.

### Responsibilities
- Elicit and document business requirements, processes, and constraints
- Identify gaps, assumptions, and dependencies in proposed requirements
- Refine requirements and acceptance context with relevant stakeholders
- Maintain traceability between business needs and delivered capabilities

### Goals
- Give the team a shared, testable understanding of the problem
- Reduce rework caused by unclear or incomplete requirements

### Typical Communication
- Requirements workshops and stakeholder interviews
- Process maps, user stories, and acceptance criteria
- Ongoing clarification with delivery teams

### Interactions with Existing Roles
- Partner with Product Managers to clarify user and business needs; Product Managers retain ownership of product vision and backlog priority.
- Work with Developers to answer requirement questions and validate technical interpretation.
- Give Project Managers visibility into requirement changes, open questions, and dependencies that may affect scope or plans.

---

## UX Designers / User Researchers

### Role Summary
UX Designers and User Researchers investigate user needs and shape accessible, usable experiences. They inform product decisions and collaborate with the team to validate designs.

### Responsibilities
- Plan and conduct user research and usability testing
- Create and validate user flows, wireframes, and interaction designs
- Consider accessibility and consistency throughout the experience
- Share research findings and design decisions with the delivery team

### Goals
- Ensure solutions address observed user needs
- Make experiences understandable, accessible, and easy to use

### Typical Communication
- Research plans, findings, and design reviews
- Prototypes and user-flow documentation
- Usability feedback and accessibility discussions

### Interactions with Existing Roles
- Work with Product Managers to connect user research to problem definition, prioritization, and outcome measures.
- Collaborate with Developers to assess feasibility, explain design intent, and refine implementation details.
- Coordinate research and design milestones with Project Managers so they are reflected in delivery plans and dependencies.

---

## Quality Assurance / Test Leads

### Role Summary
Quality Assurance and Test Leads coordinate testing and quality practices so the team can assess whether a change is fit for release. They make quality risks visible; quality remains a shared responsibility.

### Responsibilities
- Define test approaches and identify functional and non-functional coverage needs
- Coordinate test planning, execution, and defect triage
- Report test results, quality risks, and release-blocking issues
- Improve test practices based on defects and delivery feedback

### Goals
- Find important issues early and reduce escaped defects
- Give stakeholders clear evidence about product quality and risk

### Typical Communication
- Test plans, test results, and defect reports
- Testability discussions during refinement and development
- Quality and readiness updates before release

### Interactions with Existing Roles
- Partner with Developers on testability, automation, defect investigation, and prevention; Developers remain responsible for testing their work.
- Work with Product Managers to ensure acceptance criteria reflect expected behavior and to clarify trade-offs when quality findings affect scope.
- Report quality risks and readiness evidence to Project Managers for planning and escalation; Project Managers coordinate decisions but do not override quality evidence.

---

## Release / DevOps Leads

### Role Summary
Release and DevOps Leads enable reliable delivery and operation of software through deployment planning, automation, and operational safeguards.

### Responsibilities
- Define deployment, rollback, and environment-readiness practices
- Maintain or coordinate delivery pipelines and release automation
- Identify operational dependencies and readiness risks
- Support monitoring and incident response for releases

### Goals
- Make releases repeatable, observable, and recoverable
- Reduce deployment risk and time to restore service

### Typical Communication
- Release checklists and deployment plans
- Pipeline, environment, and operational-readiness reviews
- Release status and incident updates

### Interactions with Existing Roles
- Work with Developers to build and maintain deployable, observable services and to resolve pipeline or environment issues.
- Align release scope and timing with Product Managers so user and business priorities are reflected in release decisions.
- Coordinate release dependencies, readiness checkpoints, and rollback communications with Project Managers, who track cross-team plans and escalations.

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads help teams identify and address security, privacy, and regulatory requirements and risks throughout delivery.

### Responsibilities
- Clarify applicable security, privacy, and compliance requirements
- Advise on threat assessment, controls, and risk mitigation
- Coordinate security or compliance reviews and track findings
- Escalate unresolved risks through agreed governance processes

### Goals
- Address security and compliance needs early rather than late in delivery
- Make residual risks and required mitigations explicit

### Typical Communication
- Security and compliance requirements and review findings
- Threat and risk assessments
- Remediation tracking and escalation updates

### Interactions with Existing Roles
- Advise Developers on secure implementation, control requirements, and remediation; Developers implement and verify agreed technical changes.
- Work with Product Managers to make security, privacy, and compliance needs visible in product requirements and prioritization.
- Share review timelines, dependencies, and unresolved risks with Project Managers for planning and escalation; risk acceptance follows the organization’s designated authority.

---

## Data / Analytics Leads

### Role Summary
Data and Analytics Leads define how teams will measure product outcomes and ensure the data needed for those measures is reliable and appropriately handled.

### Responsibilities
- Define event tracking, instrumentation, and metric specifications
- Validate data quality and communicate limitations
- Analyze product usage and outcome measures
- Coordinate responsible data access and handling with relevant specialists

### Goals
- Make product outcomes measurable and interpretable
- Enable evidence-based decisions without overstating what the data shows

### Typical Communication
- Metric definitions and instrumentation plans
- Dashboards, analysis, and data-quality notes
- Outcome reviews with product and delivery teams

### Interactions with Existing Roles
- Work with Product Managers to define success measures and interpret results against product goals.
- Partner with Developers to implement and validate instrumentation and to explain technical data constraints.
- Tell Project Managers about analytics dependencies and measurement readiness so these can be tracked alongside delivery milestones.

---

## Customer / Support Representatives

### Role Summary
Customer and Support Representatives bring customer feedback and service experience into planning and delivery, and help prepare support teams for changes.

### Responsibilities
- Summarize customer questions, feedback, and recurring service issues
- Identify support, documentation, and training needs for upcoming changes
- Coordinate support readiness and communicate known issues or changes to customers
- Feed post-release customer and service signals back to the team

### Goals
- Ensure delivery decisions account for customer and support impact
- Make product changes easier to adopt and support

### Typical Communication
- Customer feedback summaries and issue trends
- Support-readiness reviews and knowledge-base updates
- Release notes and post-release feedback

### Interactions with Existing Roles
- Share customer needs and service trends with Product Managers, who own product prioritization and roadmap decisions.
- Work with Developers to clarify reported defects and provide reproducible customer context.
- Coordinate support readiness, customer communications, and escalation of service impacts with Project Managers.

---

## Stakeholders / Executive Sponsors

### Role Summary
Stakeholders and Executive Sponsors represent organizational interests affected by a project. A sponsor provides strategic direction, sponsorship, and decisions within their authority; other stakeholders contribute relevant expertise and needs.

### Responsibilities
- Communicate strategic objectives, constraints, and expected outcomes
- Provide timely decisions on escalated scope, resource, or priority trade-offs within their authority
- Support stakeholder alignment and remove organizational blockers
- Review progress and outcomes at agreed checkpoints

### Goals
- Ensure the project remains aligned with organizational priorities
- Enable timely decisions and realization of expected benefits

### Typical Communication
- Project status and decision briefings
- Governance checkpoints and escalations
- Outcome and benefits reviews

### Interactions with Existing Roles
- Align with Product Managers on strategic outcomes and major product trade-offs; Product Managers continue to own product vision and backlog prioritization.
- Provide Project Managers with timely decisions and help resolve escalations beyond the team’s authority; Project Managers provide transparent status, risks, and options.
- Engage Developers through the product and project leads when technical constraints or delivery trade-offs require sponsor decisions, rather than directing implementation details.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Not every project needs a dedicated person for every persona; teams can combine roles or involve specialist personas as needed, while making ownership and decision authority explicit.

