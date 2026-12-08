# Scenarios

**Source of truth: the issues.** This page is generated from them on 2026-12-08 and lists only IDs, titles and links; read each issue for its statement and status. Live views: [goals](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues?q=is%3Aopen+label%3Atype%3Agoal) · [stakeholder requirements](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues?q=is%3Aopen+label%3Atype%3Areq-stakeholder) · [system requirements](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues?q=is%3Aopen+label%3Atype%3Areq-system) · [quality requirements](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues?q=is%3Aopen+label%3Atype%3Areq-quality) · [scenarios](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues?q=is%3Aopen+label%3Atype%3Ascenario) · [board #24](https://github.com/orgs/FEUP-MESW0002/projects/24)

Each scenario satisfies a goal and shows its requirements in use: a main scenario, plus exception and misuse scenarios. Seeker and helper are actor roles played by the same stakeholder, a UPorto student.

## G-003

Students get timely help from a helper who is free at that time ([#42](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/42))

| ID | Scenario | Kind | Requirements shown | Issue |
|---|---|---|---|---|
| SCN-001 | A student gets help that fits her week | main | REQ-QLT-022, REQ-STK-001, REQ-STK-003, REQ-STK-020, REQ-STK-021, REQ-SYS-001, REQ-SYS-003, REQ-SYS-004, REQ-SYS-006, REQ-SYS-027 | [#43](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/43) |
| SCN-007 | A student providing help cancels the night before and the system reopens the help request | exception | REQ-STK-010, REQ-SYS-019, REQ-SYS-020 | [#108](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/108) |
| SCN-009 | A hostile actor accepts help requests and cancels at the last minute | exception, misuse | REQ-STK-010, REQ-SYS-019, REQ-SYS-020 | [#158](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/158) |

## G-004

Students know what the platform is for and students without local networks are not left out ([#20](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/20))

_Refined by the sub-goals [G-010](#g-010), [G-011](#g-011)._

## G-005

Students can trust peers and interact in a safe, appropriate task environment ([#15](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/15))

_Refined by the sub-goals [G-007](#g-007), [G-008](#g-008)._

## G-006

Seeker and helper agree on the task before committing ([#141](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/141))

| ID | Scenario | Kind | Requirements shown | Issue |
|---|---|---|---|---|
| SCN-008 | Seeker and helper agree a task's details before the helper commits | main | REQ-QLT-023, REQ-STK-002, REQ-SYS-002, REQ-SYS-005 | [#30](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/30) |

## G-007

Students can judge whether a peer is reliable before committing to a task ([#147](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/147))

| ID | Scenario | Kind | Requirements shown | Issue |
|---|---|---|---|---|
| SCN-005 | Students assess peer reliability and share feedback after a task | main | REQ-STK-008, REQ-STK-025, REQ-STK-027 | [#18](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/18) |

## G-008

Help requests and offers stay legal and appropriate for the student community ([#148](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/148))

| ID | Scenario | Kind | Requirements shown | Issue |
|---|---|---|---|---|
| SCN-006 | Student attempts to post a prohibited task and is blocked | main, misuse | REQ-STK-009, REQ-STK-026, REQ-SYS-017 | [#39](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/39) |

## G-010

Students know which everyday tasks fit the platform before posting or accepting a request ([#217](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/217))

| ID | Scenario | Kind | Requirements shown | Issue |
|---|---|---|---|---|
| SCN-004 | A student posts a clearly scoped everyday help request and a helper finds it by category | main | REQ-STK-006, REQ-STK-022, REQ-SYS-011, REQ-SYS-013 | [#25](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/25) |

## G-011

Students new to UPorto can get everyday help without a local network ([#218](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/218))

| ID | Scenario | Kind | Requirements shown | Issue |
|---|---|---|---|---|
| SCN-010 | A student new to UPorto gets everyday help without local contacts | main | REQ-STK-007, REQ-STK-023, REQ-STK-024, REQ-SYS-012, REQ-SYS-014, REQ-SYS-023 | [#222](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/222) |

