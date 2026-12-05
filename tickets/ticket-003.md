
# Ticket HD-003: Application Launch Failure

## Ticket Information
- Employee: Jessica Mitchell
- Priority: Medium
- Status:
- Department: Accounting
- Assigned Technician: IT Support

## User Complaint
"I've been trying to open Microsoft Excel, but every time I click it, nothing happens. Sometimes it briefly appears in Task Manager before disappearing. I restarted my computer, but that didn't fix it."

## Initial Diagnosis
User is unable to open Excel application. Startup process is interrupted and cancelled for an unknown reason. Application appears in Task Manager briefly before being terminated. System restart did not resolve issue. Symptoms suggest an application-level problem, corrupted files, or an Excel background process issue. Further Investigating needed to identify root cause.

## Troubleshooting Steps
1. Attempt to open Excel application while watching Task Manager
   Result: Appears briefly, then disappears
2. Check Event Viewer
   Result: Application error entry for EXCEL.EXE, Event ID 1000
   Details of the error include; Faulting module-VBE7.DLL, Exception                 code-0xc0000005, Fault offset-0x000000000001a2b4
3. Attempt to launch application in safe ode using "excel /safe"
   Result: Excel successfully opened in safe mode without crashing
4. Investigate application add-ons
   Result: There are three add-ons installed. One of which is a third party          accounting automation add-on

## Root Cause
[Explain what caused the problem.]

## Resolution
[Explain how the issue was resolved.]

## Prevention
[Explain how to prevent the issue from happening again.]

## Final Status
Resolved / Escalated / Pending

## Technical Skills Demonstrated
- 
-

