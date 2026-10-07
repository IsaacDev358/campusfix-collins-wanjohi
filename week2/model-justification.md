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

## Week-by-week plan through Week 5

| Week | What I will do | Deliverable | Done when |
|------|----------------|-------------|-----------|
| 4 | Write the requirements and draft the SRS (functional and non-functional). Identify the actors from the four stakeholder groups and write use cases for the report-to-close workflow. Prioritise the requirements and group them into increments. | Draft SRS, use case descriptions and diagram, and an increment plan | Every step of the workflow has at least one requirement and one use case, and every requirement is assigned to an increment |
| 5 | Finalise the SRS. Design the architecture and draw the main UML diagrams (for example class and sequence). Set up the repo structure and README. Write acceptance criteria for Increment 1. | Final SRS, architecture description, UML diagrams and Increment 1 plan, all committed to the repo | The documents agree with each other, are committed to the repo, and Increment 1 is ready to start coding |