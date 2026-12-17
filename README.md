<h1 align="center">Microsoft 365, Entra ID and Intune Lab</h1>

<p align="center">
<b>The cloud side of my home lab: a Microsoft 365 tenant, cloud identity with Entra ID, and a Windows 11 device managed by Intune.</b>
</p>

My [Active Directory Home Lab](https://github.com/malik-labs/ActiveDirectoryLab) covers the on-premises side: a domain controller, a domain-joined PC and 8 helpdesk tickets. This lab adds the cloud tools most UK service desks use every day. I set up a **Microsoft 365 Business Premium** tenant (30-day trial), created licensed users, configured sign-in and device enrolment settings, then joined a Windows 11 virtual machine (**CLOUD01**) to **Entra ID**, enrolled it in **Intune** and tested a compliance policy. I also worked cloud helpdesk tickets against it.

> All users, tickets and faults in this lab are simulated in my own trial tenant. Screenshots are cropped to the relevant window, and the numbered red markers show what each one proves. Passwords are hidden and IDs are replaced with made-up values before publishing.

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

1. [Tenant and users](#part-1-tenant-and-users) (Steps 1–4)
2. Sign-in and enrolment settings (Steps 5–7)
3. The Windows 11 device: Entra join and Intune enrolment *(being written up)*
4. Compliance policy: non-compliant to compliant *(being written up)*

---

## Part 1: Tenant and users

### Step 1: Start with a new tenant

<p align="center">
<img src="images/M365-01-admin-center-home.png" alt="Microsoft 365 admin center home for the Malik Labs tenant, with only the admin account listed"/>
</p>

After signing up for the Business Premium trial, the **Microsoft 365 admin center** opens on a new tenant called **Malik Labs**. The only account is the admin I created during sign-up **(1)**, which already holds a Business Premium licence. Everything else in this lab is added from here.

*Not shown: straight after sign-up I turned off recurring billing, so the trial expires at the end of the month instead of converting to a paid plan.*

### Step 2: Check the licences

<p align="center">
<img src="images/M365-02-licences-before.png" alt="Billing > Licenses: Microsoft 365 Business Premium, 1 of 25 assigned"/>
</p>

Billing › Licenses shows **1/25 assigned (1)**: the subscription has 25 licences **(2)** and only the admin uses one so far. Business Premium is a common plan for small businesses because it bundles the Office apps, Exchange email, **Entra ID P1** and **Intune** in one licence, which is why I chose it for this lab.

### Step 3: Create a user: Nina Patel

Users › Active users › **Add a user**.

<p align="center">
<img src="images/M365-03-new-user-basics.png" alt="Add a user, basics: Nina Patel, username ninapatel, require password change at first sign-in ticked"/>
</p>

**Basics:** first, last and display name, and the username `ninapatel@adminmaliklabs.onmicrosoft.com` **(1)**. I let Microsoft 365 create the password and ticked **Require this user to change their password when they first sign in (2)**, so only Nina ends up knowing her own password.

<p align="center">
<img src="images/M365-04-assign-licence.png" alt="Add a user, product licences: location United Kingdom, Microsoft 365 Business Premium selected"/>
</p>

**Licences:** set the location to United Kingdom (a location is required before a licence can be assigned) and gave her **Microsoft 365 Business Premium (1)**. Without a licence she would have no mailbox, Teams or Office apps.

<p align="center">
<img src="images/M365-05-user-added.png" alt="Nina Patel added to active users, licence assigned: Microsoft 365 Business Premium"/>
</p>

**Finish:** Nina is added to active users **(1)** with the licence assigned **(2)**. The temporary password is shown once on this screen (hidden here). In a real handover it goes to the user or their manager by a separate channel, never in the ticket.

---

<h2>Helpdesk Tickets</h2>

Cloud tickets, written up in the same format as my [Active Directory tickets](https://github.com/malik-labs/ActiveDirectoryLab#helpdesk-tickets).

| Scenario | Category | Write-up |
|---|---|---|
| MFA reset: user has a new phone | Entra ID / MFA | 🔜 Coming soon |
| Account blocked after repeated wrong passwords | Entra ID / Sign-in | 🔜 Coming soon |
