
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
   Result: There are three add-ons installed. One of which is a third party          accounting automation add-on
5. Remove or update faulty add-in
   Result: Organization approved update installed for faulty add-in
6. Launch Excel normally with all add-ins enabled
   Result: Application opened successfully without crashing

## Root Cause
The Excel application was not able to complete startup and would be terminated unexpectedly. After investigating event viewer records, and deciphering event details it was confirmed that the component associated with automation was failing. After reviewing the installed add-ins in safe mode, a third-party accounting automation add-in was found. The add-in was disabled and the application was able to be relaunched normally. This showed that in conjunction with the former automation module error, and the third-party add-in hindering startup it showed the add-in to be faulty.

## Resolution
After finding the add-in to be the cause of the problem, an update or removal was needed. An organization approved update was available for installation. After installing the update, the add-in was reenabled. Excel was able to be launched and sustained without crashing.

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
-Technical Documentation

