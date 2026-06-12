# OctoAcme Project Management Process Docs

This README indexes the OctoAcme project management process documents and provides a summary of the processes used to run cross-functional projects.

## Project Management Overview

OctoAcme follows a structured, customer-centric lifecycle approach that emphasizes iterative delivery, clear ownership, and data-informed decision-making. The methodology is organized around five core phases: **Initiation**, **Planning**, **Execution**, **Release**, and **Closure & Retrospective**. Each phase is guided by principles prioritizing customer value, psychological safety, and measurable outcomes.

OctoAcme defines clear roles and responsibilities across three primary personas: **Developers** focus on reliable code delivery and quality, **Product Managers** own the product vision and prioritization, and **Project Managers** coordinate execution, manage risks, and maintain transparency. This separation of concerns enables efficient decision-making and accountability. Communication is highly structured—weekly syncs between PM and Product Manager, twice-weekly standups for delivery teams, and monthly stakeholder updates ensure alignment. Daily standups surface blockers and dependencies early, while formal escalation paths (team-level → PM → Product Lead → Sponsor) prevent issues from lingering unresolved.

Quality and testing are embedded throughout the delivery cycle, not bolted on at the end. Teams maintain a risk register updated weekly, track velocity and burndown metrics, and enforce a Definition of Done that includes unit tests, integration tests, security scanning, and automated CI/CD validation before code reaches production. Pull requests must be small (≤400 lines when possible) with clear acceptance criteria and at least one approval. Before any release, the team runs smoke tests, documents rollback plans, and schedules deployment windows. This rigor ensures predictable, safe releases with clear pre- and post-deployment verifications.

Finally, OctoAcme embeds continuous learning into its culture through structured retrospectives held after each sprint, release, or milestone. Teams reflect on what went well, identify improvements, and convert action items into backlog stories with clear owners and due dates. By capturing learnings, measuring the impact of improvements, and celebrating progress, OctoAcme creates a cycle of incremental refinement that strengthens processes over time while maintaining the flexibility to adapt.

### Key Workflows & Processes

- **Initiation**: Validate business need through a lightweight Project One-pager that confirms the problem statement, identifies stakeholders, establishes success metrics, and makes a go/no-go decision before planning begins.

- **Planning**: Break work into shippable increments with detailed acceptance criteria. Estimate scope using story points or t-shirt sizing, define Definition of Done, identify dependencies, and create a release plan with milestone mapping.

- **Execution & Tracking**: Maintain a team rhythm of daily standups (15 min), weekly delivery syncs, and sprint planning. Use a project board with workflow stages (Backlog → Ready → In Progress → In Review → QA → Done). Pull requests should be small (≤400 lines) with acceptance criteria. Track velocity, burndown, and key metrics via dashboards.

- **Release & Deployment**: Execute pre-release checks including passing CI, security scans, and smoke tests. Follow a deployment checklist with post-deploy verifications. Document rollback and incident playbooks to reduce production risk.

- **Retrospectives & Continuous Improvement**: Hold structured retrospectives after each sprint or milestone to capture learnings. Convert action items into backlog stories with clear owners and due dates, then measure impact of improvements.

- **Risk & Communication**: Maintain an active risk register throughout the project lifecycle. Communicate regularly with stakeholders (weekly or milestone-based), follow escalation paths (team → PM → Product Lead → Sponsor), and use a single source of truth for status.

### Roles & Responsibilities

- **Developers**: Design, build, test, and deliver software. Write and maintain tests, participate in reviews, estimate work, and help identify technical risks.

- **Product Managers**: Define what should be built to deliver customer and business value. Own the product vision, prioritize the backlog, and measure outcomes through data-driven decisions.

- **Project Managers**: Coordinate delivery activities, manage schedules and risks, facilitate meetings, ensure documentation, and maintain alignment across stakeholders and teams.

### Quality Assurance Practices

Quality is embedded throughout the delivery cycle:
- Unit tests and integration tests for all new logic
- Automated CI/CD validation (linting, security scanning) before code review
- Code review with at least one approval before merging
- End-to-end smoke tests for critical flows before release
- Manual QA for feature acceptance when needed
- Post-deploy verifications to catch issues early

---

## Process Documents

| Document | Purpose |
|----------|----------|
| [Project Management Overview](octoacme-project-management-overview.md) | Concise introduction to OctoAcme's approach, roles, and key artifacts |
| [Project Initiation Guide](octoacme-project-initiation.md) | Initial steps to validate and authorize work, align stakeholders, and create a lightweight plan |
| [Project Planning](octoacme-project-planning.md) | Turn an approved initiative into an actionable plan and backlog for delivery |
| [Execution & Tracking](octoacme-execution-and-tracking.md) | Manage day-to-day execution and track progress toward project milestones |
| [Release & Deployment Guide](octoacme-release-and-deployment.md) | Standardize how OctoAcme releases features to production |
| [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | Capture learnings and convert them into actionable improvements |
| [Risk Management & Communication](octoacme-risks-and-communication.md) | Identify, manage, and communicate risks and dependencies |
| [Roles & Personas](octoacme-roles-and-personas.md) | Define typical roles and responsibilities used in OctoAcme projects |

---

## How to Use These Docs

- **New to OctoAcme?** Start with the [Project Management Overview](octoacme-project-management-overview.md) for context, then reference specific documents as you move through project phases.
- **Starting a new project?** Follow the [Project Initiation Guide](octoacme-project-initiation.md), then move into [Project Planning](octoacme-project-planning.md).
- **Looking for a specific process?** Use the table above to find the relevant document.
- **Proposing process improvements?** See `.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml` to submit a process doc update.

Keep these docs updated as your team learns and improves. They are a living source of truth for how OctoAcme runs projects.
