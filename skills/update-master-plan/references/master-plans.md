# Known master test plans

Add a row here whenever the user shares another master plan link. Layouts change, so always re-read the target tab before writing. Treat this file as a starting map, not as truth.

## Connect (the bulk of the work)

| Sheet | Link | Use for |
|---|---|---|
| CCC Web Platform [Master] [v2] | find it in the QA shared Drive | commcare-connect web UI: programs, opportunities, workers, visit verification, invoices, messaging, tasks, microplanning, Organization Home |
| CCC: Mobile App Regression [Master] [v2] | find it in the QA shared Drive | Connect / PersonalID flows in the CommCare Android app: PID sign-up, landing page, messaging, notifications, manage profile, email verification |
| CCC: Smoke Test Plan [Master] | find it in the QA Drive | Only when the user asks for a smoke-level entry |

**Web layout (as of 2026-10):**
- Columns: `Test Case ID | Description | Steps | Outcome | Status (Pass/Fail) | Ticket/ Bug | Comments`. Status is column **E**. Some tabs still label F "QA Ticket"; it's the same column. Ticket/ Bug holds bug or issue tickets raised during regression runs, so leave it blank when adding cases.
- Older tabs have no section row. Newer ones use section rows per workflow. IDs look like `Re-Learn_01`, or `OrgHome_01` / `OrgMembers_01` in the "My Organization" tab, which has an Organization Home section (Details tab, CCCT-2782) and an Organization Members section (Members tab, CCCT-2567).
- Tabs added 2026-11-05: `Solicitations`, `LLO Directory`, `Access & Permissions` (roles, role-based access, access by page) and `Audit`, all with section rows, the Status dropdown and tracker rows. Microplanning now has Work Area Upload, Progress Map, Implementation Areas, Work Area Groups & Clustering, Work Area Add & Clear, Assignment Mode, Inaccessible Mode and Coverage Metrics sections.
- Added 2026-12-07: new tab `Header Context Selector` (CtxSel_, with tracker row). New sections: Opportunity creation > "Edit Opportunity - API Key" (EditOppKey_) and "Payment Unit & Opportunity Dates" (PayUnitDates_, OppDates_); Opportunity dashboard > "Learn Modules" and "Payment Units - pay by role" (OD_39+); LLO Directory > "Directory updates" (LLODir_31+). The Sheets connector (update_values / update_spreadsheet) works for this sheet, so Chrome isn't needed; prefix cells starting with "-" with an apostrophe.
- Workflow tabs come between `Test Tracker` and `Test Tracker [Horizontal]`. Analysis tabs (`Read Me`, `Dashboard`, `Gap Analysis`, `Automation (existing MTP)`) are not workflow tabs, so never add cases there.

**Mobile layout (as of 2026-10):**
- Columns: `Test Case ID | Description | Steps | Expected Outcome | Status (Pass/Fail) | Ticket/ Bug ID | Comments | Notes`.
- The first data row is a section row holding the tab name. IDs look like `Manage profile_01`.
- Steps start "Login with PID user …".

**Test Tracker (both sheets):**
- Column A holds the exact tab name. B is the Execution Status dropdown.
- F-J count Pass / Fail / N/A / Blocking / blank with `=countif(INDIRECT("'"&A<row>&"'!"&"<col>2:<col>1000"), "<value>")`, and K is `=sum(F:J)`.
- Known issue: the existing web rows count column **F**, which is Ticket/ Bug on the 7-column layout, so they never count real results. New rows must point at the tab's real Status column. Don't change existing rows unless asked.
- Several recent tabs (e.g. Re-Learn Task on web; Email Verification, Manage profile and others on mobile) have no tracker row or formulas. Mention it, don't fix it unasked.

## CommCare HQ

HQ masters are one Google Sheet per feature, filed by area under QA shared Drive > Commcare > HQ Test Plans > `<area>` (Users, Reports, Data, Messaging, Applications, Formplayer, SSO, Project Settings - Integration, …). Examples: `Users and Roles [Master]`, `Case Sharing [Master]`, `Custom User Data [Master]`, `Locations Test Plan - Master`, `Case Search and Claim [MASTER]`. The CommCare mobile master is `[Master] Mobile Plan (2026)`.

These sheets are older and their layouts vary, so read the target tab before mapping columns. If the user hasn't named the sheet, propose the likeliest one by area and ask for the link.

QA shared Drive root: Operations Division > Tech - Ops > QA (ask the QA team for the link).
