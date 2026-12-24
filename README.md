# Active Directory & IT Support Home Lab

## Overview
A self-hosted Windows Active Directory home lab built in **VMware Workstation Pro** to simulate real-world **IT Support / Help Desk** administration, Group Policy management, and end-user troubleshooting on an isolated virtual network.

## Objectives & Skills Demonstrated
- **Active Directory Administration:** Domain promotion (`lab.local`), Organizational Units (OUs), Global Security Groups, and mock user lifecycle management.
- **Networking & Infrastructure:** Isolated Host-Only networking (`VMnet2`, `10.0.10.0/24`), static IP addressing, DNS, and DHCP configuration.
- **Group Policy (GPO):** Enforcing domain-wide Password & Account Lockout policies and automating mapped network drives (`S:`).
- **Help Desk Troubleshooting:** Diagnosing account lockouts, password resets with forced change at next logon, DNS flushing, and GPO verification (`gpupdate /force`, `gpresult /r`).

## Lab Architecture & Specifications
- **Hypervisor:** VMware Workstation Pro
- **Host Specs:** AMD Ryzen 7 7700X (8-core / 16-thread), 32 GB RAM, ~300 GB SSD
- **Virtual Network:** Host-Only (`VMnet2`), Subnet `10.0.10.0/24`, Gateway `10.0.10.1`, DNS `10.0.10.10`

| VM Name | OS / Role | vCPU | RAM | Disk | IP Address | Notes |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **DC01** | Windows Server 2022 (AD DS, DNS, DHCP) | 2 | 4 GB | 60 GB | `10.0.10.10` (Static) | Primary Domain Controller |
| **WIN11-CLIENT01** | Windows 11 Pro (Domain-Joined Client) | 2 | 6 GB | 50 GB | DHCP | End-user simulation |

### Network Diagram
```text
          +--------------------------------------------------+
          |            Host Machine (Windows PC)             |
          |     VMware Workstation Pro (Ryzen 7 7700X)       |
          +--------------------------------------------------+
                                   |
                         [ VMnet2 — Host-Only ]
                        Subnet: 10.0.10.0/24
                       Gateway: 10.0.10.1
                                   |
            +----------------------+----------------------+
            |                                             |
+-----------------------+                     +-----------------------+
|         DC01          |                     |     WIN11-CLIENT01    |
|  Windows Server 2022  |                     |     Windows 11 Pro    |
|   IP: 10.0.10.10      | <---- DNS / AD ---- |       IP: DHCP        |
|   DNS: 10.0.10.10     |   (lab.local GPO)   |   DNS: 10.0.10.10     |
| Roles: AD DS, DNS,    |                     |  Logged in as domain  |
|   DHCP, File Share    |                     |  users (dchen, etc.)  |
+-----------------------+                     +-----------------------+
```

## Key Configurations
1. **Organizational Units & Users:** Created department OUs (`Sales`, `HR`, `IT`), Global Security Groups (`Sales_Team`, `HR_Team`, `HelpDesk_Staff`), and mock user accounts (`dchen`, `ecarter`, etc.).
2. **Domain Password & Lockout Policy:** Configured `Default Domain Policy` with minimum password length, complexity requirements, minimum password age (`1 day`), and account lockout threshold (`5 invalid attempts` / `30-minute duration`).
3. **Mapped Network Drive GPO:** Configured a shared folder (`\\DC01\Sales`) and deployed `Map Sales Drive (S:)` via Group Policy Preferences linked to `lab.local/Sales`.

---

## Troubleshooting Log (Simulated Help Desk Tickets)

### Entry #001 — Account Lockout (`dchen`)
- **Date:** 2026-12-24
- **Affected VM(s):** WIN11-CLIENT01, DC01
- **Symptom / Error Message:** `"Invalid credentials, delaying next attempt..."` followed by `"The referenced account is currently locked out and may not be logged on to."`
- **Suspected Cause:** User exceeded the domain Account Lockout threshold after multiple failed login attempts.
- **Diagnostic Steps Taken:**
  1. Attempted to sign in as `LAB\dchen` on `WIN11-CLIENT01` and reproduced the lockout notice.
  2. Opened Active Directory Users and Computers on `DC01`, navigated to the `Sales` OU, and checked the `Account` tab for `David Chen`.
- **Root Cause:** Account locked out after 5 invalid password attempts within 30 minutes (per Default Domain Policy).
- **Resolution / Fix:**
  1. In `dchen` Properties > **Account**, checked **"Unlock account"** and clicked **OK**.
  2. Verified `LAB\dchen` could sign in successfully on `WIN11-CLIENT01`.
- **Takeaway / Help Desk Note:** Verified the user's identity, unlocked the account in Active Directory on `DC01`, and reminded the user that 5 failed attempts temporarily lock the account for 30 minutes to protect against brute-force logins.

