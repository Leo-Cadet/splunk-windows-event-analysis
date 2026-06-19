# Splunk Windows Event Analysis

This lab documents Windows security event analysis using Splunk.

## Objective

Use Splunk to review Windows Event Logs and identify activity that matters for help desk, system administration, and SOC analyst workflows.

## Tools Used

- Windows Event Logs
- Splunk Enterprise
- SPL searches
- Windows Security event IDs

## Focus Areas

- Failed login attempts
- Successful logins
- Account activity
- System events
- Suspicious authentication patterns
- Basic Windows security monitoring

## Common Windows Event IDs

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logoff |
| 4648 | Logon with explicit credentials |
| 4720 | User account created |
| 4726 | User account deleted |
| 4732 | User added to local group |
| 4740 | Account locked out |

## Example SPL Searches

```spl
index=* EventCode=4625
```

```spl
index=* EventCode=4625
| stats count by Account_Name, ComputerName, src_ip
| sort - count
```

```spl
index=* EventCode=4740
| table _time, Account_Name, ComputerName
```

## Analysis Questions

- Which account had the most failed login attempts?
- Which host generated the most events?
- Did the same source IP appear repeatedly?
- Was there a successful login after multiple failures?
- Does the activity need escalation?

## Skills Practiced

- Windows Event Log analysis
- Splunk SPL searches
- Authentication review
- Event ID mapping
- SOC-style documentation
- Help desk/security crossover analysis

## Next Improvements

- Add screenshots from Splunk
- Add sample Windows event data
- Create a dashboard for Event ID 4625 and 4740
- Add an analyst report for one suspicious login scenario
