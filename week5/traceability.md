**Course:** ICS 2314 Software Engineering / **Name:** Collins Wanjohi /
**Registration No.:** SCT 253-032/2023 / **Deliverable:** Week 5, Architecture and Design Decisions

# CampusFix Architecture

## 1. System overview

CampusFix is a web-based application that supports the full lifecycle of a facilities fault: reporting, logging, triage, assignment, status updates, resolution, closure, and basic administrative dashboards. The system serves three internal actors—Reporter (students and staff who submit fault reports), Admin (facilities management staff who triage, assign, and manage tickets), and Technician (maintenance staff who perform repairs)—and runs on a single local server with MySQL. University administration is a stakeholder who uses CampusFix indirectly to review ticket volumes, elapsed times, and status summaries to inform funding decisions; it does not hold a user account, submit tickets, or perform any action inside the system boundary. The system boundary therefore includes the web application, its presentation layer, business logic, and local database, and excludes the browser (which is the actor's interface), MySQL (an external data store), and university administration (an external stakeholder served through exported reports and summaries).

## 2. Constraints

**Technical constraint: single-server Flask + MySQL on XAMPP.**
[Prompt: one sentence on how this limits choices. E.g. rules out horizontal scaling, distributed caching, or microservice decomposition; the whole app must fit on one machine.]

**Organisational constraint: solo until Week 7, then a small team.**
[Prompt: one sentence. Solo work means no parallel service teams, no dedicated DevOps, and a design that can be built incrementally by one person before Week 7.]

**Organisational constraint: semester deadline (fixed date, no extension).**
[Prompt: one sentence. This limits scope; no feature that doesn't serve a core use case earns a place.]

**Legal/standards constraint: Kenya Data Protection Act (2019).**
[Prompt: verify and write one sentence. CampusFix stores names, registration numbers, and photos of campus spaces, which are personal data. The Act requires lawful processing, secure storage, and user consent. This limits you to hashed passwords, access controls, and an audit log rather than raw data handling. Confirm whether the Act applies to university systems before citing it.]

## 3. Architecture diagram

![CampusFix Architecture — Layered (Hexagonal) Pattern](architecture-diagram.png)

The diagram follows five rules: every box is one component with one clear job, named by that job; every arrow is labelled with what travels along it; external systems (MySQL, University Administration) are shown with dashed outlines; boxes are grouped into layers (Presentation, Business Logic, Data Access); and a legend explains the shapes. The pattern name, "Layered (Hexagonal) Pattern," appears in the diagram title.

## 4. Pattern choice

### Layered (Hexagonal) Pattern

| Field | Content |
|-------|---------|
| **Pattern** | Layered (Hexagonal) Pattern |
| **How it appears in my design** | The presentation layer (HTML templates, CSS) handles user interaction. The business-logic layer (Flask route handlers, authentication middleware, ticket management) implements use cases. The data-access layer (SQL queries, Flask-SQLAlchemy or raw MySQL connector) handles persistence. External systems (MySQL, browser) sit outside the hexagon. |
| **Why it fits my requirements and constraints** | My requirements are straightforward CRUD operations with role-based access. The constraint of a single server and solo development means I cannot afford complex microservice overhead. A layered pattern keeps concerns separated without adding deployment complexity. |
| **Advantages I am relying on** | Clear separation of concerns makes testing possible (business logic can be unit-tested without the web framework). Easy to add new external systems (e.g., email notifications) without changing core logic. Simple to understand for a solo developer. |
| **Disadvantages I am accepting** | Tight coupling between layers if not careful (e.g., Flask request objects leaking into business logic). Performance bottlenecks at the data-access layer if queries are not indexed. Limited scalability beyond a single server. |
| **One alternative I considered and why I rejected it** | Microservices. Rejected because solo development and a single-server constraint make deploying, monitoring, and debugging multiple services impractical. A monolithic layered app is sufficient for 50 concurrent users on a campus LAN. |

## 5. Components

| Component | Its one job | Use cases it supports | Requirements it supports (FR/NFR) |
|-----------|-------------|----------------------|-----------------------------------|
| Auth Component | Authenticate users and issue session tokens | UC-12, all UCs requiring login | FR-13, NFR-03, NFR-04 |
| Reporting Component | Accept and validate fault reports | UC-01 | FR-01, FR-02, FR-03, FR-13 |
| Triage Component | Display tickets, allow sorting/filtering, assign priority and technician | UC-05, UC-06 | FR-04, FR-05, FR-06, FR-12 |
| Ticket Update Component | Update status, add notes, manage re-open | UC-07, UC-08, UC-09, UC-03 | FR-07, FR-08, FR-09, FR-10 |
| Admin Views Component | Display dashboards, elapsed times, recurring-fault signals | UC-04, UC-10, UC-11 | FR-11, FR-12, NFR-01, NFR-07 |
| User Management Component | Manage user accounts and roles | UC-13 | FR-14, NFR-04 |
| Database Component | Persist all data | All components | FR-02, NFR-03, NFR-07 |

## 6. Non-functional requirements to decisions

| NFR | Architectural decision | How it supports the NFR |
|-----|------------------------|--------------------------|
| NFR-01 (dashboard < 2s) | Single-server MySQL with indexed queries on ticket status, date, and priority columns | Local host reduces network latency; indexed columns allow O(log n) lookups instead of full table scans on the dashboard query |
| NFR-02 (50 concurrent users) | Synchronous Flask app on a single server with MySQL on the same host | Acceptable for 50 users on a campus LAN; the limitation is that beyond 50, a second web server or load balancer would be needed, which is outside the project constraints |
| NFR-03 (bcrypt hashing) | Flask-Bcrypt in the authentication component | Passwords are hashed server-side before any write to the database; no plaintext ever touches storage or logs |
| NFR-04 (technician visibility) | Role-based access control middleware in the route-handling component | Every route handler checks the authenticated user's role before returning data; technicians receive only tickets where technician_id matches their user_id |
| NFR-05 (no training needed) | Mobile-first responsive templates in the presentation layer | Simple form layout, large touch targets, and progressive disclosure keep the reporter interface intuitive without documentation |
| NFR-06 (mobile-first) | CSS framework or custom media queries in the presentation layer | Same as above; desktop is a secondary breakpoint, not the primary design target |
| NFR-07 (audit log) | Dedicated audit_log table written by a post-update hook in the ticket management component | Every status change and role change triggers an insert with user_id, timestamp, old_value, and new_value; this is a cross-cutting concern handled in the business-logic layer, not in individual views |

## 7. Risks and limits

1. **Single point of failure:** The entire application runs on one server with one MySQL instance. If either crashes, the system is unavailable. This is acceptable given the solo development constraint and the 50-user ceiling, but it means CampusFix is not suitable for production deployment without redundancy.
2. **No horizontal scaling:** Adding a second web server or load balancer would require refactoring the session management (currently server-side sessions) and database connection pooling. This is a known limit accepted to meet the semester deadline.
3. **Manual recurring-fault detection:** FR-12 relies on a periodic check (e.g., a cron job or scheduled query) rather than real-time event streaming. This means there may be a delay between the third ticket and the escalation, which is acceptable for a prototype but would need improvement for production.

## 8. If things change

### Scenario A: Ten times as many users (500+ concurrent)

The presentation and business-logic layers would remain the same, but the data-access layer would need to change significantly. A read replica would be added to MySQL for dashboard queries (FR-04, FR-11), and a message queue (e.g., RabbitMQ or Redis) would be introduced to decouple ticket creation from notification logic. The Auth Component would need to migrate from server-side sessions to distributed session storage (e.g., Redis-backed sessions) to support multiple web servers. The Database Component would split into a write database and a read replica.

### Scenario B: A new type of user is added (e.g., External Auditor)

If university administration or an external auditor were given direct system access, a fourth actor would be added. A new component—the Audit Views Component—would be created to handle read-only access to ticket history, audit logs, and recurring-fault trends. The Auth Component and User Management Component would need to support this new role. The presentation layer would add a new template set for the auditor interface. All existing components (Reporting, Triage, Ticket Update) would stay the same, as they do not interact with auditors.

## Changes made to earlier deliverables

During this design pass, I reviewed the stakeholder-vs-role mismatch between Week 1 and Week 4. I confirmed that Admin maps to facilities management (not the entire group), and university administration remains outside the system boundary as an indirect stakeholder. No Week 4 use cases or actors needed changing—only this explanation was added. I also verified that FR-13 and FR-14 correctly support UC-12 and UC-13, and that NFR-03, NFR-04, and NFR-07 are all addressed by architectural decisions in Section 6.

