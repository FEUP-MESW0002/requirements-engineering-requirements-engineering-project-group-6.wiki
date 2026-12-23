# Part II: Software Requirements Specification (SRS)

<!-- Outline: ISO/IEC/IEEE 29148:2018 Figure 8, as in the srs-generator template. Each `items:` marker is replaced at build time by the open issues whose Project 24 `Spec Section` is that option, each showing its statement; add `| show: <parts>` (or `| show: all`) to choose the parts, listed by `python3 scripts/report-items.py --parts`. See report/README.md. -->

## Introduction

### Purpose

This part specifies the software of PeerUP: what it must do, and how
well, so that the stakeholder requirements of [Part
I](Report-3-StRS#part-i-stakeholder-requirements-specification-strs) are met. It is
the basis for designing and verifying the software.

There is no system requirements specification (SyRS): the standard notes
one would typically state the interfaces between a larger system and its
software ([ISO/IEC/IEEE 2018, sec. 8.5.1](#ref-iso29148), p. 56), but
the platform is software only, so a SyRS would repeat this SRS.

### Scope

The software product is **PeerUP**, a local service and errand helper
network: a platform for UPorto students. It lets a student publish a
help request for an everyday task, lets other students find requests
that fit their availability and the kinds of task they are willing to
do, and supports offering help, agreeing the task, cancelling,
confirming completion and leaving feedback. It admits only students
currently enrolled at UPorto, blocks illegal and inappropriate content,
and lists the active support initiatives of the student associations.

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
enrolled (`REQ-SYS-028`, `REQ-QLT-024`). It notifies students of new
requests, offers, changes and cancellations; the channel for those
notifications is not yet specified. The hardware and communications
interfaces, the memory limits and the site adaptation are not yet
specified, and no interface requirement exists yet.

**User interfaces.** Students and moderators use the platform through
web pages in a browser, mostly on their phones. A student signs in on
UPorto’s single sign-on page and then uses the platform’s pages to
publish help requests, browse and filter open help requests, offer help,
agree, cancel and confirm tasks, and leave feedback. Moderators use
pages for blocked and reported content. The pages follow one set of
rules for how they are built and operated: WCAG 2.1 Level AA, which a
usability requirement makes binding (`REQ-QLT-036`). The core journeys
are offered in Portuguese and English (`REQ-QLT-028`). The layout and
visual style of the pages are not yet specified.

**Software interfaces.** The platform needs no software on the student’s
device other than a web browser. It requires the following software
products, with no mnemonic or specification number:

| Name              | Version                            | Source |
|-------------------|------------------------------------|--------|
| Safari on iOS     | current and previous major version | Apple  |
| Chrome on Android | current and previous major version | Google |

29148 notes that it is “rarely feasible to require a specific version”
of such software ([ISO/IEC/IEEE 2018, sec. 9.6.4](#ref-iso29148),
p. 69), so versions are counted back from the current one. Each browser
displays the platform’s pages and passes the student’s input back to the
platform. The interface is web content (HTML, CSS and JavaScript) as
each browser’s maker documents it. A portability requirement makes the
browsers binding (`REQ-QLT-035`).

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

#### Assumptions and dependencies

If any of these changes, the requirements that depend on it must be
reviewed.

- UPorto agrees to connect the platform to its single sign-on
  (`REQ-SYS-025`).
- UPorto tells the platform who is currently enrolled and when an
  enrolment ends (`REQ-SYS-028`, `REQ-QLT-024`).
- Enough community moderators are available to decide on reports within
  the moderation time limit (`REQ-QLT-027`).
- Student associations supply their support initiatives, and a moderator
  keeps the active ones up to date (`REQ-SYS-012`, `REQ-QLT-030`).
- Tasks are carried out in person, outside the platform.
- The needs come from simulated and role-played stakeholders, so real
  students may change them.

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

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/10"
id="req-sys-001">REQ-SYS-001</a>** When half of the time between an open
help request’s publication and the start of its time window has passed
and the request has no pending offer, the system shall notify the
student seeking help that the request has no pending offer.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/29"
id="req-sys-002">REQ-SYS-002</a>** The system shall reject publication
of a help request that lacks a task description, a time window or an
estimated duration.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/33"
id="req-sys-003">REQ-SYS-003</a>** When a helper views open help
requests, the system shall list the requests whose time window falls
within one of the helper’s availability slots before the other requests.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/58"
id="req-sys-004">REQ-SYS-004</a>** The system shall keep each offer in
one of the states pending, accepted, declined or closed, and shall
notify the student who made the offer whenever the state changes, naming
the help request and the new state. A pending offer becomes closed when
another offer on the help request is accepted, the request is withdrawn,
or its time window starts.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/59"
id="req-sys-005">REQ-SYS-005</a>** If the student seeking help changes
the task description, time window or estimated duration after accepting
an offer, the system shall notify the student whose offer was accepted
and shall keep the task assigned to that student only if they confirm
the new details within 25% of the time between the change and the start
of the help request’s time window, as it is after the change.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/23"
id="req-sys-011">REQ-SYS-011</a>** When creating a help request, the
system shall require the seeker to select a predefined everyday-help
category.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/24"
id="req-sys-012">REQ-SYS-012</a>** The system shall show students only
the student-association support initiatives that a moderator has marked
as active.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/73"
id="req-sys-013">REQ-SYS-013</a>** When a student providing help selects
one or more everyday-help categories, the system shall list only the
open help requests in the selected categories.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/74"
id="req-sys-014">REQ-SYS-014</a>** When the “New to UPorto” filter is
on, the system shall list only the open help requests by students whose
“New to UPorto” indicator is on.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/37"
id="req-sys-017">REQ-SYS-017</a>** When a student submits a help request
or offer, the system shall check it against the prohibited-content rules
below and block publication if any rule applies.

**Prohibited-content rules**

These rules are based on the examples in \#39 (SCN-006); agreed by the
team as the initial scope.

1.  Block submissions that request or offer the sale of illegal
    substances.
2.  Block submissions that request or offer exam solutions for academic
    misconduct.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/110"
id="req-sys-019">REQ-SYS-019</a>** When the student seeking help or the
student providing help cancels a task after an offer was accepted, the
system shall notify the other student as soon as the cancellation is
made.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/111"
id="req-sys-020">REQ-SYS-020</a>** When the student providing help
cancels a task after their offer was accepted, the system shall open the
help request again to other helpers and notify every helper who offered
on it before.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/214"
id="req-sys-027">REQ-SYS-027</a>** When a help request is published, the
system shall notify every other student whose availability slots cover
the request’s time window.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/292"
id="req-sys-029">REQ-SYS-029</a>** When a student appeals the decision
to block their help request or offer, the system shall make the appeal,
the blocked submission, and the original blocking reason available to a
designated community moderator for review.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/341"
id="req-sys-031">REQ-SYS-031</a>** While an open help request has no
pending or accepted offer, the system shall let the student who
published it change its time window.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/342"
id="req-sys-032">REQ-SYS-032</a>** When a help request receives an
offer, the system shall notify the student who published it, naming the
help request.

### Performance requirements

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/223"
id="req-qlt-022">REQ-QLT-022</a>** The system shall deliver each
notification required by \#10 REQ-SYS-001, \#342 REQ-SYS-032, \#58
REQ-SYS-004, \#59 REQ-SYS-005 and \#214 REQ-SYS-027 within the
notification delay limit of the event that triggers it, in at least 95%
of cases for each of them. The notification delay limit is 1 minute.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/322"
id="req-qlt-027">REQ-QLT-027</a>** The system shall support the review
and recording of a moderation decision by a designated community
moderator for each reported request, offer or review within the
moderation time limit of its report submission. The moderation time
limit is 24 hours.

### Usability requirements

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/224"
id="req-qlt-023">REQ-QLT-023</a>** The system shall enable at least 9
out of 10 students who have not used the platform before to publish a
help request with its task description, time window and estimated
duration, without help, within the publishing time limit, counted from
opening the form to create a help request. The publishing time limit is
2 minutes.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/327"
id="req-qlt-028">REQ-QLT-028</a>** The system shall provide every core
journey in both Portuguese and English. The core journeys are publishing
a help request, finding a help request and offering help, accepting an
offer, and finding an active support initiative.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/328"
id="req-qlt-029">REQ-QLT-029</a>** The system shall enable at least 9
out of 10 students to tell which everyday-help category a task belongs
to, or that the task is excluded from the platform.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/329"
id="req-qlt-030">REQ-QLT-030</a>** The system shall enable at least 9
out of 10 students new to UPorto to find an active student-association
support initiative within the initiative search time limit, without
help. The initiative search time limit is 1 minute.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/336"
id="req-qlt-036">REQ-QLT-036</a>** The system shall meet every Level A
and Level AA success criterion of WCAG 2.1 on every page.

### Interface requirements

No interface requirement has been specified yet. The interfaces known so
far are described under Product perspective.

### Logical database requirements

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/60"
id="req-sys-006">REQ-SYS-006</a>** The system shall store, for each
student, zero or more weekly availability slots, each made of a day of
the week, a start time and a later end time on the same day, and shall
accept the addition, change or removal of each slot by that student at
any time.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/71"
id="req-sys-010">REQ-SYS-010</a>** The system shall record the outcome
submitted by the student seeking help for an agreed task (either
**Completed as agreed** or **Not completed as agreed**) and display it
to both participating students.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/120"
id="req-sys-023">REQ-SYS-023</a>** The system shall store a “New to
UPorto” indicator for each student, off by default, that only that
student can switch on or off.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/320"
id="req-sys-030">REQ-SYS-030</a>** The system shall exclude user
passwords and password hashes from the information it places in its
database.

### Design constraints

No design constraint was elicited beyond sign-in through UPorto single
sign-on, which is specified under Security (`REQ-SYS-025`).

### Standards compliance

The one standard made binding so far, WCAG 2.1 Level AA, is specified
under Usability requirements (`REQ-QLT-036`). EU data protection law
applies (see Limitations), but no requirement addresses it.

### Software system attributes

#### Reliability

No reliability requirement was elicited.

#### Service availability

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/331"
id="req-qlt-031">REQ-QLT-031</a>** During the UPorto academic term, the
system shall be available for at least the service availability target
in each calendar month.

The system is available in a minute when a student can sign in, publish
a help request, and another student can find it among the open help
requests and offer to help, during that minute. The service availability
target is 99% of the minutes in each calendar month of the term.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/332"
id="req-qlt-032">REQ-QLT-032</a>** During the UPorto academic term, the
system shall back up all stored data at least once every checkpoint
interval. The checkpoint interval is 24 hours.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/333"
id="req-qlt-033">REQ-QLT-033</a>** After a failure that loses the
running system or its stored data during the UPorto academic term, the
system shall be restored from the latest backup and be available again
within the recovery time limit. The recovery time limit is 4 hours.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/334"
id="req-qlt-034">REQ-QLT-034</a>** When a process of the system fails
during the UPorto academic term, the system shall restart it without
manual action and be available again within the restart time limit. The
restart time limit is 5 minutes.

#### Security

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/321"
id="req-qlt-024">REQ-QLT-024</a>** The system shall end a person’s
access to platform actions once UPorto records that the person’s
enrolment at the University of Porto (UPorto) has ended.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/323"
id="req-qlt-025">REQ-QLT-025</a>** The system shall restrict access to a
student’s task history and feedback to authenticated students currently
enrolled at UPorto, without disclosing personal contact details or home
addresses through that information.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/324"
id="req-qlt-026">REQ-QLT-026</a>** The system shall accept feedback
about a task recorded as **Completed as agreed** only from its two
participating students, allowing each participant to submit feedback
about the other participant at most once per task.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/196"
id="req-sys-025">REQ-SYS-025</a>** The system shall authenticate each
user, in each role (student, community moderator and administrator),
only through University of Porto (UPorto) single sign-on.

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/115"
id="req-sys-028">REQ-SYS-028</a>** The system shall grant a person
access to platform actions at sign-in only when UPorto records the
person as currently enrolled at the University of Porto (UPorto).

#### Maintainability

No maintainability requirement was elicited.

#### Portability

**<a
href="https://github.com/FEUP-MESW0002/requirements-engineering-requirements-engineering-project-group-6/issues/335"
id="req-qlt-035">REQ-QLT-035</a>** The system shall provide every
function to a student using any of the supported mobile browsers, on a
screen 360 CSS pixels wide. The supported mobile browsers are:

| Name              | Version                            | Source |
|-------------------|------------------------------------|--------|
| Safari on iOS     | current and previous major version | Apple  |
| Chrome on Android | current and previous major version | Google |

Each browser shows the platform’s pages to the student and passes the
student’s input back; the interface is the web content (HTML, CSS and
JavaScript) the browser implements, as its maker documents it.

#### Other attributes

No other attribute was elicited.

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
