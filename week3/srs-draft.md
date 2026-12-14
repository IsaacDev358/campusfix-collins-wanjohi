# Software Requirements Specification (SRS)

**Course:** ICS 2314 Software Engineering

**Name:** Collins Wanjohi

**Registration No.:** SCT 253-032/2023

**Deliverable:** Week 3, SRS Draft

---

## 1. Introduction

### 1.1 Purpose
This document defines the functional and non-functional requirements for **CampusFix**, a prototype system designed to manage university facilities faults. It serves as the primary reference for the design, implementation, and testing phases of the semester project.

### 1.2 Scope
CampusFix is a web-based application that supports the full lifecycle of a facilities fault:
- **In Scope:** Fault reporting, logging, triage, assignment, status updates, resolution, closure, and basic administrative dashboards.
- **Out of Scope:** Integration with financial/HR systems, spare parts inventory, preventive maintenance scheduling, and non-facilities IT support.

### 1.3 Definitions
- **Ticket:** A unique record of a reported fault.
- **Triage:** The process of assessing a ticket's priority and categorizing it.
- **Recurring Fault:** Three or more tickets sharing the same location and category.
- **Increment:** A small, functional slice of the system built sequentially (see Week 2 Process Model).

## 2. Overall Description

### 2.1 User Characteristics
| Role | Description |
| --- | --- |
| **Reporter** (Student/Staff) | Reports faults; needs a simple interface and status visibility. |
| **Admin** | Manages users; assigns priority and ownership to tickets. |
| **Technician** | Receives assigned tasks; updates progress and marks as resolved. |

### 2.2 Assumptions and Dependencies
- Users have access to a web browser and a university network.
- The system relies on a MySQL database (via XAMPP) for data persistence.
- Password hashing is handled by the Flask-Bcrypt extension.
- Feedback is provided by the course lecturer rather than real stakeholders.

## 3. Functional Requirements

### 3.1 Module 1: Fault Reporting (Increment 1)
| ID | Requirement | Priority |
| --- | --- | --- |
| **FR-01** | The system shall allow any user to submit a fault report. The report must include: **Location** (a free-text field, e.g., "Lab 101, Building A"), **Category** (e.g., Electrical, Plumbing, Furniture), and **Description** (a brief text summary). | High |
| **FR-02** | The system shall assign a unique Ticket ID and timestamp to every report automatically. | High |
| **FR-03** | The system shall allow users to attach a maximum of **5 photos** per report, with each file under **5MB**. Uploads exceeding these limits shall be rejected with a clear error message. | Medium |

### 3.2 Module 2: Triage and Assignment (Increment 2)
| ID | Requirement | Priority |
| --- | --- | --- |
| **FR-04** | Admins shall be able to view a list of all open tickets. The default view shall be sorted by **date created** (newest first), with filtering by status, priority, and location available. | High |
| **FR-05** | Admins shall assign a Priority level (Low, Medium, High, Critical) to each ticket. | High |
| **FR-06** | Admins shall assign a specific Technician to a ticket. If no Technician is assigned, the ticket shall remain flagged as **"Unassigned"** in the queue until an Admin assigns one. | High |

### 3.3 Module 3: Progress and Resolution (Increment 3)
| ID | Requirement | Priority |
| --- | --- | --- |
| **FR-07** | Technicians shall update the status of a ticket (e.g., "In Progress," "Resolved"). | High |
| **FR-08** | Technicians shall add notes to a ticket. Notes are **public**: visible to the Reporter, Admins, and all Technicians on that ticket. | Medium |
| **FR-09** | The system shall prevent a ticket from being closed without a "Resolved" status. | High |
| **FR-10** | If the Reporter indicates a fault is still broken after resolution, the ticket shall support a **"Re-open"** action, returning it to the active queue with its full history preserved. | Medium |

### 3.4 Module 4: Administrative Views (Increment 4)
| ID | Requirement | Priority |
| --- | --- | --- |
| **FR-11** | The system shall display the elapsed time since a ticket was opened, formatted in **hours and days** (e.g., "26 hours" / "3 days") for readability. | Medium |
| **FR-12** | The system shall identify recurring faults as **3 or more tickets sharing the same location and category**, and shall escalate such tickets to **High priority** automatically for Admin review. | Low |

