# Analysis Model — Support Request Tracking System

- **Course:** Software Engineering Laboratory — Group E, Fall 1405
- **Deliverable:** `docs/analysis.md` (activity diagrams and conceptual domain model)
- **Based on:** `docs/vision.md`, `README.md`, `docs/requirements.md`
- **Status:** Draft for team review. Points that need confirmation are listed in [Section 7](#7-assumptions-and-open-issues).

---

## 1. Introduction

### 1.1 Purpose

This document turns the project vision, the README and the requirements specification into an analysis model of the Support Request Tracking System. It contains:

- **Activity diagrams** (Section 3) that show how a support request flows through the system, including the rules for changing its status.
- **Request status model** (Section 4), the state machine of a request. Modeling it correctly is the main educational challenge of Group E.
- **Conceptual domain model** (Section 5), the business concepts of the system with their attributes and relationships.

Every element is traced to the requirement IDs in `requirements.md` (`FR-`, `NFR-`, `AC-`) and to the business rules `BR-1` to `BR-8`. The business rules are numbered in the order in which they appear in the README.

### 1.2 Scope

- **Covered:** the six core functions: request registration, agent assignment, status management, response notes, agent queue and reports.
- **Not drawn as activity diagrams:** registration, email verification, login and password recovery (FR-01 to FR-05, FR-22). They are preconditions of the diagrams below, and the data they need (`User`, `SecureToken`) is part of the domain model.
- **Out of scope here:** non-functional requirements NFR-05 to NFR-10, the user interface and the implementation.

### 1.3 Notation

All diagrams are written in [Mermaid](https://mermaid.js.org/), which GitHub renders directly inside Markdown files. To export an image for the `diagrams/` folder, paste the code of a diagram into <https://mermaid.live> and download it as PNG or SVG.

Conventions for the activity diagrams:

- Rounded nodes are start and end points, rectangles are actions, and diamonds are decisions.
- Rectangles with double side borders call another activity (AD-02).
- Colours show who is responsible: 🟦 Customer, ⬜ System, 🟧 Manager, 🟩 Assignee (an agent, or a manager who handles the request directly).

### 1.4 Terminology

| Term | Meaning in this document |
|---|---|
| Request | A support request (ticket) submitted by a customer. |
| Status | One of `Open`, `In Progress`, `Answered`, `Closed`. |
| Open request | An informal term in the sources. Here it means a request with status `Open` or `In Progress`, which still waits for an answer (see A-2). |
| Active request | Any request that is not `Closed`. |
| Assignee | The one person currently responsible for a request: an agent, or a manager who handles it directly. |
| Response note | A note written by the assignee as part of the answer to the customer. |
| Additional information | A message the customer adds to a request that is not `Closed`. |
| Agent queue | The open requests of one assignee, filtered and ordered by urgency (BR-5, BR-6). |

---

## 2. Actors

| Actor | Responsibilities in the model | Main sources |
|---|---|---|
| **Customer** | Submits requests, attaches files, views status and responses, adds additional information. | FR-06 to FR-09 |
| **Support Agent** | Handles assigned requests, writes response notes, changes the status of assigned requests. | FR-16 to FR-18 |
| **Support Manager** | Assigns requests, monitors all requests, manages agent accounts, handles requests directly (acts as assignee), reopens closed requests, generates reports. | FR-10 to FR-13, FR-19 to FR-21 |
| **System** | Validates input, enforces the business rules, records assignment and status history. | NFR-02, BR-1 to BR-8 |

---

## 3. Activity Diagrams

Four activity diagrams describe the core behaviour. AD-01 is the main diagram. AD-02 to AD-04 detail the status rules, the agent queue and the report.

### 3.1 AD-01: Support request lifecycle (main diagram)

The diagram follows one request from submission to closure and an optional reopening. Each lane is one actor.

**Precondition:** the customer is registered, has verified the email address and is logged in.

```mermaid
flowchart TB
    ST(["Start"])
    EN(["End"])

    subgraph CUS["Customer"]
        C1["Fill in the request form<br/>(title, description, category, urgency)<br/>optionally attach files or images"]
        C2["View status and response"]
        C3{"Issue<br/>resolved?"}
        C4["Add additional information"]
    end

    subgraph SYS["System"]
        S1{"Required fields<br/>valid?"}
        S2["Show validation errors"]
        S3["Create the request (T1)<br/>status = Open<br/>record the first status change"]
        S4["Record the assignment<br/>(a change ends the previous<br/>active assignment)"]
        S5[["Change status<br/>Open to In Progress (T2)<br/>see AD-02"]]
        S6{"At least one<br/>response note?"}
        S8["Set status Answered (T3)<br/>record the status change"]
        S7["Reject the change<br/>no response note yet (BR-7)"]
        S9[["Change status<br/>Answered to In Progress (T5)<br/>see AD-02"]]
        S10[["Change status<br/>Answered to Closed (T4)<br/>see AD-02<br/>request becomes read-only"]]
        S11[["Change status<br/>Closed to Open (T6)<br/>see AD-02<br/>reopening event recorded"]]
    end

    subgraph MGR["Manager"]
        M1["Review the new request"]
        M2["Select the assignee<br/>(an agent or the manager)"]
        M3{"Reopening<br/>needed?"}
        M4["Perform the explicit<br/>reopening event"]
    end

    subgraph ASG["Assignee (Agent or Manager)"]
        A1["Open the request from the queue<br/>and start handling"]
        A2["Write a response note"]
        A3["Mark the request as Answered"]
        A4["Close the request"]
    end

    ST --> C1
    C1 --> S1
    S1 -->|"No"| S2
    S2 --> C1
    S1 -->|"Yes"| S3
    S3 --> M1
    M1 --> M2
    M2 --> S4
    S4 --> A1
    A1 --> S5
    S5 --> A2
    A2 --> A3
    A3 --> S6
    S6 -->|"Yes"| S8
    S6 -->|"No"| S7
    S8 --> C2
    S7 --> A2
    C2 --> C3
    C3 -->|"No, needs more help"| C4
    C4 --> S9
    S9 --> A2
    C3 -->|"Yes"| A4
    A4 --> S10
    S10 --> M3
    M3 -->|"Yes"| M4
    M4 --> S11
    S11 --> M1
    M3 -->|"No"| EN

    classDef customer fill:#DCEEFF,stroke:#1E6FD9,color:#0B1F33
    classDef system fill:#ECEFF1,stroke:#607D8B,color:#1C2A33
    classDef manager fill:#FFF0D9,stroke:#E08A00,color:#3A2500
    classDef assignee fill:#E2F5E4,stroke:#2E8B3D,color:#12301A
    classDef terminal fill:#263238,stroke:#263238,color:#FFFFFF

    class C1,C2,C3,C4 customer
    class S1,S2,S3,S4,S5,S6,S7,S8,S9,S10,S11 system
    class M1,M2,M3,M4 manager
    class A1,A2,A3,A4 assignee
    class ST,EN terminal

    style CUS stroke:#1E6FD9,stroke-width:2px
    style SYS stroke:#607D8B,stroke-width:2px
    style MGR stroke:#E08A00,stroke-width:2px
    style ASG stroke:#2E8B3D,stroke-width:2px
```

**Key points**

- **Submission (FR-06, AC-05):** a request with missing required fields is rejected and the customer returns to the form. A valid request is created with status `Open`.
- **Assignment (FR-13 to FR-15, FR-20, BR-1, BR-2):** the manager selects the assignee, who can be an agent or the manager. A change of assignee ends the previous active assignment and is recorded. The same step is used to reassign a request at any time before it is closed.
- **Handling (FR-16 to FR-18):** the assignee takes the request from the queue, starts handling it (`In Progress`) and writes response notes.
- **Answering (BR-7, AC-07):** the system refuses the change to `Answered` until at least one response note exists. This guard is drawn explicitly here because it is the key rule of the lifecycle; AD-02 shows the same check as part of every status change.
- **Follow-up (FR-09):** if the issue is not resolved, the customer adds information and the request goes back to `In Progress` (T5).
- **Closure and reopening (BR-3, BR-4, BR-8, AC-08):** a closed request is read-only and is listed separately from the queue. Only an explicit reopening event brings it back, as `Open` (T6).

### 3.2 AD-02: Change request status

Every status change in AD-01 (rectangles with double side borders) follows this activity. The checks run in a fixed order: who is acting, whether the move is a valid transition (Section 4), and whether the guard of that transition is satisfied. Any failed check leaves the status unchanged.

```mermaid
flowchart TB
    ST(["Start"])
    R1["Receive the status change request<br/>(request, target status, actor)"]
    D1{"Actor allowed to<br/>make this change?"}
    D2{"Valid transition?<br/>(Closed accepts only T6)"}
    D3{"Guard satisfied?<br/>T2: assignee exists<br/>T3: response note exists"}
    U1["Update the request status"]
    U2["Record the status change<br/>(from, to, actor, time)"]
    OKN(["Status changed"])
    REJ["Reject the change<br/>the status stays the same<br/>show the reason"]
    KON(["Change rejected"])

    ST --> R1 --> D1
    D1 -->|"No"| REJ
    D1 -->|"Yes"| D2
    D2 -->|"No"| REJ
    D2 -->|"Yes"| D3
    D3 -->|"No"| REJ
    D3 -->|"Yes"| U1 --> U2 --> OKN
    REJ --> KON

    classDef system fill:#ECEFF1,stroke:#607D8B,color:#1C2A33
    classDef terminal fill:#263238,stroke:#263238,color:#FFFFFF

    class R1,D1,D2,D3,U1,U2,REJ system
    class ST,OKN,KON terminal
```

### 3.3 AD-03: View agent queue

Implements FR-16, BR-5, BR-6 and BR-8. A manager who handles requests directly uses the same queue for the requests assigned to them. The filtering rule follows the README; see A-1.

```mermaid
flowchart TB
    ST(["Start"])
    Q1["Open the request queue"]
    Q2["Select the requests assigned to the agent<br/>with status Open or In Progress"]
    Q3{"Is any selected request<br/>High urgency?"}
    Q4["Keep only the High-urgency requests<br/>(BR-6)"]
    Q5["Keep all selected requests"]
    Q6["Sort by urgency, highest first,<br/>then oldest first (BR-5)"]
    Q7["Display the queue<br/>(closed requests are listed separately, BR-8)"]
    EN(["End"])

    ST --> Q1 --> Q2 --> Q3
    Q3 -->|"Yes"| Q4 --> Q6
    Q3 -->|"No"| Q5 --> Q6
    Q6 --> Q7 --> EN

    classDef assignee fill:#E2F5E4,stroke:#2E8B3D,color:#12301A
    classDef system fill:#ECEFF1,stroke:#607D8B,color:#1C2A33
    classDef terminal fill:#263238,stroke:#263238,color:#FFFFFF

    class Q1 assignee
    class Q2,Q3,Q4,Q5,Q6,Q7 system
    class ST,EN terminal
```

### 3.4 AD-04: Generate request report

Implements FR-21. See A-6 for how the date range and the counts are interpreted.

```mermaid
flowchart TB
    ST(["Start"])
    P1["Select the report period<br/>(start date and end date)"]
    P2{"Period valid?<br/>(both dates given,<br/>start not after end)"}
    P3["Show a validation error"]
    P4["Select the requests created<br/>within the period"]
    P5["Count the requests by status<br/>Open, Answered, Closed"]
    P6["Display the report"]
    EN(["End"])

    ST --> P1 --> P2
    P2 -->|"No"| P3 --> P1
    P2 -->|"Yes"| P4 --> P5 --> P6 --> EN

    classDef manager fill:#FFF0D9,stroke:#E08A00,color:#3A2500
    classDef system fill:#ECEFF1,stroke:#607D8B,color:#1C2A33
    classDef terminal fill:#263238,stroke:#263238,color:#FFFFFF

    class P1 manager
    class P2,P3,P4,P5,P6 system
    class ST,EN terminal
```

---

## 4. Request Status Model

The sources fix only part of the workflow: BR-7 (a response note is needed before `Answered`) and BR-3 / BR-4 (closed requests are read-only and can only be reopened by an explicit event). The other transitions below are proposed (see A-3) and must be confirmed by the team.

### 4.1 State diagram

```mermaid
stateDiagram-v2
    direction LR
    %% The alias is declared after the first transition so the layout reads left to right.
    [*] --> Open : T1 submit request
    state "In Progress" as InProgress
    Open --> InProgress : T2 start handling - needs an assignee
    InProgress --> Answered : T3 mark answered - needs a response note
    Answered --> Closed : T4 close request
    Answered --> InProgress : T5 customer follow-up
    Closed --> Open : T6 reopening event

    note right of Closed
        Read-only. Only the reopening event T6 can change a closed request (BR-3, BR-4).
    end note
```

### 4.2 Valid transitions

Every transition is recorded as a `StatusChange` (Section 5).

| ID | Transition | Triggered by | Guard | Effect |
|---|---|---|---|---|
| T1 | *(new)* → Open | The customer submits a request | All required fields are filled (FR-06, AC-05) | The request is created and the first status change is recorded |
| T2 | Open → In Progress | The assignee starts handling the request | The request has an active assignee, and the actor is that assignee or a manager | The status change is recorded |
| T3 | In Progress → Answered | The assignee marks the request as answered | At least one response note exists (BR-7, AC-07) | The customer can see the response |
| T4 | Answered → Closed | The assignee or a manager closes the request | None | The request becomes read-only (BR-3) and moves to the closed list (BR-8) |
| T5 | Answered → In Progress | The customer adds additional information (FR-09), or the assignee resumes work | None | The request returns to the assignee's queue |
| T6 | Closed → Open | An authorized user performs the reopening event (BR-4, AC-08) | The actor is a manager (A-4) | The request can be edited again, the event is recorded, and the assignee stays unless the manager changes it |

### 4.3 Blocked transitions

Everything that is not listed in 4.2 is blocked. These are the cases worth testing:

| ID | Attempted change | Why it is blocked |
|---|---|---|
| IT-1 | Open → Answered | Handling must start first; the request has to pass through In Progress. |
| IT-2 | Open → Closed | A request that has not been answered cannot be closed (A-3). |
| IT-3 | In Progress → Open | No transition back to Open exists. Reassigning a request does not change its status. |
| IT-4 | In Progress → Closed | The request must be answered before it is closed. |
| IT-5 | Answered → Open | Not defined. A customer follow-up moves the request to In Progress (T5). |
| IT-6 | Closed → In Progress | A closed request can only be reopened, and reopening leads to Open (BR-4). |
| IT-7 | Closed → Answered | Same as IT-6. |
| IT-8 | T2 without an active assignee | A request needs a responsible person before work starts (A-3). |
| IT-9 | T3 without a response note | At least one response note is required (BR-7, AC-07). |
| IT-10 | T6 by a user who is not authorized | Reopening needs an authorized user (AC-08, A-4). |

Also blocked: any edit of a `Closed` request (BR-3) and any change from a status to itself.

**Testing hint:** the README asks for at least one test case per status transition. T1 to T6 give the positive cases and IT-1 to IT-10 the negative cases for `docs/tests.md`.

---

## 5. Conceptual Domain Model

### 5.1 Class diagram

```mermaid
classDiagram
    direction LR
    class User {
        email : String
        passwordHash : String
        role : Role
        isEmailVerified : Boolean
        failedLoginCount : Integer
        lockedUntil : DateTime
    }
    class Request {
        title : String
        description : String
        urgency : UrgencyLevel
        status : RequestStatus
        createdAt : DateTime
    }
    class Category {
        name : String
    }
    class Assignment {
        assignedAt : DateTime
        endedAt : DateTime
    }
    class ResponseNote {
        content : String
        createdAt : DateTime
    }
    class AdditionalInfo {
        content : String
        createdAt : DateTime
    }
    class Attachment {
        fileName : String
        fileType : String
        uploadedAt : DateTime
    }
    class StatusChange {
        fromStatus : RequestStatus
        toStatus : RequestStatus
        changedAt : DateTime
    }
    class SecureToken {
        purpose : String
        expiresAt : DateTime
        usedAt : DateTime
    }
    class RequestReport {
        periodStart : Date
        periodEnd : Date
        openCount : Integer
        answeredCount : Integer
        closedCount : Integer
    }
    class Role {
        <<enumeration>>
        CUSTOMER
        AGENT
        MANAGER
    }
    class RequestStatus {
        <<enumeration>>
        OPEN
        IN_PROGRESS
        ANSWERED
        CLOSED
    }
    class UrgencyLevel {
        <<enumeration>>
        LOW
        MEDIUM
        HIGH
    }

    User "1" --> "0..*" Request : submits
    Request "0..*" --> "1" Category : classified in
    Request "1" *-- "0..*" Assignment : assignment history
    Assignment "0..*" --> "1" User : assignee
    Assignment "0..*" --> "1" User : assigned by
    Request "1" *-- "0..*" ResponseNote : responses
    User "1" --> "0..*" ResponseNote : writes
    Request "1" *-- "0..*" AdditionalInfo : follow-ups
    User "1" --> "0..*" AdditionalInfo : adds
    Request "1" *-- "0..*" Attachment : attachments
    Request "1" *-- "1..*" StatusChange : status history
    StatusChange "0..*" --> "1" User : changed by
    User "1" *-- "0..*" SecureToken : owns
    Request <.. RequestReport : summarizes
    User ..> Role
    Request ..> RequestStatus
    Request ..> UrgencyLevel
    StatusChange ..> RequestStatus

    note for Assignment "At most one assignment per request is active (endedAt is empty). BR-1, BR-2"
    note for StatusChange "A change that leaves CLOSED is the explicit reopening event. BR-4"
```

Attributes are conceptual. Data types and identifiers will be fixed in the design phase (`docs/design.md`).

**Modeling decisions**

- **Roles are values, not subclasses.** `User.role` holds `CUSTOMER`, `AGENT` or `MANAGER`, because a customer can be promoted to agent (FR-11) and the same user then changes role.
- **History is kept as records.** `Assignment` keeps who was responsible and when (BR-1, BR-2). `StatusChange` keeps every transition, and a change that leaves `CLOSED` is the explicit reopening event (BR-4).
- **Two kinds of notes.** `ResponseNote` (written by the assignee) and `AdditionalInfo` (written by the customer) are separate, so BR-7 counts only support responses.
- **Reports are derived.** `RequestReport` is computed from requests and does not have to be stored.

### 5.2 Concepts

| Concept | Description | Key attributes | Sources |
|---|---|---|---|
| `User` | A person who uses the system. Has exactly one role. A customer can be promoted to agent by a manager. | `email` (unique), `passwordHash`, `role`, `isEmailVerified`, `failedLoginCount`, `lockedUntil` | FR-01, FR-03, FR-10 to FR-12, NFR-01, NFR-03 |
| `Request` | A support request submitted by a customer. Its `status` follows the state machine of Section 4. | `title`, `description`, `urgency`, `status`, `createdAt` | FR-06, FR-08, BR-3 |
| `Category` | The classification the customer chooses when registering a request. | `name` | FR-06 |
| `Assignment` | One period in which one person is responsible for a request. The list of assignments is the assignment history. | `assignedAt`, `endedAt` | FR-13 to FR-15, BR-1, BR-2 |
| `ResponseNote` | A note written by the assignee as part of the answer. All notes are kept. | `content`, `createdAt` | FR-17, BR-7 |
| `AdditionalInfo` | A message the customer adds to a request that is not closed. | `content`, `createdAt` | FR-09 |
| `Attachment` | A file or image the customer attaches to a request (optional feature). | `fileName`, `fileType`, `uploadedAt` | FR-07 |
| `StatusChange` | One record of a status transition: old status, new status, who and when. It gives the lifecycle history of a request. | `fromStatus`, `toStatus`, `changedAt` | FR-18, BR-4 |
| `SecureToken` | A time-limited, single-use token sent by email, either to verify an email address or to reset a password. | `purpose`, `expiresAt`, `usedAt` | FR-02, FR-05, FR-22, NFR-04 |
| `RequestReport` | A summary of how many requests are open, answered and closed in a period. | `periodStart`, `periodEnd`, `openCount`, `answeredCount`, `closedCount` | FR-21 |

### 5.3 Relationships

| ID | Association | Multiplicity | Rule |
|---|---|---|---|
| R1 | `User` submits `Request` | 1 to 0..* | The submitter has the role `CUSTOMER`. |
| R2 | `Request` is classified in `Category` | * to 1 | A category is required (AC-05). |
| R3 | `Request` has `Assignment` | 1 to 0..* | At most one assignment is active (BR-1). Each change creates a new record (BR-2). |
| R4 | `Assignment` has an assignee (`User`) | * to 1 | The assignee has the role `AGENT` or `MANAGER` (FR-20). |
| R5 | `Assignment` was made by (`User`) | * to 1 | The user has the role `MANAGER` (FR-13). |
| R6 | `Request` has `ResponseNote` | 1 to 0..* | At least one note is required before `ANSWERED` (BR-7). |
| R7 | `User` writes `ResponseNote` | 1 to 0..* | The author has the role `AGENT` or `MANAGER`. |
| R8 | `Request` has `AdditionalInfo` | 1 to 0..* | Allowed only while the request is not `CLOSED` (BR-3). |
| R9 | `User` adds `AdditionalInfo` | 1 to 0..* | The author is the customer who submitted the request. |
| R10 | `Request` has `Attachment` | 1 to 0..* | Optional (FR-07). |
| R11 | `Request` has `StatusChange` | 1 to 1..* | At least the creation record (T1). |
| R12 | `StatusChange` is made by (`User`) | * to 1 | Every change has an actor. |
| R13 | `User` owns `SecureToken` | 1 to 0..* | Expired or already used tokens are rejected (AC-02, AC-04). |
| R14 | `RequestReport` summarizes `Request` | derived | Requests created inside the report period (A-6). |

### 5.4 Enumerations

| Enumeration | Values | Note |
|---|---|---|
| `Role` | `CUSTOMER`, `AGENT`, `MANAGER` | One role per user. Customers cannot change their own role (FR-12). |
| `RequestStatus` | `OPEN`, `IN_PROGRESS`, `ANSWERED`, `CLOSED` | Workflow of Section 4. |
| `UrgencyLevel` | `LOW`, `MEDIUM`, `HIGH` | The sources name only "high urgency". The other values are assumed (A-5). |

---

## 6. Traceability

### 6.1 Business rules

| Rule | Where it appears |
|---|---|
| BR-1 One active assignee per request | `Assignment` (R3), AD-01 "Record the assignment" |
| BR-2 Assignment changes are recorded | `Assignment` history (R3), AD-01 "Record the assignment" |
| BR-3 Closed requests cannot be edited | T4, AD-02, R8 |
| BR-4 Reopening only through an explicit event | T6, AD-01, `StatusChange` |
| BR-5 High urgency first in the queue | AD-03 sorting, `UrgencyLevel` |
| BR-6 Only high urgency shown when any exists | AD-03 filter (see A-1) |
| BR-7 Response note before `Answered` | T3, AD-01, AD-02, R6 |
| BR-8 Closed list separate from the queue | T4, AD-01, AD-03 |

### 6.2 Requirements

| Requirements | Covered by |
|---|---|
| FR-01 to FR-05, FR-22, NFR-01, NFR-03, NFR-04 | `User`, `SecureToken` (domain model only, no activity diagram) |
| FR-06, AC-05 | AD-01 (form and validation), T1, `Request`, `Category` |
| FR-07 | AD-01 (attach files), `Attachment` |
| FR-08, FR-09 | AD-01 (view response, add information), T5, `AdditionalInfo` |
| FR-10 to FR-12, AC-09, NFR-02 | `User.role`, `Role`, authorization check in AD-02 |
| FR-13 to FR-15, FR-20, AC-06 | AD-01 (assignment), `Assignment` |
| FR-16 | AD-03 |
| FR-17, AC-07 | AD-01 (response note), `ResponseNote` |
| FR-18, AC-08 | Section 4, AD-02 |
| FR-19 | Managers can see all requests; no separate flow is drawn |
| FR-21 | AD-04, `RequestReport` |

---

## 7. Assumptions and Open Issues

The source files leave the points below open or contradict each other. This document makes the decision shown in the last column; the team should confirm or change it.

| ID | Issue | Decision in this document |
|---|---|---|
| A-1 | **BR-6 differs between the files.** The README says that if any high-urgency request exists, only high-urgency requests are shown. `requirements.md` says that if all requests are high urgency, only high-urgency requests are shown, which is always true and has no effect. | AD-03 follows the README. `requirements.md` should be corrected to match. |
| A-2 | **"Open request" is used loosely** (agent queue, FR-09, reports). | The queue holds requests with status `Open` or `In Progress`. Customers may add information to any request that is not `Closed`, because BR-3 is the only restriction. The report counts `Open`, `Answered` and `Closed` (see A-6). |
| A-3 | **The transitions are only partly defined.** The sources fix BR-7 and the closed and reopening rules. | Section 4 proposes T1 to T6 and blocks everything else. Choices to confirm: T5 (`Answered` to `In Progress`) for customer follow-up, reopening leads to `Open`, T2 needs an assignee, an unanswered request cannot be closed directly, and T3 checks that at least one note exists in total (not one new note per cycle). |
| A-4 | **Who may do what** is not fixed. FR-18 says "agents and managers", AC-08 says "authorized". | An agent changes the status only of requests assigned to them, a manager can change any request, only a manager can reopen, and customers never change a status directly (T5 happens when they add information). |
| A-5 | **Urgency levels** are not listed. Only "high urgency" is named. | `LOW`, `MEDIUM` and `HIGH` are assumed. Requests with the same urgency are ordered oldest first. Categories are a predefined list, and managing that list is not specified. |
| A-6 | **The report definition** is not detailed: meaning of the date range, who generates it, how "open" is counted. | A manager selects the range. Requests created inside the range (both dates included) are counted by their current status. `In Progress` requests are not part of the three required counts; they could be added so that the totals add up. |
| A-7 | **Attachments:** allowed file types and size limits are not specified. | Not modeled. Only the existence of `Attachment` is shown (FR-07, priority Could). |
