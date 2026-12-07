# Workshop 2 - Requirements Validation

Simulated validation workshop for our project, following the Requirements Engineering lab guidelines (Gil Gonçalves & Jorge Melegati). Fellow students from other groups play our stakeholders to validate our candidate requirements, goals, and assumptions. As the participants are playing assigned roles (except the generic student, who answers as themselves), the outcomes reflect simulated stakeholder feedback used to refine our system model.

## Scope

### Focus

Validating our core requirements and system goals around how students agree on, execute, and close everyday tasks, specifically addressing the open questions and conflicts identified in Workshop 1: task clarity and scope, mutual expectations, trust and rating mechanisms, and compensation/favour models.

### Objective

Verify whether the proposed requirements and goals accurately reflect stakeholder needs, identify any remaining conflicts or invalid assumptions, and determine which features, goals, or stakeholder definitions must be accepted, modified, or dropped.

### In scope

- Validating candidate goals (G-XX) and functional/non-functional requirements (REQ-XX).
- Confirming or rejecting proposed solutions from Workshop 1 (e.g., two-way ratings, request-first priority, moderation filters).
- Resolving open questions regarding favours vs. paid tasks and cancellation handling.

### Out of scope (exclusions)

- Detailed UI mockups and visual styling.
- Payment gateway integration and financial compliance.
- Backend architecture and database schemas.
- Marketing and campus rollout strategy.

### Expected outcome

A validated list of goals and requirements marked as Accepted, Modified, or Rejected (with clear rationale), alongside a concrete action plan detailing changes to our stakeholder model, system scope, and feature set.

## Stakeholders

### Selected

| Stakeholder | Relevance / knowledge | Interest / influence | Why include them |
|---|---|---|---|
| Student seeking help | Starts every agreement; knows what goes wrong when a request is unclear or the helper drops out | High interest: the task has to get done. High influence: no requests, no agreements | Main source of needs about what must be agreed and how fast |
| Student providing help | Decides whether to accept; knows the time, travel and effort a task really takes. | High interest: their own time is at stake. High influence: can decline or cancel | Brings the constraints the seeker doesn't see, and the likely conflicts with the seeker |
| FEUP student association (AEFEUP) | Sees student life across courses and years, beyond one person's experience | Medium interest, medium influence: could promote or object to an initiative among students | Gives the community view: who is responsible when something goes wrong, and paid tasks vs. voluntary peer help |
| FEUP student (generic) | Takes part as themselves, without the role of seeking or providing help | High interest: a potential user either way. High influence: their everyday habits decide whether the problem exists | The seeker and provider roles assume students need help and peers offer it. The generic student's answers can confirm or contradict that |

Participants play their stakeholder from their own experience as FEUP students where they can, rather than inventing a persona. The generic student plays no role at all.

## Validation Record and Findings

### Goals Discussed

| Goal ID | Statement | Validation Status | Feedback |
|---|---|---|---|---|
| **G-002** | Students can request help in exchange for compensation | **Rejected** | Shifts focus away from voluntary peer solidarity |
| **G-003** | Students get timely help from a helper who is free at that time | **Accepted** | Aligns with the core need for timely availability and quick task matching |
| **G-005** | Students can trust peers and interact in a safe, appropriate task environment | **Accepted** | Essential for tasks involving personal belongings, homes, and campus safety|

### Requirements Discussed

| Req ID | Statement | Validation Status | Feedback |
|---|---|---|---|---|---|
| **REQ-STK-001** | A student who asks for help needs to know in time when nobody has offered to help |**Accepted** | Prevents seekers from waiting indefinitely without feedback so they can make alternative plans |
| **REQ-STK-002** | Seeker and helper need to know what a task involves and when before committing | **Accepted** | Prevents vague scope and mismatched expectations before either party commits |
| **REQ-STK-004** | Students need to agree on compensation before accepting help | **Rejected** | Follows the rejection of G-002; formalizing compensation upfront is unnecessary because the platform is supposed to focus strictly on voluntary peer help/favours |
| **REQ-STK-008** | Students need to assess a peer's reliability before committing to a task | **Accepted** | Directly addresses trust and safety concerns when interacting with unfamiliar peers |

## Resulting Project Changes

Based on the validation findings from Workshop 2, the following changes will be applied to our project specification, stakeholder model, and feature roadmap:

### 1. Stakeholder Model Updates

| Stakeholder | Change Type | Rationale & Updated Definition |
|---|---|---|
| **Generic Student** | **Refined** | Now serves as the core active stakeholder encompassing both requesting and offering voluntary tasks (with compensation-based roles removed after rejecting G-002 and REQ-STK-004). |
| **Student Academic Association (AEFEUP)** | **Retained / Refined** | Focuses on institutional alignment, promoting voluntary peer solidarity, and supporting student integration rather than operational task moderation. |
| **Moderators / Admins** | **Added** | Introduced as a dedicated stakeholder group to enforce safety, handle inappropriate requests/behaviour, and maintain a trustworthy task environment (**G-005**). |

### 2. Removed Features & Dropped Requirements

- **Compensation & Payment Agreement Flows (G-002, REQ-STK-004):** Removed completely. The system will no longer support negotiating fees, tracking monetary compensation, or requiring payment agreements before accepting a task.
- **Paid-Task Rating Distinctions:** Since all tasks are now strictly voluntary peer help, separate rating rules for paid vs. unpaid tasks are no longer needed; reliability assessment (REQ-STK-008) will rely solely on voluntary-appropriate trust signals.

### 3. Modified Features & New Constraints

- **Upfront Task Scope & Timing Card (REQ-STK-002):** Task requests will require clear scope ("what it involves") and timing ("when") fields before a helper can commit, while removing any compensation/price fields.
- **Unanswered Request Timeout / Notification (REQ-STK-001):** Added a timely notification mechanism to alert seekers when a request receives no offers within an expected window, enabling them to adjust plans early.
- **Pre-Commitment Reliability Indicators (G-005, REQ-STK-008):** Focused peer profiles on lightweight reliability signals (e.g., FEUP verification, past task completion/cancellation record) so students can evaluate trustworthiness before committing to a task.