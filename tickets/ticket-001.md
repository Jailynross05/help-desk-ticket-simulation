
# HD-001: Wi-Fi Connectivity Issue

## Ticket Information
- Employee: Sarah Miller
- Department: Accounting
- Priority: High
- Status: Resolved
- Assigned Technician: IT Support

## User Complaint
"My computer says it's connected to Wi-Fi,
but I can't access any websites. Everyone else
in the office seems fine."

## Initial Diagnosis
Initial investigation indicated that the workstation had network connectivity but could not resolve website domain names. Further DNS testing was required to identify the cause.

## Troubleshooting Steps
1. Ran ipconfig /all to inspect network configuration.
   Result: Valid IPv4 Configuration, Incorrect DNS Server
2. Ran ping against the default gateway.
   Result: Successful
3. Ran ping 8.8.8.8
   Result: Successful
4. Ran nslookup google.com
   Result: Failed
5. Updated DNS configuration to use approved organizational DNS server.
6. Ran nslookup google.com again
   Result: Success
7. Tested website access
   Result: Websites loaded successfully
## Root Cause
The issue was caused by a DNS resolution failure on Sarah's workstation. The computer had a valid IP address and could successfully communicate with the network and external IP addresses. However, DNS lookups were failing, preventing the computer from translating website names into IP addresses.

## Resolution
The workstation's DNS configuration was corrected to use the organization's approved DNS server. DNS resolution was tested again using nslookup, and successful results were confirmed. Sarah was then able to access websites normally.

## Prevention
-Ensure workstations receive the correct DNS settings through DHCP.

-Monitor DNS server availability and performance.

-Include DNS resolution checks in the standard network troubleshooting process.

-Educate employees on reporting connectivity issues promptly.

## Final Status
Resolved. DNS configuration was corrected, successful name resolution was verified, and Sarah confirmed that she could access websites normally.

## Technical Skills Demonstrated
- Network troubleshooting
- IP configuration
- DNS diagnostics
- Connectivity testing
- Technical documentation

