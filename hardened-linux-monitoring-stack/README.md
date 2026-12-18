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
<p align="center">
  <img src="https://github.com/engcortezangel/homelab-infra-portfolio/blob/7cb51c762e292c69ab90286b761059da00d32370/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/public-key-auth.png" width="700"><br>

**Proof the exposure is limited to my own machine:**
![SSH loopback-only port forward](https://github.com/engcortezangel/homelab-infra-portfolio/blob/b6f1c62ad52f5b7b005865377a97c5ae509fe05e/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/01-ssh-loopback-portforward.png)

**Proof key-based login works:**
![SSH key login success](https://github.com/engcortezangel/homelab-infra-portfolio/blob/b6f1c62ad52f5b7b005865377a97c5ae509fe05e/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/02-ssh-key-login.png)

### 2. Live Storage Expansion (Zero Downtime)
* Identified the default Ubuntu installer only allocates 50% of the physical disk to the LVM logical volume.
* Extended the volume and resized the filesystem in a single operation: `lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv`, no reboot, no service interruption.
<p align="center">
  <img src="https://github.com/engcortezangel/homelab-infra-portfolio/blob/7cb51c762e292c69ab90286b761059da00d32370/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/storage-expansion.png" width="700"><br>
      
* Confirmed before/after with `df -h` — root filesystem grew from 12GB to 23GB.
<p align="center">
  <img src="https://github.com/engcortezangel/homelab-infra-portfolio/blob/7cb51c762e292c69ab90286b761059da00d32370/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/storage-usage.png" width="700"><br>
      
### 3. Database Hardening
* Ran MariaDB's official hardening script before letting Zabbix touch it: removed anonymous accounts, disallowed remote root login, deleted the default test database.

![MariaDB hardening](https://github.com/engcortezangel/homelab-infra-portfolio/blob/b6f1c62ad52f5b7b005865377a97c5ae509fe05e/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/03-mariadb-hardening.png)

### 4. Multi-Host Monitoring with Zabbix
* Confirmed every prerequisite (PHP version, memory limits, modules) passed before database setup — catching environment issues before they became runtime failures.

![Zabbix install wizard](https://github.com/engcortezangel/homelab-infra-portfolio/blob/b6f1c62ad52f5b7b005865377a97c5ae509fe05e/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/04-zabbix-install-wizard.png)

* Added a second host (Windows Server domain controller) over a private host-only network, confirming green availability status on both.
* Built custom service-state items (`service.info[...]`) to monitor domain-critical Windows services (NTDS, DNS, Netlogon, KDC) beyond generic CPU/memory checks.
* Configured the actual trigger logic, the condition that decides when a metric becomes an alert:

![Zabbix trigger configuration](https://github.com/engcortezangel/homelab-infra-portfolio/blob/b6f1c62ad52f5b7b005865377a97c5ae509fe05e/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/05-zabbix-trigger-config.png)

### 5. Security Audit & Remediation
* Ran a baseline Lynis audit:

![Lynis baseline audit](https://github.com/engcortezangel/homelab-infra-portfolio/blob/b6f1c62ad52f5b7b005865377a97c5ae509fe05e/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/07-lynis-baseline.png)

* Closed real findings: installed `rkhunter` (rootkit detection) with an updated signature baseline, deployed `auditd` with a file-integrity watch rule on `/etc/passwd`, and added an SSH pre-login warning banner.

<p align="center">
  <img src="https://github.com/engcortezangel/homelab-infra-portfolio/blob/cc5855a4f346cf71924657a94b565817282ffd4f/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/rkhunter-rootkit-detection.png" width="700"><br>

<p align="center">
  <img src="https://github.com/engcortezangel/homelab-infra-portfolio/blob/cc5855a4f346cf71924657a94b565817282ffd4f/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/login-banner.png" width="700"><br>

---

## 🚨 Simulated Incident Runbook & Root Cause Analysis (RCA)

### Scenario: Sustained High CPU Utilization
1. **Detection (Trigger: 5-minute threshold):** Generated artificial load with `stress-ng --cpu 2 --timeout 720s` to simulate a runaway process.
2. **Validation:** Confirmed via `top` that CPU utilization held above 90% across both vCPUs, matching the trigger's required duration.
3. **Alert Confirmation:** Zabbix's **High CPU Utilization** trigger fired at `Average` severity in **Monitoring → Problems** within the expected window.
4. **Recovery Verification:** Stopped the load generator, waited one polling cycle, and confirmed the problem transitioned to **RESOLVED** with a recorded recovery time.

**This is the single piece of evidence I'm proudest of in this lab** — it's not a screenshot of a dashboard that happens to be green, it's a graph showing the exact spike I caused, against the exact threshold line that triggered the alert:


<p align="center">
  <img src="https://github.com/engcortezangel/homelab-infra-portfolio/blob/1efcc526ba0da459dbdf1dc85701743307456614/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/spike.png" width="700"><br>

<p align="center">
  <img src="https://github.com/engcortezangel/homelab-infra-portfolio/blob/a0d91352a226226d9ec861f964c3e932d268833b/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/recovery.png" width="700"><br>



### Scenario: AD Service Outage (Netlogon)
1. **Detection:** Deliberately stopped the Netlogon service on the monitored domain controller (`Stop-Service -Name Netlogon`).
2. **Alert Confirmation:** Custom trigger `Netlogon service is not running on {HOST.NAME}` fired at **High** severity within one polling cycle.
3. **Recovery Verification:** Restarted the service, confirmed the problem cleared automatically — validating that service-level checks catch failures generic host-up monitoring would miss entirely.

__Stopped Service__
<p align="center">
  <img src="https://github.com/engcortezangel/homelab-infra-portfolio/blob/15d3be7647834db39167e5b6fe1417e9893e4827/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/AD-Alert.png" width="700"><br>

__Running Service__
<p align="center">
  <img src="https://github.com/engcortezangel/homelab-infra-portfolio/blob/15d3be7647834db39167e5b6fe1417e9893e4827/hardened-linux-monitoring-stack/hardened-linux-monitoring-stack/screenshots/AD-Resolved.png" width="700"><br>
    
---

## 📂 Repository Structure
```text
├── README.md
├── configs/
│   ├── ssh/
│   │   └── 00-hardening.conf
│   ├── zabbix/
│   │   └── zabbix_server.conf.sample
│   └── netplan/
│       └── 01-netcfg.yaml
├── docs/
│   └── command-evidence.txt          ← real terminal output, not just screenshots
└── screenshots/
    ├── 01-ssh-loopback-portforward.png
    ├── 02-ssh-key-login.png
    ├── 03-mariadb-hardening.png
    ├── 04-zabbix-install-wizard.png
    ├── 05-zabbix-trigger-config.png
    └── 06-lynis-baseline.png
```

---

## 📈 Lessons Learned & Next Steps
* **Takeaway:** Configuring a control and verifying a control are different skills — the `Permission denied (publickey)` test and the fire-then-recover alert cycle were both deliberate negative-case checks, not just "it looks right in the dashboard."
* **Takeaway:** A failed `wget` with a `404` almost always means a wrong filename, not a broken network — checking the real repository listing instead of guessing a version number saved repeated failed attempts.
* **Takeaway:** "Not supported" log lines (e.g., unstarted IPMI/VMware pollers) are informational noise, not errors — separating real failures from expected startup messages is a core triage skill.
* **Next Steps:** Integrate Ansible for repeatable hardening baselines across future hosts; close the remaining Lynis findings to push past the current hardening score.
