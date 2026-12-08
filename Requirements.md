# Requirements

**Source of truth: the issues.** This page is generated from them on 2026-12-08 and lists only IDs, titles and links; read each issue for its statement and status. Live views: [goals](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues?q=is%3Aopen+label%3Atype%3Agoal) · [stakeholder requirements](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues?q=is%3Aopen+label%3Atype%3Areq-stakeholder) · [system requirements](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues?q=is%3Aopen+label%3Atype%3Areq-system) · [quality requirements](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues?q=is%3Aopen+label%3Atype%3Areq-quality) · [scenarios](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues?q=is%3Aopen+label%3Atype%3Ascenario) · [board #24](https://github.com/orgs/FEUP-MESW0002/projects/24)

`REQ-STK-xxx`: stakeholder requirement (a need in the stakeholder's terms). `REQ-SYS-xxx`: system requirement (what the system does to meet it). `REQ-QLT-xxx`: quality requirement. Each derives from the issue in the "Derives from" column; "Verified by" lists the scenarios that use it. "Student" means a person currently enrolled at the University of Porto (see GLOSSARY.md).

## G-003

Students get timely help from a helper who is free at that time ([#42](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/42))

| ID | Title | Derives from | Verified by | Source | Issue |
|---|---|---|---|---|---|
| REQ-STK-001 | A student who asks for help needs to know in time when nobody has offered to help | G-003 | SCN-001 | W-16 | [#9](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/9) |
| REQ-QLT-022 | Deliver help notifications within the notification delay limit | REQ-STK-001 | SCN-001 | W-16, F-I12-03 | [#223](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/223) |
| REQ-SYS-001 | Notify the seeker when a help request has no offer halfway to the task | REQ-STK-001 | SCN-001 | W-16 | [#10](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/10) |
| REQ-STK-003 | A student who asks for help needs the request to reach helpers who are free at that time | G-003 | SCN-001 | W-09, F-I12-03 | [#31](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/31) |
| REQ-SYS-003 | List the help requests that fit a helper's availability first | REQ-STK-003 | SCN-001 | W-09, F-I12-03, W-08 | [#33](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/33) |
| REQ-SYS-027 | Notify helpers whose availability covers a newly published help request | REQ-STK-003 | SCN-001 | W-09, F-I12-03 | [#214](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/214) |
| REQ-STK-010 | A student whose task is cancelled needs to know in time to make other arrangements | G-003 | SCN-007, SCN-009 | W-12, F-I12-03 | [#109](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/109) |
| REQ-SYS-019 | Tell the other side straight away when a task is cancelled | REQ-STK-010 | SCN-007, SCN-009 | W-12, F-I12-03 | [#110](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/110) |
| REQ-SYS-020 | Open a help request again when the student providing help cancels | REQ-STK-010 | SCN-007, SCN-009 | W-12, F-I12-03 | [#111](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/111) |
| REQ-STK-020 | A student who offers to help needs to know what happened to the offer | G-003 | SCN-001 | W-16 | [#211](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/211) |
| REQ-SYS-004 | Track each offer's state and notify the helper when it changes | REQ-STK-020 | SCN-001 | W-16 | [#58](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/58) |
| REQ-STK-021 | A student who offers to help needs to be able to say when they are usually free | G-003 | SCN-001 | W-09, F-I12-03, W-08 | [#212](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/212) |
| REQ-SYS-006 | Store each helper's weekly availability slots | REQ-STK-021 | SCN-001 | W-09, W-08, F-I12-03 | [#60](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/60) |

## G-004

Students know what the platform is for and students without local networks are not left out ([#20](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/20))

_Refined by the sub-goals [G-010](#g-010), [G-011](#g-011)._

## G-005

Students can trust peers and interact in a safe, appropriate task environment ([#15](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/15))

| ID | Title | Derives from | Verified by | Source | Issue |
|---|---|---|---|---|---|
| REQ-STK-011 | A student needs everyone they deal with on the platform to be currently enrolled at UPorto | G-005 | — | W-02, W-07, F-I12-04 | [#114](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/114) |
| REQ-SYS-025 | Authenticate all users exclusively via UPorto single sign-on | REQ-STK-011 | — | — | [#196](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/196) |
| REQ-SYS-028 | Restrict participation to people currently enrolled at UPorto | REQ-STK-011 | — | W-02, W-07, F-I12-04 | [#115](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/115) |

## G-006

Seeker and helper agree on the task before committing ([#141](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/141))

| ID | Title | Derives from | Verified by | Source | Issue |
|---|---|---|---|---|---|
| REQ-STK-002 | Seeker and helper need to know what a task involves and when before committing | G-006 | SCN-008 | W-12, F-I12-02 | [#28](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/28) |
| REQ-QLT-023 | A first-time student publishes a help request within the publishing time limit | REQ-STK-002 | SCN-008 | F-I12-02, W-08 | [#224](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/224) |
| REQ-SYS-002 | Reject a help request without a description, time window or duration | REQ-STK-002 | SCN-008 | W-12, F-I12-02 | [#29](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/29) |
| REQ-SYS-005 | Ask the helper to confirm again when an accepted request changes | REQ-STK-002 | SCN-008 | F-I12-02, F-I12-03 | [#59](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/59) |

## G-007

Students can judge whether a peer is reliable before committing to a task ([#147](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/147))

| ID | Title | Derives from | Verified by | Source | Issue |
|---|---|---|---|---|---|
| REQ-STK-005 | Students need to confirm the agreed help was completed | G-007 | — | W-12 | [#67](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/67) |
| REQ-SYS-010 | Each task has a completion status | REQ-STK-005 | — | W-12 | [#71](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/71) |
| REQ-STK-008 | Students need to assess a peer's reliability before committing to a task | G-007 | SCN-005 | W-02, W-03, W-04, F-I12-04 | [#75](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/75) |
| REQ-STK-025 | Students need to share optional feedback after completing a task | G-007 | SCN-005 | W-03, W-04 | [#35](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/35) |
| REQ-STK-027 | Students need to review a peer's past task history and feedback | G-007 | SCN-005 | W-02, W-03, F-I12-04 | [#17](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/17) |

## G-008

Help requests and offers stay legal and appropriate for the student community ([#148](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/148))

| ID | Title | Derives from | Verified by | Source | Issue |
|---|---|---|---|---|---|
| REQ-STK-009 | Students need a safe and appropriate task environment free from harmful or illegal content | G-008 | SCN-006 | W-07 | [#76](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/76) |
| REQ-SYS-017 | Prevent publication of illegal or inappropriate task requests and offers | REQ-STK-009 | SCN-006 | W-07 | [#37](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/37) |
| REQ-STK-026 | Students need to report inappropriate or out-of-scope content | G-008 | SCN-006 | W-07 | [#38](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/38) |

## G-010

Students know which everyday tasks fit the platform before posting or accepting a request ([#217](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/217))

| ID | Title | Derives from | Verified by | Source | Issue |
|---|---|---|---|---|---|
| REQ-STK-006 | Seekers and helpers need clear boundaries on which everyday tasks are eligible | G-010 | SCN-004 | W-11, F-I12-02, F-I3-03 | [#21](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/21) |
| REQ-SYS-011 | Require seekers to select an everyday-help category when creating a request | REQ-STK-006 | SCN-004 | W-11, F-I12-02, F-I3-03 | [#23](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/23) |
| REQ-SYS-024 | Allow helpers to flag published requests that fall outside everyday-help scope | REQ-STK-006 | — | W-11, F-I12-02 | [#121](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/121) |
| REQ-STK-022 | A student providing help needs to find open requests for the kinds of task they are willing to do | G-010 | SCN-004 | W-11, F-I12-02 | [#219](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/219) |
| REQ-SYS-013 | List only open help requests in the categories a helper selects | REQ-STK-022 | SCN-004 | W-11, F-I12-02 | [#73](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/73) |

## G-011

Students new to UPorto can get everyday help without a local network ([#218](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/218))

| ID | Title | Derives from | Verified by | Source | Issue |
|---|---|---|---|---|---|
| REQ-STK-007 | Students new to UPorto need to get everyday help without an existing friend network | G-011 | SCN-010 | W-15, F-I12-06, F-I3-04, W-01 | [#22](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/22) |
| REQ-SYS-023 | Store an optional "New to UPorto" indicator for each student, off by default | REQ-STK-007 | SCN-010 | W-15, F-I12-06, F-I3-04 | [#120](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/120) |
| REQ-STK-023 | Students new to UPorto need to find active student-association support initiatives | G-011 | SCN-010 | W-15, F-I12-06, F-I3-04, W-01 | [#220](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/220) |
| REQ-SYS-012 | Show students only the support initiatives marked as active | REQ-STK-023 | SCN-010 | W-15, F-I12-06, F-I3-04, W-01 | [#24](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/24) |
| REQ-STK-024 | A student providing help needs to find help requests from students new to UPorto | G-011 | SCN-010 | W-15, F-I12-06, F-I3-04, W-01 | [#221](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/221) |
| REQ-SYS-014 | List only requests by students with the "New to UPorto" indicator on | REQ-STK-024 | SCN-010 | W-15, F-I12-06, F-I3-04, W-01 | [#74](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/74) |

