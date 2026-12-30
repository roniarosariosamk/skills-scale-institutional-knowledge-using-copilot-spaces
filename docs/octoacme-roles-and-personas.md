# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Roles describe responsibilities, not required headcount: one person may cover multiple roles on a small team, but ownership and handoffs should remain explicit.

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
- Weekly alignment with the Project Manager and engineering leads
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

## Stakeholders

### Role Summary
Stakeholders are people or groups affected by the project or responsible for providing input, expertise, resources, or approval. The Project Manager coordinates engagement; the Product Manager remains accountable for product priorities and outcomes.

### Responsibilities
- Share customer, business, operational, or policy needs relevant to the project
- Review plans and deliverables at agreed decision points
- Provide timely feedback and make decisions within their delegated authority
- Surface impacts, constraints, and dependencies in their area

### Goals
- Ensure project decisions account for affected groups and business needs
- Provide clear, actionable input without obscuring the accountable decision owner

### Typical Communication
- Kickoffs, milestone reviews, and scheduled status updates
- Written feedback on proposals, acceptance criteria, and release communications
- Escalations through the Project Manager when a decision or dependency is blocked

---

## Engineering / Technical Leads

### Role Summary
Engineering or Technical Leads guide technical design and implementation. They make or coordinate engineering decisions within the agreed product scope and architecture guardrails; the Product Manager owns product priority and the Project Manager coordinates delivery commitments.

### Responsibilities
- Lead technical discovery, architecture, and implementation planning
- Identify feasibility constraints, technical dependencies, and delivery risks
- Set or apply engineering standards and facilitate technical decisions
- Support Developers through design reviews and complex implementation work
- Ensure designs account for security, quality, operability, and maintainability

### Goals
- Enable a coherent, maintainable technical solution
- Make technical trade-offs visible early enough to inform planning
- Help the team deliver safely and predictably

### Typical Communication
- Design proposals, architecture decision records, and code reviews
- Estimation and dependency discussions during planning
- Technical risk updates in delivery and release readiness reviews

### Interactions with Existing Roles
- Work with the Product Manager to assess technical options against user value, scope, and acceptance criteria; communicate feasibility trade-offs rather than setting product priority.
- Work with the Project Manager to provide estimates, sequencing, and dependency or risk updates for the plan.
- Partner with Developers on design, implementation, review, and technical problem-solving.
- Consult QA/Quality on testability and quality risks, Security on threat mitigation, and Release/Deployment on operational design.

---

## UX / Design Leads

### Role Summary
UX or Design Leads make sure solutions are understandable, accessible, and grounded in user needs. They own the design approach and usability evidence, working with Product on product direction and Developers on implementation.

### Responsibilities
- Lead user research, interaction design, and experience validation
- Translate user needs and research findings into design options and flows
- Identify usability and accessibility requirements and risks
- Maintain design artifacts and communicate changes to the delivery team

### Goals
- Deliver usable and accessible experiences that address user needs
- Validate design assumptions before they create costly implementation changes

### Typical Communication
- Research plans and findings, prototypes, and design reviews
- Collaboration on product discovery and acceptance criteria
- Usability and accessibility feedback during implementation and QA

### Interactions with Existing Roles
- Partner with the Product Manager to connect user evidence to product goals, prioritization, and acceptance criteria.
- Work with Developers and the Engineering/Technical Lead to assess feasibility and resolve implementation questions while preserving the intended experience.
- Collaborate with QA/Quality on usability and accessibility checks, and with Stakeholders to gather domain feedback without bypassing the Product Manager's prioritization decisions.

---

## QA / Quality Leads

### Role Summary
QA or Quality Leads guide how the team verifies requirements and manages product quality. They define the test approach and provide evidence for release readiness; quality ownership is shared by the delivery team, not delegated solely to QA.

### Responsibilities
- Define test strategy and appropriate unit, integration, and end-to-end coverage
- Identify quality risks, test data needs, and test environment dependencies
- Coordinate defect triage and communicate test results and gaps
- Establish quality gates with the team and improve test automation where useful
- Prepare acceptance and smoke-test evidence for release decisions

### Goals
- Detect defects early and provide transparent evidence of product quality
- Ensure acceptance criteria and critical user flows are adequately verified

### Typical Communication
- Test plans, test reports, and defect tracking
- Acceptance-criteria reviews with Product and Developers
- Quality and release-readiness updates with the Project Manager and Release/Deployment Lead

### Interactions with Existing Roles
- Work with the Product Manager to make acceptance criteria observable and confirm which user outcomes require verification.
- Partner with Developers and the Engineering/Technical Lead to build testability into designs, automate appropriate checks, and resolve defects.
- Report coverage, defects, and remaining quality risks to the Project Manager for delivery tracking; the Product Manager and designated release owner make scope and release decisions.
- Coordinate smoke testing and production verification with the Release/Deployment Lead.

---

## Release / Deployment Leads (DevOps)

### Role Summary
Release/Deployment Leads coordinate the safe movement of changes through environments and into production. They own deployment execution and operational readiness practices; the Project Manager coordinates the release plan and stakeholder communication.

