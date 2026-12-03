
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
2. Checked local storage capacity
  Result: 3GB Free of 475GB (<1% of free storage)
3. Checked startup applications
  Result: Three unfamiliar applications were identified as significant resource     consumers during startup
4. Checked for Windows updates
  Result: Pending updates ready for installation 
5. Checked Application and System logs
  Result: No error logs

## Root Cause
The workstation experienced severe performance degradation caused by a lack of available storage and high resource utilization. There were 3 applications that were potentially causing startup times to be slow because of the extensive amount of resources being used. These applications were using 10% of CPU usage, over 200GB of local storage, and about 10GB of memory. Further investigation determined that the applications were unnecessary but not malicious. Their resource consumption, combined with critically low available storage, contributed to the workstation's performance problems.

## Resolution
The workstation's data was backed up to approved cloud storage and verified. The hard drive was cleaned of the unnecessary applications and files, and checked for malware. A malware scan completed with no threats detected. Available storage was restored and startup times have returned to normal. Pending Windows updates were installed successfully, and automatic updates were enabled. Performance was retested, and has returned to normal operating standards.

## Prevention
- Ensure employee downloads applications from verified sources
- Install and maintain approved endpoint protection software
- Educate employees on safe downloads and suspicious applications
- Restrict software installation through standard user permissions

## Final Status
Resolved. Workstation's hard drive is free of unnecessary applications and has 250GB of free storage. CPU usage 6%, Memory usage at 38%, Disk active time at 2%. Windows up to date, and James has confirmed normal startup times.

## Technical Skills Demonstrated
- Windows performance troubleshooting
- Task Manager and Resource Monitor
- Storage management
- Startup application analysis
- Windows Update management
- Technical Documentation

