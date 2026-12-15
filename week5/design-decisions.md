**Course:** ICS 2314 Software Engineering / **Name:** Collins Wanjohi /
**Registration No.:** SCT 253-032/2023 / **Deliverable:** Week 5, Design Decisions

## Decision 1: Authentication and Session Management

| Field | Content |
|-------|---------|
| **Decision** | Use Flask-Bcrypt for password hashing and server-side sessions for authentication. |
| **Driven by** | NFR-03 (passwords hashed before storage) and NFR-04 (role-based access control). |
| **Options considered** | (1) Flask-Bcrypt + server-side sessions. (2) JWT tokens with a separate token store. |
| **Chosen option and reasons** | Flask-Bcrypt + server-side sessions. Simpler to implement for a solo developer, no need for a separate token store, and Flask's built-in session management handles expiration automatically. |
| **Why this one won** | Meets NFR-03 and NFR-04 with minimal infrastructure. JWT would require a token store (Redis or database table), adding deployment complexity that conflicts with the single-server constraint. |
| **Trade-off accepted** | Server-side sessions tie users to a specific server instance, limiting horizontal scalability. This is acceptable given the 50-user ceiling and solo development constraint. |
| **Requirements it supports** | FR-13, NFR-03, NFR-04 |

## Decision 2: Ticket Closure Authority

| Field | Content |
|-------|---------|
| **Decision** | Only Admins may close a ticket; Technicians mark tickets as "Resolved" but cannot close them. |
| **Driven by** | Organisational constraint (facilities management must verify repairs before closure) and a gap in the SRS where no requirement specified who closes a ticket. |
| **Options considered** | (1) Admin-only closure. (2) Technician closure after resolution. |
| **Chosen option and reasons** | Admin-only closure. This ensures a quality check: the Technician fixes the fault, but the Admin verifies it is truly resolved before closing. This matches the real-world workflow in facilities management where supervisors approve completed work. |
| **Why this one won** | Aligns with the incremental workflow (report → triage → progress → closure) and the Admin's role in facilities management. Adds a verification step that reduces false closures. |
| **Trade-off accepted** | Technicians cannot independently close tickets, which may slow down resolution for minor faults. This is acceptable because the Admin review adds accountability, and the system already supports re-opening by the Reporter if the fix was inadequate. |
| **Requirements it supports** | FR-09 (prevent closure without "Resolved" status), NFR-04 (access control) |

## Decision 3: Location as Free-Text Field

| Field | Content |
|-------|---------|
| **Decision** | Location is a free-text field (e.g., "Lab 101, Building A") rather than a structured address with building, floor, and room codes. |
| **Driven by** | Decision D-01 from the SRS and the constraint of solo development with a semester deadline. |
| **Options considered** | (1) Free-text location. (2) Structured address with dropdowns for building, floor, and room. |
| **Chosen option and reasons** | Free-text location. Simpler for reporters to use (no navigation through dropdowns), reduces database complexity (no lookup tables for buildings), and avoids the upfront effort of maintaining a building/room registry. |
| **Why this one won** | Faster to implement, lower barrier to entry for reporters, and sufficient for the prototype. Structured addresses would require a separate lookup table and admin interface to maintain it, which is out of scope for the semester project. |
| **Trade-off accepted** | Free-text locations are less queryable (e.g., "show all tickets in Building A" requires string matching, not a clean filter). This is acceptable because the recurring-fault rule (FR-12) already handles pattern detection by matching location strings, and structured addresses are deferred to future work. |
| **Requirements it supports** | FR-01, D-01 |

