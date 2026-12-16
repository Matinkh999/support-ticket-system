# Analysis Document
## Support Request Tracking System

| | |
|---|---|
| **Course** | Software Engineering Laboratory |
| **Group** | E |
| **Academic Term** | Fall 1405 |
| **Project** | Support Request Tracking System |
| **Document** | `docs/analysis.md` |
| **Author** | Amir Hossein Dehghani — Activity Diagram, Domain Model and State Diagram |
| **Team Leader** | Alireza Cheraghali |
| **Other Members** | Mohammad Matin Khodaveusi; Mohammad Mahdi Abasi |
| **Version** | 1.0 — 16 December 2026 |
| **Status** | Draft for team review |

### Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12-16 | Amir Hossein Dehghani | First complete version: activity diagram, conceptual domain model, request status state diagram, decisions on the open points of `docs/usecases.md` §10, traceability to FR / UC IDs |

---

## 1. Introduction

### 1.1 Purpose

This document is the analysis step of the Support Request Tracking System. It
takes the requirements (`docs/requirements.md`, FR-01 … FR-22) and the use
cases (`docs/usecases.md`, UC-01 … UC-20) and describes **what the system
contains and how a request flows through it**, before any design or code
decision:

- an **activity diagram** of request handling, from submission to closure
  (§2);
- a **conceptual domain model** — the concepts of the problem domain and how
  they are related (§3);
- the **request status state diagram**, with every allowed and forbidden
  transition (§4).

Implementation choices (classes, methods, layers) belong to `docs/design.md`.

### 1.2 References

| Document | Content used here |
|---|---|
| `docs/vision.md` | Goals, stakeholders, scope |
| `docs/requirements.md` | FR-01 … FR-22, business rules, status workflow, AC-01 … AC-10 |
| `docs/usecases.md` v1.2 | UC-01 … UC-20, §6 status table, §7 business rules BR-1 … BR-8, §10 open points |
| `diagrams/usecase-diagram.puml` | Actors and use cases |

### 1.3 Decisions on the open points of `usecases.md` §10

Two points were left open in the use case document. They are fixed here, so
that analysis, design and implementation all use the same workflow:

| # | Open point | Decision in this document |
|---|---|---|
| 1 | Reopen target status (UC-19) | A reopened request returns to **Open**. It then follows the normal path again (assignment check, Open → In Progress). The reopening event itself is recorded: who, when, why (BR-4). |
| 2 | In Progress → Open | **Allowed.** An agent may send a request back to Open, for example while waiting for information from the customer. It stays assigned to the same agent unless the manager reassigns it (UC-13). |

The remaining open points (who may reopen, the exact category list,
notifications, and the BR-6 wording) are noted in §6; none of them changes
the diagrams in this document. The category examples of UC-05 — *Account,
Technical, Billing, General* — are used as the initial category list.

---

## 2. Activity Diagram — Handling a Support Request

Source: [`diagrams/activity-diagram.puml`](../diagrams/activity-diagram.puml)

![Activity Diagram](../diagrams/activity-diagram.png)

### How to read it

The diagram has three swimlanes — **Customer**, **Support Manager** and
**Support Agent** — and follows one request from submission to closure:

1. **Submit (Customer, UC-05 / FR-06).** The customer logs in (UC-03) and
   submits a request with title, description, category and urgency; attaching
   a file or image is optional (UC-06 / FR-07). If a required field is
   missing, the system shows a validation error and **no request is
   created** (AC-05); the customer corrects the form and resubmits. A valid
   request is created with status **Open** and no assignee yet.
2. **Assign (Manager, UC-12 / FR-13).** The manager sees the request in the
   unassigned / all-requests list (UC-16 / FR-19) and assigns it to exactly
   one agent — or to themselves (FR-20). Every assignment change is recorded
   (FR-15); a request never has two active assignees (BR-1 / FR-14).
3. **Handle (Agent, UC-09, UC-10, UC-11).** The agent works from their
   assigned queue, in priority order: high-urgency requests first (BR-5),
   and if any high-urgency requests exist, only those are shown (BR-6). The
   agent starts work (Open → In Progress), investigates, and may ask the
   customer for more information — the customer answers through UC-08 while
   the request stays In Progress. The agent adds at least one **response
   note** (UC-10 / FR-17) and only then marks the request **Answered**
   (UC-11 / FR-18). The guard on this step is the central rule of the
   project: **In Progress → Answered without a response note is refused**
   (BR-7 / AC-07).
