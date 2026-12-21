# 🖥️ Hardened Linux Server & Multi-Host Monitoring Lab

![Status](https://img.shields.io/badge/Status-Complete-success)
![Environment](https://img.shields.io/badge/Environment-VirtualBox-blue)
![Focus](https://img.shields.io/badge/Focus-SysAdmin%20%7C%20Monitoring%20%7C%20Hardening-orange)

## 💡 Why I Built This

A year on a NOC desk teaches you to *read* alerts fast. It doesn't automatically teach you how those alerts get built, or what's actually happening on the server underneath the dashboard. I wanted to close that gap by building a server from nothing, locking it down the way a security-conscious sysadmin would, and then wiring up the exact kind of monitoring I use every shift, but this time, I'm the one who configured the trigger, not just the one responding to it.

Two things mattered to me going in: first, that I could prove the hardening actually worked, not just that I'd typed the right commands. Second, that I could prove the monitoring actually caught something, not just that a dashboard existed and looked busy. Most tutorials stop at "install Zabbix." I wanted to go further: disable password SSH and then try to break back in with a password to confirm it was really off, and generate real CPU load on purpose just to watch the alert fire and clear.

I also hit real problems along the way, a failed Ubuntu install from a bad mirror, a Zabbix package 404 from guessing a filename instead of checking the actual repository listing, a typo that left a config file owned by the wrong user. I kept those in, because knowing how to diagnose and recover from a broken step is a bigger part of the job than anything going smoothly on the first try.

---

## 📌 Executive Summary
This project builds a production-style Linux server from the ground up and proves — not just configures — that its monitoring actually works. The goal was to harden SSH access, resize storage without downtime, stand up a two-host Zabbix monitoring stack, and validate the entire alert pipeline by deliberately causing the failure condition it's meant to catch, then confirming detection, escalation, and recovery.

---

## 🏗️ Network Architecture & Topology

```mermaid
flowchart TB
    subgraph HOST["Host PC — VirtualBox"]
        NAT["NAT Adapter<br/>Internet access + package updates"]
        PF["Port Forward Rule<br/>127.0.0.1:2222 → Guest:22<br/>(loopback-only, no LAN exposure)"]
    end

    subgraph VM["ubuntu-srv01 — Ubuntu Server 24.04 LTS"]
        SSH["SSH Daemon<br/>Ed25519 key-only<br/>Password auth disabled"]
        LVM["LVM Storage<br/>Root volume extended live<br/>(+100% free space, zero downtime)"]
        DB["MariaDB<br/>Hardened via mysql_secure_installation"]
        WEB["Apache2"]
        ZBX["Zabbix Server 7.0 LTS"]
        AGENT["Zabbix Agent2<br/>(local self-monitoring)"]
    end

    subgraph REMOTE["Remote Monitored Host"]
        DC["Windows Server<br/>Domain Controller<br/>Zabbix Agent2"]
    end

    NAT --> PF --> SSH
    DB --> ZBX
    WEB --> ZBX
    ZBX --> AGENT
    ZBX -. host-only network .-> DC

    style SSH fill:#2d3748,stroke:#68d391,color:#fff
    style ZBX fill:#2d3748,stroke:#f6ad55,color:#fff
    style LVM fill:#2d3748,stroke:#63b3ed,color:#fff
```

> This diagram shows the two access boundaries that matter most: the NAT port-forward that limits SSH to the host PC only, and the host-only network Zabbix uses to reach the second monitored machine.

---

## 🔧 Tech Stack & Tooling
* **Virtualization & Networking:** Oracle VirtualBox, NAT port forwarding, netplan
* **OS & Storage:** Ubuntu Server 24.04 LTS, LVM
* **Monitoring:** Zabbix 7.0 LTS Server + Agent2, MariaDB, Apache2
* **Security & Hardening:** OpenSSH (Ed25519), Lynis, rkhunter, auditd, systemd

---

## ⚙️ Key Implementations

### 1. SSH Hardening (Key-Only Authentication)
* Generated an Ed25519 key  pair on the client (a modern, secure alternative to the typical username/password login), deployed the public key to `~/.ssh/authorized_keys` with correct `700`/`600` permissions.
* Disabled password authentication via a dedicated config file (`/etc/ssh/sshd_config.d/00-hardening.conf`), validated syntax with `sshd -t` before applying.
* Verified the negative case, not just the positive one: forced a password-only connection attempt (`-o PubkeyAuthentication=no`) and confirmed `Permission denied (publickey)` with no password prompt ever shown.
<div align="center">

![pub_key_auth](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/01-public-key-auth.png)

</div>

**Proof the exposure is limited to my own machine:**
![SSH loopback-only port forward](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/02-ssh-loopback-portforward.png)

**Proof key-based login works:**
![SSH key login success](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/03-ssh-key-login.png)

### 2. Live Storage Expansion (Zero Downtime)
* Identified the default Ubuntu installer only allocates 50% of the physical disk to the LVM logical volume.
* Extended the volume and resized the filesystem in a single operation: `lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv`, no reboot, no service interruption.
<div align="center">

![storage_expansion](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/04-storage-expansion.png)

</div>
      
* Confirmed before/after with `df -h` — root filesystem grew from 12GB to 23GB.
<div align="center">

![storage_usage](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/05-storage-usage.png)

</div>
      
### 3. Database Hardening
* Ran MariaDB's official hardening script before letting Zabbix touch it: removed anonymous accounts, disallowed remote root login, deleted the default test database.

![MariaDB hardening](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/06-mariadb-hardening.png)

### 4. Multi-Host Monitoring with Zabbix
* Confirmed every prerequisite (PHP version, memory limits, modules) passed before database setup — catching environment issues before they became runtime failures.

![Zabbix install wizard](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/07-zabbix-install-wizard.png)

* Added a second host (Windows Server domain controller) over a private host-only network, confirming green availability status on both.
* Built custom service-state items (`service.info[...]`) to monitor domain-critical Windows services (NTDS, DNS, Netlogon, KDC) beyond generic CPU/memory checks.
* Configured the actual trigger logic, the condition that decides when a metric becomes an alert:

![Zabbix trigger configuration](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/08-zabbix-trigger-config.png)

### 5. Security Audit & Remediation
* Ran a baseline Lynis audit:

![Lynis baseline audit](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/09-lynis-baseline_audit.png)

* Closed real findings: installed `rkhunter` (rootkit detection) with an updated signature baseline, deployed `auditd` with a file-integrity watch rule on `/etc/passwd`, and added an SSH pre-login warning banner.

<div align="center">

![rkhunter_rootkit_detection](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/10-rkhunter-rootkit-detection.png)

</div>

<div align="center">

![login_banner](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/11-login-banner.png)

</div>

---

## 🚨 Simulated Incident Runbook & Root Cause Analysis (RCA)

### Scenario: Sustained High CPU Utilization
1. **Detection (Trigger: 5-minute threshold):** Generated artificial load with `stress-ng --cpu 2 --timeout 720s` to simulate a runaway process.
2. **Validation:** Confirmed via `top` that CPU utilization held above 90% across both vCPUs, matching the trigger's required duration.
3. **Alert Confirmation:** Zabbix's **High CPU Utilization** trigger fired at `Average` severity in **Monitoring → Problems** within the expected window.
4. **Recovery Verification:** Stopped the load generator, waited one polling cycle, and confirmed the problem transitioned to **RESOLVED** with a recorded recovery time.

**This is the single piece of evidence I'm proudest of in this lab** — it's not a screenshot of a dashboard that happens to be green, it's a graph showing the exact spike I caused, against the exact threshold line that triggered the alert:

<div align="center">

![zabbix_spike](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/12-zabbix-spike.png)

</div>


<div align="center">

![zabbix_recovery](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/13-zabbix-recovery.png)

</div>

### Scenario: AD Service Outage (Netlogon)
1. **Detection:** Deliberately stopped the Netlogon service on the monitored domain controller (`Stop-Service -Name Netlogon`).
2. **Alert Confirmation:** Custom trigger `Netlogon service is not running on {HOST.NAME}` fired at **High** severity within one polling cycle.
3. **Recovery Verification:** Restarted the service, confirmed the problem cleared automatically — validating that service-level checks catch failures generic host-up monitoring would miss entirely.

__Stopped Service__
<div align="center">

![AD_alert](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/14-AD-Alert.png)

</div>

__Running Service__
<div align="center">

![AD_resolved](https://github.com/engcortezangel/homelab-infra/blob/8bc7ce0dd4e69975527db9f8bd90fab899970830/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/15-AD-Resolved.png)

</div>
    
---

## 📂 Repository Structure
```text
├── README.md
   ├── hardened-linux-monitoring-stack
   ├── configs/
     │   ├── ssh/
     │   │   └── 00-hardening.conf
     │   ├── network/
     │   │   └── 01-netplan-01-lab.yaml
     │   └── zabbix/
     │       └── 02-zabbix_server.conf
  └── screenshots/
     ├── 01-public-key-auth.png
     ├── 02-ssh-loopback-portforward.png
     ├── 03-ssh-key-login.png
     ├── 04-storage-expansion.png
     ├── 05-storage-usage.png
     ├── 06-mariadb-hardening.png
     ├── 07-zabbix-install-wizard.png
     ├── 08-zabbix-trigger-config.png
     ├── 09-lynis-baseline-audit.png
     ├── 10-rkhunter-rootkit-detection.png
     ├── 11-login-banner.png
     ├── 12-zabbix-spike.png
     ├── 13-zabbix-recovery.png
     ├── 14-AD-alert.png
     └── 15-AD-resolved.png
```

---

## 📈 Lessons Learned
Setting up a security control and actually proving it works are two different things. Anyone can disable password login and assume it's done, but I wanted real evidence, so I tried logging back in with just a password and confirmed the server refused it with `Permission denied (publickey)`. I did the same with the monitoring alert: I didn't just build it and hope, I caused the exact problem it was meant to catch, then watched it fire and clear on its own. Testing the "it should fail" case is just as important as testing the "it should work" case.

When a download fails with a 404 Not Found error, the instinct is to assume something's wrong with the network or the server, it's almost never that. Nine times out of ten, it just means the filename or version number you typed doesn't exist. Instead of guessing again, I learned to pull the real file listing directly from the source and copy the exact name, which stopped me from repeating the same failed download over and over.

Not every scary-looking line in a log file is actually a problem. I ran into messages saying certain background processes (like IPMI or VMware monitoring components) "became not supported" during startup, and at first that looked like something was broken. It wasn't, those were just informational notices about optional features that weren't enabled, not real errors. Learning to tell the difference between genuine failures and normal startup noise is a core part of triaging issues quickly instead of chasing false alarms.