## 4. Non-Functional Requirements

### 4.1 Performance
- **NFR-01:** The system shall load the main dashboard in under 2 seconds on a standard campus network.
- **NFR-02:** The system shall support at least 50 concurrent users without degradation.

### 4.2 Security
- **NFR-03:** Passwords shall be hashed using **Flask-Bcrypt** before storage; plaintext passwords shall never be stored or logged.
- **NFR-04:** Access control shall ensure Technicians only see tickets assigned to them, while Admins see all tickets.

### 4.3 Usability
- **NFR-05:** The reporting interface shall be usable by a first-time user without training.
- **NFR-06:** The system shall follow a **mobile-first** responsive design, prioritising the phone experience while remaining fully functional on desktop browsers.

### 4.4 Reliability
- **NFR-07:** The system shall maintain an audit log of all status changes and user actions.

## 5. Decision Log

| ID | Decision | Rationale |
| --- | --- | --- |
| D-01 | Location is a free-text field | Simpler for reporters; structured addresses deferred to future work. |
| D-02 | Max 5 photos, 5MB each | Prevents abuse (huge files, bulk uploads) while keeping evidence useful. |
| D-03 | Default sort by date | Recency is the most universally understood ordering; priority filtering remains available. |
| D-04 | "Unassigned" state for tickets | Makes gaps in the queue visible instead of hiding them. |
| D-05 | Notes are public | Keeps reporters informed; avoids the complexity of internal-only threads in a prototype. |
| D-06 | Re-open action supported | Fixes sometimes fail; reporters need a path to reopen without losing history. |
| D-07 | Elapsed time in hours/days | "1440 minutes" is unreadable; human-friendly units aid triage. |
| D-08 | Recurring = 3+ tickets, same location + category, auto-escalate to High priority | Turns repeated complaints into a visible signal that justifies attention. |
| D-09 | Flask-Bcrypt for password hashing | Standard, well-documented Flask extension. |
| D-10 | Mobile-first design | Reporters are mostly students on phones; the reporting flow must work there first. |# Software Requirements Specification (SRS)

**Course:** ICS 2314 Software Engineering

**Name:** Collins Wanjohi

**Registration No.:** SCT 253-032/2023

**Deliverable:** Week 3, SRS Draft

---

## 1. Introduction

### 1.1 Purpose
This document defines the functional and non-functional requirements for **CampusFix**, a prototype system designed to manage university facilities faults. It serves as the primary reference for the design, implementation, and testing phases of the semester project.

### 1.2 Scope
CampusFix is a web-based application that supports the full lifecycle of a facilities fault:
- **In Scope:** Fault reporting, logging, triage, assignment, status updates, resolution, closure, and basic administrative dashboards.
- **Out of Scope:** Integration with financial/HR systems, spare parts inventory, preventive maintenance scheduling, and non-facilities IT support.

### 1.3 Definitions
- **Ticket:** A unique record of a reported fault.
- **Triage:** The process of assessing a ticket's priority and categorizing it.
- **Recurring Fault:** Three or more tickets sharing the same location and category.
- **Increment:** A small, functional slice of the system built sequentially (see Week 2 Process Model).

## 2. Overall Description

### 2.1 User Characteristics
| Role | Description |
| --- | --- |
| **Reporter** (Student/Staff) | Reports faults; needs a simple interface and status visibility. |
| **Admin** | Manages users; assigns priority and ownership to tickets. |
| **Technician** | Receives assigned tasks; updates progress and marks as resolved. |

### 2.2 Assumptions and Dependencies
- Users have access to a web browser and a university network.
- The system relies on a MySQL database (via XAMPP) for data persistence.
- Password hashing is handled by the Flask-Bcrypt extension.
- Feedback is provided by the course lecturer rather than real stakeholders.

## 3. Functional Requirements

