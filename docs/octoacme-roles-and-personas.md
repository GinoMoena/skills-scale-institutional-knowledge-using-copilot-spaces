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

## QA / Testing

### Role Summary
QA / Testing validates that work meets acceptance criteria, quality expectations, and release readiness standards before customer impact.

### Responsibilities
- Create and maintain test plans for critical user flows
- Validate acceptance criteria and regression risk
- Flag release blockers and quality gaps early
- Partner with developers on reproducible defects and retest needs

### Goals
- Catch defects before release
- Improve confidence in changes entering production
- Keep quality gates clear and consistent across teams

### Typical Communication
- Test plan reviews and acceptance sign-off notes
- Bug reports with reproduction steps and severity
- Release readiness and go/no-go discussions

---

## Stakeholders

### Role Summary
Stakeholders provide business context, approvals, and escalation support for project decisions that affect scope, timing, customers, or organizational priorities.

### Responsibilities
- Clarify business goals, constraints, and success criteria
- Approve key milestones, trade-offs, and launch readiness
- Provide timely decisions when delivery teams raise escalations
- Review outcomes and support follow-up actions

### Goals
- Ensure delivery aligns with business priorities
- Reduce decision latency on cross-functional issues
- Keep project outcomes visible and supported

### Typical Communication
- Milestone reviews and status updates
- Decision requests with options and trade-offs
- Launch communications and retrospective readouts

---

## Engineering Manager

### Role Summary
Engineering Managers align team capacity, delivery health, and people leadership so teams can execute predictably without losing quality or sustainability.

### Responsibilities
- Manage staffing, team capacity, and delivery trade-offs
- Coach engineers and remove organizational blockers
- Monitor delivery health, quality trends, and team sustainability
- Support escalation when scope or dependencies threaten commitments

### Goals
- Keep delivery plans realistic and sustainable
- Improve team effectiveness and technical quality
- Surface resource or execution risks early

### Typical Communication
- Weekly delivery health reviews with project and product leads
- 1:1s, staffing discussions, and escalation follow-ups
- Capacity and staffing updates during planning

### Interactions with Existing Roles
- **Developers:** Coaches on execution quality, workload balance, and unblock support.
- **Product Managers:** Aligns priorities with available team capacity and trade-offs.
- **Project Managers:** Replans staffing or sequencing when delivery risk increases.
- **QA / Testing:** Partners on quality trends, defect patterns, and release staffing needs.
- **Stakeholders:** Escalates delivery risks that require scope, timeline, or staffing decisions.

---

## Technical Lead / Architect

### Role Summary
Technical Leads / Architects set technical direction, make architecture decisions, and keep implementation aligned with non-functional requirements and long-term maintainability.

### Responsibilities
- Define solution design, technical standards, and integration patterns
- Lead design reviews and identify architectural risks
- Clarify non-functional requirements such as reliability, performance, and scalability
- Guide dependency sequencing and technical decision records

### Goals
- Enable sound technical decisions early
- Reduce rework caused by unclear architecture
- Balance delivery speed with maintainability and risk control

### Typical Communication
- Design reviews and architecture decision records
- Technical risk updates in planning and status reviews
- Implementation guidance in engineering syncs and PR discussions

### Interactions with Existing Roles
- **Developers:** Provides design guidance, code review support, and implementation guardrails.
- **Product Managers:** Translates product outcomes into technical options and trade-offs.
- **Project Managers:** Flags dependency, sequencing, and architecture risks that affect plans.
- **QA / Testing:** Aligns on test strategy for integration, performance, and regression risk.
- **Stakeholders:** Explains technical trade-offs when decisions affect scope, timing, or cost.

---

## UX/UI Designer

### Role Summary
UX/UI Designers turn product requirements into user flows, wireframes, and interface guidance that reduce ambiguity before implementation begins.

### Responsibilities
- Define user flows, prototypes, and interaction patterns
- Validate usability assumptions with lightweight research or feedback
- Deliver implementation-ready design assets and acceptance notes
- Clarify accessibility and content requirements with the team

### Goals
- Reduce rework caused by unclear user experience decisions
- Improve usability and accessibility outcomes
- Keep design handoffs actionable for engineering and QA

### Typical Communication
- Design reviews, prototype walkthroughs, and annotated handoffs
- Feedback sessions with product, engineering, and QA
- Clarifications on edge cases, content, and accessibility expectations

### Interactions with Existing Roles
- **Developers:** Hands off design-ready specs and resolves implementation questions quickly.
- **Product Managers:** Aligns problem framing, user outcomes, and scope priorities.
- **Project Managers:** Communicates design dependencies and review timing that affect milestones.
- **QA / Testing:** Defines acceptance expectations for usability, content, and responsive behavior.
- **Stakeholders:** Shares prototypes or demos to confirm direction before build completion.

