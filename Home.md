This wiki documents our Requirements Engineering work for the Local Service & Errand Helper Network App: an app that connects University of Porto (UPorto) students who need a hand with everyday tasks with peers who can help.

## Team

Group 6: 
- João Cordeiro - up202205682@up.pt
- Alef Keuffer - up202610147@up.pt
- Daniel Marques - up202306365@up.pt
- Pedro Monteiro - up202307242@up.pt
- Nádia Silva - up202305685@up.pt

## Pages

- [Goals](Goals): the goal tree and an index of every goal.
- [Requirements](Requirements): stakeholder and system requirements, grouped by goal.
- [Scenarios](Scenarios): main, exception and misuse scenarios, grouped by goal.
- [Workshop 1 ‐ Requirements Elicitation](Workshop-1-‐-Requirements-Elicitation)
- [Workshop 2 ‐ Requirements Validation](Workshop-2-‐-Requirements-Validation)

## How we manage requirements

- **The issues are the source of truth.** Every goal, requirement and scenario is a GitHub issue. These wiki pages index the issues and link to them; when a page and an issue disagree, the issue wins.
- **IDs.** `G-xxx` for goals, `REQ-STK-xxx` for stakeholder requirements, `REQ-SYS-xxx` for system requirements, `REQ-QLT-xxx` for quality requirements, and `SCN-xxx` for scenarios. The ID is the start of the issue title and never changes.
- **Hierarchy.** Sub-issues give the traceability: a goal is refined by stakeholder requirements, each stakeholder requirement by system requirements, and scenarios sit under the goal they satisfy.
- **Labels.** `type:*` (goal, req-stakeholder, req-system, req-quality, scenario…), `status:*` (proposed, analyzed, in-validation, approved, rejected), `area:*` and `priority:*`.
- **Board.** [Project #24 "Group 6: requirements"](https://github.com/orgs/FEUP-MESW0002/projects/24) shows every artefact with its Status, Kind and Source.
- **Baselines.** Each milestone (v0.1, v0.2, …) is a baseline. An issue's milestone is the baseline it belongs to, and its Changelog records the version of each change.
- **Never closed to mark work done.** Rejected artefacts stay open with `status:rejected`, so their history and links are kept.
- **Student** means a person currently enrolled at UPorto, including exchange students (see the repo's GLOSSARY.md).
