# Design Document
## Support Request Tracking System

| | |
|---|---|
| **Course** | Software Engineering Laboratory |
| **Group** | E |
| **Academic Term** | Fall 1405 |
| **Project** | Support Request Tracking System |
| **Document** | `docs/design.md` |
| **Author** | Amir Hossein Dehghani — Class Diagram and Sequence Diagram |
| **Team Leader** | Alireza Cheraghali |
| **Other Members** | Mohammad Matin Khodaveusi; Mohammad Mahdi Abasi |
| **Version** | 1.0 — 16 December 2026 |
| **Status** | Draft for team review |

### Revision History

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 2026-12-16 | Amir Hossein Dehghani | First complete version: design class diagram, sequence diagram for UC-05 ticket registration, package layering, GRASP design decisions, traceability table |

---

## 1. Introduction

### 1.1 Purpose

This document is the design step of the Support Request Tracking System. It
turns the analysis in `docs/analysis.md` (activity diagram, conceptual domain
model, status state diagram) into a software design that can be implemented
in **Python 3** with **SQLite** storage and **pytest** tests, as set by the
project specification:

- a **design class diagram** — classes, attributes, key methods,
  relationships and enumerations (§3);
- a **sequence diagram** for the ticket-registration scenario, UC-05 Submit
  Support Request (§4);
- the **package layering** and the design decisions behind the class
  responsibilities (§2, §5).

No application code is part of this document; code is optional in the project
specification. The design is written so that, if code is added, every class
and method below maps directly to a Python class.

### 1.2 References

| Document | Content used here |
|---|---|
| `docs/requirements.md` | FR-01 … FR-22, NFR-01 … NFR-10, AC-01 … AC-10 |
| `docs/usecases.md` v1.2 | UC-01 … UC-20; detailed UC-05 (§5.1), UC-10/UC-11 (§5.2), UC-12 (§5.3) |
| `docs/analysis.md` | Activity diagram, domain model, state diagram, decisions on reopen / In Progress → Open |

---

## 2. Package Layering

The system is organised in three layers. Dependencies point **downwards
only**; a lower layer never calls an upper one.

```
┌─────────────────────────────────────────────┐
│  UI                                         │  Persian RTL pages / forms
│  (request form, my requests, agent queue,   │  (NFR-05, NFR-06, NFR-07)
│   manager monitor, report page)             │
└──────────────────┬──────────────────────────┘
                   │ calls
┌──────────────────▼──────────────────────────┐
│  Application                                │  RequestService (Controller)
│  (use-case operations, validation,          │  UserService, Report logic
│   status rules via SupportRequest)          │
└──────────────────┬──────────────────────────┘
                   │ calls
┌──────────────────▼──────────────────────────┐
│  Data access                                │  RequestRepository
│  (repositories over SQLite)                 │  UserRepository
└─────────────────────────────────────────────┘
```

- **UI** only displays data and forwards user actions. It contains no
  business rule: for example, hiding the "Answered" button is *not* how BR-7
  is enforced.
- **Application** (`RequestService`) receives every system event (submit,
  assign, add note, update status), validates input, checks the actor's role
  (NFR-02), and coordinates the domain objects and repositories.
- **Data access** (repositories) is the only layer that talks to SQLite. It
  returns domain objects to its caller; it never calls the UI to show an
  error — results and errors travel back up as return values. Returning a
  saved request (with its new id) from `RequestRepository` to
  `RequestService` is a normal return, **not** a reverse dependency.

This keeps the status rules in exactly one place (see §5), so the same rule
holds whether the request is handled from a web form today or another
interface later.

---

## 3. Design Class Diagram

Source: [`diagrams/class-diagram.puml`](../diagrams/class-diagram.puml)

![Design Class Diagram](../diagrams/class-diagram.png)

### 3.1 From domain model to design classes

The design classes are the domain concepts of `docs/analysis.md` §3, made
precise: attributes get types, the three value sets become enumerations, and
two kinds of technical class are added — the application service and the
repositories. The three user concepts (Customer, SupportAgent,
SupportManager) become **one** `User` class with a `role` attribute, because
a customer can be promoted to agent (FR-11) without becoming a different
person, and a manager must be able to do everything an agent can (FR-20).

