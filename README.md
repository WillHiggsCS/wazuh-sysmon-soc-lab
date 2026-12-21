# Wazuh v5.0.0 + Sysmon SOC Detection Home Lab

An isolated, end-to-end detection engineering and threat-hunting lab built in VirtualBox to simulate adversary reconnaissance, collect deep Windows endpoint telemetry via Sysmon, and triage events in Wazuh SIEM.

## Architecture & Network Topology

All three virtual machines operate on an isolated VirtualBox Host-Only network (`192.168.56.0/24`) with no external exposure during testing.

| Role | OS / Platform | IP Address | Key Components |
| :--- | :--- | :--- | :--- |
| **SIEM / Manager** | Wazuh v5.0.0 (OVA) | `192.168.56.101` | Wazuh Manager, Indexer (OpenSearch), Dashboard |
| **Victim Endpoint** | Windows 11 Enterprise Evaluation | `192.168.56.102` | Wazuh Agent (`003`, `WIN11VICTIM`), Sysmon64 + SwiftOnSecurity |
| **Attacker** | Kali Linux (2026.3) | `192.168.56.103` | `nmap` TCP connect scanning & recon |

## Telemetry & Pipeline Setup

1. **Agent Enrollment:** Deployed the Wazuh v5.0.0 agent inside `WIN11VICTIM` (Agent ID `003`), registered over the isolated Host-Only subnet, and confirmed active heartbeat.
2. **Sysmon Deployment:** Installed `Sysmon64` using the **SwiftOnSecurity** configuration to capture process creation, command-line arguments, network connections, and remote thread activity.
3. **Log Forwarding (`ossec.conf`):** Configured the Wazuh agent to ingest the `Microsoft-Windows-Sysmon/Operational` channel via `eventchannel` (saved in [`configs/ossec-sysmon-snippet.xml`](configs/ossec-sysmon-snippet.xml)):
   ```xml
   <localfile>
     <location>Microsoft-Windows-Sysmon/Operational</location>
     <log_format>eventchannel</log_format>
   </localfile>
