# ATHF Agent Context

**Workspace:** threat-hunting-lab

This file provides context to AI assistants about your threat hunting environment.

## Data Sources

### SIEM / Log Aggregation
- **Platform:** Splunk
- **Query Language:** SPL
- **Indexes:** [Add your indexes here]
- **Retention:** 90 days
- **Access:** [Add access method]

### EDR / Endpoint Security
- **Platform:** CrowdStrike
- **Telemetry:** Process execution, network connections, file modifications
- **Query Access:** [Add query method]

### Other Data Sources
[Add additional data sources]

## Technology Stack

### Security Tools
- SIEM: Splunk
- EDR: CrowdStrike
- [Add more tools]

### Cloud Platforms
[Add cloud platforms if applicable]

## Known Visibility Gaps

Document what you can't see:
- [Add visibility gaps]

## Hunt Numbering Convention

- **Prefix:** H-
- **Format:** H-XXXX (e.g., H-0001)
- **Retention:** 365 days

## Team Context

[Add information about your team, shift coverage, escalation procedures]