### Entry #002 — Forgotten Password & Forced Change at Next Logon (`ecarter`)
- **Date:** 2026-12-24
- **Affected VM(s):** WIN11-CLIENT01, DC01
- **Symptom / Error Message:** User (`Emily Carter` / `LAB\ecarter`) reported forgetting her domain password and being unable to sign in. After reset, sign-in displayed: `"The user's password must be changed before signing in."`
- **Suspected Cause:** User forgot her existing Active Directory credentials.
- **Diagnostic Steps Taken:**
  1. Verified the user account (`Emily Carter`) existed and was active (not disabled or locked out) in Active Directory Users and Computers (`Sales` OU) on `DC01`.
  2. Reviewed the domain Password Policy requirements in Group Policy Management (`Default Domain Policy`) to ensure the temporary password met complexity and length rules.
- **Root Cause:** Forgotten user password requiring an administrative reset.
- **Resolution / Fix:**
  1. On `DC01`, opened Active Directory Users and Computers > `Sales` OU, right-clicked **Emily Carter**, and selected **Reset Password...**.
  2. Set a compliant temporary password (`TempLab!2026`), checked **"User must change password at next logon"**, and clicked **OK**.
  3. On `WIN11-CLIENT01`, signed in as `LAB\ecarter` with the temporary password, confirmed the forced password change prompt appeared, set a new permanent password, and verified access to the Windows 11 desktop.
- **Takeaway / Help Desk Note:** Reset the user's password to a temporary credential and enforced a mandatory change at next logon so the user immediately sets a private password that only they know—keeping the account secure while restoring access quickly.

### Entry #003 — Missing Mapped Drive / Group Policy Verification (`dchen`)
- **Date:** 2026-12-24
- **Affected VM(s):** WIN11-CLIENT01, DC01
- **Symptom / Error Message:** User (`David Chen` / `LAB\dchen`) reported that the `Sales Shared Drive (S:)` appeared missing under This PC.
- **Suspected Cause:** Stale or unapplied Group Policy, DNS caching issue, or disconnected network drive preference.
- **Diagnostic Steps Taken:**
  1. Ran `ipconfig /flushdns` and `gpupdate /force` in Command Prompt on `WIN11-CLIENT01` to refresh DNS and Group Policy.
  2. Ran `gpresult /r` to verify that `Map Sales Drive (S:)` appeared under **Applied Group Policy Objects**.
  3. Checked File Explorer > **This PC** and confirmed connectivity to `\\DC01\Sales`.
- **Root Cause:** No active outage; verified the `S:` drive mapping was intact and applied via Group Policy. (In a real scenario, often caused by a user looking in the wrong folder/Quick Access or a stale session needing `gpupdate /force`.)
- **Resolution / Fix:** Confirmed the `Map Sales Drive (S:)` GPO was actively applied, verified read/write access to `\\DC01\Sales`, and showed the user where to locate it under **This PC > Network locations**.
- **Takeaway / Help Desk Note:** Verified network connectivity, flushed DNS, and confirmed Group Policy application with `gpresult /r` before confirming with the user that their shared drive was accessible under This PC.

---

## Screenshots

### Network & Infrastructure
![Isolated VMnet2 Network](Screenshots/VMnet2.png)

*Isolated Host-Only `VMnet2` (`10.0.10.0/24`) virtual network configured in VMware Workstation Pro with local DHCP disabled so `DC01` manages IP addressing.*

### Active Directory Structure (`lab.local`)
![WIN11-CLIENT01 in ADUC](Screenshots/WIN11-CLIENT01%20in%20ADUC.png)

*`WIN11-CLIENT01` joined to the `lab.local` domain under Computers.*

![Sales OU in ADUC](Screenshots/Sales%20OU%20in%20ADUC.png)

*`Sales` OU containing mock users (`David Chen`, `Emily Carter`) and the `Sales_Team` Global Security Group.*

![HR OU in ADUC](Screenshots/HR%20OU%20in%20ADUC.png)

*`HR` OU containing `Michael Davis` and the `HR_Team` Global Security Group.*

![IT OU in ADUC](Screenshots/ITOU%20in%20ADUC.png)

*`IT` OU containing `James Miller`, `Sarah Johnson`, and the `HelpDesk_Staff` Global Security Group.*

### Group Policy & Shared Drive Verification
![Map Sales Drive GPO](Screenshots/Map%20Sales%20Drive.png)

*`Map Sales Drive (S:)` Group Policy Object linked to `lab.local/Sales` and enabled.*

![Password Policy](Screenshots/Password%20Policy.png)

*Domain-wide Password Policy configured under `Default Domain Policy`.*

![Account Policy](Screenshots/Account%20Policy.png)

*Account Lockout Policy configured under `Default Domain Policy`.*

![Sales Shared Drive and gpresult](Screenshots/Shared%20Sales%20Drive.png)

*`Sales Shared Drive (S:)` mapped on `WIN11-CLIENT01` alongside `gpresult /r` verifying `Map Sales Drive (S:)` applied from `DC01.lab.local`.*

---

## Future Enhancements
- Deploy an optional Linux VM (`UBUNTU-01`) to host a local ticketing system (e.g., osTicket).
- Expand GPOs with desktop wallpaper restrictions and software deployment.
