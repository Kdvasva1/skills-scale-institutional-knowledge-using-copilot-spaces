# OctoAcme Project Management Documentation

This directory contains the OctoAcme project management framework — a concise, practical set of process documents to guide teams from initial idea through delivery and continuous improvement. Our approach is lightweight and iterative: projects begin with a Project One-pager to capture the problem, measurable goals, stakeholders, and initial risks; approved initiatives move into planning where work is broken into shippable increments with acceptance criteria and a Definition of Done; execution focuses on small, testable deliveries tracked on a visible project board; releases are performed with pre-release checks and rollback plans; and retrospectives convert learnings into prioritized action items.

Key workflows emphasize clear, repeatable handoffs and quality gates. Planning produces a prioritized backlog with acceptance criteria and estimates; Pull Request and CI policies require small, well-scoped changes, linked issues, automated tests and linting, and at least one reviewer approval before merging. Release guidance distinguishes patch/minor/major releases and requires passing CI, release notes, a rollback plan, and smoke tests; an incident playbook documents steps for triage and rollback if needed. Templates and checklists (initiation, planning, execution, deployment) are provided so teams can follow consistent, auditable practices.

Roles and responsibilities are explicit to reduce ambiguity: Product Managers define outcomes and measure success, Project Managers coordinate schedules/risk/communications, Developers implement and test features, and QA validates acceptance criteria. These personas guide who runs kickoffs, maintains the risk register, drafts release notes, and owns retrospective action items so accountability is clear throughout the lifecycle.

Communication and quality practices are integrated into the team cadence: daily standups to surface blockers, weekly delivery syncs for progress and risks, demos at the end of sprints or milestones, and regular stakeholder updates using a single source of truth (project README or release doc). Quality assurance spans unit, integration, and end-to-end smoke tests, manual QA as needed, security scans in CI, and post-deploy verifications. Retrospectives are timeboxed and focus on 2–3 top action items that are tracked back into the backlog to measure impact and drive continuous improvement.

## Documentation Index

| Phase | Document | Purpose |
|-------|----------|---------|
| Overview | [Project Management Overview](./octoacme-project-management-overview.md) | Quick introduction to OctoAcme approach, core roles, and key artifacts |
| Initiation | [Project Initiation Guide](./octoacme-project-initiation.md) | Steps to validate work, align stakeholders, create a lightweight plan |
| Planning | [Project Planning](./octoacme-project-planning.md) | Turn approved initiatives into actionable plans and prioritized backlogs |
| Execution | [Execution & Tracking](./octoacme-execution-and-tracking.md) | Manage day-to-day execution, team rhythm, and quality standards |
| Risk & Communication | [Risk Management & Communication](./octoacme-risks-and-communication.md) | Identify and manage risks, communication templates, escalation paths |
| Release | [Release & Deployment Guide](./octoacme-release-and-deployment.md) | Standardize release process, deployment checklist, rollback procedures |
| Retrospective | [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) | Run retrospectives, capture learnings, and track improvements |
| Reference | [Roles & Personas](./octoacme-roles-and-personas.md) | Definitions and responsibilities for key project roles |

## Quick Reference: Phase → Start Here
- New to OctoAcme / Overview: read [Project Management Overview](./octoacme-project-management-overview.md)  
- Starting a new project: follow [Project Initiation Guide](./octoacme-project-initiation.md)  
- Planning work and backlog: see [Project Planning](./octoacme-project-planning.md)  
- Day-to-day delivery: use [Execution & Tracking](./octoacme-execution-and-tracking.md) and the project board  
- Managing risks & stakeholders: read [Risk Management & Communication](./octoacme-risks-and-communication.md)  
- Preparing and executing releases: read [Release & Deployment Guide](./octoacme-release-and-deployment.md)  
- After a sprint or release: run [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)  

## Getting Started (for new team members)
1. Start with the Overview to understand principles and lifecycle.  
2. If joining an active project, ask the Project Manager for the Project One-pager and current project board.  
3. Review the Roles & Personas doc to understand who owns which decisions and artifacts.  
4. Follow the relevant phase doc (Initiation → Planning → Execution → Release → Retrospective) for checklists and templates.

## Key Contacts
For questions about these processes, contact your Project Manager or Product Lead. If you need help with Copilot Spaces or documentation, raise an issue in the repository.

## Acceptance Criteria (for this README)
- The README provides a single entry point and navigation to all docs in docs/  
- The README includes a brief overview of OctoAcme processes, roles, and key workflows  
- The README improves discoverability and onboarding for new team members
