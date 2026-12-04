# Goals

Goals are tracked as issues of type **Goal** (ID `G-xxx`). The issue is the source of truth; this page is an index generated from the issues on 2026-12-04.

## Goal tree

```mermaid
graph TD
  G001["G-001"] --> G003["G-003"]
  G001["G-001"] --> G004["G-004"]
  G001["G-001"] --> G005["G-005"]
  G005["G-005"] --> G007["G-007"]
  G005["G-005"] --> G008["G-008"]
  G001["G-001"] --> G006["G-006"]
```

## Index

| ID | Goal | Parent | Status | Issue |
|---|---|---|---|---|
| G-001 | Students can get help with everyday tasks from their peers | — | proposed | [#54](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/54) |
| G-003 | Students get timely help from a helper who is free at that time | G-001 | proposed | [#42](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/42) |
| G-004 | Students clearly know which everyday tasks fit the platform and newcomers without local networks can access help | G-001 | proposed | [#20](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/20) |
| G-005 | Students can trust peers and interact in a safe, appropriate task environment | G-001 | proposed | [#15](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/15) |
| G-006 | Seeker and helper agree on the task before committing | G-001 | proposed | [#141](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/141) |
| G-007 | Students can judge whether a peer is reliable before committing to a task | G-005 | proposed | [#147](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/147) |
| G-008 | Help requests and offers stay legal and appropriate for the student community | G-005 | proposed | [#148](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/148) |

## G-001: Students can get help with everyday tasks from their peers

Students who need help with everyday tasks can connect with peers who are willing to provide that help, allowing them to get the support they need despite their academic and personal commitments.

- Issue: [#54](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/54)
- Source: W-01, W-02, W-03, W-04, W-05, W-06, W-07, W-08, W-09, W-10, W-11, W-12, W-13, W-14, W-15, W-16

## G-003: Students get timely help from a helper who is free at that time

Students get timely help from a helper who is free at that time: a student who asks for help hears back soon enough not to give up; a help request reaches the helpers who are free when the task happens, since whether a helper says yes depends on their free time; and if either side cancels, the other finds out in time to make other arrangements.

- Issue: [#42](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/42)
- Refines: G-001 [#54](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/54)
- Requirements and scenarios: [Requirements](Requirements#g-003), [Scenarios](Scenarios#g-003)
- Source: W-16, W-09, W-12, F-I12-03

## G-004: Students clearly know which everyday tasks fit the platform and newcomers without local networks can access help

Students clearly understand which everyday tasks belong on the platform versus out-of-scope activities, and newcomers or international students who lack established local friend networks can easily request everyday peer help and reach existing support initiatives run by student associations, such as AEFEUP.

- Issue: [#20](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/20)
- Refines: G-001 [#54](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/54)
- Source: W-11, W-15, F-I12-02, F-I12-06, F-I3-04, W-01

## G-005: Students can trust peers and interact in a safe, appropriate task environment

Students seeking or providing help can assess peer reliability before committing to a task and interact within a safe, legal, and appropriate community environment, so that they are willing to deal with peers they don't already know.

- Issue: [#15](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/15)
- Refines: G-001 [#54](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/54)
- Source: W-02, W-03, W-04, W-07, F-I12-04

## G-006: Seeker and helper agree on the task before committing

Before a helper commits to a help request, the student seeking help and the student providing help agree on what the task is, when it happens, roughly how long it takes and what, if anything, is given in return, and both keep the same agreed details if the request changes afterwards.

- Issue: [#141](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/141)
- Refines: G-001 [#54](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/54)
- Requirements and scenarios: [Requirements](Requirements#g-006), [Scenarios](Scenarios#g-006)
- Source: W-12, F-I12-02

## G-007: Students can judge whether a peer is reliable before committing to a task

Students seeking or providing help can judge whether a peer is reliable before they commit to a task, so that they avoid damage, theft or unsafe situations when the task takes place in their home or involves their belongings.

- Issue: [#147](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/147)
- Refines: G-005 [#15](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/15)
- Source: W-02, W-03, W-04, F-I12-04

## G-008: Help requests and offers stay legal and appropriate for the student community

The platform keeps help requests and offers legal, safe and appropriate for the UPorto student community, so that no student meets illegal services, academic misconduct or harmful content through it.

- Issue: [#148](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/148)
- Refines: G-005 [#15](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/15)
- Source: W-07

## Rejected

Kept open for traceability; not refined further.

| ID | Goal | Issue |
|---|---|---|
| G-002 | Students can request help in exchange for compensation. | [#53](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/53) |
| G-009 | Platform maintainers can deploy and operate the platform reliably with minimal disruption to service availability | [#209](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/209) |
