# CampusFix: Process Model Justification and Project Plan

**Course:** ICS 2314 Software Engineering

**Name:** Collins Wanjohi

**Registration No.:** SCT 253-032/2023

**Deliverable:** Week 2, Process Model Justification

---

## The model I chose

I chose the **Incremental model**. I gather the requirements and plan the overall architecture up front, like Waterfall, but I do not build the whole system in one pass. Instead I split it into small slices, called increments, and build them one after another. Each increment gets its own short cycle of design, coding and testing, and when it is done I have a working system that does a bit more than before. For CampusFix the increments follow the fault workflow: first reporting and logging a fault, then triage and assignment, then progress updates and closure, and finally the views that show administration what is open, how old it is and where problems repeat.

## Why it fits CampusFix

**The problem is well understood and the workflow is a clear chain.** A fault is reported, logged, triaged, assigned, updated, fixed and closed. Because the steps are so clear, the requirements are fairly stable and I can plan the whole system up front. The chain also splits naturally into increments, one or two steps each.

**The scope is deliberately small.** CampusFix is a prototype with no finance, HR or inventory. Each increment is small enough for one person to finish in a short time, and the overall risk is low.

**The course requires documents in a defined order.** The SRS, use cases, architecture and UML all come before the code. Incremental lets me write them first and then build against them, so the documents and the software stay consistent.

**A real change request will arrive.** With Incremental, I can absorb it as a new increment or a change to a later one. The earlier increments are already working and tested, so the change does not force me to reopen the whole design.

**I work alone first, then join a team in Week 7.** Increments with clear boundaries give teammates natural pieces to take over. The SRS and architecture explain how the pieces fit together, so the handover does not depend on what is in my head.

**My feedback is limited.** CampusFix has four real stakeholder groups (students and staff, facilities management, maintenance technicians and university administration), but I probably cannot interview them. The lecturer is my most likely source of feedback. A working increment at the end of each cycle gives me something concrete to show and ask about at regular points.

**I want something running early.** A working prototype is due by Week 14. With Incremental, the report-and-log feature runs first and everything else grows from it, so I am never waiting until the end to find out whether the system works.

## Why I did not choose the others

**Waterfall.** It matches the stable requirements and the document-first deliverables, but nothing runs until the end. When the change request arrives late, I would have to go back through finished phases, and any design mistake would only show up when it is expensive to fix.

**Spiral.** Spiral's value is repeating risk analysis on large, uncertain, costly projects. CampusFix is small and well understood, so the risk analysis on every loop would take more of my time than the risks it catches, especially working alone.

**Agile/Scrum.** It relies on a product owner, frequent feedback from real users, and a team with roles and regular meetings. I am solo for Weeks 1 to 5 and cannot reach the four stakeholder groups, so most of that would be ritual with nobody to do it with. It also treats up-front documentation as secondary, while this course requires the SRS and UML in a set order.

## Risks and limits of my choice

**A flaw in the architecture hits every increment.** Each increment builds on the shared design, so a bad decision early on spreads. *What I will do:* review the architecture carefully in Week 5 before writing any code, and keep modules loosely coupled so one can change without breaking the rest.

**Increments may be sized badly.** If one grows too big, I lose the benefit of early working software. *What I will do:* tie each increment to one or two steps of the workflow, and set a time limit for it.

**New increments may break old ones.** *What I will do:* keep tests for earlier increments and re-run them after every new one.

**The change request may touch several increments.** *What I will do:* keep a requirements list and a short change log, so I can see straight away which parts are affected.

**The handover in Week 7 may go badly.** *What I will do:* keep the SRS, diagrams and README up to date as I go, not at the end.

**Feedback may be thin if only the lecturer reviews my work.** *What I will do:* check each increment against acceptance criteria written in the SRS, and ask for feedback at fixed points.

# Project Plan: CampusFix

## 1. Project Objectives
Deliver a working prototype of CampusFix that demonstrates a full professional software engineering process, from requirements to maintenance, by Week 14.

## 2. Phases and Milestones

### Phase 1: Inception & Specification (Weeks 1–3)
*   **Week 1:** Define problem statement, identify stakeholders, and set up repository.
*   **Week 2:** Justify software process model (Incremental) and create project plan.
*   **Week 3:** Draft Software Requirements Specification (SRS).

### Phase 2: Design (Weeks 4–5)
*   **Week 4:** Create use-case model, UML class diagrams, and sequence diagrams.
*   **Week 5:** Define system architecture and complete individual prototype foundation.

### Phase 3: Implementation – Increment 1 (Weeks 6–7)
*   **Week 6:** Implement fault reporting and logging (Increment 1).
*   **Week 7:** **Team Formation.** Merge individual work with team members; integrate reporting module into team codebase.

### Phase 4: Implementation – Increment 2 (Weeks 8–9)
*   **Week 8:** Implement triage and assignment features (Increment 2).
*   **Week 9:** Implement progress updates and resolution workflow (Increment 3).

### Phase 5: Implementation – Increment 3 (Weeks 10–11)
*   **Week 10:** Implement administrative views and dashboards (Increment 4).
*   **Week 11:** Integrate all increments; perform system-wide testing.

### Phase 6: Verification & Validation (Weeks 12–13)
*   **Week 12:** Finalize testing evidence (unit, integration, and E2E tests). Update quality plan.
*   **Week 13:** Respond to "real change request" with refactoring evidence; finalize technical documentation.

### Phase 7: Closure (Week 14)
*   **Week 14:** Final presentation and individual defense. Submit all documentation and code.

## 3. Risk Management
| Risk | Mitigation |
| --- | --- |
| Scope creep | Strictly adhere to the SRS; log all changes as "future work." |
| Team integration issues | Maintain clean, modular code and up-to-date documentation during Weeks 1–5. |
| Technical debt | Write tests alongside code in each increment; refactor weekly. |

## 4. Configuration Management
- **Branching:** `main` for stable releases; `feature/<name>` for development.
- **Version Control:** Git with meaningful commit messages and Pull Requests for all merges.
- **Documentation:** All deliverables stored in `week1/` through `week14/` folders.