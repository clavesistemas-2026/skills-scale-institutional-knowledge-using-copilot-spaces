# OctoAcme Project Management Docs

## Project management overview

OctoAcme projects move through initiation, planning, execution, release, and retrospective closeout. Initiation validates the business need and measurable outcome, aligns stakeholders and resources, identifies early risks, and creates a Project One-pager before work is approved for planning. Planning turns approved work into a prioritized and estimated backlog with acceptance criteria, a Definition of Done, milestones, dependencies, capacity, and a test approach.

Delivery is iterative and visible through project boards and a consistent team rhythm. Cross-functional work is coordinated through named Project Managers and Product Managers, with Developers building and testing features and QA stakeholders validating quality. PM + PdM alignment, twice-weekly delivery standups or an agreed cadence, weekly delivery syncs, demos, and monthly stakeholder updates keep decisions and progress transparent; blockers move from team triage through PM and Product Lead escalation to Sponsor escalation when needed.

Quality is built into execution: small pull requests link to an issue and acceptance criteria, automated tests and linting run in CI, reviews require an approval under the team policy, and security scanning is part of the pipeline. Unit, integration, and critical end-to-end smoke tests are used according to risk, with manual QA for feature acceptance when necessary. Delivery metrics, dashboards, velocity, burndown, and the success measures in the One-pager help teams validate outcomes and adjust based on evidence.

Releases require all acceptance criteria and PRs to be complete, passing CI and security scans, prepared release notes, rollback or mitigation plans, and smoke tests. Teams deploy to staging and production through an automated pipeline when possible, run post-deploy verification, announce the release, and follow incident response procedures if a deployment fails. After sprints, releases, milestones, or incidents, retrospectives capture what went well and what to improve, with a small number of owned, dated, measurable action items tracked in the backlog and reviewed for continuous improvement.

## Process documents

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation Guide](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution & Tracking](octoacme-execution-and-tracking.md)
- [Risk Management & Communication](octoacme-risks-and-communication.md)
- [Release & Deployment Guide](octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles & Personas](octoacme-roles-and-personas.md)
