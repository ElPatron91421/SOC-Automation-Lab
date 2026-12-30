# SOC Automation Lab

**Status: In progress**

A personal cybersecurity home lab focused on security monitoring, alert triage, incident response and automation using authorized virtual machines.

## Planned architecture
Windows 11 + Sysmon → Wazuh → Shuffle → TheHive (analyst review).

## Progress
- [x] Set up VirtualBox and Windows 11 VM (reported by author)
- [ ] Configure Ubuntu and Wazuh
- [ ] Configure Sysmon and endpoint monitoring
- [ ] Configure Shuffle and case management
- [ ] Validate with benign simulated events
- [ ] Document results

## Documentation
- [Architecture](diagrams/architecture.md)
- [Setup plan](documentation/setup.md)
- [Incident report template](documentation/incident-report.md)
- [Automation plan](automation/README.md)

No completed integrations or test results are claimed yet. Never commit credentials, private logs or API keys.
