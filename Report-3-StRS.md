# Part I: Stakeholder Requirements Specification (StRS)

<!-- Outline: ISO/IEC/IEEE 29148:2018 Figure 6, as in the strs-generator template. Each `items:` marker is replaced at build time by the open issues whose Project 24 `Spec Section` is that option; see report/README.md. -->

## Introduction

### Stakeholder purpose

Students of the University of Porto (UPorto) have everyday practical
tasks, such as moving furniture, a grocery run or looking after a pet,
that are hard to fit around classes, assignments and internships. Today
they arrange help through friends and WhatsApp groups. The
[Process](Report-2-Process#process) found three problems with that: a request’s scope
and timing are often unclear, a helper’s availability is hard to count
on, and a student without friends nearby, such as a newcomer, has nobody
to ask.

The platform is meant to help the UPorto student community help itself.
Students ask for and offer help with everyday tasks as voluntary peer
help, with clear expectations on both sides, and students new to UPorto
are not left out. The student academic associations, such as AEFEUP,
want this kind of peer solidarity and integration, and the platform
gives them a place to point students to their support initiatives.

### Stakeholder scope

The domain is **voluntary peer help between UPorto students with
everyday practical tasks**.

It includes asking for help with a task, offering to help, agreeing what
the task involves and when it happens, carrying it out and confirming
it, cancelling, judging whether a peer is reliable, reporting and
moderating inappropriate content, and finding student-association
support initiatives.

It leaves out:

- payment of any kind, since help is voluntary (`G-002` and
  `REQ-STK-004` were rejected at Workshop 2, see [Process](Report-2-Process#process));
- tutoring and other academic help, and transport to the faculty
  (`W-13`, `W-14`);
- paid local services, such as removal companies or pet sitters, which
  stay an alternative outside the platform;
- the tasks themselves, which happen in person, off the platform.

The system supports the arranging of help, not the help. It assumes that
every participant is a current UPorto student, identified by the
university’s single sign-on, and that the task is done face to face.

### Overview

The domain has four parts:

- **Students** take both sides: in one task a student seeks help, in
  another the same student provides it. Only students ask for and offer
  help.
- **Moderators / admins** keep requests and offers legal and
  appropriate, acting on what the system blocks and what students
  report.
- **Student academic associations**, such as AEFEUP, run support and
  integration initiatives that the platform lists.
- **External entities:** UPorto, whose single sign-on and enrolment
  records decide who may take part; the messaging groups students
  already use, which remain an alternative; and paid local services, out
  of scope.

Students exchange requests, offers, agreements, cancellations and
feedback through the platform. Moderators see reported and blocked
content. Associations supply the initiatives students see. UPorto
supplies identity and enrolment status.

### Definitions

The terms used in this report, such as *student*, *generic student*,
*moderator / admin*, *capability requirement*, *constraint requirement*,
*service availability* and the scenario terms (*goal satisfaction*,
*variant*, *misuse scenario*), have the meanings given in the project’s
[glossary](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/GLOSSARY.md).
The acronyms are:

| Acronym | Meaning |
|----|----|
| AEFEUP | Associação de Estudantes da Faculdade de Engenharia da Universidade do Porto, the FEUP student association |
| FEUP | Faculty of Engineering of the University of Porto |
| SRS | Software requirements specification (Part II) |
| StRS | Stakeholder requirements specification (this part) |
| SyRS | System requirements specification, not produced (see Part II) |
| UPorto | University of Porto |

### Stakeholders

| Stakeholder | Relation to the system |
|----|----|
| Generic student | Uses the system to ask for help and to offer it, on one side of each task. The core stakeholder since Workshop 2. Includes exchange students and students new to UPorto. |
| Moderator / admin | Operates the system: enforces safety, handles inappropriate requests and behaviour, and keeps the task environment trustworthy. |
| Student academic association | Promotes voluntary peer solidarity and supports student integration; its support initiatives are listed on the platform. It does not moderate tasks. |

Two groups from the first stakeholder map are not stakeholders of the
system. The student seeking help and the student providing help became
sides of a task within the generic student. Local service providers were
mapped but never consulted, and with payment out of scope no requirement
concerns them.

## References

- ISO/IEC/IEEE 29148:2018, whose example StRS outline this part follows
  ([ISO/IEC/IEEE 2018, fig. 6](#ref-iso29148), p. 53).
- [Part II](Report-4-SRS#part-ii-software-requirements-specification-srs), the SRS,
  which refines the stakeholder requirements into system and quality
  requirements.
- The project’s
  [glossary](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/GLOSSARY.md)
  and [elicitation
  docs](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/tree/main/docs/11-requirements-elicitation),
  which hold the beliefs and findings the items cite as their source.
- The issues on the [requirements
  board](https://github.com/orgs/FEUP-MESW0002/projects/24), each item’s
  single source of truth.

## Business management requirements

### Business environment

- **The university.** UPorto has many faculties, and its students
  include exchange students and students who enrol late. The interviews
  and Workshop 1 suggested that the need for help is greatest among
  renters and newcomers (`F-I12-06`, `F-I3-04`, `W-15`).
- **Existing channels.** Students already arrange help through WhatsApp,
  a free channel where everyone already is (`F-I12-05`). A new platform
  competes with it for attention.
- **Culture of favours.** Help is given as a favour or for
  reimbursement, not for a fee (`F-I12-01`, `F-I3-01`), and trust
  depends on knowing the person and on the risk of the task
  (`F-I12-04`).
- **Laws and social responsibility.** Requests and offers must stay
  legal and appropriate (`G-008`). The platform handles students’
  personal data, so EU data protection law applies; no requirement
  addresses it yet.
- **Technology base.** UPorto runs a single sign-on for its students,
  which the platform relies on to tell who is enrolled.

### Mission, goals and objectives

#### G-001 — Students can get help with everyday tasks from their peers

**Status:** proposed ·
[\#54](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/54)

**Statement**

Students who need help with everyday tasks can connect with peers who
are willing to provide that help, allowing them to get the support they
need despite their academic and personal commitments.

**Success criteria**

- Students can publish requests for assistance with everyday tasks.
- Students can find and receive offers from peers willing to help.
- Students can assess whether potential helpers are reliable.
- Students can arrange the necessary support and get their tasks
  completed.

Timeliness and helper availability are measured in \#42 G-003; agreeing
on a task is measured in \#141 G-006.

**Source**

- W-01: Students often rely on friends and personal networks to find
  help, and finding someone available can be difficult.
- W-02: Seekers need to assess the reliability of helpers, particularly
  when tasks involve their homes or belongings.
- W-03: Students want access to reviews, ratings and task history to
  assess reliability.
- W-04: Whether favour-based help should be rated remains an open
  question.
- W-05: Whether help should be voluntary, paid or rewarded with points
  remains an open question.
- W-06: Payment should only be released after task completion and seeker
  confirmation.
- W-07: Requests and offers should be filtered to prevent illegal or
  inappropriate activities.
- W-08: The platform should prioritise requests for help over
  advertising availability.
- W-09: How helpers indicate their availability remains an open
  question.
- W-10: What constitutes an acceptable price for help remains an open
  question.
- W-11: Which tasks qualify as everyday help remains an open question.
- W-12: How task scope, timing and cancellations should be handled
  remains unclear.
- W-13: Transport to FEUP for students in areas with limited public
  transport is out of scope.
- W-14: Promoting tutoring services is out of scope.
- W-15: Students who join FEUP late or come from abroad may need
  additional support finding help and building connections.
- W-16: Students should receive replies to their requests within an
  acceptable timeframe.

#### G-003 — Students get timely help from a helper who is free at that time

**Status:** approved ·
[\#42](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/42)

**Statement**

Students get timely help from a helper who is free at that time: a
student who asks for help hears back soon enough not to give up; a help
request reaches the helpers who are free when the task happens, since
whether a helper says yes depends on their free time; and if either side
cancels, the other finds out in time to make other arrangements.

**Success criteria**

- At least 80% of help requests receive a first offer before half of the
  time between their publication and the start of their time window has
  passed; the rest trigger the notification in \#10 REQ-SYS-001. Team
  decision (value not validated with stakeholders; see Source).
- At least half of the first offers on help requests come from helpers
  whose availability slots cover the request’s time window (#33
  REQ-SYS-003, \#214 REQ-SYS-027). Team decision (value not validated
  with stakeholders; see Source).
- Fewer than 10% of accepted tasks are cancelled by either side less
  than 24 hours before the task starts. Team decision (value not
  validated with stakeholders; see Source).

**Source**

- W-16: How long will a student wait for a reply before giving up? (open
  question)
- W-09: How would a helper show when they are available? (open question)
- W-12: What happens on a cancellation? (open question; the part on
  agreeing scope and timing is in \#141 G-006)
- F-I12-03: Whether a helper says yes depends on free time, distance and
  effort (Constraint, B1, B3)
- Team decision, 2026-12-04 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d5-goal-success-criteria)

#### G-004 — Students know what the platform is for and students without local networks are not left out

**Status:** approved ·
[\#20](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/20)

**Statement**

Students know what the platform is for, and students without local
networks are not left out, so that the platform serves the whole UPorto
student community.

**Success criteria**

- The success criteria of \#217 G-010 and \#218 G-011 are met.

**Source**

- W-11: Which tasks count as everyday help (pets, plants)? (open
  question, Obs ~09:45)
- W-15: Students who join FEUP late or come from abroad may struggle to
  build connections and find help; AEFEUP is interested in making
  existing support initiatives easier to reach (open question, R11)
- F-I12-02: Vague scope at request time leads to wasted time and
  frustration (Need, B3)
- F-I12-06, F-I3-04: Students away from family, recent movers, and
  newcomers lack local networks (contrasting with W-01)
- B1: Enough students need help (specifically unestablished segments)

#### G-005 — Students can trust peers and interact in a safe, appropriate task environment

**Status:** in-validation ·
[\#15](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/15)

**Statement**

Students seeking or providing help can assess peer reliability before
committing to a task and interact within a safe, legal, and appropriate
community environment, so that they are willing to deal with peers they
don’t already know.

**Success criteria**

- The success criteria of \#147 G-007 and \#148 G-008 are met.
- The acceptance criteria of \#114 REQ-STK-011 are met.

**Source**

- W-02: For tasks in someone’s home or with their belongings, the seeker
  needs to be able to judge whether a helper is reliable (damage, theft,
  safety) (R4, Obs ~09:53)
- W-03: Reviews, ratings and task history, for both helpers and seekers,
  to assess reliability (R5, R10, Obs ~10:00)
- W-04: Should help given as a favour be rated? (R5, R10, open question)
- W-07: Filters against illegal or inappropriate requests and offers,
  moderated by FEUP community members (R8, Obs ~10:03)
- F-I12-04: Trust depends on knowing the person and task risk; need for
  confidence that a helper is reliable
- B2, B4

#### G-006 — Seeker and helper agree on the task before committing

**Status:** in-validation ·
[\#141](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/141)

**Statement**

Before a helper commits to a help request, the student seeking help and
the student providing help agree on what the task is, when it happens,
roughly how long it takes and what, if anything, is given in return, and
both keep the same agreed details if the request changes afterwards.

This goal covers what the two students agree for each individual help
request. Which kinds of tasks the platform accepts, and how a help
request is written (including stating the return offered), are covered
by \#20 G-004.

**Success criteria**

- Fewer than 10% of accepted help requests have their task description,
  time window or estimated duration changed after the helper accepted.
  Team decision (value not validated with stakeholders; see Source).
- When they are changed, at least 90% are confirmed again by the helper
  within 25% of the time between the change and the start of the task
  (#59 REQ-SYS-005). Team decision (value not validated with
  stakeholders; see Source).

**Source**

- W-12: How do students agree a task’s scope and timing? (open question;
  the cancellation part is in \#42 G-003)
- F-I12-02: Vague scope at request time leads to wasted time and
  frustration (Need, B3)
- Team decision, 2026-12-04 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d5-goal-success-criteria)

#### G-007 — Students can judge whether a peer is reliable before committing to a task

**Status:** proposed ·
[\#147](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/147)

**Statement**

Students seeking or providing help can judge whether a peer is reliable
before they commit to a task, so that they avoid damage, theft or unsafe
situations when the task takes place in their home or involves their
belongings.

**Success criteria**

- Before accepting an offer or a help request, a student can see
  reliability information about the other student.
- Disputes about damage, theft or misconduct remain rare; the target is
  set once W-04 is resolved.

**Source**

- W-02: For tasks in someone’s home or with their belongings, the seeker
  needs to be able to judge whether a helper is reliable (damage, theft,
  safety) (R4, Obs ~09:53)
- W-03: Reviews, ratings and task history, for both helpers and seekers,
  to assess reliability (R5, R10, Obs ~10:00)
- W-04: Should help given as a favour be rated? (R5, R10, open question)
- F-I12-04: Trust depends on knowing the person and task risk; need for
  confidence that a helper is reliable
- B2, B4

#### G-008 — Help requests and offers stay legal and appropriate for the student community

**Status:** proposed ·
[\#148](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/148)

**Statement**

The platform keeps help requests and offers legal, safe and appropriate
for the UPorto student community, so that no student meets illegal
services, academic misconduct or harmful content through it.

**Success criteria**

- Illegal, unsafe or inappropriate help requests and offers are blocked
  before publication or removed after it; the time limit for removal is
  still to be set.

**Source**

- W-07: Filters against illegal or inappropriate requests and offers,
  moderated by FEUP community members (R8, Obs ~10:03)
- R8: Filters should prevent illegal or inappropriate activities from
  being requested or offered. Moderation could be handled by members of
  the FEUP community.

#### G-010 — Students know which everyday tasks fit the platform before posting or accepting a request

**Status:** in-validation ·
[\#217](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/217)

**Statement**

Students seeking or providing help know which everyday tasks are
eligible on the platform and which activities are excluded before they
post or accept a request, so that they do not waste time on requests
that do not belong on it.

**Success criteria**

- Every published help request has a valid everyday-help category.
- No out-of-scope request (such as tutoring) stays published after
  review.

**Source**

- W-11: Which tasks count as everyday help (pets, plants)? (open
  question, Obs ~09:45)
- F-I12-02: Vague scope at request time leads to wasted time and
  frustration (Need, B3)
- F-I3-03: Bureaucracy and information-only queries fall outside
  practical task scope

#### G-011 — Students new to UPorto can get everyday help without a local network

**Status:** in-validation ·
[\#218](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/218)

**Statement**

Students who enroll at UPorto late or arrive from abroad can get
everyday peer help without relying on an existing friend network and can
find active student-association support initiatives, so that they are
not left without help while they build local contacts.

**Success criteria**

- Incoming and late-enrolled students can publish and fulfill everyday
  help requests without prior local contacts at UPorto.
- Every student can reach the list of active student-association support
  initiatives (for example, AEFEUP’s). Targets remain to be refined
  because W-15 stays open until validation.

**Source**

- W-15: Students who join late or come from abroad may struggle to build
  connections and find help; AEFEUP is interested in making existing
  support initiatives easier to reach (open question, R11)
- F-I12-06, F-I3-04: Students away from family, recent movers, and
  newcomers lack local networks (contrasting with W-01)
- B1: Enough students need help

### Business model

The platform has no business model in the commercial sense. Students
give help voluntarily, and nobody pays or is paid: the platform neither
sets nor negotiates fees, and has no revenue. Its users are UPorto
students only, across all faculties. It reaches them through the student
academic associations, which can point students to the platform and use
it to list their own support initiatives. Who would fund, host and run
the platform was not elicited.

### Information environment

- **Project portfolio:** no other system pursues the same goals.
- **Long-term system plan:** the platform builds on UPorto’s single
  sign-on rather than keeping its own accounts (`REQ-SYS-025`).
- **Organization data:** a student’s enrolment status comes from UPorto,
  and the platform must follow it, so that access ends when enrolment
  ends (`REQ-SYS-028`). No other shared data was identified.

## System operational requirements

### System processes

The system supports these processes. Each names the operational
scenarios that show it and the policies and rules (in the next
subsection) that govern it.

1.  **Ask for help.** A student publishes a help request saying what the
    task involves, when, and for how long, in a category of everyday
    help (`REQ-STK-006`). Scenarios `SCN-004`, `SCN-006`.
2.  **Find and offer help.** A student who is free, or willing to do
    that kind of task, finds the request and offers to help. Scenarios
    `SCN-001`, `SCN-004`, `SCN-010`.
3.  **Agree the task.** The two sides agree the task’s details before
    the helper commits. Scenario `SCN-008`.
4.  **Cancel.** Either side cancels, the other is told, and a request
    whose helper cancelled is open again. Scenarios `SCN-007`,
    `SCN-009`.
5.  **Complete and give feedback.** Both sides confirm the help was
    given, and may leave feedback that later helps others judge a peer’s
    reliability. Scenario `SCN-005`.
6.  **Moderate.** The system blocks illegal or inappropriate requests
    and offers, and students report what gets through (`REQ-STK-009`).
    Scenario `SCN-006`.
7.  **Find support initiatives.** A student new to UPorto finds the
    active initiatives of the student associations. Scenario `SCN-010`.

Every process is open only to students currently enrolled at UPorto
(`REQ-STK-011`).

### System operational policies and rules

#### REQ-STK-006 — Seekers and helpers need clear boundaries on which everyday tasks are eligible

**Status:** in-validation ·
[\#21](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/21)

**Statement**

A student seeking or offering help needs to know which everyday tasks
(such as groceries, pet care, plant care, or moving help) are eligible
on the platform and which activities (such as academic tutoring) are
excluded before posting or accepting a request.

**Acceptance criteria**

- When creating a request, a student seeking help can see the supported
  everyday-help categories (Pet Care, Home & Plants, Groceries &
  Errands, Moving Help).
- When creating a request, a student seeking help can see the excluded
  activities (academic tutoring, coursework completion and commercial
  services).
- A student providing help can see the category of each published
  request before opening it.

**Rationale**

During the workshop (W-11), a stakeholder asked whether caring for a dog
or watering plants counts as everyday help, while tutoring was ruled out
of scope. Without explicit task boundaries, students waste time posting
or negotiating invalid requests (F-I12-02).

**Source**

- W-11: Which tasks count as everyday help (pets, plants)? (open
  question, Obs ~09:45)
- F-I12-02: Vague scope at request time leads to wasted time and
  frustration (Need, B3)
- F-I3-03: Bureaucracy and information-only queries fall outside
  practical task scope
- [Workshop
  scope](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/wiki/Workshop-1-%E2%80%90-Requirements-Elicitation#workshop-scope):
  In scope (everyday errands); Out of scope (tutoring)

#### REQ-STK-009 — Students need a safe and appropriate task environment free from harmful or illegal content

**Status:** in-validation ·
[\#76](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/76)

**Statement**

A student using the platform needs task requests, offers, and
interactions to remain legal, safe, and appropriate for the UPorto
student community.

**Acceptance criteria**

- Prohibited, illegal, or inappropriate listings are prevented from
  reaching the community.
- Community members can report suspicious content for review by
  community moderators.

**Rationale**

Unfiltered or unmoderated postings introduce safety risks, liability,
and potential misuse such as illegal services or academic misconduct
(W-07, R8).

**Source**

- W-07: Filters against illegal or inappropriate requests and offers,
  moderated by FEUP community members (R8, Obs ~10:03)
- R8: Filters should prevent illegal or inappropriate activities from
  being requested or offered. Moderation could be handled by members of
  the FEUP community.

#### REQ-STK-011 — A student needs everyone they deal with on the platform to be currently enrolled at UPorto

**Status:** proposed ·
[\#114](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/114)

**Statement**

A student needs everyone they deal with on the platform to be currently
enrolled at the University of Porto (UPorto), including exchange
students.

**Acceptance criteria**

- Students seeking help and students providing help that we interview
  confirm that dealing only with people currently enrolled at UPorto is
  what they need to trust the other side.
- Exchange students currently enrolled at UPorto count as enrolled, like
  any other student.
- University staff, alumni, and student-association members who aren’t
  students are not covered by this need.
- How enrolment is checked is not part of this need (settled separately
  at the system level in \#196 REQ-SYS-025).

**Rationale**

This is a constraint on how help is given, not a capability: it limits
who a student can meet through the platform. Trust depends on knowing
the person (F-I12-04), and for tasks in someone’s home or with their
belongings the seeker needs to be able to judge whether a helper is
reliable (W-02). Knowing that the other person is a fellow UPorto
student is the baseline that reviews and ratings (#75 REQ-STK-008) build
on, and community moderation (W-07) only reaches people inside that
community.

Exchange students are included because they are the newcomers without
local networks of W-15 and \#20 G-004: leaving them out would shut out
the students the platform is meant to reach. Per `GLOSSARY.md`,
“student” means a person currently enrolled at UPorto.

**Source**

- G-001 (#54): the platform is for students (University of Porto)
- W-02: For tasks in someone’s home or with their belongings, the seeker
  needs to be able to judge whether a helper is reliable (damage, theft,
  safety) (R4, Obs ~09:53)
- W-07: Filters against illegal or inappropriate requests and offers,
  moderated by community members (R8, Obs ~10:03)
- F-I12-04: Trust depends on knowing the person and on the task’s risk;
  the underlying need is confidence that a helper is reliable
  (Constraint, B2, B4)
- Grilling record
  `docs/grilling/2026-12-04-uporto-signin-and-password-requirements.md`
  (decision 9: broaden scope from FEUP to UPorto)

### System operational constraints

### System operational modes and states

The platform has one mode of operation. No peak, degraded or maintenance
mode was elicited.

Each task has a status, set out in Part II (`REQ-SYS-010`): proposed,
while no helper has been accepted; in progress, once a helper is
accepted; and then completed or not completed, depending on whether the
help was given as agreed. A task whose helper cancels goes back to
waiting for a helper (`SCN-007`).

### System operational quality

## User requirements

### Context of use

The users are UPorto students, arranging help around classes,
assignments and internships. A task is usually small and local, such as
a grocery run or moving a few boxes, needed within days and sometimes
the same day, and done in person, often in the home of the student
seeking help. Both sides have limited and changing availability. The two
sides may not know each other, and how far they trust a stranger depends
on what the task puts at risk. A student new to UPorto may have no local
contacts at all. The devices and places from which students use the
platform were not elicited.

#### REQ-STK-001 — A student who asks for help needs to know in time when nobody has offered to help

**Status:** in-validation ·
[\#9](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/9)

**Statement**

A student who asks for help needs to be told if nobody has offered to
help before half of the time until the task has passed, and to be able
to widen the help request then.

**Acceptance criteria**

- A student whose help request has no offer when half of the time
  between publishing it and the start of the task has passed is told so.
- From then on, that student can change the request’s time window or
  show it to all helpers.

**Rationale**

A student who hears nothing back assumes they were ignored and leaves:
AEFEUP joined a platform and heard nothing for two months (W-16). Being
told while there is still time lets them widen the request instead. W-16
(how long a student waits before giving up) stayed open; the team set
the limit at half of the time until the task on 4 Dec. The helper side,
which this requirement used to include, is now \#211 REQ-STK-020.

**Source**

- W-16: AEFEUP joined a platform and heard nothing back for two months
  (Obs ~09:55)
- Team decision, 2026-12-04 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d1-reply-limit)

#### REQ-STK-002 — Seeker and helper need to know what a task involves and when before committing

**Status:** in-validation ·
[\#28](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/28)

**Statement**

Before a helper commits to a task, the seeker and the helper need to
know what the task is, when it happens and roughly how long it takes.

**Acceptance criteria**

- Before a helper can accept a help request, they can see its task
  description, time window and estimated duration, as they are at that
  moment.
- After a helper accepts, the student seeking help and the helper see
  the same task description, time window and estimated duration.
- If the student seeking help changes any of the three after a helper
  accepted, the helper is told and decides again whether to keep the
  task (#59 REQ-SYS-005).

**Rationale**

When the scope is vague, both sides lose time or the task turns out
different from what was agreed (F-I12-02).

**Source**

- W-12: How do students currently agree a task’s scope and timing, and
  what happens on a cancellation? (open question)
- F-I12-02: Vague scope at request time leads to wasted time and
  frustration (Need, B3)

#### REQ-STK-003 — A student who asks for help needs the request to reach helpers who are free at that time

**Status:** in-validation ·
[\#31](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/31)

**Statement**

A student who asks for help needs the request to reach helpers who are
actually free at the time the task happens.

**Acceptance criteria**

- When a student publishes a help request, every helper whose stated
  free times cover its time window is told about it (#214 REQ-SYS-027).
- Those helpers see the request before the requests outside their free
  times (#33 REQ-SYS-003).
- Helpers who have not said when they are free can still see and offer
  on the request.

**Rationale**

Whether a helper can say yes depends on their free time (F-I12-03); a
request seen by people who are never free at that time waits for
nothing.

**Source**

- W-09: How would a helper show when they are available? (open question)
- F-I12-03: Whether a helper says yes depends on free time, distance and
  effort, and last-minute cancellations or same-day needs are hard
  (Constraint, B1, B3)

#### REQ-STK-005 — Students need to confirm the agreed help was completed

**Status:** in-validation ·
[\#67](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/67)

**Statement**

After the agreed task, the student seeking help needs to record whether
the help was provided as agreed. Both students need to see the recorded
outcome.

**Acceptance criteria**

- **Pending confirmation state:** After the agreed task takes place and
  before an outcome is recorded, the exchange remains open (pending
  confirmation) and both students can see that confirmation has not yet
  been submitted.
- **Recording “Completed as agreed”:** The student seeking help can
  record the outcome **Completed as agreed**, closing the exchange.
- **Recording “Not completed as agreed”:** The student seeking help can
  record the outcome **Not completed as agreed**, closing the exchange.
- **Shared visibility:** Once submitted, both the student seeking help
  and the student providing help can see the recorded outcome
  (**Completed as agreed** or **Not completed as agreed**).
- **Decoupled from feedback:** Recording the completion outcome does not
  require submitting feedback; sharing feedback remains optional under
  \#35 (REQ-STK-025).

**Rationale**

Recording whether voluntary peer help was provided as agreed gives both
students clear closure on the exchange and builds a reliable completion
history (validated in Workshop 2 as a key signal for assessing peer
reliability under REQ-STK-008). Separating mandatory outcome recording
from optional feedback keeps closure lightweight for voluntary favours.

**Source**

- [Workshop 2 finding on completion history as a reliability
  signal](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/wiki/Workshop-2-%E2%80%90-Requirements-Validation#resulting-project-changes)
- Team decision, 2026-12-16 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d8-task-closure-needs-a-recorded-outcome)

#### REQ-STK-007 — Students new to UPorto need to get everyday help without an existing friend network

**Status:** in-validation ·
[\#22](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/22)

**Statement**

A student who enrolls at UPorto late or arrives from abroad needs to be
able to request everyday peer help without relying on an existing friend
network.

**Acceptance criteria**

- A student with no contacts on the platform can publish a help request
  that any student providing help can see.
- A student can choose to show that they are new to UPorto.

**Rationale**

Local students usually turn to existing friends for help (W-01), whereas
international and late-arriving students lack local contacts (W-15,
F-I3-04).

**Source**

- W-15: Students who join late or come from abroad may struggle to build
  connections and find help (open question, R11)
- F-I12-06, F-I3-04: Students away from family, recent movers, and
  newcomers lack local networks (contrasting with W-01)
- B1: Enough students need help

#### REQ-STK-008 — Students need to assess a peer’s reliability before committing to a task

**Status:** in-validation ·
[\#75](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/75)

**Statement**

A student seeking or providing help needs to assess a peer’s reliability
before agreeing to a task, especially when it involves personal spaces
or belongings.

**Acceptance criteria**

- Seekers and helpers can inspect relevant reliability information about
  a peer before accepting a task.
- Peers can share feedback after completing a task, while respecting the
  agreed rules for unpaid favours (W-04).

**Rationale**

Tasks in a peer’s home or involving personal belongings carry risks of
damage, theft, or discomfort (W-02). Both seekers and helpers need
visibility into past behaviour and peer feedback to make informed
commitments (W-03, R10). Whether voluntary favours should be rated
remains an open question (W-04).

**Source**

- W-02: For tasks in someone’s home or with their belongings, the seeker
  needs to be able to judge whether a helper is reliable (damage, theft,
  safety) (R4, Obs ~09:53)
- W-03: Reviews, ratings and task history, for both helpers and seekers,
  to assess reliability (R5, R10, Obs ~10:00)
- W-04: Should help given as a favour be rated? (R5, R10, open question)
- F-I12-04: Trust depends on knowing the person and task risk; need for
  confidence that a helper is reliable
- B2, B4

#### REQ-STK-010 — A student whose task is cancelled needs to know in time to make other arrangements

**Status:** proposed ·
[\#109](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/109)

**Statement**

When a task is cancelled after an offer was accepted, the student on the
other side needs to know in time to make other arrangements.

**Acceptance criteria**

- Students seeking help and students providing help that we interview
  confirm that knowing about a cancellation in time is what they need to
  make other arrangements.
- How much notice counts as “in time” (the notice period) is still to be
  set: W-12 asks what happens on a cancellation today.
- A late cancellation carries no penalty, such as an effect on ratings:
  there is no evidence for one, and it would depend on W-04.

**Rationale**

Either side may cancel: the student seeking help or the student
providing help. Helper availability is variable and last-minute
cancellations are hard (F-I12-03), so a student who only finds out when
nobody turns up has no time left to find someone else. Nobody knows yet
what happens on a cancellation today (W-12).

**Source**

- W-12: How do students currently agree a task’s scope and timing, and
  what happens on a cancellation? (open question)
- F-I12-03: Whether a helper says yes depends on free time, distance and
  effort, and last-minute cancellations or same-day needs are hard
  (Constraint, B1, B3)

#### REQ-STK-020 — A student who offers to help needs to know what happened to the offer

**Status:** in-validation ·
[\#211](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/211)

**Statement**

A student who offers to help needs to know what happened to the offer:
accepted, declined, or closed because the help request was filled or
withdrawn.

**Acceptance criteria**

- A student who offered to help can tell, for each of their offers,
  whether it is still pending, was accepted, was declined, or was closed
  because the help request was filled or withdrawn.

**Rationale**

A student who offers to help and hears nothing back assumes they were
ignored and leaves, which is what happened to AEFEUP (W-16). This was
the helper side of \#9 REQ-STK-001, which covered both sides in one
requirement.

**Source**

- W-16: AEFEUP joined a platform and heard nothing back for two months
  (Obs ~09:55)

#### REQ-STK-021 — A student who offers to help needs to be able to say when they are usually free

**Status:** in-validation ·
[\#212](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/212)

**Statement**

A student who offers to help needs to be able to say on which days of
the week, and between which times, they are usually free, and to change
or remove each of those times on its own.

**Acceptance criteria**

- A student who offers to help can say they are usually free on a given
  day of the week between a start time and an end time, and can give
  several such times.
- They can change or remove one of those times without changing the
  others.
- Saying when they are free is optional: a student who says nothing can
  still offer to help.

**Rationale**

Whether a helper can say yes depends on their free time (F-I12-03), so
help requests can only reach helpers who are free at that time (#31
REQ-STK-003) if helpers can say when they are free. W-09 stayed open
after the workshop; the team chose weekly slots on 4 Dec. Saying it
stays optional because W-08 puts requesting help ahead of advertising
availability.

**Source**

- W-09: How would a helper show when they are available? (open question)
- F-I12-03: Whether a helper says yes depends on free time, distance and
  effort (Constraint, B1, B3)
- W-08: Requesting help has priority over advertising availability (why
  this is optional)
- Team decision, 2026-12-04 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d3-weekly-availability-slots)

#### REQ-STK-022 — A student providing help needs to find open requests for the kinds of task they are willing to do

**Status:** in-validation ·
[\#219](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/219)

**Statement**

A student providing help needs to find the open help requests for the
kinds of everyday task they are willing to do.

**Acceptance criteria**

- A student providing help can choose one or more everyday-help
  categories and see only the open requests in those categories.
- A student providing help can go back to seeing all open requests.

**Rationale**

Students providing help are not willing to do every kind of task (W-11).
Without a way to narrow the open requests to the kinds of task they
accept, they spend time reading requests they would never take
(F-I12-02).

**Source**

- W-11: Which tasks count as everyday help (pets, plants)? (open
  question, Obs ~09:45)
- F-I12-02: Vague scope at request time leads to wasted time and
  frustration (Need, B3)

#### REQ-STK-023 — Students new to UPorto need to find active student-association support initiatives

**Status:** in-validation ·
[\#220](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/220)

**Statement**

A student who enrolls at UPorto late or arrives from abroad needs to
find the active support initiatives run by UPorto student associations,
such as AEFEUP’s.

**Acceptance criteria**

- From the platform, a student can reach a list of student-association
  support initiatives.
- The list shows only initiatives that are currently active.
- Each initiative in the list leads to the student association that runs
  it.

**Rationale**

Students new to UPorto lack local contacts who would point them to
existing support (W-15, F-I3-04), and AEFEUP wants its integration and
support initiatives to be easier for these students to reach (R11).

**Source**

- W-15: Students who join late or come from abroad may struggle to build
  connections and find help; AEFEUP is interested in making existing
  support initiatives easier to reach (open question, R11)
- F-I12-06, F-I3-04: Students away from family, recent movers, and
  newcomers lack local networks (contrasting with W-01)

#### REQ-STK-024 — A student providing help needs to find help requests from students new to UPorto

**Status:** in-validation ·
[\#221](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/221)

**Statement**

A student providing help, including student-association volunteers,
needs to find the help requests posted by students who are new to
UPorto.

**Acceptance criteria**

- A student providing help can see only the open requests from students
  who chose to show they are new to UPorto.
- Requests from students who did not choose to show it never appear
  among them.

**Rationale**

Students new to UPorto have no local friends to turn to for everyday
help (W-15, F-I3-04), and AEFEUP wants to support their integration
(R11). Students providing help who want to support newcomers need to
tell these requests apart from the rest.

**Source**

- W-15: Students who join late or come from abroad may struggle to build
  connections and find help; AEFEUP is interested in making existing
  support initiatives easier to reach (open question, R11)
- F-I12-06, F-I3-04: Students away from family, recent movers, and
  newcomers lack local networks (contrasting with W-01)

#### REQ-STK-025 — Students need to share optional feedback after completing a task

**Status:** in-validation ·
[\#35](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/35)

**Statement**

After completing a task, a student needs the option to provide a rating
and written feedback about the other student.

**Acceptance criteria**

- A student can provide feedback about the other participant after the
  task is completed.
- Providing a rating or written feedback is optional.
- The need applies to both the student who sought help and the student
  who provided it.

**Rationale**

Students need to share feedback about reliability while retaining the
choice not to rate informal favours, where ratings may feel
uncomfortable (W-04, R10).

**Source**

- W-03: Reviews, ratings and task history for both helpers and seekers
  (R5, R10, Obs ~10:00)
- W-04: Ratings may feel uncomfortable for voluntary favours; provider
  accepted reviews when paid, less comfortable for favours (R10, Obs
  ~10:00)

#### REQ-STK-026 — Students need to report inappropriate or out-of-scope content

**Status:** in-validation ·
[\#38](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/38)

**Statement**

A student using the platform needs to report requests, offers, or
reviews that are inappropriate, harmful, illegal, or out of scope.

**Acceptance criteria**

- A student can report a request, offer, or review and give a reason for
  the complaint.
- “Out of scope (academic tutoring, coursework completion, commercial
  promotion)” is available as a complaint reason.
- Students need reports to be reviewed by designated community
  moderators.

**Rationale**

Students need a way to raise concerns about content that could make the
platform unsafe or unsuitable for the UPorto student community.
Out-of-scope content includes academic tutoring, coursework completion,
and commercial promotion.

**Source**

- W-07: Moderated by FEUP community members (R8, Obs ~10:03)
- R8: Moderation could be handled by members of the FEUP community.

#### REQ-STK-027 — Students need to review a peer’s past task history and feedback

**Status:** in-validation ·
[\#17](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/17)

**Statement**

Before agreeing to a task, a student needs to review the other student’s
completed task history and available feedback.

**Acceptance criteria**

- The need applies to both students seeking help and students providing
  it.
- A student can learn whether a peer has completed tasks and what
  feedback is available about them.
- The need still applies when a peer has no completed tasks or available
  feedback.

**Rationale**

Tasks in someone’s home or involving personal belongings carry risks of
damage, theft, or discomfort (W-02). Past task history and peer feedback
help students make informed decisions before accepting a commitment
(W-03).

**Source**

- W-02: Seeker needs to judge reliability for home/belongings tasks (R4,
  Obs ~09:53)
- W-03: Reviews, ratings and task history to assess reliability (R5,
  R10, Obs ~10:00)
- F-I12-04: Confidence that the helper is reliable

## Detailed life-cycle concepts of the proposed system

### Operational concept

- **Policies and constraints.** Only current UPorto students take part,
  help is voluntary, and only everyday tasks are eligible; illegal and
  inappropriate content is blocked or removed. These are the policies
  and rules above.
- **The proposed system.** A shared place where a student publishes a
  help request with its task, time and duration; students who are free
  or willing see it, offer to help, and agree the details; both sides
  are told of changes and cancellations; and after the task both confirm
  it and may leave feedback.
- **Modes of operation.** One normal mode, as described under the system
  operational modes and states above.
- **User classes and other personnel.** Generic students, on either side
  of a task; moderators / admins; and the student academic associations,
  which supply their initiatives.
- **Support environment.** UPorto’s single sign-on and enrolment
  records. Who hosts and maintains the platform was not elicited.

### Operational scenarios

#### SCN-001 — A student gets help that fits her week

**Status:** in-validation ·
[\#43](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/43)

**Narrative**

Ana needs help carrying boxes to her new flat on Saturday morning. She
posts what she needs, when, and roughly how long it will take. Helpers
who said they are usually free on Saturday mornings see her request
first. Rui is one of them: he sees exactly what the task involves before
he accepts, and both get the same agreed details. If nobody had offered
to help by half of the time until Saturday morning, Ana would have been
told, and she could have widened her request instead of waiting without
knowing.

**Pre-conditions / triggers**

- Ana needs help with a task at a specific time.
- Rui is a registered helper.

**Steps**

1.  Ana publishes a help request to carry boxes to her new flat on
    Saturday morning, with the task description, the time window and the
    estimated duration (#29 REQ-SYS-002).
2.  The system notifies the helpers whose weekly availability slots
    cover Saturday morning (#214 REQ-SYS-027), Rui among them (#60
    REQ-SYS-006).
3.  Rui opens his list of open help requests and sees Ana’s request
    before the requests outside his free times (#33 REQ-SYS-003).
4.  Rui sees the task description, the time window and the estimated
    duration, and offers to help (#28 REQ-STK-002).
5.  Ana accepts Rui’s offer. The system marks the offer as accepted and
    notifies Rui (#58 REQ-SYS-004).
6.  Ana and Rui both see the same agreed details.

Variation: - 3a. No helper has offered to help by half of the time
between publication and Saturday morning. The system notifies Ana and
offers to change the time window or show the request to all helpers (#10
REQ-SYS-001).

**Post-conditions**

- Ana has a helper who is free at that time and has agreed what the task
  involves.

**Goal satisfied**

\#42 G-003

**Source**

- Goal: \#42 G-003
- Related scenario: \#108 SCN-007 A student providing help cancels the
  night before and the system reopens the help request
- Related scenario: \#158 SCN-009 A hostile actor accepts help requests
  and cancels at the last minute
- Stakeholder requirements: \#9 REQ-STK-001, \#211 REQ-STK-020, \#31
  REQ-STK-003, \#212 REQ-STK-021
- System requirements: \#10 REQ-SYS-001, \#58 REQ-SYS-004, \#33
  REQ-SYS-003, \#214 REQ-SYS-027, \#60 REQ-SYS-006
- Quality requirements: \#223 REQ-QLT-022 (notifications in steps 2, 5
  and 3a)
- Agreeing on the task is detailed in \#30 SCN-008 (under \#141 G-006):
  \#28 REQ-STK-002, \#29 REQ-SYS-002, \#59 REQ-SYS-005
- Source: W-09, W-12, W-16, F-I12-02, F-I12-03
- Replaces the step-by-step scenarios \#11 SCN-301 and \#34 SCN-303 (#30
  SCN-302 was reopened as SCN-008 on 2026-11-28)

#### SCN-004 — A student posts a clearly scoped everyday help request and a helper finds it by category

**Status:** in-validation ·
[\#25](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/25)

**Narrative**

Sofia needs someone to feed her cat and water her plants over the
weekend. When she creates the request, she sees the supported
everyday-help categories alongside the excluded activities, such as
tutoring, so she picks Pet Care and publishes her request without
ambiguity. Inês, who only takes pet and plant tasks, selects those
categories in the list of open requests, finds Sofia’s request with its
Pet Care category and accepts it.

**Pre-conditions / triggers**

- Sofia and Inês are authenticated with their UPorto accounts.
- Sofia needs weekend pet and plant care.

**Steps**

No response

**Post-conditions**

- Sofia’s request is published with a valid everyday-help category.
- Inês has accepted Sofia’s request.

**Goal satisfied**

\#217 G-010

**Source**

- Goal: \#217 G-010
- Stakeholder requirements: \#21 REQ-STK-006, \#219 REQ-STK-022
- System requirements: \#23 REQ-SYS-011, \#73 REQ-SYS-013
- Source: W-11, F-I12-02, F-I3-03

#### SCN-005 — Students assess peer reliability and share feedback after a task

**Status:** in-validation ·
[\#18](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/18)

**Narrative**

Marta needs help carrying furniture inside her apartment. When Tomás
offers to help, Marta checks his profile history and peer reviews to
feel confident about inviting him into her home before accepting. After
they complete the task and confirm completion, both are invited to leave
feedback for each other, updating their platform reputation; if the task
was an informal favour and Marta prefers not to rate it, she can skip
the rating.

**Pre-conditions / triggers**

- Marta has published a help request and Tomás has offered to help.
- Marta and Tomás are registered students.

**Post-conditions**

- Marta has accepted a helper whose reliability she verified.
- Any submitted ratings and reviews are reflected on both peers’
  profiles.

**Goal satisfied**

\#147 G-007

**Source**

- Goal: \#147 G-007
- Stakeholder requirement: \#75 REQ-STK-008
- System requirements: \#17 REQ-SYS-015, \#35 REQ-SYS-016
- Source: W-02, W-03, W-04, R4, R5, R10
- Replaces the step-by-step scenario \#36 SCN-102

#### SCN-006 — Student attempts to post a prohibited task and is blocked

**Status:** in-validation ·
[\#39](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/39)

**Narrative**

Carlos attempts to post a request offering to sell exam solutions or
illegal substances. Automated content checks detect prohibited content,
prevent the listing from being published, inform Carlos why it violates
community guidelines, and record the attempt for community moderation
review.

**Pre-conditions / triggers**

- Carlos is authenticated on the platform and attempts to submit a task
  request.

**Post-conditions**

- The prohibited request is not published.
- The incident is logged for community moderation review.

**Goal satisfied**

\#148 G-008

**Source**

- Goal: \#148 G-008
- Stakeholder requirement: \#76 REQ-STK-009
- System requirements: \#37 REQ-SYS-017, \#38 REQ-SYS-018
- Source: W-07, R8

#### SCN-007 — A student providing help cancels the night before and the system reopens the help request

**Status:** proposed ·
[\#108](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/108)

**Narrative**

On Friday night, Rui cancels his accepted offer in the system. The
system notifies Ana of the cancellation straight away. The system opens
Ana’s help request again. The system shows Ana’s help request to other
students providing help who are free on Saturday morning.

**Pre-conditions / triggers**

- Ana has a help request to carry boxes to her new flat on Saturday
  morning, with an accepted offer from Rui (#43 SCN-001).
- Other students providing help are free on Saturday morning.
- Trigger: On Friday night, Rui cancels his accepted offer.

**Post-conditions**

- Ana has received the cancellation notice from the system.
- Ana’s help request for Saturday morning is open and visible to other
  students providing help who are free on Saturday morning.
- Ana’s help request has no accepted offer.

**Goal satisfied**

\#42 G-003

**Source**

- Goal: \#42 G-003
- Related scenario: \#43 SCN-001 A student gets help that fits her week
- Related scenario: \#158 SCN-009 A hostile actor accepts help requests
  and cancels at the last minute
- Requirements: \#109 REQ-STK-010, \#110 REQ-SYS-019, \#111 REQ-SYS-020
- Source: W-12, F-I12-03

#### SCN-008 — Seeker and helper agree a task’s details before the helper commits

**Status:** in-validation ·
[\#30](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/30)

**Narrative**

Ana needs help moving boxes to her new flat. She posts a help request
with what the task is, when it happens and how long it is expected to
take. Rui sees all three before he accepts, and both get a confirmation
with the same agreed details. If Ana later changes the time, Rui is told
and asked to confirm again.

**Pre-conditions / triggers**

- Ana and Rui are registered users.
- Ana needs help with a task.

**Steps**

1.  Ana posts the help request “Help me carry boxes to my new flat” for
    Saturday 10:00 to 12:00, estimated at 2 hours.
2.  Rui opens the request and sees the description, the time window and
    the estimated duration.
3.  Rui accepts the request.
4.  The system confirms the task to Ana and Rui with the agreed details.

Variation: - 3a. After Rui accepts, Ana changes the time window. The
system notifies Rui and asks him to confirm again.

**Post-conditions**

- Ana and Rui have the same agreed description, time window and duration
  for the task.

**Goal satisfied**

- \#141 G-006

**Source**

- Goal: \#141 G-006
- Requirements: \#28 REQ-STK-002, \#29 REQ-SYS-002, \#59 REQ-SYS-005
- Quality requirements: \#224 REQ-QLT-023 (publishing in step 1)
- Source: W-12, F-I12-02
- See also: \#43 SCN-001 (the high-level scenario of \#42 G-003)

#### SCN-009 — A student accepts help requests and cancels at the last minute

**Status:** proposed ·
[\#158](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/158)

**Narrative**

Bruno offers to help with Ana’s Saturday morning help request. Ana
accepts Bruno’s offer. The system closes Ana’s help request to other
students providing help. Ten minutes before the task starts on Saturday
morning, Bruno cancels his accepted offer. The system notifies Ana of
the cancellation straight away. The system reopens Ana’s help request
for other students providing help. No other student providing help makes
an offer in the remaining ten minutes before the task starts. Ana misses
the Saturday morning task with no time to make other arrangements.

**Pre-conditions / triggers**

- Ana has an open help request to carry boxes to her new flat on
  Saturday morning (#43 SCN-001).
- Bruno is registered on the platform as a student providing help and
  intends to disrupt students seeking help by locking their help
  requests until it is too late to find another helper.
- Other students providing help are free on Saturday morning.
- Trigger: Bruno offers to help with Ana’s help request during \#43
  SCN-001, then cancels ten minutes before the task starts.

**Post-conditions**

- Ana has received the cancellation notice ten minutes before the
  Saturday morning task starts.
- Ana’s help request has no accepted offer when the Saturday morning
  task time arrives.
- Ana has received no help for the Saturday morning task.

**Goal satisfied**

\#42 G-003

**Source**

- Goal: \#42 G-003
- Related scenario: \#43 SCN-001 A student gets help that fits her week
- Related scenario: \#108 SCN-007 A student providing help cancels the
  night before and the system reopens the help request
- Related requirements: \#109 REQ-STK-010, \#110 REQ-SYS-019, \#111
  REQ-SYS-020
- Source: W-12, F-I12-03

#### SCN-010 — A student new to UPorto gets everyday help without local contacts

**Status:** in-validation ·
[\#222](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/222)

**Narrative**

Lukas arrived at FEUP two weeks late and has no local friends yet. After
signing in, he finds the list of active student-association support
initiatives, including AEFEUP’s integration programme, switches on his
“New to UPorto” indicator and posts a Groceries & Errands request for
help carrying his shopping. Inês, who volunteers with AEFEUP, turns on
the “New to UPorto” filter, finds Lukas’s request and accepts it.

**Pre-conditions / triggers**

- Lukas and Inês are authenticated with their UPorto accounts.
- Lukas is newly arrived at FEUP without local contacts and needs help
  carrying groceries.

**Steps**

No response

**Post-conditions**

- Lukas’s request is published and shows “New to UPorto”.
- Inês has accepted Lukas’s request.
- Lukas knows which student-association support initiatives are active.

**Goal satisfied**

\#218 G-011

**Source**

- Goal: \#218 G-011
- Stakeholder requirements: \#22 REQ-STK-007, \#220 REQ-STK-023, \#221
  REQ-STK-024
- System requirements: \#120 REQ-SYS-023, \#24 REQ-SYS-012, \#74
  REQ-SYS-014
- Source: W-15, R11, F-I12-06, F-I3-04
- Split from \#25 SCN-004

### Acquisition concept

The project specifies the platform but does not build it. No acquirer
was identified: whether UPorto, a student association or another party
would commission and build it is open.

### Deployment concept

Not elicited. Since students sign in with UPorto’s single sign-on
(`REQ-SYS-025`), deploying the platform needs UPorto’s agreement to
connect it.

### Support concept

Moderators / admins handle reported and blocked content (`G-008`). Who
answers students’ questions, fixes faults and keeps the list of support
initiatives current was not elicited.

### Retirement concept

Not elicited. How long the platform keeps students’ requests, feedback
and history, and what happens to them when it is retired, is open.

## Project constraints

- **Specification only.** The project is a requirements engineering
  course project, so it ends with this specification; nothing is built,
  and no requirement is implemented or verified against running
  software.
- **Schedule.** The work follows the course’s semester and its delivery
  dates; each delivery is a tagged version of this report.
- **People and cost.** A team of five students, with no budget.
- **Stakeholder access.** Stakeholders were simulated by chatbots
  (interviews) or played by students from other groups (workshops), so
  the findings are hypotheses to test with real students. Requirements
  are approved by an internal team review, as described in the
  [Process](Report-2-Process#process).

# References

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-iso29148" class="csl-entry">

ISO/IEC/IEEE. 2018. *Systems and Software Engineering — Life Cycle
Processes — Requirements Engineering*. ISO/IEC/IEEE 29148:2018.
International Organization for Standardization.

</div>

</div>