4. **Confirm and close (Customer, Agent).** The customer reads the response
   (UC-07 / UC-08). If the problem is not solved, the request goes back
   Answered → In Progress and the agent answers again. If it is solved, the
   agent closes it: Answered → Closed. A closed request cannot be edited
   (BR-3) and is listed separately from active requests (BR-8).
5. **Reopen (Manager, UC-19).** The only way back from Closed is an explicit
   reopening event (BR-4), which returns the request to **Open** (§1.3) and
   records who reopened it, when and why.

---

## 3. Conceptual Domain Model

Source: [`diagrams/domain-model.puml`](../diagrams/domain-model.puml)

![Conceptual Domain Model](../diagrams/domain-model.png)

This is a **conceptual** model: it names the concepts of the support domain,
their important attributes and their associations with multiplicities. It
deliberately has **no methods** and no database or implementation detail —
that is the job of the design class diagram in `docs/design.md`.

| Concept | Meaning | Key attributes |
|---|---|---|
| **User** | A person with an account. Abstract: every user is a Customer or a member of staff. | email, passwordHash, emailVerified, createdAt |
| **Customer** | Submits and tracks requests (UC-05, UC-07, UC-08). | — (inherits User) |
| **SupportAgent** | Handles assigned requests (UC-09, UC-10, UC-11). | — (inherits User) |
| **SupportManager** | Supervises the process; a Manager **is also** an Agent (FR-20), so Manager inherits from SupportAgent. | — (inherits SupportAgent) |
| **SupportRequest** | One support request / ticket, tracked from submission to closure. | requestId, title, description, urgency (Low / Medium / High), status (Open / In Progress / Answered / Closed), createdAt, updatedAt, closedAt |
| **Category** | The kind of problem, chosen at submission (UC-05): initially *Account, Technical, Billing, General*. | name |
| **ResponseNote** | A written answer by an Agent/Manager (UC-10), or additional information added by the Customer (UC-08). At least one note is required before Answered (BR-7). | text, createdAt |
| **Attachment** | An optional file or image attached to a request (UC-06 / FR-07). | fileName, fileType, uploadedAt |
| **AssignmentRecord** | One entry in the assignment history of a request: previous assignee, new assignee, who made the change and when (FR-15). | assignedAt, previousAssignee, newAssignee |
| **Report** | Counts of Open / Answered / Closed requests in a selected date range (UC-17 / FR-21). | dateFrom, dateTo, openCount, answeredCount, closedCount |

### Associations and multiplicities

- A **Customer** submits **0..\*** SupportRequests; every SupportRequest is
  submitted by exactly **1** Customer.
- Every SupportRequest belongs to exactly **1** Category; a Category can
  contain **0..\*** requests.
- A SupportRequest has **0..1** active assignee (SupportAgent): none when it
  is newly submitted, exactly one after assignment — never two (BR-1 /
  FR-14). An agent can be assigned **0..\*** requests.
- A SupportRequest **has 0..\*** ResponseNotes (composition: notes belong to
  their request) and **0..\*** Attachments. Each note is written by exactly
  **1** User — an Agent/Manager answering, or the Customer adding
  information.
- A SupportRequest **has 0..\*** AssignmentRecords (its assignment history);
  each record is made by exactly **1** SupportManager (UC-12, UC-13).
- A SupportManager generates **0..\*** Reports; a Report summarises
  **0..\*** SupportRequests in its date range.

Role rules that the model must respect: a Customer can never change their own
role (FR-12); only a Manager creates agent accounts (FR-10) or promotes a
Customer to Agent (FR-11). In the model this is the move from Customer to
SupportAgent under the same User identity.

---

## 4. Request Status State Diagram

Source: [`diagrams/state-diagram.puml`](../diagrams/state-diagram.puml)

![Request Status State Diagram](../diagrams/state-diagram.png)

The request status is the highest-risk part of the project: if a transition
is allowed that should not be, a request can be "answered" without an answer
or edited after closure, which is exactly the failure the system exists to
prevent. The diagram therefore shows **all** allowed transitions with their
guards, and lists the forbidden ones explicitly.

### 4.1 Allowed transitions