| Class | Responsibility | Key attributes / methods |
|---|---|---|
| `User` | An account and its role. Passwords are stored hashed only (NFR-01). | `email`, `password_hash`, `role: Role`, `email_verified`; `verify_password()`, `is_agent()`, `is_manager()` |
| `Category` | A request category (initially Account, Technical, Billing, General). | `id`, `name` |
| `SupportRequest` | One ticket and **its status rules**. | `title`, `description`, `urgency: Urgency`, `status: RequestStatus`, timestamps; `can_transition_to()`, `change_status()`, `has_response_note()`, `is_editable()`, `reopen()` |
| `ResponseNote` | One answer (UC-10) or customer follow-up (UC-08). | `text`, `created_at`; belongs to one request, written by one user |
| `Attachment` | One uploaded file/image (UC-06). | `file_name`, `file_type`, `stored_path`, `uploaded_at` |
| `AssignmentRecord` | One assignment-history entry (FR-15). | `assigned_at`; previous assignee, new assignee, assigned-by manager |
| `Report` | Open / Answered / Closed counts for a date range (UC-17). | `date_from`, `date_to`, `open_count`, `answered_count`, `closed_count` |
| `RequestService` | Application-layer controller for the request use cases. | `submit_request()`, `assign()`, `reassign()`, `add_response_note()`, `update_status()`, `agent_queue()`, `generate_report()` |
| `RequestRepository` | SQLite persistence for requests and their parts. | `save()`, `find_by_id()`, `find_by_customer()`, `find_assigned_to()`, `find_unassigned()`, `count_by_status()` |
| `UserRepository` | SQLite persistence for users. | `save()`, `find_by_email()` |

Enumerations: `Role { CUSTOMER, AGENT, MANAGER }`,
`Urgency { LOW, MEDIUM, HIGH }`,
`RequestStatus { OPEN, IN_PROGRESS, ANSWERED, CLOSED }` — the four statuses
of the state diagram, no more and no fewer.

### 3.2 Relationships

- `User 1 — 0..* SupportRequest` as customer (submits), and
  `User 0..1 — 0..* SupportRequest` as assigned agent: a request has at most
  one active assignee (BR-1 / FR-14), and none before assignment.
- `SupportRequest 0..* — 1 Category`.
- `SupportRequest 1 *— 0..* ResponseNote`, `1 *— 0..* Attachment`,
  `1 *— 0..* AssignmentRecord` (composition: these parts belong to their
  request and are deleted with it).
- `AssignmentRecord` references three users: previous assignee (`0..1` —
  empty for the first assignment), new assignee (`1`) and the manager who
  made the change (`1`).
- `RequestService` creates/uses `SupportRequest`, `AssignmentRecord` and
  `Report`, and depends on the two repositories. Nothing depends on the UI.

### 3.3 Where the status rules live

`SupportRequest.change_status(new_status, actor)` is the single gate for
every status change. It implements the state diagram of `docs/analysis.md`
§4 exactly:

- `OPEN → IN_PROGRESS`, `IN_PROGRESS → OPEN`, `ANSWERED → IN_PROGRESS`,
  `ANSWERED → CLOSED` are allowed for the assigned agent or a manager;
- `IN_PROGRESS → ANSWERED` is allowed **only if `has_response_note()`**
  (BR-7); otherwise it raises/refuses and the status stays In Progress
  (AC-07);
- every other transition — `OPEN → ANSWERED`, `OPEN → CLOSED`,
  `IN_PROGRESS → CLOSED`, `ANSWERED → OPEN` — is refused;
- a `CLOSED` request is not editable (`is_editable()` is false, BR-3); the
  only way out is `reopen(actor, reason)`, which records the reopening event
  and returns the request to `OPEN` (BR-4).

Because the rule sits in the domain object, no caller — form, service or
test — can bypass it.

---

## 4. Sequence Diagram — UC-05 Submit Support Request

Source: [`diagrams/sequence-submit-request.puml`](../diagrams/sequence-submit-request.puml)

![Sequence Diagram — UC-05 Submit Support Request](../diagrams/sequence-submit-request.png)

This is the ticket-registration scenario required by the project
specification, following the detailed specification of UC-05 in
`docs/usecases.md` §5.1:

1. The **Customer** opens the new-request form; the **UI** shows title,
   description, category, urgency and the optional attachment area.
2. The customer submits; the UI forwards everything to
   `RequestService.submit_request(...)`. The UI itself validates nothing
   that matters — the service is the authority.
3. **Validation (alt fragment).** `RequestService` checks that title and
   description are not empty and that category and urgency are selected
   (FR-06).
   - *Invalid:* the service returns a validation error, the UI highlights
     the missing fields, and **no request is created** (AC-05). The customer
     corrects the form and resubmits.
   - *Valid:* the service creates a `SupportRequest` with status **Open**,
     the creation time, and no assignee yet, then calls
     `RequestRepository.save(request)`, which inserts the request (and any
     attachments) into SQLite and returns the new request id.
