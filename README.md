# campusfix-collins-wanjohi
ICS 2314 Software Engineering semester project — a facilities maintenance tracking system that takes campus faults from report to confirmed fix.
# CampusFix

**ICS 2314: Software Engineering — Semester Project**

A small-scale system for reporting and managing university facilities faults, from first report to confirmed fix.

---

## The problem

Facilities faults on campus — broken projectors, dead computers, water leaks, faulty doors — are currently reported informally. A verbal complaint here, a WhatsApp message there, an email nobody checks, sometimes nothing at all.

Because none of it leaves a record, nobody can answer the basic questions: what's still broken, what's urgent, who's responsible, how long it's been waiting, or whether maintenance is keeping up.

## What CampusFix does

One place to report a fault, one tracked record that follows it through:

> Report → Record → Triage & prioritise → Assign → Update status → Resolve → Close

Every step is timestamped and attributed, so the state of campus maintenance becomes visible, prioritised, owned, and measurable.

## Who it serves

| Stakeholder | What they need |
| --- | --- |
| Students & staff | A simple way to report a fault and see it was acted on |
| Facilities management | A complete, prioritised queue with clear ownership |
| Maintenance technicians | Know what they're assigned, where, and what to expect |
| University administration | Data on response times, recurring faults, and workload |

## Scope

This is a **prototype**, not a production university system. It does not integrate with finance or HR platforms, manage spare parts inventory, schedule preventive maintenance, or handle IT helpdesk requests. Its purpose is to demonstrate a full professional software engineering process applied end to end.

## Tech stack

- **Language / framework:** _[e.g. Python + Flask]_
- **Database:** _[e.g. SQLite / PostgreSQL]_
- **Frontend:** _[e.g. plain HTML/CSS]_
- **Version control:** Git + GitHub


## Getting started

```bash
git clone https://github.com/<your-username>/campusfix.git
cd campusfix
pip install -r requirements.txt
python app.py
