
# Ticket HD-002: Slow Computer Performance

## Ticket Information
- Employee: James Wilson
- Priority: Medium
- Status: Resolved
- Department: Human Resources
- Assigned Technician: IT Support

## User Complaint
Employee reports their Windows computer has become unusually slow. Applications take a long time to open, and the computer frequently freezes.

## Initial Diagnosis
Initial investigation showed that Windows boot time and Application start time were unusually high. Storage and System testing are required to identify the cause.

## Troubleshooting Steps
1. Checked CPU usage, Memory usage, and Disk activity
  Result: CPU usage at 67%, Memory usage at 95%, and Disk activity at 47%
2. Checked Local Storage Capacity
  Result: 3GB Free of 475GB (<1% of free storage)
3. Checked Startup Applications
  Result: 3 unknown applications using majority of resources on startup
4. Checked for Windows Updates
  Result: Pending updates ready for installation 
5. Checked Application and System logs
  Result: No error logs

## Root Cause
The workstation experienced severe performance degradation caused by a lack of available storage and high resource utilization. There were 3 applications that were potentially causing startup times to be slow because of the extensive amount of resources being used. These applications were using 10% of CPU usage and over 200GB of memory.  These applications were also responsible for the majority of used space in local storage. Further investigation required to determine whether these applications were unnecessary or malicious. 

## Resolution
The workstation's data was backed up to Cloud storage and verified. The hard drive was cleaned of the unnecessary applications and files, and checked for malware. Malware check came back clean. Available storage was restored and startup times have returned to normal. Windows is fully updated and automatic updates are enabled. Performance was retested, and has returned to normal operating standards.

## Prevention
-Ensure employee downloads applications from verified sources
-Install and maintain approved endpoint protection software
-Educate employees on safe downloads and suspicious applications
-Restrict software installation through standard user permissions.
## Final Status
Resolved. Workstation's hard drive is free of unnecessary applications and has 250GB of free storage. CPU usage 6%, Memory usage at 38%, Disk usage at 2%. Windows up to date, and James has confirmed normal startup times.

## Technical Skills Demonstrated
- Windows performance troubleshooting
- Task Manager and Resource Monitor
- Storage Management
- Startup application analysis
- Windows Update management
- Technical Documentation