### 3.1 Module 1: Fault Reporting (Increment 1)
| ID | Requirement | Priority |
| --- | --- | --- |
| **FR-01** | The system shall allow any user to submit a fault report. The report must include: **Location** (a free-text field, e.g., "Lab 101, Building A"), **Category** (e.g., Electrical, Plumbing, Furniture), and **Description** (a brief text summary). | High |
| **FR-02** | The system shall assign a unique Ticket ID and timestamp to every report automatically. | High |
| **FR-03** | The system shall allow users to attach a maximum of **5 photos** per report, with each file under **5MB**. Uploads exceeding these limits shall be rejected with a clear error message. | Medium |

### 3.2 Module 2: Triage and Assignment (Increment 2)
| ID | Requirement | Priority |
| --- | --- | --- |
| **FR-04** | Admins shall be able to view a list of all open tickets. The default view shall be sorted by **date created** (newest first), with filtering by status, priority, and location available. | High |
| **FR-05** | Admins shall assign a Priority level (Low, Medium, High, Critical) to each ticket. | High |
| **FR-06** | Admins shall assign a specific Technician to a ticket. If no Technician is assigned, the ticket shall remain flagged as **"Unassigned"** in the queue until an Admin assigns one. | High |

### 3.3 Module 3: Progress and Resolution (Increment 3)
| ID | Requirement | Priority |
| --- | --- | --- |
| **FR-07** | Technicians shall update the status of a ticket (e.g., "In Progress," "Resolved"). | High |
| **FR-08** | Technicians shall add notes to a ticket. Notes are **public**: visible to the Reporter, Admins, and all Technicians on that ticket. | Medium |
| **FR-09** | The system shall prevent a ticket from being closed without a "Resolved" status. | High |
| **FR-10** | If the Reporter indicates a fault is still broken after resolution, the ticket shall support a **"Re-open"** action, returning it to the active queue with its full history preserved. | Medium |

### 3.4 Module 4: Administrative Views (Increment 4)
| ID | Requirement | Priority |
| --- | --- | --- |
| **FR-11** | The system shall display the elapsed time since a ticket was opened, formatted in **hours and days** (e.g., "26 hours" / "3 days") for readability. | Medium |
| **FR-12** | The system shall identify recurring faults as **3 or more tickets sharing the same location and category**, and shall escalate such tickets to **High priority** automatically for Admin review. | Low |

## 4. Non-Functional Requirements

### 4.1 Performance
- **NFR-01:** The system shall load the main dashboard in under 2 seconds on a standard campus network.
- **NFR-02:** The system shall support at least 50 concurrent users without degradation.

### 4.2 Security
- **NFR-03:** Passwords shall be hashed using **Flask-Bcrypt** before storage; plaintext passwords shall never be stored or logged.
- **NFR-04:** Access control shall ensure Technicians only see tickets assigned to them, while Admins see all tickets.

### 4.3 Usability
- **NFR-05:** The reporting interface shall be usable by a first-time user without training.
- **NFR-06:** The system shall follow a **mobile-first** responsive design, prioritising the phone experience while remaining fully functional on desktop browsers.

### 4.4 Reliability
- **NFR-07:** The system shall maintain an audit log of all status changes and user actions.

## 5. Decision Log

| ID | Decision | Rationale |
| --- | --- | --- |
| D-01 | Location is a free-text field | Simpler for reporters; structured addresses deferred to future work. |
| D-02 | Max 5 photos, 5MB each | Prevents abuse (huge files, bulk uploads) while keeping evidence useful. |
| D-03 | Default sort by date | Recency is the most universally understood ordering; priority filtering remains available. |
| D-04 | "Unassigned" state for tickets | Makes gaps in the queue visible instead of hiding them. |
| D-05 | Notes are public | Keeps reporters informed; avoids the complexity of internal-only threads in a prototype. |
| D-06 | Re-open action supported | Fixes sometimes fail; reporters need a path to reopen without losing history. |
| D-07 | Elapsed time in hours/days | "1440 minutes" is unreadable; human-friendly units aid triage. |
| D-08 | Recurring = 3+ tickets, same location + category, auto-escalate to High priority | Turns repeated complaints into a visible signal that justifies attention. |
| D-09 | Flask-Bcrypt for password hashing | Standard, well-documented Flask extension. |
| D-10 | Mobile-first design | Reporters are mostly students on phones; the reporting flow must work there first. |