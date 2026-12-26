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
Release Managers coordinate release readiness and ensure that deployments are planned, communicated, and reversible.

### Responsibilities
- Confirm that acceptance criteria, CI checks, release notes, and rollback plans are complete
- Schedule and coordinate deployments with Developers and the Project Manager
- Verify smoke tests and post-deployment checks
- Communicate release status and timing to stakeholders and Operations / Support
- Coordinate rollback or mitigation decisions when a release fails

### Goals
- Deliver releases predictably and with minimal disruption
- Make release readiness and ownership visible
- Reduce recovery time for deployment failures

### Typical Communication
- Pre-release readiness reviews with QA/Testing and the Technical Lead
- Deployment plans and status updates for the Project Manager and Product Manager
- Release announcements and incident handoffs with Operations / Support

### Interactions with Existing Roles
- Receives approved backlog items and success expectations from the Product Manager
- Works with Developers on deployment steps and rollback options
- Coordinates quality gates with QA/Testing and security checks with the Security Lead
- Uses the Project Manager to align timing, stakeholders, and escalations

---

## QA / Testing Leads

### Role Summary
QA / Testing Leads define and coordinate quality activities so that acceptance criteria are validated before and after release.

### Responsibilities
- Develop test strategy and identify unit, integration, and end-to-end coverage
- Review acceptance criteria for testability
- Coordinate test execution and report defects and quality risks
- Recommend manual or automated checks for release candidates
- Support post-release verification and regression learning

### Goals
- Prevent defects from reaching production
- Keep test coverage aligned with customer and business risk
- Improve the feedback loop between quality findings and implementation

### Typical Communication
- Test planning and defect triage with Developers
- Acceptance readiness reviews with the Product Manager
- Quality status and blockers in delivery syncs with the Project Manager
- Test evidence and release gates with the Release Manager

### Interactions with Existing Roles
- Refines acceptance criteria with Product Managers and developers
- Escalates unresolved quality risks to the Project Manager
- Confirms test scope and evidence with the Release Manager
- Uses instrumentation and reporting guidance from the Data / Analytics Lead

---

## Security Leads

### Role Summary
Security Leads provide security guidance and ensure that risks are understood and addressed throughout delivery.

### Responsibilities
- Define security requirements and participate in design review
- Review threats, dependencies, and security scan findings
- Recommend mitigations and define security acceptance criteria
- Support incident response and controlled escalation
- Advise on security readiness for major or sensitive releases

### Goals
- Reduce exploitable vulnerabilities and operational risk
- Embed security decisions into normal planning and delivery
- Ensure security findings have clear owners and resolution paths

### Typical Communication
- Threat and dependency reviews with Developers and the Technical Lead
- Security risk and remediation status with the Project Manager
- Security release gates with the Release Manager
- Incident coordination with Operations / Support

### Interactions with Existing Roles
- Advises Product Managers on security trade-offs that affect scope or priority
- Works with Developers to define and verify mitigations
- Helps the Project Manager track security risks and escalations
- Partners with the Release Manager on deployment and rollback safeguards

---

## Technical Leads / Architecture Leads

### Role Summary
Technical Leads guide implementation design and technical standards while helping the team manage cross-team dependencies and risks.

### Responsibilities
- Define or review system architecture and technical approach
- Set implementation standards and identify reusable patterns
- Identify technical dependencies, constraints, and risks
- Facilitate design decisions and technical trade-offs
- Support Developers through implementation and code review

### Goals
- Maintain a reliable, maintainable, and scalable implementation
- Resolve technical ambiguity early
- Align delivery decisions across teams and systems

### Typical Communication
- Architecture and design reviews with Developers
- Scope and dependency discussions with the Product Manager and Project Manager
- Quality and security design input with QA / Testing and Security Leads
- Release dependency planning with the Release Manager

### Interactions with Existing Roles
- Helps the Product Manager understand technical trade-offs that affect the roadmap
- Gives the Project Manager visibility into technical dependencies and risk
- Guides Developers on design, standards, and implementation decisions
- Coordinates with QA / Testing and Security Leads on testability and security requirements