| From | To | Event | Guard / condition | Use case |
|---|---|---|---|---|
| (new) | Open | Submit request | Title, description, category and urgency valid | UC-05, FR-06 |
| Open | In Progress | Start work | Actor is the assigned agent or a manager | UC-11, FR-18 |
| In Progress | Answered | Mark answered | **At least one response note exists (BR-7)** | UC-10 + UC-11, FR-17, FR-18 |
| In Progress | Open | Back to queue | E.g. waiting for the customer (§1.3) | UC-11 |
| Answered | Closed | Close request | Work complete, or customer confirms the problem is solved | UC-11 |
| Answered | In Progress | Problem not solved | Customer adds information (UC-08) | UC-11, FR-09 |
| Closed | Open | Reopen | **Explicit reopening event only**, recorded with who / when / why (BR-4) | UC-19 |

### 4.2 Forbidden transitions

The system must refuse each of these and keep the current status:

| Forbidden | Why |
|---|---|
| Open → Answered | A request must pass through In Progress, and Answered needs a response note (BR-7). |
| Open → Closed | A request must be Answered before it can be Closed. |
| In Progress → Answered with no response note | BR-7 / AC-07 — the main educational point of the project. The agent must first add a note (UC-10). |
| In Progress → Closed | Must be Answered first. |
| Answered → Open | Use Answered → In Progress instead; Open means "not started / back in queue", not "answer rejected". |
| Closed → any edit, note or assignment | Closed requests cannot be edited (BR-3). Reopen first (UC-19). |
| Closed → In Progress / Answered directly | Reopening always lands in Open (§1.3), then the normal path applies. |

---

## 5. Traceability

### 5.1 Business rules

| Rule | Where it appears in this document |
|---|---|
| BR-1 One active assignee | Activity diagram (Assign step); domain model multiplicity `0..1` on the assignee association |
| BR-2 Assignment changes recorded | Activity diagram; AssignmentRecord concept |
| BR-3 Closed cannot be edited | State diagram (Closed state, forbidden transitions); activity diagram (Close step) |
| BR-4 Reopen only via explicit event | State diagram (Closed → Open guard); activity diagram (Reopen step) |
| BR-5 High urgency first in queue | Activity diagram (agent queue note) |
| BR-6 Only high-urgency shown if any exist | Activity diagram (agent queue note) — see §6 on wording |
| BR-7 Answered needs ≥ 1 response note | State diagram guard; activity diagram guard; ResponseNote concept |
| BR-8 Closed listed separately | State diagram (Closed state); activity diagram (Close step) |

### 5.2 Requirements and use cases

| Diagram element | Use cases | Requirements |
|---|---|---|
| Submit + validation (activity) | UC-05, UC-06 | FR-06, FR-07, AC-05 |
| Assign + record change (activity) | UC-12, UC-13, UC-16 | FR-13, FR-14, FR-15, FR-19, FR-20 |
| Agent queue (activity) | UC-09 | FR-16 |
| Response note + Answered guard (activity, state) | UC-10, UC-11 | FR-17, FR-18, AC-07 |
| Customer follow-up (activity) | UC-07, UC-08 | FR-08, FR-09 |
| Close / reopen (activity, state) | UC-11, UC-19 | FR-18, AC-08 |
| Customer / Agent / Manager (domain model) | UC-01 … UC-04, UC-14, UC-15 | FR-01 … FR-05, FR-10, FR-11, FR-12 |
| Report (domain model) | UC-17 | FR-21 |

---

## 6. Open Points and Notes for the Team

1. **Who may reopen (UC-19)?** This document draws the reopen step in the
   Manager swimlane, following the use case document's default. If the team
   decides the assigned agent may also reopen, only the swimlane changes —
   the state diagram is unaffected.
2. **BR-6 wording.** `docs/requirements.md` §4 says *"If all requests in an
   agent's queue are high urgency, the queue must display only high-urgency
   requests"*, while `docs/usecases.md` (UC-09, §7) uses the stronger reading
   *"if **any** high-urgency requests exist, only those are displayed"* and
   flags the difference for the team leader (§10, item 6). The activity
   diagram follows the use case document. This should be confirmed and then
   made identical in both documents; it is the one inconsistency found
   between the existing documents while writing this analysis.
3. **Notifications** are not in the requirements, so no notification step is
   drawn. If e-mail notification on assignment/answer is added later, it
   belongs after the Assign and Mark Answered steps of the activity diagram.
