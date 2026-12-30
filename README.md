# Welcome to My Cybersecurity & IT Infrastructure Portfolio

Hi, I'm Joseph. I am an Information Security graduate specializing in Cybersecurity, Systems Administration, and IT Support Operations. Below is a curated directory of hands-on technical labs demonstrating my capabilities in virtualization, ticketing automation, script coding, and vulnerability assessments.

---

## 🛠️ Core Practical Technical Labs

### 1. [Same-Day Joiner, Mover and Leaver Access (Home Lab)](https://github.com/jahmedotori/joiner-mover-leaver-okta)
*   **Core Focus:** Identity lifecycle management, role-based access control, single sign-on (OIDC), multi factor authentication and PowerShell automation.
*   **Environment:** Windows Server 2019, Active Directory, Windows 11, Okta, Okta Verify, Grafana and PowerShell, running in UTM virtual machines.
*   **Outcome:** Gave six fictional employees access by job role, driven by an HR list. Joiner, mover and leaver changes were each completed and checked in under 21 minutes, with no script errors. Found that a disabled leaver still had admin access in an open Grafana session, closed it, and recommended ending app sessions for every leaver.

### 2. [Active Directory access cleanup after a simulated company merger (home lab)](https://github.com/jahmedotori/ad-merger-access-cleanup)
*   **Core Focus:** Finding and fixing risky access after two fictional companies merged, including active leavers, hidden admin rights and conflicting access..
*   **Environment:** Environment: Windows Server 2019, Active Directory, PowerShell and ADAudit Plus, with 5,000 fictional employee accounts..
*   **Outcome:** Fixed all 366 planted access risks, removed hidden domain admin rights from 12 people, and kept all 4,880 active employees enabled. Added and tested a critical alert for privileged group changes.


### 3. [Network Infrastructure Reconnaissance & Vulnerability Assessment](https://github.com/jahmedotori/network-vulnerability-assessment)
*   **Core Focus:** Network mapping, CVE analysis, and server security hardening.
*   **Environment:** Kali Linux executing advanced Nmap arrays (`-sS`, `-Pn`, `-n`) against a minimized Ubuntu target.
*   **Outcome:** Successfully fingerprinted info-leaking server banners and documented a complete remediation roadmap.

### 4. [IT Helpdesk & Ticketing Automation Lab](https://github.com/jahmedotori/it-support-ticketing-lab)
*   **Core Focus:** ITSM operations, SLA compliance tracking, and helpdesk workflow automation.
*   **Environment:** Zoho Desk admin console configuration simulating corporate Tier 1-3 helpdesk tracks.
*   **Outcome:** Programmed category-based ticket assignment strings and simulated live lifecycle fixes for network and IAM bugs.

### 5. [ARM64 Linux Virtualization & Infrastructure Telemetry Lab](https://github.com/jahmedotori/kali-linux-utm-deployment)
*   **Core Focus:** Low-level hypervisor management, GRUB hacking, and telemetry auditing.
*   **Environment:** Kali Linux deployment on Apple Silicon M2 hardware utilizing the UTM hypervisor container.
*   **Outcome:** Bypassed graphics driver boot crashes via serial terminals and `nomodeset` flags; audited active background services.

### 6. [System Security Monitor (Python Toolkit)](https://github.com/jahmedotori/python-security-tools)
*   **Core Focus:** Network socket programming, automation scripting, and system health logging.
*   **Environment:** Native macOS terminal shell environment running a custom-built Python daemon script.
*   **Outcome:** Built low-level socket loops using pure Python to scan local port whitelists and alert administrators of storage drops.

### 7. [Windows 11 Hypervisor Deployment Lab](https://github.com/jahmedotori/windows-11-deployment-lab)
*   **Core Focus:** Windows client administration, image compilation, and driver kernel integration.
*   **Environment:** Windows 11 Enterprise (ARM64) compiled via CrystalFetch and deployed natively on Apple Silicon.
*   **Outcome:** Ingested SPICE kernel extensions to optimize display, storage, and network adapters.

---

## 🧠 Technical Skills Matrix
*   **Security & Analysis:** Threat Detection, Log Auditing, Incident Triage, Vulnerability Profiling.
*   **Systems & Virtualization:** Linux Administration (CLI), Windows Desktop Support, UTM Hypervisors.
*   **Networking:** TCP/IP Diagnostics (`ping`, `traceroute`, `nslookup`), DNS/DHCP, Port/Socket Auditing.
*   **Automation & Tools:** Python Scripting, Zoho Desk, Freshdesk, Git/GitHub Code Deployment.

📬 **Connect with me on LinkedIn:** [://linkedin.com](www.linkedin.com/in/jahmedotori)
