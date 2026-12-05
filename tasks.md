# VISORA — Specification Tasks and Team Work Plan

## 1. Purpose

This document assigns the one-day specification work, dependencies and estimated effort. Team member names are intentionally left as placeholders for the group to fill in.

## 2. Work items

| ID | Task | Deliverable | Suggested owner | Dependency | Estimate |
|---|---|---|---|---|---|
| T-01 | Agree on problem, target users and MVP | Confirmed scope and user journey in `spec.md` | Member 1 / TBD | None | 45 min |
| T-02 | Define functional requirements and acceptance criteria | FR table in `spec.md` | Member 1 / TBD | T-01 | 60 min |
| T-03 | Define non-functional requirements and proposed targets | NFR table in `spec.md` | Member 1 / TBD | T-01 | 45 min |
| T-04 | Draw offline and online architecture pipelines | Architecture diagrams in `plan.md` | Member 2 / TBD | T-01 | 60 min |
| T-05 | Document technology stack and justifications | Technology table in `plan.md` | Member 3 / TBD | T-04 | 45 min |
| T-06 | Document ResNet50 inference and similarity approach | AI approach in `plan.md` | Member 3 / TBD | T-05 | 60 min |
| T-07 | Identify and verify dataset source, access and license | Dataset verification notes in `data.md` | Member 4 / TBD | T-01 | 60 min |
| T-08 | Define metadata schema, mapping and cleaning | Data specification in `data.md` | Member 4 / TBD | T-07 | 60 min |
| T-09 | Define independent evaluation queries and metrics | Evaluation plan in `data.md` and `plan.md` | Member 4 / TBD | T-08 | 45 min |
| T-10 | Create shared GitHub repository and add documents | Repository with five Markdown files | Member 5 / TBD | T-01 to T-09 drafts | 45 min |
| T-11 | Review consistency, completeness and risks | Reviewed specification package | All members | T-02 to T-10 | 60 min |
| T-12 | Share repository link in team group | Submission message and repository URL | Member 5 / TBD | T-11 | 15 min |

Estimates are planning estimates, not mentor-provided timings. Adjust them to the team's size and progress.

## 3. Suggested one-day schedule

| Suggested time (EAT) | Activity |
|---|---|
| 13:30–14:30 | Agree on problem, users and MVP |
| 14:30–16:00 | Requirements and acceptance criteria |
| 16:00–17:30 | Architecture and technology stack |
| 17:30–19:00 | Dataset and AI model specification |
| 19:00–21:00 | Complete the Markdown documents |
| 21:00–23:00 | GitHub upload and team review |
| 23:00–00:00 | Final checks and submission |

This is a suggested team plan, not an official schedule from the mentor.

## 4. Repository checklist

- [ ] `README.md` explains the project and links to the specification files.
- [ ] `spec.md` includes problem, scope, user stories, requirements and acceptance criteria.
- [ ] `plan.md` includes architecture, technology decisions, data pipeline, AI approach, testing and risks.
- [ ] `data.md` includes dataset source, schema, sample size, cleaning, license/access checks and independent evaluation queries.
- [ ] `tasks.md` identifies tasks, owners, dependencies and estimates.
- [ ] All team members have reviewed the documents.
- [ ] Open decisions and unverified assumptions are clearly labelled.
- [ ] GitHub repository link is shared in the team group.

## 5. Suggested GitHub collaboration process

1. Create one shared repository named `VISORA`.
2. Add the five Markdown files to the repository root.
3. Assign an owner to each document or task.
4. Ask each owner to review their section with the team.
5. Use commits or pull requests so changes can be reviewed.
6. Resolve conflicting decisions before submission.
7. Share the repository URL in the group.

## 6. Submission deadline

**12:00 AM EAT (midnight), 6 December 2026.**

The required submission is the shared GitHub repository and specification documents. The assignment does not require application coding today. Coding begins only after the specification has been reviewed and agreed.