### Responsibilities
- Maintain deployment automation, environments, and release procedures
- Coordinate release readiness, deployment timing, and required approvals
- Prepare rollback or mitigation steps and confirm monitoring and recovery plans
- Coordinate deployment execution and post-deployment verification
- Ensure operational handoff information is available to Support/Operations

### Goals
- Make releases repeatable, observable, and reversible where practical
- Reduce deployment risk and shorten recovery time when issues occur

### Typical Communication
- Release plans, deployment checklists, and operational runbooks
- Readiness coordination with Developers and QA/Quality
- Deployment status, verification results, and incident escalation updates

### Interactions with Existing Roles
- Coordinate with the Project Manager on release milestones, dependencies, risks, and stakeholder updates.
- Work with Developers and the Engineering/Technical Lead to assess change readiness, deployment requirements, and rollback options.
- Coordinate staging smoke tests and post-deploy verification with QA/Quality; communicate unresolved risks before proceeding.
- Partner with Support/Operations on handoff, monitoring, and incident response readiness, and inform Stakeholders through the agreed communication path.

---

## Data / Analytics Leads

### Role Summary
Data/Analytics Leads help teams define and measure whether a project achieves its intended outcomes. They own measurement design and reporting practices in collaboration with the Product Manager, who remains accountable for product goals and priorities.

### Responsibilities
- Translate product success criteria into measurable indicators and analysis plans
- Define instrumentation, data quality, and reporting requirements
- Coordinate dashboards, experiments, and outcome analysis where appropriate
- Explain limitations and uncertainty in data and recommendations

### Goals
- Provide trustworthy evidence to inform product decisions
- Make success criteria measurable before delivery and review outcomes after release

### Typical Communication
- Metric definitions, instrumentation plans, and dashboard updates
- Analysis readouts with the Product Manager and Stakeholders
- Instrumentation and data-quality discussions with Developers

### Interactions with Existing Roles
- Partner with the Product Manager to define success metrics and interpret results without taking ownership of product prioritization.
- Work with Developers and the Engineering/Technical Lead to implement and validate instrumentation and data collection.
- Coordinate with UX/Design Leads to combine behavioral data with research findings, and with QA/Quality to verify tracking behavior.
- Provide the Project Manager and Stakeholders with clear, appropriately caveated reporting for milestone and post-release reviews.

---

## Security Leads

### Role Summary
Security Leads help the team identify and manage security risks throughout delivery. They define security guidance and review security-sensitive decisions; product, engineering, and release owners incorporate that guidance into their respective decisions.

### Responsibilities
- Identify security requirements, threats, and compliance constraints
- Advise on secure design, access controls, and data handling
- Coordinate security reviews, testing, and vulnerability remediation
- Communicate security risks and any release requirements to decision owners

### Goals
- Reduce the likelihood and impact of security vulnerabilities
- Integrate security work into planning and delivery rather than treating it as a late gate

### Typical Communication
- Threat models, security requirements, and review findings
- Remediation coordination with Developers and the Engineering/Technical Lead
- Security risk and release-readiness updates with the Project Manager and release owner

### Interactions with Existing Roles
- Work with the Product Manager to surface security, privacy, and compliance constraints that affect scope or acceptance criteria.
- Partner with Developers and the Engineering/Technical Lead on secure designs, threat mitigations, and vulnerability fixes.
- Coordinate security testing and verification with QA/Quality, and communicate release risks to the Project Manager and Release/Deployment Lead.
- Escalate material security risks through the established security incident or risk process; do not rely on stakeholder review as a substitute for security approval where required.

---

## Support / Operations Leads

### Role Summary
Support/Operations Leads represent the needs of teams that operate the product and help customers after release. They prepare support and operational readiness and feed customer and incident learnings back to Product and delivery teams.

### Responsibilities
- Identify operational, support, and customer-impact requirements before release
- Prepare support documentation, escalation paths, and operational handoff materials
- Coordinate readiness for monitoring, incident response, and service recovery
- Share recurring issues and post-release feedback with the delivery team

### Goals
- Enable support teams to resolve customer issues effectively
- Reduce avoidable operational disruption and improve feedback loops after release

### Typical Communication
- Readiness reviews, runbooks, and support knowledge-base updates
- Release coordination with the Project Manager and Release/Deployment Lead
- Incident reviews and recurring customer issue summaries with Product and Engineering

### Interactions with Existing Roles
- Work with the Project Manager to plan operational readiness, support communications, and escalation ownership.
- Partner with the Release/Deployment Lead on monitoring, runbooks, handoff, and incident response preparation.
- Coordinate with Developers, the Engineering/Technical Lead, and QA/Quality to resolve operational risks and verify support-critical user flows.
- Share customer issues and service trends with the Product Manager to inform prioritization, and provide domain input as a Stakeholder where appropriate.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Teams may combine roles based on size and context; agree on a named owner for each decision and handoff so shared responsibilities do not become unclear.
