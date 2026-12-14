**Course:** ICS 2314 Software Engineering

**Name:** Collins Wanjohi

**Registration No.:** SCT 253-032/2023


# Week 4 — Use-Case Model

![Use-case diagram](use-case-diagram.png)

## What drawing the diagram revealed

Drawing the diagram exposed three concrete weaknesses in my Week 3 requirements. First, my SRS had no functional requirement for authentication at all: "Register / Log In" was on the diagram as a use case every actor needs, but it traced to nothing, because NFR-03 only demanded hashed passwords. A use case with no requirement behind it is exactly what the traceability check exists to catch, so I added FR-13. Second, my earlier sketch had automatic recurrence escalation as its own use case, which is wrong by definition: FR-12 fires with no actor present, and a use case is something an actor wants to achieve. It is now a numbered step inside UC-05 Triage Ticket. Third, I had drawn "Attach Photos" as a separate oval hanging off Report a Fault, but as an extend-only oval it connected to no actor, breaking the rule that every oval touches an actor; photos are now steps 3 and 4 inside UC-01, and I chose a correct diagram over the optional extend relationship. I also split the vague "Log in / Register" oval into the single goal "Register Account", since logging in is a means, not a goal an actor pursues for its own sake.

## Changes made to week3/srs-draft.md

- **Added FR-13:** the system shall authenticate users and store a role (Reporter, Admin, Technician) controlling what each may do. Reason: UC-12 needed a requirement to trace to.
- **Added FR-14 and use case UC-13 "Manage User Roles":** settling design decision D-13 (Admin-only role promotion) showed that without this, anyone could self-register as an Admin, defeating NFR-04. This is the one diagram change this week.
- **Reworded FR-01:** reporting now requires a logged-in account (D-12), so audit entries always name an actor.
- FR-02 to FR-12 are unchanged, so all earlier traceability in week3 remains valid.

All changes are recorded in the SRS v1.3 Decision Log.