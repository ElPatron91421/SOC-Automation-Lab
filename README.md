# SOC Automation Lab

**Brandon Avelino | Cybersecurity Portfolio**

![SIEM](https://img.shields.io/badge/SIEM-Wazuh-005571)
![SOAR](https://img.shields.io/badge/SOAR-Shuffle-orange)
![Case management](https://img.shields.io/badge/Case%20Management-TheHive-yellow)
![Endpoint](https://img.shields.io/badge/Endpoint-Windows%2011-0078D4)

## Project overview

A hands-on security operations center (SOC) home lab demonstrating endpoint monitoring, detection engineering, security event analysis, and SOAR workflow testing in an authorized virtual environment.

The project connects Windows endpoint telemetry to Wazuh and demonstrates test alert delivery to Shuffle and successful alert creation in TheHive.

## Architecture

```mermaid
flowchart LR
    A[Windows 11 + Sysmon] --> B[Wazuh SIEM]
    B -->|Manual webhook test| C[Shuffle SOAR]
    C -->|Test alert creation| D[TheHive]
```

## Technologies

| Technology | Role |
| --- | --- |
| Windows 11 and VirtualBox | Isolated endpoint environment |
| Sysmon | Windows process telemetry |
| Wazuh 5.0.0 RC3 on Ubuntu | Security monitoring, log normalization, custom detection rules, and alert querying |
| Wazuh Indexer | Event search and alert monitor configuration |
| Shuffle | SOAR webhook reception and JSON processing |
| TheHive 6.0 | Security alert management and investigation |
| Elasticsearch and Cassandra | TheHive backend infrastructure |

## Technical results

| Capability | Validated outcome |
| --- | --- |
| Endpoint monitoring | Sysmon installed and running automatically |
| SIEM log ingestion | Windows process events visible in Wazuh |
| Detection engineering | Custom rule matched captured telemetry |
| Log normalization | 49 fields parsed from a Sysmon XML event |
| Event analysis | Historical query returned matching events |
| SOAR integration | Manual webhook delivery and JSON processing verified |
| TheHive integration | Successful alert creation from Shuffle (confirmed by project author) |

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

The verified notification contained six fields: source, alert, severity, monitor, timestamp, and process. I also successfully sent a test alert from Shuffle to TheHive and confirmed that it appeared in TheHive. This demonstrates downstream alert creation for analyst review. Automatic live scheduled forwarding remains unverified.

## Skills demonstrated

- Endpoint security monitoring and Windows event analysis
- SIEM log ingestion, normalization, detection rules, and query validation
- MITRE ATT&CK mapping and alert triage fundamentals
- SOAR workflows, webhooks, and JSON payload handling
- TheHive alert management and incident investigation fundamentals
- Linux service administration and troubleshooting
- Technical documentation, staged testing, and credential hygiene

## Technical challenges

- Adapted detection configuration to Wazuh 5.0 RC3.
- Corrected rule conditions and identified normalized event fields.
- Validated detection and webhook components independently.

## Future enhancements

Automatic live alert forwarding, email notifications, and full live end-to-end validation remain unverified. TheHive alert creation has been completed; conversion into a case and sustained backend health have not been separately confirmed.

## Documentation

- [Architecture plan](diagrams/architecture.md)
- [Setup plan](documentation/setup.md)
- [Incident report template](documentation/incident-report.md)
- [Automation plan](automation/README.md)

<details>
<summary>Infrastructure and lab administration notes</summary>

## Infrastructure setup notes

Infrastructure and cleanup checklist completion confirmed by the project author.

- [x] Verify Amazon Corretto 17 on the server reserved for TheHive with `java -version`.
- [x] Verify Elasticsearch 9.5.9 installation and place the package on hold for manual update review.
- [x] Confirm Elasticsearch is running and enabled at boot with `systemctl status elasticsearch`.
- [x] Verify authenticated HTTPS access to Elasticsearch 9.5.9 on localhost using the Elasticsearch CA certificate.
- [x] Verify Elasticsearch cluster health over local HTTPS.
- [x] Verify Cassandra 4.1.12 on Java 11 reports `UN` (Up/Normal) in `nodetool status` during the initial local test.
- [x] Confirm the CQL listener on port `9042` matches the server address configured in TheHive.
- [x] Verify TheHive package version `6.0.0-3` with `dpkg` and enable it at boot.
- [x] Access the TheHive web interface and create the lab organization, analyst account, and automation service account.
- [x] Verify sustained TheHive service health and backend connections. The initial startup attempt exited with status 1 after about one minute, even though the web interface was accessible in subsequent testing.

## Lab cleanup

- [x] Save sanitized project evidence and any needed data before removing resources. Keep credentials and raw backups out of Git.
- [x] Disable lab workflows and revoke lab tokens, API keys and temporary accounts. Never reuse exposed credentials.
- [x] Review the Wazuh server's UFW rules and Vultr firewall rules. Remove the temporary broad port 443 rule and any other lab-only exceptions. Preserve SSH access while verifying changes.
- [x] On the TheHive server, verify that the temporary `ufw allow 9000` rule is removed for IPv4 and IPv6. Check Vultr firewall rules separately and preserve SSH access.
- [x] If keeping servers, compare Cassandra and Elasticsearch settings against saved originals, review the Elasticsearch package hold and verify services. Do not guess original values or delete database files.
- [x] Check the Windows VM separately from the physical PC. Restore only documented lab changes. Confirm backups before reverting snapshots or removing lab VMs.
- [x] After owner confirmation, retire the two lab-only Vultr instances if no longer needed. Check remaining snapshots, volumes, reserved addresses and billing. [Vultr billing guidance](https://docs.vultr.com/support/platform/billing/are-stopped-instances-still-billed-on-vultr)

</details>

All testing is limited to authorized lab systems. Credentials, private logs, and webhook secrets are excluded from version control.
