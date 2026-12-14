Basic Vulnerability Scan on Local PC

What I Did

• Installed Nessus Essentials and set up a basic network scan on localhost (127.0.0.1).
• Ran the vulnerability scan and reviewed the 29 items in the generated report.
• Checked the identified issues, severity levels, and documented my findings in a separate file.

What I Found

• Found 1 High severity issue (Oracle TNS Listener Remote Poisoning) and Medium severity TLS issues.
• Observed multiple Informational findings related to Windows services, settings, and service detection.
• Noted how database listener settings and outdated TLS configurations can expose a local machine to security risks.

What I Learned

• How to run a basic vulnerability scan using Nessus Essentials.
• How to read a scan report and check CVSS scores and severity levels.
• Basic understanding of local PC vulnerabilities and how to apply fixes.