CampusFix — Problem Statement

**Course:** ICS 2314: Software Engineering

**Deliverable:** Week 1 — Problem Statement

**Author:** [Collins Wanjohi]

**Date:** September 2026

---

 *The problem, in plain terms*

You walk into a lab and the projector is dead. Or there's water coming through

the ceiling of a corridor. Or the door to a classroom won't close.

What happens next depends entirely on who you are and how much effort you feel

like putting in. You might tell someone at reception. You might WhatsApp a

friend who knows a technician. You might email a department address nobody

checks. You might fill in a paper form and leave it on a desk. And honestly,

a lot of the time, you just walk away and assume somebody else will say

something.

That's the actual problem. Not broken projectors — those happen everywhere.

The problem is that nothing about this process leaves a record.

 *Who we're building this for*

**Students and teaching staff.** They see the fault first. Right now they have

no easy way to report it, and no way to know whether anyone ever acted on it.

**Facilities management.** They're the ones who should be deciding what gets

fixed first and who does the work. Today they're working from memory and

scattered messages, with no complete picture of what's outstanding.

**Maintenance technicians.** They need to know what they've been asked to do,

where to go, and what they'll find when they get there. Instead they get

chased down corridors by people asking "did you ever fix that?"

**University administration.** They want to know whether maintenance is

actually keeping up. Without any data, nobody can answer that question at all.

*What goes wrong because of it*

Because there's no central record, everything downstream falls apart:

- Nobody can say which faults are still open. So the same broken thing gets
  reported three times by three different people who each assume they're thefirst.
- Urgency gets decided by who complains loudest, not by what's actually
  dangerous. An exposed wire waits behind a squeaky hinge.
- Nobody owns anything. Everyone reasonably assumes someone else has handled
  it, so nobody does.
- There's no timestamp anywhere, so "how long has this been waiting?" has no
  answer.
- A projector that fails every month in the same room generates five separate
  complaints and never one observation that says *this needs replacing*.
- Since none of this is measured, nobody can say whether the service is good
  or bad, which means nobody can improve it.
- And students notice. When reporting feels pointless, they stop doing it, and
  things stay broken quietly.

*What CampusFix does*

One place to report a fault, and one tracked record that follows it all the

way through:

> Someone reports it → the system logs it → it gets triaged and prioritised →

> a technician picks it up → progress gets updated as work happens → it's fixed

> → it's closed.

Every step is timestamped and attributed. That single change answers most of

the questions above without anyone having to remember anything.

*What we're deliberately not doing*

This is a prototype, not a real university IT rollout. We're not connecting to

finance or HR systems, not managing spare parts inventory, not scheduling

preventive maintenance, and not handling IT helpdesk tickets like password

resets. The point is to prove the workflow works and that we applied a proper

engineering process to it — not to build an enterprise platform.

*How we'd know it worked*

If someone can open CampusFix and immediately tell us:

- which faults are still open
- which ones are urgent
- who's responsible for each
- how long each has been waiting
- which rooms keep having the same problem
- whether we're hitting our response-time targets

...then we've solved the problem we set out to solve.

*One-sentence version*

Campus replaces informal, forgettable complaint-chasing with a single tracked

record per fault, so campus maintenance becomes visible, prioritised, owned,

and measurable instead of scattered across WhatsApp threads and other people's

memories.