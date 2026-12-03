
# Ticket HD-002: Slow Computer Performance

## Ticket Information
- Priority: Medium
- Status: Open
- Department: Human Resources
- Date:12/3/2026
- Assigned Technician: IT Support

## User Complaint
Employee reports their Windows computer has become unusually slow. Applications take a long time to open, and the computer frequently freezes.

## Initial Diagnosis
Initial investigation showed that Windows boot time and Application start time were unusually high. Storage and System testing are required to identify the cause.

## Troubleshooting Steps
1.Checked CPU usage, Memory usage, and Disk activity
  Result: CPU usage at 67%, Memory usage at 95%, and Disk activity at 47%
2.Checked Local Storage Capacity
  Result: 3GB Free of 475GB (<1% of free storage)
3.Checked Startup Applications
  Result: 3 unknown applications using majority of resources on startup
4.Checked for Windows Updates
  Result: Pending updates ready for installation 
5.Check Application and System logs
  Result: No error logs

## Root Cause
The issue was caused by a lack of available storage and a multitude of misused resources. There were 3 applications believed to be malware, that were causing startup times to be slow because of the extensive amount of resources being used. These applications were also responsible for the majority of used space in local storage. There was also pending Windows updates that contributed to long buffering durations.

## Resolution
The workstation's data was backed up to Cloud storage and the hard drive was purged. After reinstallation of Operating System and company configurations, startup times have returned to normal. Windows is fully updated and automatic updates are enabled.

## Prevention
-Ensure employee downloads applications from verified sources
-Installed malware detector to automatically fight off malware
-Educate employees on the potential dangers of malware
-Integrate administration boundaries to prevent downloading malware

## Final Status
Resolved. Workstation's hard drive is free of unknown applications and has more than 50% of free storage. Windows up to date, and Justin has confirmed normal startup times.

## Technical Skills Demonstrated
- 
-

