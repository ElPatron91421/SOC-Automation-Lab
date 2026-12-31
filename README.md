# SOC Automation Lab

**Brandon Avelino | Cybersecurity Portfolio**

![Status](https://img.shields.io/badge/Status-In%20progress-blue)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-005571)
![SOAR](https://img.shields.io/badge/SOAR-Shuffle-orange)
![Endpoint](https://img.shields.io/badge/Endpoint-Windows%2011-0078D4)

## Overview

A hands-on security operations center (SOC) lab focused on endpoint monitoring, SIEM detection engineering, alert triage, and security orchestration. I built and troubleshot the lab using authorized virtual machines, with an emphasis on validating each component and documenting evidence.

**Current milestone:** Windows endpoint telemetry, a custom Wazuh detection rule, and Wazuh-to-Shuffle test webhook delivery have been verified. Automatic live alert forwarding, TheHive alert creation, and email notification delivery remain pending.

## Architecture

```mermaid
flowchart TD
    A["Windows 11 VM + Sysmon"] -->|"Process telemetry verified"| B["Wazuh 5.0 SIEM"]
    B -->|"Manual notification test verified"| C["Shuffle SOAR"]
    B -.->|"Live monitor forwarding pending"| C
    C -.-> D["TheHive case management"]
    C -.-> E["Email notifications"]
    D -.-> F["Analyst review"]
```

Solid arrows represent verified milestones. Dotted arrows represent functionality awaiting validation.

## Technologies

| Technology | Role |
| --- | --- |
| Windows 11 and VirtualBox | Isolated endpoint environment |
| Sysmon | Windows process telemetry |
| Wazuh 5.0.0 RC3 on Ubuntu | Security monitoring, log normalization, custom detection rules, and alert querying |
| Wazuh Indexer | Event search and alert monitor configuration |
| Shuffle | SOAR webhook reception and JSON processing |
| TheHive 6.0 | Case management (integration pending) |
| Elasticsearch and Cassandra | TheHive backend infrastructure |

## Verified results

| Milestone | Result |
| --- | --- |
| Windows VM and Sysmon installation | Passed — Sysmon service running with automatic startup |
| Windows endpoint log collection | Passed — Windows Sysmon process events visible in Wazuh |
| Custom detection rule | Passed — captured Sysmon process event matched the custom rule in Wazuh Log test |
| Log normalization | Passed — 49 fields parsed from the original Sysmon XML event |
| Historical event search | Passed — monitor query returned previously indexed matching events |
| Wazuh notification channel | Passed — manual webhook test delivered to Shuffle |
| Shuffle workflow | Passed — completed webhook execution with six alert fields and successful JSON processing |
| Automatic live alert forwarding | Pending — no end-to-end scheduled detection-to-webhook test verified |
| TheHive alert creation | Pending — organization and accounts created; connector/API alert creation not verified |
| Email notifications | Pending — delivery not verified |

On December 30, 2026, the original Windows installation output confirmed that Sysmon applied its configuration and started its driver and service. Windows Services showed `sysmon64` as Running with Automatic startup.

## Detection engineering

I created a custom critical-severity rule named **Mimikatz Usage Detected** to identify a suspicious process name in normalized Sysmon process-creation telemetry.

| Detection detail | Value |
| --- | --- |
| Log source | Windows Sysmon process creation (Event ID 1) |
| Normalized field | `process.name` |
| Detection indicator | `mimikatz.exe` |
| MITRE ATT&CK technique | T1003 — OS Credential Dumping |
| Rule lifecycle | Draft → Test → Custom |
| Validation result | One rule evaluated, one matched |

The rule was validated by replaying a previously captured event through the Wazuh Log test interface. The current rule is a process-name indicator and does not establish that credential dumping occurred. Production-quality coverage would require additional behavioral evidence, tuning, and false-positive testing.

## Security automation

I configured an indexer alerting monitor and a custom webhook notification channel. A manual notification test successfully reached Shuffle, where the workflow displayed a completed execution and processed the received JSON data.

The verified notification contained six fields: source, alert, severity, monitor, timestamp, and process. The workflow currently demonstrates alert transport and data handling. Live scheduled forwarding and downstream case creation have not been validated.

## Troubleshooting and lessons learned

- Adapted the configuration approach to Wazuh 5.0.0 RC3, which differs from the older tutorial's manager configuration layout.
- Resolved a detection condition that referenced a nonexistent selection.
- Identified the normalized process-name field and corrected the log test input by using the original Sysmon XML event.
- Tested an indexer query against historical data before attempting scheduled detection.
- Verified webhook delivery and JSON processing independently of downstream integrations.
- Investigated TheHive connector and HTTP errors. Deferred case creation and email notifications until the remaining connectivity, authentication, and app availability issues are resolved.

## Skills demonstrated

- Endpoint security monitoring and Windows event analysis
- SIEM log ingestion, normalization, detection rules, and query validation
- MITRE ATT&CK mapping and alert triage fundamentals
- SOAR workflows, webhooks, and JSON payload handling
- Linux service administration and troubleshooting
- Technical documentation, staged testing, and credential hygiene

## Project roadmap

- [x] Set up an authorized Windows 11 VM in VirtualBox.
- [x] Install Sysmon, apply `sysmonconfig-export.xml`, and confirm automatic startup.
- [x] Install Wazuh 5.0 on Ubuntu and initialize the dashboard.
- [x] Verify Windows Sysmon events in Wazuh.
- [x] Create and test a custom detection rule using captured telemetry.
- [x] Promote the tested rule to the Custom space.
- [x] Validate the monitor query against historical events.
- [x] Verify manual Wazuh-to-Shuffle webhook delivery and JSON processing.
- [x] Document verified milestones and troubleshooting.
- [ ] Verify local Sysmon Operational log separately, if needed.
- [ ] Validate automatic scheduled forwarding using authorized, benign test events.
- [ ] Confirm stable TheHive backend health and secure connectivity.
- [ ] Complete TheHive alert creation and email notifications.
- [ ] Complete end-to-end testing and save sanitized evidence.

## Infrastructure setup notes

Earlier setup milestones are retained here for reference.

- [x] Verify Amazon Corretto 17 on the server reserved for TheHive with `java -version`.
- [x] Verify Elasticsearch 9.5.9 installation and place the package on hold for manual update review.
- [x] Confirm Elasticsearch is running and enabled at boot with `systemctl status elasticsearch`.
- [x] Verify authenticated HTTPS access to Elasticsearch 9.5.9 on localhost using the Elasticsearch CA certificate.
- [ ] Verify Elasticsearch cluster health over local HTTPS.
- [x] Verify Cassandra 4.1.12 on Java 11 reports `UN` (Up/Normal) in `nodetool status` during the initial local test.
- [x] Confirm the CQL listener on port `9042` matches the server address configured in TheHive.
- [x] Verify TheHive package version `6.0.0-3` with `dpkg` and enable it at boot.
- [x] Access the TheHive web interface and create the lab organization, analyst account, and automation service account.
- [ ] Verify sustained TheHive service health and backend connections. The initial startup attempt exited with status 1 after about one minute, even though the web interface was accessible in subsequent testing.

## Documentation

These linked files contain the original project plans and templates. The verified results in this README reflect the current project status.

- [Architecture plan](diagrams/architecture.md)
- [Setup plan](documentation/setup.md)
- [Incident report template](documentation/incident-report.md)
- [Automation plan](automation/README.md)

All testing is limited to authorized lab systems. Keep API keys, webhook URLs, credentials, private logs, and unredacted screenshots out of version control.

## Lab cleanup

- [ ] Save sanitized project evidence and any needed data before removing resources. Keep credentials and raw backups out of Git.
- [ ] Disable lab workflows and revoke lab tokens, API keys and temporary accounts. Never reuse exposed credentials.
- [ ] Review the Wazuh server's UFW rules and Vultr firewall rules. Remove the temporary broad port 443 rule and any other lab-only exceptions. Preserve SSH access while verifying changes.
- [ ] On the TheHive server, verify that the temporary `ufw allow 9000` rule is removed for IPv4 and IPv6. Check Vultr firewall rules separately and preserve SSH access.
- [ ] If keeping servers, compare Cassandra and Elasticsearch settings against saved originals, review the Elasticsearch package hold and verify services. Do not guess original values or delete database files.
- [ ] Check the Windows VM separately from the physical PC. Restore only documented lab changes. Confirm backups before reverting snapshots or removing lab VMs.
- [ ] After owner confirmation, retire the two lab-only Vultr instances if no longer needed. Check remaining snapshots, volumes, reserved addresses and billing. [Vultr billing guidance](https://docs.vultr.com/support/platform/billing/are-stopped-instances-still-billed-on-vultr)
