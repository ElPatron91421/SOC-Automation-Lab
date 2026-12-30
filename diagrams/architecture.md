# Planned architecture

```mermaid
flowchart TD
 A[Windows 11 and Sysmon] --> B[Wazuh]
 B --> C[Shuffle]
 C --> D[TheHive]
 D --> E[Analyst review]
```

All components are planned except the Windows VM. Keep the lab isolated and use only authorized test data.
