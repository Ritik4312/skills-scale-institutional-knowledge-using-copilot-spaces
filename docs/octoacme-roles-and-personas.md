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
Release Managers coordinate a project's path from release readiness through deployment and post-deployment verification. The role may be assigned to an existing team member when a dedicated position is not available.

### Responsibilities
- Coordinate release dates, scope, readiness reviews, and deployment activities
- Confirm that acceptance criteria, CI, security checks, release notes, smoke tests, and rollback or mitigation plans are ready
- Track release dependencies and communicate go/no-go decisions to the appropriate decision-makers
- Coordinate post-deployment verification and capture release follow-ups

### Goals
- Make releases predictable, observable, and low-risk
- Ensure teams and stakeholders understand release status and ownership
- Enable a clear handoff from delivery to production support

### Typical Communication and Interactions
- Partner with Project Managers on milestones, dependencies, and release communications
- Align with Product Managers on release scope, customer impact, and announcement timing
- Coordinate with Developers and QA/Testing on build quality, acceptance, and smoke-test results
- Work with the Security Lead and Support/Operations Lead to confirm security and operational readiness
- Escalate unresolved readiness risks to the designated decision-maker rather than approving outside their authority

---

## Security Leads

### Role Summary
Security Leads help teams identify and address security risks throughout discovery, planning, implementation, testing, and incident response. They provide security guidance and coordinate with the appropriate security authority where formal approval is required.

### Responsibilities
- Help define security requirements, risk controls, and threat-modeling activities
- Advise on secure design and implementation and coordinate security reviews
- Work with Developers and QA/Testing to plan security validation and track remediation
- Identify and communicate security risks and follow the applicable incident process

### Goals
- Detect and mitigate security risks early
- Make security responsibilities and escalation paths clear
- Support delivery of trustworthy products without avoidable late-stage rework

### Typical Communication and Interactions
- Collaborate with Product Managers to include security requirements in scope and acceptance criteria
- Advise Developers on secure implementation and remediation options
- Coordinate with QA/Testing on security test coverage and findings
- Keep Project Managers informed of security risks, dependencies, and schedule impacts
- Coordinate with the Release Manager and Support/Operations Lead on security readiness and incident handoffs; follow the security incident runbook for incidents

---

## UX/Design Leads

### Role Summary
UX/Design Leads guide user research and experience design so that delivered solutions are usable, accessible, and aligned with customer needs.

### Responsibilities
- Lead or coordinate discovery, interaction design, and usability validation
- Define design artifacts and accessibility expectations for delivery
- Review implementation against agreed experience requirements and incorporate feedback
- Surface design dependencies and usability risks early

### Goals
- Improve customer usability, accessibility, and satisfaction
- Reduce ambiguity and rework by making experience expectations clear
- Ensure product decisions are informed by user needs and feedback

### Typical Communication and Interactions
- Partner with Product Managers on problem framing, research insights, and acceptance criteria
- Work with Developers on feasibility, design handoff, and implementation questions
- Coordinate with QA/Testing on usability and accessibility validation
- Share research and design decisions with Project Managers and stakeholders so dependencies and feedback are visible

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads help teams define measurable outcomes and ensure the data needed to evaluate product and project results is trustworthy and useful.

### Responsibilities
- Collaborate on success metrics, instrumentation plans, and measurement definitions
- Coordinate with Developers on event instrumentation and with QA/Testing on data validation
- Analyze results, experiments, and trends while documenting assumptions and limitations
- Communicate evidence and data-quality concerns to decision-makers

### Goals
- Make outcomes measurable and interpretable
- Improve the quality and consistency of product and delivery decisions
- Close the loop between launch, observed impact, and future prioritization

### Typical Communication and Interactions
- Work with Product Managers to connect success metrics to customer and business outcomes
- Coordinate with Developers on instrumentation and with QA/Testing on verification
- Share project-level signals and measurement caveats with Project Managers
- Present findings to stakeholders and support follow-up prioritization without replacing Product Manager accountability for product decisions

---

## Support/Operations Leads

### Role Summary
Support/Operations Leads represent production support and operational readiness throughout delivery, release, and post-release learning.

### Responsibilities
- Identify supportability, service-health, monitoring, runbook, and operational readiness needs
- Coordinate support preparation and operational handoffs before releases
- Help triage production issues and route incidents through established escalation processes
- Summarize customer and operational feedback for the delivery team

### Goals
- Improve service reliability and support readiness
- Reduce time to detect, communicate, and resolve production issues
- Ensure operational and customer feedback informs future improvements

### Typical Communication and Interactions
- Partner with the Release Manager and Developers on deployment readiness, monitoring, and rollback or mitigation preparation
- Work with QA/Testing on operational scenarios and critical-flow checks
- Share support trends and customer feedback with Product Managers
- Coordinate operational risks, incidents, and stakeholder updates with Project Managers, following the established incident process
- Collaborate with the Security Lead when an operational issue has security implications

---

## Role Boundaries and Handoffs

These roles may be combined or adapted to team size, but accountability should remain explicit. Product Managers own product outcomes and priorities; Project Managers coordinate delivery plans, risks, and communication; Developers own implementation; QA/Testing validates quality and acceptance; specialist leads provide guidance and coordinate their domain; and stakeholders provide input or approvals as defined by the project. The Release Manager coordinates readiness and deployment but does not replace the accountable product, engineering, or operational decision-makers. Security incidents and production incidents follow their established response procedures.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
