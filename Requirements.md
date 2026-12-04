# Requirements

Requirements are issues of type **Requirement**: `REQ-STK-xxx` (stakeholder: a need in the stakeholder's terms), `REQ-SYS-xxx` (system: what the system does to meet it) and `REQ-QLT-xxx` (quality). Each REQ-SYS derives from a REQ-STK, and each REQ-STK from a goal. The issue is the source of truth; this page only indexes it.

"Student" means a person currently enrolled at the University of Porto (see GLOSSARY.md).

## G-003

Students get timely help from a helper who is free at that time ([#42](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/42))

| ID | Statement | Derives from | Verified by | Source | Status | Issue |
|---|---|---|---|---|---|---|
| REQ-STK-001 | A student who asks for help needs to be told if nobody has offered to help before half of the time until the task has passed, and to be able to widen the help request then. | G-003 | SCN-001 | W-16 | proposed | [#9](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/9) |
| REQ-SYS-001 | When half of the time between a help request's publication and the start of its time window has passed and the request has no offer, the system shall send the student seeking help a notification offering two actions: change the request's time window, or show the request to all helpers. | REQ-STK-001 | SCN-001 | W-16 | proposed | [#10](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/10) |
| REQ-STK-003 | A student who asks for help needs the request to reach helpers who are actually free at the time the task happens. | G-003 | SCN-001 | W-09, F-I12-03 | proposed | [#31](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/31) |
| REQ-SYS-003 | When a helper views open help requests, the system shall list the requests whose time window falls within one of the helper's availability slots before the other requests. | REQ-STK-003 | SCN-001 | W-09, F-I12-03, W-08 | proposed | [#33](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/33) |
| REQ-SYS-027 | When a help request is published, the system shall notify every helper whose availability slots cover the request's time window. | REQ-STK-003 | SCN-001 | W-09, F-I12-03 | proposed | [#214](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/214) |
| REQ-STK-010 | When a task is cancelled after an offer was accepted, the student on the other side needs to know in time to make other arrangements. | G-003 | SCN-007, SCN-009 | W-12, F-I12-03 | proposed | [#109](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/109) |
| REQ-SYS-019 | When the student seeking help or the student providing help cancels a task after an offer was accepted, the system shall notify the other student as soon as the cancellation is made. | REQ-STK-010 | SCN-007, SCN-009 | W-12, F-I12-03 | proposed | [#110](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/110) |
| REQ-SYS-020 | When the student providing help cancels a task after their offer was accepted, the system shall open the help request again to other helpers and notify every helper who offered on it before. | REQ-STK-010 | SCN-007, SCN-009 | W-12, F-I12-03 | proposed | [#111](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/111) |
| REQ-STK-020 | A student who offers to help needs to know what happened to the offer: accepted, declined, or closed because the help request was filled or withdrawn. | G-003 | SCN-001 | W-16 | proposed | [#211](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/211) |
| REQ-SYS-004 | The system shall keep each offer in one of the states pending, accepted, declined or closed, and shall notify the student who made the offer whenever the state changes. | REQ-STK-020 | SCN-001 | W-16 | proposed | [#58](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/58) |
| REQ-STK-021 | A student who offers to help needs to be able to say on which days of the week, and between which times, they are usually free, and to change or remove each of those times on its own. | G-003 | SCN-001 | W-09, F-I12-03, W-08 | proposed | [#212](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/212) |
| REQ-SYS-006 | The system shall store, for each helper, zero or more weekly availability slots, each made of a day of the week, a start time and an end time, and shall let the helper add, edit or remove each slot individually. | REQ-STK-021 | SCN-001 | W-09, W-08, F-I12-03 | proposed | [#60](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/60) |

## G-004

Students clearly know which everyday tasks fit the platform and newcomers without local networks can access help ([#20](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/20))

_To be added by the area owner._

## G-005

Students can trust peers and interact in a safe, appropriate task environment ([#15](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/15))

_To be added by the area owner._

## G-006

Seeker and helper agree on the task before committing ([#141](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/141))

| ID | Statement | Derives from | Verified by | Source | Status | Issue |
|---|---|---|---|---|---|---|
| REQ-STK-002 | Before a helper commits to a task, the seeker and the helper need to know what the task is, when it happens and roughly how long it takes. | G-006 | SCN-008 | W-12, F-I12-02 | proposed | [#28](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/28) |
| REQ-SYS-002 | The system shall reject publication of a help request that lacks a task description, a date or time window, or an estimated duration. | REQ-STK-002 | SCN-008 | W-12, F-I12-02 | proposed | [#29](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/29) |
| REQ-SYS-005 | If the student seeking help changes the task description, time window or estimated duration after a helper has accepted, the system shall notify the helper and shall keep the task assigned to the helper only if the helper confirms the new details within 25% of the time between the change and the start of the task. | REQ-STK-002 | SCN-008 | F-I12-02, F-I12-03 | proposed | [#59](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/59) |
| REQ-SYS-026 | The system shall show a help request's task description, time window and estimated duration to a helper before the helper can accept it. | REQ-STK-002 | SCN-008 | W-12, F-I12-02 | proposed | [#213](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/213) |

## G-007

Students can judge whether a peer is reliable before committing to a task ([#147](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/147))

_To be added by the area owner._

## G-008

Help requests and offers stay legal and appropriate for the student community ([#148](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/148))

_To be added by the area owner._

