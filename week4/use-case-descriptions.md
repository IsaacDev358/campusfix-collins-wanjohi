# Use-Case Descriptions

**Project:** CampusFix — Week 4

The three use cases below are the ones that matter most: UC-01 is why the system exists, UC-05 is where all human judgement happens, and UC-10 enforces the rule that stops tickets being waved through unverified.

---

## UC-01: Report a Fault

| Part | Content |
| --- | --- |
| **Name** | Report a Fault |
| **Actor(s)** | Reporter starts it; the Admin takes part later by triaging the result. |
| **Goal** | The Reporter gets a tracked, timestamped record of a facilities fault without needing to know who fixes it. |
| **Precondition** | Reporter is logged in and the report form is reachable. |
| **Main flow** | 1. Reporter opens the report form.<br>2. System displays empty fields for location, category, and description.<br>3. Reporter enters location (free text), picks a category, and types a description.<br>4. System checks that all three fields are filled and any photos meet the limits (FR-03).<br>5. Reporter submits the form.<br>6. System saves the ticket with a unique ID, timestamp, status **Open**, and technician **Unassigned** (FR-02, FR-06).<br>7. System writes an audit-log entry.<br>8. System shows a confirmation containing the Ticket ID. |
| **Alternative flows** | **4a. Missing or invalid fields:** system re-displays the form with error messages and keeps what the Reporter typed; flow returns to step 3.<br>**4b. Photo refused:** a photo over 5MB, or an attempt to exceed 5 photos, is rejected with a clear message; the rest of the form is untouched and the flow returns to step 3. |
| **Postcondition** | One ticket exists in the database with status Open, no technician, a creation timestamp, and one audit entry. The Reporter can quote its Ticket ID. |

---

## UC-05: Triage Ticket

| Part | Content |
| --- | --- |
| **Name** | Triage Ticket |
| **Actor(s)** | Admin starts and completes it. |
| **Goal** | The Admin turns an unclassified report into a prioritised ticket the queue can order correctly. |
| **Precondition** | At least one ticket with status Open exists; Admin is logged in. |
| **Main flow** | 1. Admin opens the ticket queue.<br>2. System lists open tickets sorted by date, newest first (FR-04).<br>3. Admin opens one ticket and reads the location, category, and description.<br>4. System shows the priority options (Low, Medium, High, Critical).<br>5. Admin chooses a priority and saves.<br>6. System checks recurrence: if this is the 3rd or later ticket with the same normalised location and category, priority is raised to High automatically (FR-12).<br>7. System saves the priority, updates the ticket's modified time, and writes an audit entry.<br>8. System re-displays the ticket showing the final priority. |
| **Alternative flows** | **6a. Recurrence escalates:** the automatic check raises the Admin's chosen priority to High and displays a note explaining why; flow continues at step 7 with the escalated value.<br>**6b. Admin changes their mind:** at step 5 the Admin cancels; the ticket keeps its previous state and no audit entry is written. |
| **Postcondition** | The ticket holds exactly one priority value; every priority change is visible in the audit log; the queue's ordering data is unchanged except for the modified time. |

---

## UC-10: Close Ticket

| Part | Content |
| --- | --- |
| **Name** | Close Ticket |
| **Actor(s)** | Admin starts it; the Technician's earlier resolution is a prerequisite, and the Reporter may take part through a dispute. |
| **Goal** | The Admin gets a confirmed-fix ticket archived out of the active queue, with the guarantee that nothing closes unverified. |
| **Precondition** | Admin is logged in and the ticket exists. |
| **Main flow** | 1. Admin opens a ticket showing status **Resolved**.<br>2. System presents the Close action.<br>3. Admin chooses Close.<br>4. System verifies the ticket's status is Resolved (FR-09).<br>5. System sets status to Closed, stamps the closing time, and writes an audit entry.<br>6. System removes the ticket from the active queue and shows the archived record with its full history. |
| **Alternative flows** | **4a. Refused, not resolved:** the ticket is still Open or In Progress, so the system refuses the Close action with a message saying resolution is required first; the ticket's status is unchanged.<br>**4b. Reporter disputes after closing:** a Reporter reports the fault is still broken, so the Admin uses Re-open Ticket (UC-03); the ticket returns to status Open with its entire history intact (FR-10). |
| **Postcondition** | Either the ticket has status Closed with a closing timestamp and an audit entry, or its status is exactly what it was before the attempt. No closed ticket exists without a prior Resolved state. |