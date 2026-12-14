## UC-01: Report a Fault

| Part | Content |
| --- | --- |
| **Name** | Report a Fault |
| **Actor(s)** | Reporter starts it; the Admin takes part later by triaging the result. |
| **Goal** | The Reporter gets a tracked, timestamped record of a facilities fault without needing to know who fixes it. |
| **Precondition** | Reporter is registered and logged in (FR-13, D-12). |
| **Main flow** | 1. Reporter opens the report form.<br>2. System displays empty fields for location, category, and description, plus the photo upload control.<br>3. Reporter fills the fields, attaches up to five photos, and submits.<br>4. System validates the entry and, if valid, saves the ticket with a unique ID, timestamp, status **Open**, technician **Unassigned**, writes one audit entry (FR-02, FR-06, NFR-07), and displays a confirmation containing the Ticket ID. |
| **Alternative flows** | **4a. Missing or invalid fields:** system re-displays the form with error messages and keeps what the Reporter typed; flow returns to step 3.<br>**4b. Photo refused:** a photo over 5MB, or an attempt to exceed five photos, is rejected with a clear message; the rest of the form is untouched; flow returns to step 3. |
| **Postcondition** | One ticket exists with status Open, no technician, a creation timestamp, and one audit entry; the Reporter can quote its Ticket ID. |

## UC-05: Triage Ticket

| Part | Content |
| --- | --- |
| **Name** | Triage Ticket |
| **Actor(s)** | Admin starts and completes it. |
| **Goal** | The Admin turns an unclassified report into a prioritised ticket the queue can order correctly. |
| **Precondition** | At least one ticket with status Open exists; Admin is logged in. |
| **Main flow** | 1. Admin opens the ticket queue.<br>2. System lists open tickets sorted by date, newest first (FR-04).<br>3. Admin opens one ticket and reads its location, category, and description.<br>4. System shows the ticket details and the priority options (Low, Medium, High, Critical).<br>5. Admin chooses a priority and saves.<br>6. System applies the recurrence rule, raising the priority to High if this is the third or later ticket with the same normalised location and category (FR-12), saves the final priority, writes an audit entry, and redisplays the ticket. |
| **Alternative flows** | **6a. Recurrence escalates:** the automatic check overrides the Admin's chosen priority with High and displays a note explaining why; step 6 completes with the escalated value.<br>**5a. Admin changes their mind:** the Admin cancels at step 5; the ticket keeps its previous state and no audit entry is written. |
| **Postcondition** | The ticket holds exactly one priority value; the change is visible in the audit log; no other ticket data changed except the modified time. |

## UC-10: Close Ticket

| Part | Content |
| --- | --- |
| **Name** | Close Ticket |
| **Actor(s)** | Admin starts it; the Technician's earlier resolution is a prerequisite. |
| **Goal** | The Admin archives a confirmed-fix ticket out of the active queue, with the guarantee that nothing closes unverified. |
| **Precondition** | Admin is logged in and the ticket exists. |
| **Main flow** | 1. Admin opens a ticket showing status **Resolved**.<br>2. System presents the Close action.<br>3. Admin chooses Close.<br>4. System verifies the status is Resolved (FR-09) and, if so, sets status to Closed, stamps the closing time, writes an audit entry, removes the ticket from the active queue, and displays the archived record with its full history. |
| **Alternative flows** | **4a. Refused, not resolved:** the ticket is Open or In Progress, so the system refuses with a message saying resolution is required first; the ticket's status is exactly what it was before the attempt.<br>**4b. Reporter disputes the fix:** the Reporter re-opens the ticket directly via UC-03 (D-14, D-15); the Admin takes no action in this flow. |
| **Postcondition** | Either the ticket has status Closed with a closing timestamp and an audit entry, or its status is unchanged. No closed ticket exists without a prior Resolved state. |

## UC-13: Manage User Roles

| Part | Content |
| --- | --- |
| **Name** | Manage User Roles |
| **Actor(s)** | Admin starts and completes it. |
| **Goal** | The Admin gets trusted colleagues operating as Technicians or Admins instead of everyone reporting. |
| **Precondition** | Admin is logged in; the target account exists. |
| **Main flow** | 1. Admin opens the user list.<br>2. System lists accounts with their current roles (FR-14).<br>3. Admin selects an account and chooses a new role.<br>4. System verifies the change is allowed, saves the role, writes an audit entry, and redisplays the account. |
| **Alternative flows** | **4a. Change refused:** demoting the only Admin, or an invalid role value, is refused with a message; the account keeps its current role. |
| **Postcondition** | The account holds exactly the chosen role; the change is visible in the audit log. |