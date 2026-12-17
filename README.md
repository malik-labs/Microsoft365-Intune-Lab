<h1 align="center">Microsoft 365, Entra ID and Intune Lab</h1>

<p align="center">
<b>The cloud side of my home lab: a Microsoft 365 tenant, cloud identity with Entra ID, and a Windows 11 device managed by Intune.</b>
</p>

My [Active Directory Home Lab](https://github.com/malik-labs/ActiveDirectoryLab) covers the on-premises side: a domain controller, a domain-joined PC and 8 helpdesk tickets. This lab adds the cloud tools most UK service desks use every day. I set up a **Microsoft 365 Business Premium** tenant (30-day trial), created licensed users, configured sign-in and device enrolment settings, then joined a Windows 11 virtual machine (**CLOUD01**) to **Entra ID**, enrolled it in **Intune** and tested a compliance policy. I also worked cloud helpdesk tickets against it.

> All users, tickets and faults in this lab are simulated in my own trial tenant.

<h2>Skills Demonstrated</h2>

- Setting up a Microsoft 365 tenant: creating users and assigning licences
- Configuring Entra ID sign-in settings, including the Temporary Access Pass
- Setting up automatic Intune enrolment for Windows devices
- Joining a Windows 11 device to Entra ID and checking it is managed by Intune
- Creating an Intune compliance policy and troubleshooting a non-compliant device
- Working cloud account tickets: an MFA reset for a new phone and a sign-in lockout

<h2>Environments and Technologies Used</h2>

- Microsoft 365 Business Premium (trial), which includes Entra ID P1 and Intune
- Microsoft 365 admin center
- Microsoft Entra admin center
- Microsoft Intune admin center
- VMware Workstation Pro (virtual TPM)
- Jira Service Management (ticketing)

<h2>Operating Systems Used</h2>

- Windows 11 Enterprise, evaluation edition (CLOUD01)

<h2>Lab at a Glance</h2>

| | |
|---|---|
| **Tenant** | Malik Labs |
| **Domain** | `adminmaliklabs.onmicrosoft.com` |
| **Licence** | Microsoft 365 Business Premium, 25 licences (trial) |
| **Users** | Admin account plus three cloud-only test users: Nina Patel, Tom Reed and Leah Grant |
| **Device** | CLOUD01: Windows 11 Enterprise VM with a virtual TPM, on VMware NAT for internet access |
| **Link to on-prem AD** | Not connected yet (Entra Connect is a next step) |

<h2>Build Steps</h2>

1. Tenant and users (Steps 1–4)
2. Sign-in and enrolment settings (Steps 5–7)
3. The Windows 11 device: Entra join and Intune enrolment *(being written up)*
4. Compliance policy: non-compliant to compliant *(being written up)*

---

<h2>Helpdesk Tickets</h2>

Cloud tickets, written up in the same format as my [Active Directory tickets](https://github.com/malik-labs/ActiveDirectoryLab#helpdesk-tickets).

| Scenario | Category | Write-up |
|---|---|---|
| MFA reset: user has a new phone | Entra ID / MFA | 🔜 Coming soon |
| Account blocked after repeated wrong passwords | Entra ID / Sign-in | 🔜 Coming soon |
