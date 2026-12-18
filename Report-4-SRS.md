# Part II: Software Requirements Specification (SRS)

<!-- Outline: ISO/IEC/IEEE 29148:2018 Figure 8, as in the srs-generator template. Each `items:` marker is replaced at build time by the open issues whose Project 24 `Spec Section` is that option; see report/README.md. -->

## Introduction

### Purpose

This part specifies the software of the Local Service & Errand Helper
Network: what it must do, and how well, so that the stakeholder
requirements of [Part
I](Report-3-StRS#part-i-stakeholder-requirements-specification-strs) are met. It is
the basis for designing and verifying the software.

There is no system requirements specification (SyRS): the standard notes
one would typically state the interfaces between a larger system and its
software ([ISO/IEC/IEEE 2018, sec. 8.5.1](#ref-iso29148), p. 56), but
the platform is software only, so a SyRS would repeat this SRS.

### Scope

The software product is the **Local Service & Errand Helper Network**, a
platform for UPorto students. It lets a student publish a help request
for an everyday task, lets other students find requests that fit their
availability and the kinds of task they are willing to do, and supports
offering help, agreeing the task, cancelling, confirming completion and
leaving feedback. It admits only students currently enrolled at UPorto,
blocks illegal and inappropriate content, and lists the active support
initiatives of the student associations.

Its application is voluntary peer help: students get timely help from a
peer who is free (`G-003`), agree what a task involves before committing
(`G-006`), can judge whether a peer is reliable (`G-007`), and deal only
with legal and appropriate requests (`G-008`) in an environment they can
trust (`G-005`); and students new to UPorto are not left out (`G-004`,
`G-011`). Together these serve `G-001`, in Part I.

### Product overview

#### Product perspective

The platform is a new, self-contained product. It replaces no existing
system; students now arrange help in WhatsApp groups, which stay
available to them. It is not part of a larger system, so no system
specification allocates requirements to it.

It depends on two UPorto services: the single sign-on, through which
every user signs in (`REQ-SYS-025`), and the record of who is currently
enrolled (`REQ-SYS-028`). It notifies students of new requests, offers,
changes and cancellations; the channel for those notifications is not
yet specified. The user, hardware and communications interfaces, the
memory limits and the site adaptation are not yet specified, and no
interface requirement exists yet.

#### Product functions

The software’s major functions, with the operational scenarios of Part I
that show them:

- **Help requests:** publish a request with its category, description,
  time window and duration, and reject one that lacks them (`SCN-004`,
  `SCN-008`).
- **Matching:** store each helper’s weekly availability, list first the
  requests that fit it, filter by category or by the “New to UPorto”
  indicator, and notify helpers whose availability covers a new request
  (`SCN-001`, `SCN-004`, `SCN-010`).
- **Offers and agreement:** track each offer’s state, notify the helper
  when it changes, and ask the helper to confirm again when an accepted
  request changes (`SCN-008`).
- **Cancellation:** tell the other side at once, and reopen a request
  whose helper cancelled (`SCN-007`, `SCN-009`).
- **Timeliness:** warn the student seeking help when a request still has
  no offer halfway to the task (`SCN-001`).
- **Completion:** record whether each task was completed (`SCN-005`).
- **Moderation:** block illegal or inappropriate requests and offers
  (`SCN-006`).
- **Access:** sign in through UPorto’s single sign-on, and admit only
  students currently enrolled.
- **Support initiatives:** show students the student associations’
  active initiatives (`SCN-010`).

#### User characteristics

- **Generic students** are UPorto students of any faculty and year,
  including exchange students. They use the platform occasionally,
  around a busy timetable, and some use it for the first time with
  nobody to show them how; hence a usability requirement on how fast a
  first-time student publishes a request (`REQ-QLT-023`). Students new
  to UPorto may know nobody locally, hence the “New to UPorto”
  indicator.
- **Moderators / admins** act on blocked and reported content; their
  training and number were not elicited.

#### Limitations

- **Regulation:** the software handles students’ personal data, so EU
  data protection law applies, although no requirement addresses it yet;
  and it must keep illegal content off the platform.
- **Interfaces to other applications:** sign-in and enrolment status
  depend on UPorto’s services, whose protocol for this application is
  not yet confirmed.
- **Safety and security:** tasks happen in person, sometimes in a
  student’s home, so whom a student meets matters; this is why only
  enrolled students take part and why reliability can be judged before
  committing.
- **Criticality:** the application is not safety-critical: when it
  fails, students fall back on the channels they use today.

### Definitions

The definitions and acronyms of [Part
I](Report-3-StRS#part-i-stakeholder-requirements-specification-strs) apply. As there,
*service availability* is the platform being up and usable when a
student needs it, and *availability* alone is when a student is free to
give or receive help.

## References

- ISO/IEC/IEEE 29148:2018, whose example SRS outline this part follows
  ([ISO/IEC/IEEE 2018, fig. 8](#ref-iso29148), p. 56).
- [Part I](Report-3-StRS#part-i-stakeholder-requirements-specification-strs), the
  StRS, whose stakeholder requirements each system and quality
  requirement derives from.
- The issues on the [requirements
  board](https://github.com/orgs/FEUP-MESW0002/projects/24), each item’s
  single source of truth.

## Requirements

### Functions

#### REQ-SYS-001 — Notify the seeker when a help request has no offer halfway to the task

**Status:** in-validation ·
[\#10](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/10)

**Statement**

When half of the time between a help request’s publication and the start
of its time window has passed and the request has no offer, the system
shall send the student seeking help a notification offering two actions:
change the request’s time window, or show the request to all helpers.

**Acceptance criteria**

- When half of the time between a help request’s publication and the
  start of its time window has passed and the request has no offer, the
  student seeking help receives one notification.
- Example: a help request published on Monday at 10:00 for Wednesday at
  10:00 with no offer triggers the notification on Tuesday at 10:00.
- No notification is sent if the request has at least one offer by then.
- From the notification, the student seeking help can change the
  request’s time window or show the request to all helpers.

**Rationale**

A student who hears nothing back assumes the request was ignored and
gives up (W-16). Telling them while half of the time is still left gives
the request another chance. W-16 stayed open; the team set the limit on
4 Dec.

**Source**

- W-16: AEFEUP joined a platform and heard nothing back for two months
  (Obs ~09:55)
- Team decision, 2026-12-04 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d1-reply-limit)

#### REQ-SYS-002 — Reject a help request without a description, time window or duration

**Status:** in-validation ·
[\#29](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/29)

**Statement**

The system shall reject publication of a help request that lacks a task
description, a date or time window, or an estimated duration.

**Acceptance criteria**

- A help request that lacks a task description, a date or time window,
  or an estimated duration cannot be published, and the student seeking
  help is told which field is missing.
- A help request with all three can be published.

**Rationale**

When the scope is vague, the helper has to ask and both sides lose time,
or the task turns out different from what was agreed (F-I12-02). Making
what, when and how long part of the request puts them in front of the
helper before they commit.

**Source**

- W-12: How do students currently agree a task’s scope and timing? (open
  question)
- F-I12-02: Vague scope at request time leads to wasted time and
  frustration (Need, B3)

#### REQ-SYS-003 — List the help requests that fit a helper’s availability first

**Status:** in-validation ·
[\#33](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/33)

**Statement**

When a helper views open help requests, the system shall list the
requests whose time window falls within one of the helper’s availability
slots before the other requests.

**Acceptance criteria**

- A time window falls within a slot when it is on the slot’s day of the
  week, starts at or after the slot’s start time and ends at or before
  the slot’s end time.
- In a helper’s list of open help requests, every request whose time
  window falls within one of their slots comes before every request that
  doesn’t.
- A helper who has no slots still sees every open help request.

**Rationale**

Whether a helper can say yes depends on their free time (F-I12-03), so a
help request listed first to helpers who are free at that time is more
likely to get a reply. W-08 puts requesting help ahead of advertising
availability, so helpers without slots still see everything. The team
decided on 4 Dec to both list these requests first and notify the
helpers (#214 REQ-SYS-027).

**Source**

- W-09: How would a helper show when they are available? (open question)
- F-I12-03: Helper availability depends on free time, distance and
  effort; same-day help cannot be assumed (Constraint, B1, B3)
- W-08: Requesting help has priority over advertising availability (why
  this is optional)
- Team decision, 2026-12-04 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d2-helpers-free-at-the-time-are-listed-first-and-notified)

#### REQ-SYS-004 — Track each offer’s state and notify the helper when it changes

**Status:** in-validation ·
[\#58](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/58)

**Statement**

The system shall keep each offer in one of the states pending, accepted,
declined or closed, and shall notify the student who made the offer
whenever the state changes.

**Acceptance criteria**

- A helper who offered receives a notification when the seeker accepts
  or declines their offer.
- If the request is filled by another helper or withdrawn, every helper
  who offered is notified.
- A helper can see the current status of each offer they made (pending,
  accepted, declined, closed).

**Rationale**

A student who offers to help needs to know what happened to the offer
(#211 REQ-STK-020). A helper who offers and hears nothing back assumes
they were ignored and leaves, which is what happened to AEFEUP (W-16).

**Source**

- W-16: AEFEUP joined a platform and heard nothing back for two months
  (Obs ~09:55)

#### REQ-SYS-005 — Ask the helper to confirm again when an accepted request changes

**Status:** in-validation ·
[\#59](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/59)

**Statement**

If the student seeking help changes the task description, time window or
estimated duration after a helper has accepted, the system shall notify
the helper and shall keep the task assigned to the helper only if the
helper confirms the new details within 25% of the time between the
change and the start of the task.

**Acceptance criteria**

- Changing the task description, time window or estimated duration of an
  accepted help request notifies the helper.
- The task stays assigned to the helper only if they confirm the new
  details within 25% of the time between the change and the start of the
  task.
- Example: a change made on Monday at 12:00 to a task starting on
  Thursday at 12:00 must be confirmed by Monday at 18:00.
- If the helper does not confirm within that time, the student seeking
  help is told and the help request is open to other helpers again.
- The three fields follow \#29 REQ-SYS-002.

**Rationale**

A helper commits to what they saw when accepting (REQ-STK-002). If the
task changes afterwards without the helper agreeing, the task no longer
matches what was agreed (F-I12-02).

**Source**

- F-I12-02: Vague scope at request time leads to wasted time and
  frustration (Need, B3)
- F-I12-03: Last-minute cancellations and same-day needs are hard
  (Constraint, B1, B3)
- Team decision, 2026-12-04 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d4-confirmation-limit-after-a-change)

#### REQ-SYS-011 — Require seekers to select an everyday-help category when creating a request

**Status:** in-validation ·
[\#23](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/23)

**Statement**

When creating a help request, the system shall require the seeker to
select a predefined everyday-help category.

**Acceptance criteria**

- The request creation form provides a mandatory selector with
  predefined everyday-help categories (Pet Care, Home & Plants,
  Groceries & Errands, and Moving Help).
- The system prevents publishing a request if no category is selected.

**Rationale**

Seekers and helpers need clear task boundaries before committing (#21
REQ-STK-006). Requiring a predefined category upfront prevents
out-of-scope requests (W-11) and reduces wasted time from vague scope
(F-I12-02).

**Source**

- W-11: Which tasks count as everyday help (pets, plants)? (Obs ~09:45)
- F-I12-02, F-I3-03
- [Workshop
  scope](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/wiki/Workshop-1-%E2%80%90-Requirements-Elicitation#workshop-scope)

#### REQ-SYS-012 — Show students only the support initiatives marked as active

**Status:** in-validation ·
[\#24](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/24)

**Statement**

The system shall store each student-association support initiative with
an “active” flag set by a platform maintainer, and shall show students
only the initiatives marked as active.

**Acceptance criteria**

- An initiative marked as active appears in the list shown to students;
  an initiative not marked as active does not.
- Each listed initiative links to the page of the student association
  that runs it.
- Only a platform maintainer can change an initiative’s “active” flag.

**Rationale**

Students new to UPorto need to find the support initiatives that are
actually running (#220 REQ-STK-023, W-15), and AEFEUP wants its
initiatives to be easier to reach (R11).

**Source**

- W-15: Late-arriving or foreign students struggling to find help;
  AEFEUP support initiatives (R11)
- F-I12-06, F-I3-04, W-01, B1

#### REQ-SYS-013 — List only open help requests in the categories a helper selects

**Status:** in-validation ·
[\#73](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/73)

**Statement**

When a student providing help selects one or more everyday-help
categories, the system shall list only the open help requests in the
selected categories.

**Acceptance criteria**

- With no category selected, all open requests are listed.
- With one or more categories selected, only the open requests in those
  categories are listed.
- Clearing the selection lists all open requests again.

**Rationale**

Students providing help need to find the requests for the kinds of task
they are willing to do (#219 REQ-STK-022, W-11) without reading requests
they would never take (F-I12-02).

**Source**

- W-11: Which tasks count as everyday help (pets, plants)? (Obs ~09:45)
- F-I12-02

#### REQ-SYS-014 — List only requests by students with the “New to UPorto” indicator on

**Status:** in-validation ·
[\#74](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/74)

**Statement**

When the “New to UPorto” filter is on, the system shall list only the
open help requests by students whose “New to UPorto” indicator is on.

**Acceptance criteria**

- The filter is off by default and all open requests are listed.
- With the filter on, only open requests by students whose indicator is
  on are listed.
- A request by a student whose indicator is off never appears with the
  filter on.

**Rationale**

Students providing help, including student-association volunteers, need
to find requests from students new to UPorto (#221 REQ-STK-024, W-15,
R11).

**Source**

- W-15: Students who join late or come from abroad may struggle to build
  connections and find help; AEFEUP is interested in making existing
  support initiatives easier to reach (open question, R11)
- F-I12-06, F-I3-04: Newcomers and international students lack local
  networks (contrasting with W-01)

#### REQ-SYS-017 — Prevent publication of illegal or inappropriate task requests and offers

**Status:** approved ·
[\#37](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/37)

**Statement**

When a student submits a help request or offer, the system shall check
it against the prohibited-content rules below and block publication if
any rule applies.

**Acceptance criteria**

- A help request or offer involving the sale of illegal substances is
  blocked before publication.
- A help request or offer involving exam solutions for academic
  misconduct is blocked before publication.
- An ordinary request or offer for help moving furniture passes these
  moderation checks when neither rule applies.
- For each blocked submission, the author is told which rule triggered
  the block, and the system records the blocked submission and the
  triggering rule for community moderation review.

**Rationale**

Allowing unfiltered postings introduces liability, safety risks, and
potential misuse for illegal services or academic misconduct (W-07, R8).

**Source**

- W-07: Filters against illegal or inappropriate requests and offers
  (R8, Obs ~10:03)
- R8: Filters should prevent illegal or inappropriate activities from
  being requested or offered.
- Team decision: initial prohibited-content rules.

#### REQ-SYS-019 — Tell the other side straight away when a task is cancelled

**Status:** proposed ·
[\#110](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/110)

**Statement**

When the student seeking help or the student providing help cancels a
task after an offer was accepted, the system shall notify the other
student as soon as the cancellation is made.

**Acceptance criteria**

- Both the student seeking help and the student providing help can
  cancel a task after an offer was accepted.
- When one of them cancels, the other receives a notification as soon as
  the cancellation is made, saying which help request was cancelled and
  by whom.
- The notification is sent however close to the task the cancellation is
  made.
- Cancelling has no other effect on the student who cancels: no penalty
  and no effect on ratings.
- The notice period (how long before the task a cancellation still
  leaves the other side time to make other arrangements) is still to be
  set (W-12). This requirement only covers telling the other side
  straight away.

**Rationale**

The sooner the other student knows, the more time they have to make
other arrangements (REQ-STK-010). A student who only finds out when
nobody turns up has no time left at all (F-I12-03).

**Source**

- W-12: How do students currently agree a task’s scope and timing, and
  what happens on a cancellation? (open question)
- F-I12-03: Whether a helper says yes depends on free time, distance and
  effort, and last-minute cancellations or same-day needs are hard
  (Constraint, B1, B3)

#### REQ-SYS-020 — Open a help request again when the student providing help cancels

**Status:** proposed ·
[\#111](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/111)

**Statement**

When the student providing help cancels a task after their offer was
accepted, the system shall open the help request again to other helpers
and notify every helper who offered on it before.

**Acceptance criteria**

- When the student providing help cancels, the help request is shown
  again to other helpers, first to those free at its time as \#33
  REQ-SYS-003 does, unless its time has already passed.
- Every other helper who offered on the help request before receives a
  notification that it is open again.
- The help request keeps what it said (what, when and how long); the
  student seeking help does not have to post it again.
- When the student seeking help cancels, the help request is not opened
  again.

**Rationale**

Opening the help request again gives the student seeking help a chance
to find someone else in time without posting it again (REQ-STK-010).
Helpers who offered before were interested and may still be free, so
they are told it is open again. Whether someone takes it in time is
uncertain (#108 SCN-007).

**Source**

- W-12: How do students currently agree a task’s scope and timing, and
  what happens on a cancellation? (open question)
- F-I12-03: Whether a helper says yes depends on free time, distance and
  effort, and last-minute cancellations or same-day needs are hard
  (Constraint, B1, B3)

#### REQ-SYS-027 — Notify helpers whose availability covers a newly published help request

**Status:** in-validation ·
[\#214](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/214)

**Statement**

When a help request is published, the system shall notify every helper
whose availability slots cover the request’s time window.

**Acceptance criteria**

- A slot covers a time window when it is on the same day of the week and
  the window starts at or after the slot’s start time and ends at or
  before the slot’s end time.
- When a help request is published, every helper with at least one slot
  covering its time window receives one notification for it.
- Helpers with no covering slot, or with no slots at all, receive no
  notification for it.
- The notification opens the help request.

**Rationale**

A helper who is free at that time is more likely to say yes (F-I12-03).
Notifying them when the request is published reaches them without
waiting for them to open the list, where \#33 REQ-SYS-003 already puts
the request first. The team decided on 4 Dec to do both.

**Source**

- W-09: How would a helper show when they are available? (open question)
- F-I12-03: Whether a helper says yes depends on free time, distance and
  effort (Constraint, B1, B3)
- Team decision, 2026-12-04 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d2-helpers-free-at-the-time-are-listed-first-and-notified)

#### REQ-SYS-029 — Route appeals of blocked submissions to a community moderator

**Status:** approved ·
[\#292](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/292)

**Statement**

When a student appeals the decision to block their help request or
offer, the system shall make the appeal, the blocked submission, and the
original blocking reason available to a designated community moderator
for review.

**Acceptance criteria**

- The author of a blocked help request or offer can submit an appeal for
  that submission.
- After the appeal is submitted, a designated community moderator can
  see the appeal, the blocked submission, and the original blocking
  reason together.
- The blocked submission stays unpublished when an appeal is submitted.

**Rationale**

A student whose submission may have been blocked in error needs a way to
ask a moderator to review the decision.

**Source**

- W-07 (R8) supports community moderation.
- Appeal behavior carried over from \#37 and split out following [Nádia
  Silva’s internal
  review](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/37#issuecomment-7804456362).
- Team decision: appeals split out of \#37 REQ-SYS-017 during internal
  review.

### Performance requirements

#### REQ-QLT-022 — Deliver help notifications within the notification delay limit

**Status:** in-validation ·
[\#223](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/223)

**Statement**

The system shall deliver each notification required by \#10 REQ-SYS-001,
\#58 REQ-SYS-004 and \#214 REQ-SYS-027 within the notification delay
limit of the event that triggers it, in at least 95% of cases. The
notification delay limit is 1 minute.

**Acceptance criteria**

- In a test with at least 100 triggering events of each of \#10, \#58
  and \#214, at least 95% of the notifications reach the recipient
  within 1 minute of the event.
- The notification delay limit is one named parameter, stated once.

**Rationale**

A student who hears nothing back assumes they were ignored and leaves
(W-16), and a helper decides on a request by their free time (F-I12-03),
so a late notification loses the help it was meant to bring. The time
limits already set (half of the time before the task in \#10, 25% in
\#59) only work if the notifications that start them arrive promptly.

**Source**

- W-16: AEFEUP joined a platform and heard nothing back for two months
  (Obs ~09:55)
- F-I12-03: Whether a helper says yes depends on free time, distance and
  effort (Constraint, B1, B3)
- Team decision, 2026-12-08 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d6-notification-delay-limit)

### Usability requirements

#### REQ-QLT-023 — A first-time student publishes a help request within the publishing time limit

**Status:** in-validation ·
[\#224](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/224)

**Statement**

A student who has not used the platform before shall be able to publish
a help request with its task description, time window and estimated
duration within the publishing time limit, and at least 9 out of 10 such
students shall succeed. The publishing time limit is 2 minutes.

**Acceptance criteria**

- In a usability test with at least 10 students who have not used the
  platform, at least 9 publish a help request with a task description, a
  time window and an estimated duration within 2 minutes, without help.
- The publishing time limit is one named parameter, stated once.

**Rationale**

Requesting help is the platform’s main purpose (W-08), and a clear
request avoids wasted time (F-I12-02), but only if stating the three
details (#29 REQ-SYS-002) is quick enough that students do it instead of
posting vaguely elsewhere. Replaces, with a source of our own, the idea
of the rejected \#186 REQ-QLT-011 (first-time onboarding).

**Source**

- F-I12-02: Vague scope at request time leads to wasted time and
  frustration (Need, B3)
- W-08: Give requesting help priority over advertising availability (R9)
- Team decision, 2026-12-08 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d7-publishing-time-limit)

### Interface requirements

### Logical database requirements

#### REQ-SYS-006 — Store each helper’s weekly availability slots

**Status:** in-validation ·
[\#60](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/60)

**Statement**

The system shall store, for each helper, zero or more weekly
availability slots, each made of a day of the week, a start time and an
end time, and shall accept the addition, change or removal of each slot
by that helper at any time.

**Acceptance criteria**

- Each slot has exactly one day of the week, a start time and an end
  time, with the start time before the end time.
- A helper can add a slot, and edit or remove one slot without changing
  their other slots.
- Slots are optional; a helper can use the platform without any.
- A helper who has no slots still sees every help request.

**Rationale**

Help requests can only reach helpers who are free at that time (#31
REQ-STK-003) if helpers can say when they are free (#212 REQ-STK-021).
W-09 stayed open; the team chose weekly slots on 4 Dec. Slots stay
optional because W-08 puts requesting help ahead of advertising
availability.

**Source**

- W-09: How would a helper show when they are available? (open question)
- W-08: Requesting help has priority over advertising availability (why
  this is optional)
- F-I12-03: Whether a helper says yes depends on free time, distance and
  effort (Constraint, B1, B3)
- Team decision, 2026-12-04 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d3-weekly-availability-slots)

#### REQ-SYS-010 — Each task has a completion status

**Status:** approved ·
[\#71](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/71)

**Statement**

The system shall record the outcome submitted by the student seeking
help for an agreed task (either **Completed as agreed** or **Not
completed as agreed**) and display it to both participating students.

**Acceptance criteria**

- **Before outcome submission:** For an agreed task that has not been
  cancelled, both the student seeking help and the student providing
  help see that no completion outcome has been recorded yet (pending
  confirmation).
- **Submitting “Completed as agreed”:** When the student seeking help
  submits the outcome **Completed as agreed**, the system records this
  outcome and displays **Completed as agreed** to both participating
  students.
- **Submitting “Not completed as agreed”:** When the student seeking
  help submits the outcome **Not completed as agreed**, the system
  records this outcome and displays **Not completed as agreed** to both
  participating students.
- **Immutability / finality:** Once an outcome is recorded, both
  students can view the final outcome on the task record.
- **Separation from cancellations:** If an agreed task is cancelled
  (handled under \#110 / REQ-SYS-019 and \#111 / REQ-SYS-020), the task
  is marked as cancelled rather than recording a **Not completed as
  agreed** outcome, and no completion outcome submission is required.

**Rationale**

Recording whether an agreed task was completed as expected provides
transparent closure for both the requester and the helper and builds a
reliable completion history (validated in Workshop 2 as a key signal for
assessing peer reliability). Keeping post-task outcomes distinct from
cancellations ensures accurate reliability records.

**Source**

- W-02: For tasks in someone’s home or with their belongings, the seeker
  needs to be able to judge whether a helper is reliable (damage, theft,
  safety) (R4, Obs ~09:53)
- W-03: Reviews, ratings and task history, for both helpers and seekers,
  to assess reliability (R5, R10, Obs ~10:00)
- Team decision, 2026-12-16 (value not validated with stakeholders):
  [Team decisions on values not validated with
  stakeholders](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/meetings/2026-12-16-team-decisions-on-values.md#d8-task-closure-needs-a-recorded-outcome)

#### REQ-SYS-023 — Store an optional “New to UPorto” indicator for each student, off by default

**Status:** in-validation ·
[\#120](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/120)

**Statement**

The system shall store a “New to UPorto” indicator for each student, off
by default, that only that student can switch on or off.

**Acceptance criteria**

- A new account has the indicator off.
- While the indicator is on, the student’s published requests show “New
  to UPorto”.
- While the indicator is off, no newcomer indicator appears on the
  student’s profile or requests.
- No other user can change a student’s indicator.

**Rationale**

Students new to UPorto lack local friend networks (#22 REQ-STK-007,
W-15, F-I3-04). Letting them choose to show it lowers barriers to peer
help without forcing disclosure.

**Source**

- W-15: Late-arriving or foreign students struggling to build
  connections and find help
- F-I12-06, F-I3-04

### Design constraints

### Standards compliance

### Software system attributes

#### Reliability

#### Service availability

#### Security

##### REQ-SYS-025 — Authenticate all users exclusively via UPorto single sign-on

**Status:** proposed ·
[\#196](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/196)

**Statement**

The system shall authenticate all users — students, community
moderators, and administrators — exclusively via University of Porto
(UPorto) single sign-on, and shall not store or verify local passwords.

**Acceptance criteria**

- Signing in redirects users to UPorto single sign-on and establishes a
  platform session only after a valid institutional authentication
  assertion is verified.
- No local registration, password sign-in, password reset, or password
  change flows exist for any user role (including moderators and
  administrators).
- The platform database does not store user passwords or password
  hashes.
- Unauthenticated users cannot access protected platform actions without
  completing UPorto sign-on.

**Rationale**

Using UPorto federated single sign-on provides institutional
verification of student enrolment (#114 REQ-STK-011, \#115 REQ-SYS-028)
without requiring the platform to manage or secure local user
credentials. Requiring every role to sign in through UPorto SSO
eliminates local password storage and verification surfaces, superseding
the local password requirements (#179 REQ-QLT-005 through \#183
REQ-QLT-009).

**Source**

- \#114 REQ-STK-011: A student needs everyone they deal with on the
  platform to be currently enrolled at UPorto
- \#115 REQ-SYS-028: Restrict participation to people currently enrolled
  at UPorto
- Grilling record
  `docs/grilling/2026-12-04-uporto-signin-and-password-requirements.md`
  (decisions 1, 5)

##### REQ-SYS-028 — Restrict participation to people currently enrolled at UPorto

**Status:** proposed ·
[\#115](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/115)

**Statement**

The system shall allow only people currently enrolled at the University
of Porto (UPorto) to take part, and shall stop a person from taking part
once they are no longer enrolled.

**Acceptance criteria**

- A person who is not currently enrolled at UPorto is turned away: they
  cannot seek help, offer help or contact anyone on the platform.
- An exchange student currently enrolled at UPorto can take part like
  any other student.
- A person whose enrolment ends can no longer seek help, offer help or
  contact anyone on the platform. How soon after their enrolment ends is
  still to be set.
- This requirement does not set the method of checking enrolment (see
  \#196 REQ-SYS-025 for the chosen authentication mechanism).

**Rationale**

Students need everyone they deal with on the platform to be currently
enrolled at UPorto (#114 REQ-STK-011). Checking enrolment only once,
when someone joins, would let people keep taking part after they leave
UPorto, so the system requirement also covers revoking participation at
the end of enrolment. This requirement defines the eligibility and
access rule (what the system allows and blocks) while staying decoupled
from the chosen authentication mechanism (#196 REQ-SYS-025).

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
- Team decision, 2026-12-04 (value not validated with stakeholders):
  [Grilling record: UPorto sign-in, password requirements, and UPorto
  student
  scope](https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/blob/main/docs/grilling/2026-12-04-uporto-signin-and-password-requirements.md)

#### Maintainability

#### Portability

#### Other attributes

### Supporting information

The background to these requirements, the problem they address and the
elicitation they came from, is in the [Process](Report-2-Process#process), in Part I and
in the [interview records](Report-5-Appendices#interview-records). That information
explains the requirements but is not part of them; only the system and
quality requirements in this part are.

## Verification

Each system and quality requirement states its acceptance criteria on
its issue, and these are the conditions for verifying it. The intended
method is test for functions, and measurement of the stated limit for
performance and usability requirements, such as the notification delay
(`REQ-QLT-022`) or a first-time student’s publishing time
(`REQ-QLT-023`). A requirement is done only once its verification
evidence is linked, as the Definition of Done in the [Process](Report-2-Process#process)
requires. The platform is not built in this project, so no requirement
has been verified yet.

# References

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-iso29148" class="csl-entry">

ISO/IEC/IEEE. 2018. *Systems and Software Engineering — Life Cycle
Processes — Requirements Engineering*. ISO/IEC/IEEE 29148:2018.
International Organization for Standardization.

</div>

</div>
