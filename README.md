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
- [x] Sign in to the Wazuh dashboard and confirm the initial agent count (0)
- [ ] Enroll the Windows 11 VM and verify its agent is active
- [ ] Confirm that a Windows event reaches Wazuh
- [x] Verify Amazon Corretto 17 on the server reserved for TheHive with `java -version`
- [x] Verify Elasticsearch 9.5.9 installation and place the package on hold for manual update review
- [x] Confirm Elasticsearch is running and enabled at boot with `systemctl status elasticsearch`
- [x] Verify authenticated HTTPS access to Elasticsearch 9.5.9 on localhost using the Elasticsearch CA certificate
- [ ] Verify Elasticsearch cluster health over local HTTPS
- [x] Verify Cassandra 4.1.12 on Java 11 reports `UN` (Up/Normal) in `nodetool status` during the initial local test
- [x] Confirm the CQL listener on port `9042` matches the server address configured in TheHive
- [x] Verify TheHive package version `6.0.0-3` with `dpkg`
- [x] Enable TheHive at boot
- [ ] Resolve TheHive startup failure and confirm it stays running. The first run exited after about one minute with status 1.
- [ ] Verify TheHive web access and connections to Cassandra and Elasticsearch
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

## Lab cleanup

- [ ] Save sanitized project evidence and any needed data before removing resources. Keep credentials and raw backups out of Git.
- [ ] Disable lab workflows and revoke lab tokens, API keys and temporary accounts. Never reuse exposed credentials.
- [ ] Review the Wazuh server's UFW rules and Vultr firewall rules. Remove the temporary broad port 443 rule and any other lab-only exceptions. Preserve SSH access while verifying changes.
- [ ] On the TheHive server, verify that the temporary `ufw allow 9000` rule is removed for IPv4 and IPv6. Check Vultr firewall rules separately and preserve SSH access.
- [ ] If keeping servers, compare Cassandra and Elasticsearch settings against saved originals, review the Elasticsearch package hold and verify services. Do not guess original values or delete database files.
- [ ] Check the Windows VM separately from the physical PC. Restore only documented lab changes. Confirm backups before reverting snapshots or removing lab VMs.
- [ ] After owner confirmation, retire the two lab-only Vultr instances if no longer needed. Check remaining snapshots, volumes, reserved addresses and billing. [Vultr billing guidance](https://docs.vultr.com/support/platform/billing/are-stopped-instances-still-billed-on-vultr)