---

## DevOps / Platform Engineer

### Role Summary
DevOps / Platform Engineers maintain the delivery platform, environments, and deployment safeguards needed for reliable builds, releases, and incident response.

### Responsibilities
- Maintain CI/CD pipelines and environment readiness
- Improve deployment automation, observability, and rollback safety
- Support infrastructure dependencies and access needs
- Partner on release readiness and operational runbooks

### Goals
- Reduce friction between build completion and safe release
- Improve deployment reliability and recovery time
- Make operational risks visible before launch

### Typical Communication
- Release readiness reviews and environment updates
- Pipeline incident coordination and deployment notices
- Observability, access, and infrastructure change reviews

### Interactions with Existing Roles
- **Developers:** Clarifies pipeline requirements, environment needs, and deployment constraints.
- **Product Managers:** Explains platform trade-offs that affect release timing or scope.
- **Project Managers:** Confirms environment readiness, operational dependencies, and release risks.
- **QA / Testing:** Ensures test environments, smoke checks, and deployment verification are ready.
- **Stakeholders:** Communicates operational readiness, incidents, and release safeguards when escalation is needed.

---

## Security / Compliance Lead

### Role Summary
Security / Compliance Leads ensure delivery plans account for security requirements, compliance obligations, and risk-based remediation before release.

### Responsibilities
- Define security and compliance requirements for planned work
- Review architecture and release plans for risk exposure
- Guide vulnerability triage, remediation priorities, and exceptions
- Support incident response and audit readiness

### Goals
- Reduce preventable security and compliance risk
- Make security review part of normal delivery flow
- Ensure escalations happen before risks become release blockers

### Typical Communication
- Security review notes and risk acceptance decisions
- Remediation guidance during planning, implementation, and release
- Incident coordination and audit evidence requests

### Interactions with Existing Roles
- **Developers:** Advises on secure implementation and remediation priorities.
- **Product Managers:** Explains risk-based delivery impacts and compliance constraints.
- **Project Managers:** Flags security checkpoints, approvals, and escalations that affect plans.
- **QA / Testing:** Aligns on validation for security-sensitive workflows and release blocking criteria.
- **Stakeholders:** Escalates high-impact security or compliance risks requiring business decisions.

---

## Customer Support / Operations Representative

### Role Summary
Customer Support / Operations Representatives bring customer-impact signals, production pain points, and operational readiness needs into planning, release, and follow-up work.

### Responsibilities
- Share recurring customer issues, incidents, and operational constraints
- Contribute support readiness inputs such as runbooks, FAQs, and response scripts
- Validate release communications and escalation contacts
- Feed post-release issues back into backlog prioritization

### Goals
- Reduce handoff failures between delivery and customer-facing teams
- Improve incident response and release communication quality
- Ensure teams learn from real production feedback

### Typical Communication
- Incident summaries, support readiness check-ins, and release communications
- Customer issue trend reviews with product and project leads
- Feedback loops after launch or major incidents

### Interactions with Existing Roles
- **Developers:** Supplies reproducible cases, logs, and customer impact details for triage.
- **Product Managers:** Shares production pain points and customer feedback for prioritization.
- **Project Managers:** Coordinates communication timing, escalations, and operational handoffs.
- **QA / Testing:** Contributes realistic scenarios and failure cases to test planning.
- **Stakeholders:** Communicates customer impact and readiness concerns that may change launch decisions.

---

## Data Analyst / Product Analyst

### Role Summary
Data Analysts / Product Analysts define metrics, instrumentation needs, and reporting views so the team can measure outcomes and make evidence-based decisions.

### Responsibilities
- Define KPI baselines, event tracking needs, and reporting cadence
- Validate that planned work includes measurable success criteria
- Analyze launch outcomes, experiments, and adoption trends
- Support retrospectives with data-backed insights

### Goals
- Make success measurable before work starts
- Improve prioritization and release decisions with evidence
- Reduce ambiguity in outcome reporting

### Typical Communication
- Metric definition reviews and dashboard readouts
- Instrumentation checklists for planning and release
- Retrospective summaries with adoption, quality, or impact trends

### Interactions with Existing Roles
- **Developers:** Confirms instrumentation requirements and data quality expectations.
- **Product Managers:** Aligns success metrics, experiment design, and outcome reporting.
- **Project Managers:** Provides status-ready metrics and flags reporting dependencies.
- **QA / Testing:** Verifies telemetry and reporting behavior alongside feature acceptance.
- **Stakeholders:** Shares outcome readouts that inform prioritization and follow-up investment.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Pair these personas with the handoff checklist to make ownership, approvals, and escalation paths explicit.
