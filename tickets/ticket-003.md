
# Ticket HD-003: Application Launch Failure

## Ticket Information
- Employee: Jessica Mitchell
- Priority: Medium
- Status: Resolved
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
3. Attempt to launch application in safe mode using "excel /safe"
   Result: Excel successfully opened in safe mode without crashing
4. Investigate application add-ons
   Result: There are three add-ons installed. Microsoft Power Pivot, Adobe           PDFMaker, and a third-party accounting automation add-in.
5. Re-enable each COM add-in individually and test Excel after each one
   Result: Excel launched successfully with Power Pivot and PDFMaker, but crashed    when enabling the third-party add-in
5. Remove or update faulty add-in
   Result: Organization approved update installed for faulty add-in
6. Launch Excel normally with all add-ins enabled
   Result: Application opened successfully without crashing

## Root Cause
After investigating event viewer records, and deciphering event details Event Viewer recorded an Application Error (Event ID 1000), identifying VBE7.DLL as the faulting module and reporting exception code 0xc0000005. Additional investigation showed that Excel was able to be launched with Power Pivot and PDFMaker enabled, but not with the third party add-in. An outdated third-party Accounting Automation COM add-in was causing Excel to terminate unexpectedly during startup.


## Resolution
After finding the add-in to be the cause of the problem, an update or removal was needed. An organization approved update was available for installation. After installing the update, the add-in was reenabled. All other add-ins were also checked for updates and were up-to-date. Excel was able to be launched and sustained without crashing.

## Prevention
- Make sure to update all application add-ins when possible
- Test add-ins when troubleshooting startup failures
- Verify software compatibility before enabling add-ins 

## Final Status
Resolved. All add-ins for Excel are up-to-date, and Jessica has confirmed that the application is able to be launched without termination.

## Technical Skills Demonstrated
- Event Viewer crash investigation
- Safe mode application launch
- COM add-in management
- Root cause isolation using process of elimination
- Technical Documentation

