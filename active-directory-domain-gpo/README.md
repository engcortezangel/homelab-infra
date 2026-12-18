# 🏢 Active Directory Domain, Group Policy & DNS/DHCP Lab

![Status](https://img.shields.io/badge/Status-Complete-success)
![Environment](https://img.shields.io/badge/Environment-VirtualBox-blue)
![Focus](https://img.shields.io/badge/Focus-Identity%20%7C%20Policy%20%7C%20Core%20Network%20Services-orange)

## 💡 Why I Built This

One of the things I'm proudest of from my current role is a 90-day password expiration policy I helped implement, one that actually notified users on their devices instead of silently locking them out. On a resume, that's one line. I wanted to prove I understand the system behind that line well enough to build it myself, from a bare server with no domain at all, to a working forest with a real policy enforced and verified.

I deliberately didn't stop at "the GPO is configured." A policy that looks right in the management console and a policy that actually changes behavior on a real machine are two different claims, and I wanted evidence for the second one, not just the first. So after building the screen-lock policy, I logged in as the actual target user, forced a policy refresh, and watched the screen lock itself. That's the difference between telling someone you implemented a security control and showing them it fired.

I also ran into a real access-recovery scenario partway through: I lost the domain Administrator password. Rather than hide that, I kept it in, because the decision I made there, attempt a documented recovery technique, recognize when it wasn't working cleanly, and choose to rebuild instead of digging a deeper hole, is itself the kind of judgment call infrastructure work actually requires.

---

## 📌 Executive Summary
This project stands up a functioning Active Directory domain from a bare Windows Server install, structures it for real policy management, and proves a Group Policy Object actually changes endpoint behavior — not just that it appears configured in the console. It also completes the core network-services pair, DNS and DHCP, with a tested client lease, and documents a real recovery scenario after losing administrative access.

---

## 🏗️ Network Architecture & Topology

```mermaid
flowchart TB
    subgraph DC["Windows Server 2022 — Domain Controller (lab.local)"]
        ADDS["AD DS<br/>New Forest: lab.local"]
        DNS["DNS Server<br/>Forward + Reverse Lookup Zones"]
        DHCP["DHCP Server<br/>Scope: 192.168.56.100–150<br/>Exclusions: .10–.20"]
        OU["OU: Lab Users"]
        GPO["GPO: Screen Lock Policy<br/>→ linked to Lab Users OU"]
        PWPOL["Default Domain Policy<br/>Password & Lockout Settings"]
        USER["Domain User<br/>→ Domain Admins"]
    end

    subgraph NET["Host-Only Network 192.168.56.0/24"]
    end

    subgraph CLIENT["Kali Linux — DHCP Test Client"]
        LEASE["Leased IP: 192.168.56.100"]
    end

    ADDS --> DNS
    ADDS --> OU --> GPO
    ADDS --> PWPOL
    OU --> USER
    DHCP --> NET
    NET --> LEASE
    DC --> NET

    style ADDS fill:#2d3748,stroke:#68d391,color:#fff
    style GPO fill:#2d3748,stroke:#f6ad55,color:#fff
    style DHCP fill:#2d3748,stroke:#63b3ed,color:#fff
```

> The key relationship to notice: the GPO links to the **OU**, not directly to the domain or to individual users — that structural choice is what makes policy scoping possible at all.

---

## 🔧 Tech Stack & Tooling
* **Directory Services:** Active Directory Domain Services (AD DS), DNS, DHCP
* **Policy Management:** Group Policy Management Console (GPMC), `gpupdate`, `gpresult`
* **OS:** Windows Server 2022 Standard (Desktop Experience)
* **Client Validation:** Kali Linux (host-only network DHCP client)

---

## ⚙️ Key Implementations

### 1. Domain Forest & Organizational Structure
* Built an Active Directory domain from scratch. I promoted a standalone Windows Server into a brand-new domain forest (`lab local`), with DNS and the domain's internal naming system set up automatically as part of that process, the same foundational step every corporate network with Windows infrastructure is built on.
* Organized user accounts the right way from day one, not just the easy way. Instead of dropping accounts into the default "Users" folder, I created a dedicated **Organizational Unit** (`Lab Users`) specifically to hold them. This wasn't just for tidiness, Group Policies can only be applied to Organizational Units, not to the default container, so this decision was what made it possible to apply security policies later at all.
* Added a domain user and escalated it to `Domain Admins` for admin-equivalent lab work, separate from the built-in Administrator account.

![domain_forest](https://github.com/engcortezangel/homelab-infra-portfolio/blob/44426e3e26d7d6ac356ab2322317bbedc820645a/active-directory-domain-gpo/active-directory-domain-gpo/screenshots/domain-forest.png)

### 2. DNS Configuration
* Configured DNS zone replication scope, determining how DNS records propagate across domain controllers:

![DNS forward zone wizard](https://github.com/engcortezangel/homelab-infra-portfolio/blob/40a2a92855a2eef3f4b540bb77d8d408dab1fc10/active-directory-domain-gpo/active-directory-domain-gpo/screenshots/01-dns-forward-zone-wizard.png)

* Added a reverse lookup zone, which resolves an IP address back to a hostname, required by some security tools and authentication protocols:

![DNS reverse lookup zone](https://github.com/engcortezangel/homelab-infra-portfolio/blob/40a2a92855a2eef3f4b540bb77d8d408dab1fc10/active-directory-domain-gpo/active-directory-domain-gpo/screenshots/02-dns-reverse-lookup-zone.png)

### 3. DHCP — Core Network Service
* Added the DHCP role, authorized the server in Active Directory (a safeguard Windows enforces so only approved servers can hand out addresses on the domain):

![DHCP post-install configuration](https://github.com/engcortezangel/homelab-infra-portfolio/blob/40a2a92855a2eef3f4b540bb77d8d408dab1fc10/active-directory-domain-gpo/active-directory-domain-gpo/screenshots/05-dhcp-postinstall-config.png)

* Built a scope (`192.168.56.100–150`) with exclusions protecting the static addresses already assigned to infrastructure hosts, and configured what clients receive automatically (DNS server, domain name):
  
<div align="center">
    
![DHCP scope options wizard](https://github.com/engcortezangel/homelab-infra-portfolio/blob/f6a25cf01bed34d1aa15b6fdbad9f88f34e0cd5f/active-directory-domain-gpo/active-directory-domain-gpo/screenshots/03-dhcp-scope-options-wizard.png)
</div>

* Validated end-to-end: connected a Kali Linux client to the same network, confirmed it received a lease in the configured range, and cross-checked that exact lease appeared in the DHCP console's **Address Leases** view:

<div align="center">

![kali_dhcp_client](https://github.com/engcortezangel/homelab-infra-portfolio/blob/62c39d29e3c7315d63ba31975e401b1a09585e8c/active-directory-domain-gpo/active-directory-domain-gpo/screenshots/kali-dhcp-client.png)
</div>
 

### 4. Group Policy — Configured and Behaviorally Verified
* Built a GPO enforcing a 60-second screen lock with password protection, linked to the `Lab Users` OU.
* Verified it two independent ways: a registry check confirming the policy values landed correctly, and a **behavioral test** — logging in as the target domain user, forcing `gpupdate /force`, and watching the session actually lock after inactivity.
* Exported the policy as a portable backup, the same way an administrator would document or migrate a policy between environments:

![GPO backup export](https://github.com/engcortezangel/homelab-infra-portfolio/blob/40a2a92855a2eef3f4b540bb77d8d408dab1fc10/active-directory-domain-gpo/active-directory-domain-gpo/screenshots/06-gpo-backup-export.png)

* Confirmed the custom policy sits correctly alongside the domain's built-in policies, all enabled:

![GPO list confirmed](https://github.com/engcortezangel/homelab-infra-portfolio/blob/40a2a92855a2eef3f4b540bb77d8d408dab1fc10/active-directory-domain-gpo/active-directory-domain-gpo/screenshots/07-gpo-list-confirmed.png)

### 5. Domain-Wide Password Policy
* Edited the **Default Domain Policy** (not a custom GPO) to enforce password expiration and account lockout thresholds — the hands-on version of the 90-day password policy I helped implement in my NOC role:

![Default Domain Policy password settings](https://github.com/engcortezangel/homelab-infra-portfolio/blob/40a2a92855a2eef3f4b540bb77d8d408dab1fc10/active-directory-domain-gpo/active-directory-domain-gpo/screenshots/08-domain-password-policy.png)

---

## 🚨 Simulated Incident Runbook & Root Cause Analysis (RCA)

### Scenario: Lost Administrative Access
1. **Incident:** After stepping away from the lab for a while, I came back and couldn't log in, I'd lost the password to the domain `LAB\Administrator` account.
2. **Diagnosis:** Before trying any kind of password reset, I checked the obvious things first, was Caps Lock on, was the keyboard layout set correctly. This mattered because repeatedly guessing a wrong password on a domain account risks triggering an account lockout policy, which would have turned a simple mistake into a bigger problem.
3. **Recovery Attempt:** I used Windows' own installation media to boot into its built-in recovery environment, then used a known technique to open a Command Prompt running with full SYSTEM-level privileges (by substituting it in place of the Ease of Access button on the login screen), and reset the account password directly with the `net user` command.
4. **Decision Point:** Partway through, the recovery process became unreliable, boot order conflicts and a disc image that wouldn't release properly kept interrupting it. Rather than keep fighting an increasingly fragile fix, I made the call to rebuild the server cleanly instead. Knowing when to stop troubleshooting and start over is its own kind of judgment call, and one I'd rather make deliberately than discover too late.
5. **Post-Incident Correction:** While rebuilding, I caught something that could have easily gone unnoticed: the DHCP server was authorized in Active Directory under the wrong hostname, an old, auto-generated name rather than the server's real one. Left alone, that mismatch would have quietly left DHCP improperly authorized without any obvious symptom, exactly the kind of small misconfiguration a real audit would flag. I corrected it before considering the rebuild complete.

---

## 📂 Repository Structure
```text
├── README.md
├── configs/
│   └── gpo-backup/                    ← real exported GPO, inspectable by technical reviewers
├── docs/
│   ├── ad-domain-info.txt
│   ├── dhcp-scope-config.txt
│   └── dns-zone-config.txt
└── screenshots/
    ├── 01-dns-forward-zone-wizard.png
    ├── 02-dns-reverse-lookup-zone.png
    ├── 03-dhcp-scope-options-wizard.png
    ├── 04-dhcp-scope-and-leases.png
    ├── 05-dhcp-postinstall-config.png
    ├── 06-gpo-backup-export.png
    ├── 07-gpo-list-confirmed.png
    └── 08-domain-password-policy.png
```

---

## 📈 Lessons Learned & Next Steps
* **Takeaway:** A policy "showing as applied" in `gpresult` is necessary but not sufficient — the real test is observing the behavior it's supposed to enforce.
* **Takeaway:** Stale or mismatched service authorizations (like a DHCP server registered under the wrong hostname) are exactly the kind of quiet misconfiguration a security or AD audit would flag — catching it during a rebuild was more valuable than if everything had worked on the first try.
* **Takeaway:** Knowing when to stop troubleshooting and rebuild is itself a skill — not every recovery path is worth extending indefinitely.
* **Next Steps:** Extend GPO practice to software restriction and account lockout policies; add a second domain-joined client to test policy inheritance across OUs.
