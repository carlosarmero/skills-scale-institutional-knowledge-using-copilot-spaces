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

## Scrum Masters and Delivery Leads

### Role Summary
Scrum Masters and Delivery Leads facilitate delivery ceremonies, help the team improve flow, and remove impediments that prevent reliable progress.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives
- Remove or escalate team-level blockers and dependencies
- Coach the team on process improvements and sustainable delivery
- Track team health, delivery flow, and impediment trends

### Goals
- Improve predictability and reduce cycle time
- Create a safe environment for feedback and continuous improvement
- Protect delivery focus while keeping work transparent

### Typical Communication
- Daily team ceremonies and blocker discussions
- Delivery-flow updates with the Project Manager
- Retrospective actions and follow-up with Developers

### Interactions with Existing Roles
- Coordinates with the **Project Manager** on schedules, dependencies, and escalations.
- Works with **Developers** to identify capacity constraints and unblock work.
- Partners with the **Product Manager** to keep priorities clear and backlog items ready for delivery.

---

## Technical Leads and Architects

### Role Summary
Technical Leads and Architects set technical direction, guide significant design decisions, and identify architectural risks.

### Responsibilities
- Define and communicate architecture and technical standards
- Lead design reviews and evaluate technical trade-offs
- Identify technical dependencies, risks, and scalability concerns
- Mentor Developers and support sound implementation decisions

### Goals
- Deliver reliable, secure, maintainable systems
- Reduce avoidable technical debt and integration risk
- Keep technical decisions aligned with project outcomes

### Typical Communication
- Design reviews and technical decision records
- Dependency and risk discussions with the Project Manager
- Implementation guidance for Developers

### Interactions with Existing Roles
- Partners with **Developers** on implementation, code quality, and technical reviews.
- Supports the **Project Manager** by clarifying technical dependencies, estimates, and escalation needs.
- Works with the **Product Manager** to explain feasibility, constraints, and product trade-offs.

---

## Business Analysts and Requirements Leads

### Role Summary
Business Analysts and Requirements Leads elicit stakeholder needs, clarify business processes, and translate them into actionable requirements.

### Responsibilities
- Facilitate discovery and requirements-validation sessions
- Document process flows, requirements, and acceptance criteria
- Resolve ambiguities between stakeholder needs and proposed solutions
- Maintain traceability between outcomes, requirements, and delivery work

### Goals
- Ensure delivery work addresses the correct business need
- Reduce rework caused by unclear or conflicting requirements
- Make stakeholder assumptions explicit and reviewable

### Typical Communication
- Requirement workshops and backlog refinement
- Clarifications with stakeholders and Product Managers
- Feasibility and acceptance-criteria discussions with Developers

### Interactions with Existing Roles
- Collaborates with the **Product Manager** on value, priorities, and measurable outcomes.
- Works with **Developers** to validate feasibility and define testable acceptance criteria.
- Acts as a liaison for stakeholders when requirements need interpretation or approval.

---

## UX and Design Leads

### Role Summary
UX and Design Leads own user experience standards, research, and design quality across the delivered solution.

### Responsibilities
- Lead or synthesize user research and usability testing
- Create and maintain interaction designs and design patterns
- Define accessibility and usability standards
- Review implemented experiences for design consistency

### Goals
- Improve usability, accessibility, and customer satisfaction
- Validate solutions against real user needs
- Minimize design-driven rework during implementation

### Typical Communication
- Discovery sessions and design critiques
- Prototype reviews with Product Managers and stakeholders
- Implementation reviews with Developers and QA

### Interactions with Existing Roles
- Partners with the **Product Manager** to translate customer needs into product experience decisions.
- Collaborates with **Developers** on implementation and with QA on usability acceptance.
- Presents research findings and design decisions to stakeholders for input and approval.

---

## Release Managers and DevOps Leads

### Role Summary
Release Managers and DevOps Leads coordinate deployment readiness, operational handoffs, and rollback planning.

### Responsibilities
- Maintain release plans, deployment procedures, and rollback options
- Coordinate environments, automation, and release dependencies
- Verify operational readiness and monitoring coverage
- Communicate release status and coordinate incident handoffs

### Goals
- Make releases repeatable and low-risk
- Reduce deployment lead time and recovery time
- Ensure production support teams are prepared

### Typical Communication
- Release planning and go/no-go reviews
- Deployment coordination with Developers and QA
- Release announcements and operational updates

### Interactions with Existing Roles
- Works with **Developers** on build, configuration, and deployment readiness.
- Partners with QA and the **Project Manager** on validation, release timing, and stakeholder communication.
- Coordinates with Technical Leads on infrastructure and rollback constraints.

---

## QA Leads and Test Managers

### Role Summary
QA Leads and Test Managers define the quality strategy, test coverage, and acceptance approach for a project.

### Responsibilities
- Create risk-based test plans and quality criteria
- Coordinate manual, integration, end-to-end, and exploratory testing
- Track defects and verify resolution against acceptance criteria
- Promote testability and continuous quality practices

### Goals
- Prevent defects from reaching production
- Provide clear evidence of release readiness
- Improve quality feedback speed across the delivery lifecycle

### Typical Communication
- Test planning and defect triage
- Acceptance reviews with Product Managers
- Testability discussions and go/no-go readiness reviews

### Interactions with Existing Roles
- Partners with **Developers** on testability, automation, and defect resolution.
- Clarifies acceptance criteria with the **Product Manager** and stakeholders.
- Supports Release Managers or DevOps Leads with release validation and risk reporting.

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads define security and compliance requirements, assess risk, and verify that controls are applied.

### Responsibilities
- Conduct threat and compliance reviews
- Define security requirements and required evidence
- Review security findings and verify remediation
- Support incident, privacy, and regulatory escalations

### Goals
- Reduce security and compliance risk
- Make control expectations clear early in delivery
- Protect customer, business, and operational assets

### Typical Communication
- Security and architecture reviews
- Risk and remediation updates with the Project Manager
- Security test and evidence reviews with QA and Developers

### Interactions with Existing Roles
- Advises **Technical Leads** and **Developers** on secure design and implementation.
- Works with QA to validate security testing and with Release Managers on release evidence.
- Escalates material risk and control gaps through the **Project Manager** and stakeholders.

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads define measurement plans, validate instrumentation, and evaluate whether outcomes are achieved.

### Responsibilities
- Establish success metrics, baselines, and measurement methods
- Review event schemas, data quality, and reporting requirements
- Analyze results and communicate findings to stakeholders
- Identify follow-up experiments and improvement opportunities

### Goals
- Provide reliable evidence for product and delivery decisions
- Ensure features are observable and outcomes are measurable
- Accelerate learning from launches and experiments

### Typical Communication
- Measurement planning with Product Managers
- Instrumentation reviews with Developers
- Outcome reviews and stakeholder reporting

### Interactions with Existing Roles
- Partners with the **Product Manager** to turn goals into measurable success criteria.
- Works with **Developers** to define event coverage and monitoring needs.
- Reports validated findings and limitations to stakeholders and project leadership.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

