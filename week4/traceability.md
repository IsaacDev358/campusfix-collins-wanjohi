# Traceability — Use Cases ↔ Requirements

**Project:** CampusFix — Week 4

## Part A. Use case → requirement(s)

| Use case | Requirement(s) satisfied |
| --- | --- |
| UC-01 Report a Fault | FR-01, FR-02, FR-03 |
| UC-02 View Ticket Status | FR-11 |
| UC-03 Re-open Ticket | FR-10 |
| UC-04 View Open Tickets | FR-04 |
| UC-05 Triage Ticket | FR-05, FR-12 |
| UC-06 Assign Technician | FR-06 |
| UC-07 Update Ticket Status | FR-07 |
| UC-08 Add Note | FR-08 |
| UC-09 Resolve Ticket | FR-07, FR-09 |
| UC-10 Close Ticket | FR-09 |
| UC-11 View Dashboard and Filters | FR-04, FR-11, FR-12 |
| UC-12 Register Account | FR-13 |

## Part B. Requirement → use case(s)

| Requirement | Use case(s) covering it | Covered? |
| --- | --- | --- |
| FR-01 Submit report (location, category, description) | UC-01 | ✅ |
| FR-02 Unique ID and timestamp | UC-01 | ✅ |
| FR-03 Max 5 photos, 5MB each | UC-01 | ✅ |
| FR-04 Open-ticket list, sorted by date | UC-04, UC-11 | ✅ |
| FR-05 Assign priority | UC-05 | ✅ |
| FR-06 Assign technician; "Unassigned" until then | UC-06 | ✅ |
| FR-07 Technician updates status | UC-07, UC-09 | ✅ |
| FR-08 Public notes | UC-08 | ✅ |
| FR-09 No closure without Resolved | UC-09, UC-10 | ✅ |
| FR-10 Re-open on dispute | UC-03 | ✅ |
| FR-11 Elapsed time in hours/days | UC-02, UC-11 | ✅ |
| FR-12 Recurrence = 3+ tickets, same normalised location + category → High | UC-05, UC-11 | ✅ |
| FR-13 Authentication and role assignment *(added in v1.2 — see week4 README)* | UC-12 | ✅ |

Every requirement is covered by at least one use case; no orphans in either direction.