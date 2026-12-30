# SOC Automation Lab

**Status: In progress**

A personal cybersecurity home lab focused on security monitoring, alert triage, incident response and automation using authorized virtual machines.

## Planned architecture
Windows 11 + Sysmon → Wazuh → Shuffle → TheHive (analyst review).

## Progress
- [x] Set up a Windows 11 VM in VirtualBox
- [x] Install Sysmon and apply `sysmonconfig-export.xml`
- [x] Confirm that `sysmon64` is running with automatic startup
- [ ] Verify recent events in the local Sysmon Operational log
- [x] Install Wazuh 5.0.0 on Ubuntu and initialize the dashboard
- [ ] Verify dashboard login
- [ ] Confirm that a Windows event reaches Wazuh
- [ ] Configure Shuffle and case management
- [ ] Validate with benign simulated events
- [ ] Document results

## Windows endpoint verification

On December 30, 2026, the PowerShell installation output showed that Sysmon applied the configuration and started the driver and service successfully. Windows Services showed **Running** and **Automatic** for `sysmon64`.

## Documentation
- [Architecture](diagrams/architecture.md)
- [Setup plan](documentation/setup.md)
- [Incident report template](documentation/incident-report.md)
- [Automation plan](automation/README.md)

No completed integrations or test results are claimed yet. Never commit credentials, private logs or API keys.
