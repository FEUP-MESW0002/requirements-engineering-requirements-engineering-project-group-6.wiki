This wiki documents our Requirements Engineering work for PeerUP - Local Service & Errand Helper Network App: an app that connects University of Porto (UPorto) students who need a hand with everyday tasks with peers who can help.

## Team

Group 6: 
- João Cordeiro - up202205682@up.pt
- Alef Keuffer - up202610147@up.pt
- Daniel Marques - up202306365@up.pt
- Pedro Monteiro - up202307242@up.pt
- Nádia Silva - up202305685@up.pt

## Final report

The final deliverable is the report, structured after ISO/IEC/IEEE 29148:2018. Its pages are generated from the GitHub issues, so they always match them.

- [Contents](Report-0-Contents)
- [Introduction](Report-1-Introduction)
- [Process](Report-2-Process): how we elicited, documented, validated and managed the requirements.
- [Part I: Stakeholder Requirements Specification (StRS)](Report-3-StRS): goals, stakeholder requirements and scenarios.
- [Part II: Software Requirements Specification (SRS)](Report-4-SRS): software and quality requirements.
- [Appendices](Report-5-Appendices): traceability matrix and interview records.

## Workshops

- [Workshop 1 ‐ Requirements Elicitation](Workshop-1-‐-Requirements-Elicitation)
- [Workshop 2 ‐ Requirements Validation](Workshop-2-‐-Requirements-Validation)

## How we manage requirements

- **The issues are the source of truth.** Every goal, requirement and scenario is a GitHub issue. The report pages are generated from them; when a page and an issue disagree, the issue wins.
- **IDs.** `G-xxx` for goals, `REQ-STK-xxx` for stakeholder requirements, `REQ-SYS-xxx` for system requirements, `REQ-QLT-xxx` for quality requirements, and `SCN-xxx` for scenarios. The ID is the start of the issue title and never changes.
- **Hierarchy.** Sub-issues give the traceability: a goal is refined by stakeholder requirements, each stakeholder requirement by system requirements, and scenarios sit under the goal they satisfy.
- **Labels.** `type:*` (goal, req-stakeholder, req-system, req-quality, scenario…), `status:*` (proposed, analyzed, in-validation, approved, rejected), `area:*` and `priority:*`.
- **Board.** [Project #24 "Group 6: requirements"](https://github.com/orgs/FEUP-MESW0002/projects/24) shows every artefact with its Status, Kind and Source.
- **Baselines.** Each milestone (v0.1, v0.2, …) is a baseline. An issue's milestone is the baseline it belongs to, and its Changelog records the version of each change.
- **Never closed to mark work done.** Rejected artefacts stay open with `status:rejected`, so their history and links are kept.
- **Student** means a person currently enrolled at UPorto, including exchange students (see the repo's GLOSSARY.md).

## Definition of Ready and approval

No further validation with stakeholders is planned, so requirements are approved by internal team review.

**Definition of Ready** (course guide, [Lean Requirements Management with GitHub](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/00.01-assets/Lean%20Requirements%20Management%20with%20GitHub.pdf), §10 Quality Gates):

- Unique ID and type set; title and statement clear
- Acceptance criteria present and testable
- Rationale and source captured
- Upstream links (goal/scenario) identified or justified
- Priority assigned; owner assigned

**Definition of Done** (same section): "Implemented and verified (test/validation evidence linked); Traceability complete (upstream/downstream); Documentation updated (Wiki, specs); Approved by designated stakeholders; status:done".

**Approval.** A requirement is approved after an internal team review: a team member who is not the owner checks it against the Definition of Ready, comments on the issue, and adds "Approved (internal team review by &lt;name&gt;)" to its changelog. Status flow: proposed → in-validation → approved.