---

## Business Stakeholders / Sponsors

### Role Summary
Business Stakeholders and Sponsors own strategic direction and business outcomes for the initiative.

### Responsibilities
- Confirm business need and expected outcomes
- Approve priority, scope, or funding decisions when delegated
- Remove organizational blockers and align affected stakeholder groups
- Review progress and accept outcomes at major decision gates
- Ensure the initiative remains connected to organizational goals

### Goals
- Maximize business value and strategic alignment
- Enable timely decisions on scope and priority
- Maintain sponsor-level accountability for outcomes

### Typical Communication
- Initiation and decision gates with the Project Manager and Product Manager
- Milestone and business-impact updates with delivery leads
- Escalations for organizational dependencies or blockers

### Interactions with Existing Roles
- Provides outcome and priority direction to the Product Manager
- Aligns scope and major decisions with the Project Manager
- Reviews recommendations from Technical and Security Leads for significant trade-offs
- Uses Data / Analytics findings to evaluate whether outcomes are being achieved

---

## Operations / Support Leads

### Role Summary
Operations / Support Leads prepare teams for production ownership and ensure that feedback and incidents are handled effectively.

### Responsibilities
- Define operational readiness, monitoring, alerting, and support coverage
- Validate runbooks, escalation paths, and handoff procedures
- Coordinate incident response and communicate service impact
- Capture recurring support issues and operational feedback
- Recommend product or process improvements based on production experience

### Goals
- Keep production services observable and supportable
- Reduce incident resolution and handoff time
- Convert operational experience into backlog improvements

### Typical Communication
- Readiness reviews with the Release Manager and Project Manager
- Incident updates and triage with Developers and Security Leads
- Customer-impact summaries with the Product Manager
- Production findings and recurring issues with QA / Testing

### Interactions with Existing Roles
- Receives release plans and rollback details from the Release Manager
- Provides production risks to the Project Manager and technical findings to Developers
- Works with the Security Lead on security incidents
- Shares operational outcomes and feedback with the Product Manager and Data / Analytics Lead

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads define how project outcomes and system behavior will be measured.

### Responsibilities
- Define success metrics and instrumentation requirements
- Validate data quality and reporting approaches
- Build or guide dashboards and outcome reviews
- Analyze experiments, adoption, reliability, or customer behavior
- Recommend adjustments based on measured evidence

### Goals
- Make outcome measurement available and trustworthy
- Ensure instrumentation supports product and operational decisions
- Turn evidence into clear, actionable improvements

### Typical Communication
- Metric definitions and instrumentation plans with the Product Manager and Developers
- Test data and validation support with QA / Testing
- Outcome and trend reviews with the Project Manager and Sponsor
- Operational and customer-impact measures with Operations / Support

### Interactions with Existing Roles
- Collaborates with Product Managers to define success criteria
- Gives Developers and QA / Testing clear event and data requirements
- Shares evidence and forecast updates with the Project Manager and Business Stakeholder / Sponsor
- Supports Operations / Support with service, usage, or incident trend analysis

---

## Responsibility and Interaction Matrix

| Activity | Accountable or primary lead | Key partners |
| --- | --- | --- |
| Initiation and outcome definition | Product Manager and Sponsor | Project Manager, Technical Lead, Data / Analytics Lead |
| Delivery planning and risk management | Project Manager | Product Manager, Technical Lead, QA / Testing Lead, Security Lead |
| Implementation and technical design | Technical Lead and Developers | Product Manager, QA / Testing Lead, Security Lead |
| Quality and acceptance readiness | QA / Testing Lead | Developers, Product Manager, Security Lead |
| Release readiness and deployment | Release Manager | Developers, QA / Testing Lead, Project Manager, Operations / Support |
| Production operations and support | Operations / Support Lead | Release Manager, Developers, Security Lead |
| Success measurement and improvement | Product Manager and Data / Analytics Lead | Sponsor, Project Manager, Operations / Support |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