4. The service returns the confirmation (request number, title, status Open)
   and the UI shows it to the customer. The request is now visible in the
   customer's list (UC-07 / FR-08) and in the manager's unassigned list
   (UC-16), ready for assignment (UC-12).

Note the dependency direction in every message: Customer → UI → Service →
Repository → DB, with results returning along the same path. The repository
never calls the UI, and the service — not the form — decides whether the
input is valid.

---

## 5. Design Decisions (GRASP)

Three GRASP patterns decide who is responsible for what. They are used as
decision criteria, not as extra classes added to every project.

| Pattern | Question | Decision in this design |
|---|---|---|
| **Information Expert** | Who has the data needed for the rule? | `SupportRequest` holds its status and its response notes, so it answers `has_response_note()` and enforces `change_status()` itself — including the BR-7 guard. The form and the service do not re-implement the transition table. |
| **Creator** | Who contains the object, or has its initial data? | `RequestService.submit_request()` has all the validated input, so it creates the `SupportRequest`; `assign()` / `reassign()` create the `AssignmentRecord`. Creating an object is not the same as storing it: the repository makes it persistent. |
| **Controller** | Who receives the system event? | `RequestService` receives submit / assign / add-note / update-status events from the UI, checks the actor's role (NFR-02), and delegates the domain decision to `SupportRequest`. The controller does not itself compute the transition rules or know SQL details. |

Two quality goals follow from this split:

- **High cohesion:** `SupportRequest` changes only when the status rules
  change; `RequestRepository` changes only when storage changes;
  `RequestService` changes only when a use-case flow changes. Each class has
  one main reason to change.
- **Low coupling:** the UI depends only on the service interface, and the
  service only on repository interfaces and domain objects. Changing the
  database layout does not touch the forms; changing a form does not touch
  the status rules. Zero coupling is not the goal — the layers above are
  enough; more intermediaries would not reduce the cost of any real change.

**Worked check — adding a second interface.** If a text/CLI interface were
added later, it would call the same `RequestService` operations, so BR-7 and
the transition table would still hold in exactly one place. If the rules
lived in the web form instead, the second interface would have to copy them —
and the copies would drift.

---

## 6. Traceability

| Requirement | Use case | Diagram element |
|---|---|---|
| FR-06 Create request (title, description, category, urgency) | UC-05 | Sequence: `submit_request()` + validation alt; Class: `SupportRequest`, `Category`, `Urgency` |
| FR-07 Attach files/images | UC-06 | Class: `Attachment`; Sequence: attachments saved with the request |
| FR-08 View my requests and statuses | UC-07 | Class: `RequestRepository.find_by_customer()` |
| FR-09 View responses, add information | UC-08 | Class: `ResponseNote` (customer as author) |
| FR-10 / FR-11 / FR-12 Agent accounts, promotion, role protection | UC-14, UC-15 | Class: `User.role`, `Role`; role checks in `RequestService` |
| FR-13 / FR-14 / FR-15 Assign, one assignee, record changes | UC-12, UC-13 | Class: assignee association `0..1`, `AssignmentRecord`, `assign()` / `reassign()` |
| FR-16 Agent queue in priority order | UC-09 | Class: `RequestService.agent_queue()` (high urgency first, BR-5/BR-6) |
| FR-17 Add response notes | UC-10 | Class: `ResponseNote`, `add_response_note()` |
| FR-18 Update status per workflow | UC-11, UC-19 | Class: `SupportRequest.change_status()`, `reopen()`, `RequestStatus` |
| FR-19 Manager monitors all requests | UC-16 | Class: `RequestRepository.find_unassigned()` and list queries |
| FR-20 Manager assigns to self / responds directly | UC-12, UC-18 | Class: `Role.MANAGER` user as assignee and note author |
| FR-21 Report by date range | UC-17 | Class: `Report`, `generate_report()`, `count_by_status()` |
| FR-01 … FR-05, FR-22 Registration, verification, login, reset | UC-01 … UC-04, UC-20 | Class: `User` (`email_verified`, `password_hash`), `UserRepository` |
| NFR-01 Password hashing | UC-01, UC-03 | Class: `User.password_hash`, `verify_password()` |
| NFR-02 Role-based access | all | Layering §2: role checks in the Application layer |
| NFR-05 / NFR-06 / NFR-07 Persian RTL, responsive, simple UI | all | Layering §2: UI layer only |

Acceptance criteria covered by this design: AC-05 (validation alt in the
sequence diagram), AC-06 (one assignee + assignment record), AC-07 (BR-7
guard in `change_status()`), AC-08 (closed not editable, reopen event),
AC-09 (role checks in the service layer).
