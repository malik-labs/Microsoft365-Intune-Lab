<h1 align="center">Microsoft 365, Entra ID and Intune Lab</h1>

<p align="center">
<b>The cloud side of my home lab: a Microsoft 365 tenant, cloud identity with Entra ID, and a Windows 11 device managed by Intune.</b>
</p>

My [Active Directory Home Lab](https://github.com/malik-labs/ActiveDirectoryLab) covers the on-premises side: a domain controller, a domain-joined PC and 8 helpdesk tickets. This lab adds the cloud tools most UK service desks use every day. I set up a **Microsoft 365 Business Premium** tenant (30-day trial), created licensed users, configured sign-in and device enrolment settings, then joined a Windows 11 virtual machine (**CLOUD01**) to **Entra ID**, enrolled it in **Intune** and tested a compliance policy. I also worked cloud helpdesk tickets against it.

> All users, tickets and faults in this lab are simulated in my own trial tenant. Screenshots are cropped to the relevant window, and the numbered red markers show what each one proves. Passwords are hidden and IDs are replaced with made-up values before publishing.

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
| **Users** | Admin account plus four cloud-only test users: Nina Patel, Tom Reed, Leah Grant and Omar Khan (added in [MYH-11](tickets/MYH-11_new-starter.md)) |
| **Device** | CLOUD01: Windows 11 Enterprise VM with a virtual TPM, on VMware NAT for internet access. Entra joined and managed by Intune, primary user Leah Grant |
| **Link to on-prem AD** | Not connected yet (Entra Connect is a next step) |

<h2>Helpdesk Tickets</h2>

Simulated cloud tickets worked in this tenant and logged in Jira Service Management, written up in the same format as my [Active Directory tickets](https://github.com/malik-labs/ActiveDirectoryLab#helpdesk-tickets): report, diagnosis, fix, verification and what I learned.

| Ticket | Scenario | Category | Write-up |
|---|---|---|---|
| MYH-9 | MFA reset: user has a new phone | Entra ID / MFA | [View](tickets/MYH-9_mfa-reset-new-phone.md) |
| MYH-10 | Account locked after repeated wrong passwords | Entra ID / Sign-in | [View](tickets/MYH-10_account-lockout.md) |
| MYH-11 | New starter: account, licence and Sales group | Microsoft 365 / Entra ID | [View](tickets/MYH-11_new-starter.md) |

---

<h2>Build Steps</h2>

1. [Tenant and users](#part-1-tenant-and-users) (Steps 1–4)
2. [Sign-in and enrolment settings](#part-2-sign-in-and-enrolment-settings) (Steps 5–7)
3. [The Windows 11 device: Entra join and Intune enrolment](#part-3-the-windows-11-device-cloud01) (Steps 8–10)
4. [Compliance policy: non-compliant to compliant](#part-4-compliance-policy) (Steps 11–14)

---

## Part 1: Tenant and users

### Step 1: Start with a new tenant

<p align="center">
<img src="images/M365-01-admin-center-home.png" alt="Microsoft 365 admin center home for the Malik Labs tenant, with only the admin account listed"/>
</p>

After signing up for the Business Premium trial, the **Microsoft 365 admin center** opens on a new tenant called **Malik Labs**. The only account is the admin I created during sign-up (arrow), which already holds a Business Premium licence. Everything else in this lab is added from here.

*Not shown: straight after sign-up I turned off recurring billing, so the trial expires at the end of the month instead of converting to a paid plan.*

### Step 2: Check the licences

<p align="center">
<img src="images/M365-02-licences-before.png" alt="Billing > Licenses: Microsoft 365 Business Premium, 1 of 25 assigned"/>
</p>

Billing › Licenses shows **1/25 assigned**: the subscription has 25 licences and only the admin uses one so far. Business Premium is a common plan for small businesses because it bundles the Office apps, Exchange email, **Entra ID P1** and **Intune** in one licence, which is why I chose it for this lab.

### Step 3: Create a user: Nina Patel

Users › Active users › **Add a user**.

<p align="center">
<img src="images/M365-03-new-user-basics.png" alt="Add a user, basics: Nina Patel, username ninapatel, require password change at first sign-in ticked"/>
</p>

**Basics:** first, last and display name, and the username `ninapatel@adminmaliklabs.onmicrosoft.com`. I let Microsoft 365 create the password and ticked **Require this user to change their password when they first sign in**, so only Nina ends up knowing her own password.

<p align="center">
<img src="images/M365-04-assign-licence.png" alt="Add a user, product licences: location United Kingdom, Microsoft 365 Business Premium selected"/>
</p>

**Licences:** set the location to United Kingdom (a location is required before a licence can be assigned) and gave her **Microsoft 365 Business Premium**. Without a licence she would have no mailbox, Teams or Office apps.

<p align="center">
<img src="images/M365-05-user-added.png" alt="Nina Patel added to active users, licence assigned: Microsoft 365 Business Premium"/>
</p>

**Finish:** Nina is added to active users with the **Business Premium licence assigned** (boxed). The temporary password is shown once on this screen (hidden here). In a real handover it goes to the user or their manager by a separate channel, never in the ticket.

### Step 4: Add the other test users

<p align="center">
<img src="images/M365-06-active-users.png" alt="Active users: Leah Grant, Malik Labs, Nina Patel and Tom Reed, all with Microsoft 365 Business Premium"/>
</p>

I added **Tom Reed** and **Leah Grant** the same way. Active users now lists the admin and three test users, each with a Business Premium licence. These are cloud-only accounts: they exist in Entra ID, not in my on-prem AD. I gave them different names from my AD lab users so they won't clash if I link the two directories later.

---

## Part 2: Sign-in and enrolment settings

### Step 5: Check the tenant in Entra

<p align="center">
<img src="images/M365-07-entra-overview.png" alt="Microsoft Entra overview: 4 users, 0 devices, Entra Connect disabled, Entra ID Premium P1"/>
</p>

The **Microsoft Entra admin center** is where cloud identity is managed: sign-in, MFA, groups and devices. The overview shows the tenant's 4 users and no devices yet **(1)**. **Entra Connect is disabled (2)** because this tenant isn't linked to my on-prem AD, so every account here is cloud-only. The tenant has **Entra ID P1 (3)** from Business Premium, which is the plan needed for features like Conditional Access. *(The tenant ID and object ID in this screenshot are replaced with made-up values.)*

### Step 6: Turn on the Temporary Access Pass

<p align="center">
<img src="images/M365-08-tap-enabled.png" alt="Entra Authentication methods: Temporary Access Pass enabled, targeted at All users"/>
</p>

Entra › Authentication methods › Policies › **Temporary Access Pass**: enabled **(1)** and targeted at all users **(2)**. A Temporary Access Pass is a time-limited passcode an admin issues so a user can sign in and set up MFA again, for example after getting a new phone. It is off by default, so I turned it on before working the MFA ticket.

### Step 7: Turn on automatic Intune enrolment

<p align="center">
<img src="images/M365-09-mdm-user-scope.png" alt="Intune Devices > Enrollment: MDM user scope set to All"/>
</p>

Intune › Devices › Enrollment › Windows › Automatic Enrollment: **MDM user scope = All**. With this set, when a licensed user joins a Windows device to Entra ID, the device is enrolled in Intune automatically, with no extra step on the device. In a real company you would often pilot with **Some** (a test group) before switching to All.

---

## Part 3: The Windows 11 device (CLOUD01)

### Step 8: Build CLOUD01 with a virtual TPM

<p align="center">
<img src="images/M365-10-vm-virtual-tpm.png" alt="VMware New Virtual Machine Wizard: encrypt only the files needed to support a virtual TPM"/>
</p>

Windows 11 needs a TPM, so I created a new VMware VM (Windows 11 x64) with a **virtual TPM**. VMware has to encrypt the TPM's files with a password, and I chose to encrypt **only the files needed for the TPM** (boxed) instead of the whole VM, which keeps it quick. Without that password the VM can't start, so I let VMware remember it in Credential Manager. I installed the Windows 11 Enterprise evaluation and put the VM on VMware's NAT network, so it can reach Microsoft's cloud. I set it up with a local account first, so I could do the Entra join as its own step.

### Step 9: Join CLOUD01 to Entra ID

<p align="center">
<img src="images/M365-11-join-entra-link.png" alt="Set up a work or school account: Join this device to Microsoft Entra ID"/>
</p>

Settings › Accounts › Access work or school › **Connect**. Instead of typing an email (which only adds a work account to the PC), I chose **Join this device to Microsoft Entra ID** (boxed), so the organisation takes over management of the whole device.

<p align="center">
<img src="images/M365-12-confirm-organisation.png" alt="Make sure this is your organization: adminmaliklabs.onmicrosoft.com, leahgrant, Administrator"/>
</p>

I signed in as **Leah Grant**, and Windows asked me to confirm the organisation (boxed): the tenant domain and Leah's account. *User type: Administrator* means Leah becomes a local admin on this PC, which Entra join does by default for the person who joins the device.

<p align="center">
<img src="images/M365-13-connected-to-entra.png" alt="Access work or school: Connected by leahgrant, Connected to Malik Labs's Entra ID"/>
</p>

After **Join** and **Done**, Access work or school shows the PC is **connected to Malik Labs's Entra ID** (boxed).

### Step 10: Check the device is joined and managed

<p align="center">
<img src="images/M365-14-entra-device-joined.png" alt="Entra Devices: CLOUD01, join type Microsoft Entra joined, MDM Microsoft Intune, compliant Yes"/>
</p>

In Entra › Devices, CLOUD01 shows join type **Microsoft Entra joined (1)** and MDM **Microsoft Intune (2)**. I didn't enrol it in Intune separately: the automatic enrolment from Step 7 did it as part of the join.

<p align="center">
<img src="images/M365-15-intune-device-list.png" alt="Intune All devices: CLOUD01 managed by Intune, Corporate, Compliant"/>
</p>

Intune › Devices › All devices lists CLOUD01 as **managed by Intune, corporate-owned and compliant** (boxed), with Leah as the primary user. It is compliant at this point because only Intune's built-in default compliance policy applies to it.

---

## Part 4: Compliance policy

### Step 11: Create a policy designed to fail

<p align="center">
<img src="images/M365-16-compliance-policy-review.png" alt="Intune Windows compliance policy review: Win-Compliance-Baseline, minimum OS version 10.0.30000.0, assigned to All devices"/>
</p>

Intune › Devices › Compliance › **Create policy** (Windows 10 and later). The policy, **Win-Compliance-Baseline**, requires a minimum OS version and a password, and marks a failing device noncompliant immediately. I set the minimum OS version to **10.0.30000.0 (1)**, deliberately higher than CLOUD01's build (10.0.26300), so the device would fail and I could practise troubleshooting it. It is assigned to **All devices (2)**.

### Step 12: The device goes non-compliant

<p align="center">
<img src="images/M365-17-device-not-compliant.png" alt="Intune device overview: CLOUD01 Not compliant"/>
</p>

After the device synced, its Intune overview shows **Not compliant** (boxed).

<p align="center">
<img src="images/M365-18-failing-setting.png" alt="Win-Compliance-Baseline policy setting compliance: Minimum OS version Not compliant, password Compliant"/>
</p>

Opening Device compliance › Win-Compliance-Baseline shows exactly which setting failed: **Minimum OS version** (boxed). The password setting passes. This is the first thing to check on a non-compliant device: find the failing setting before changing anything.

### Step 13: Fix the policy and sync

<p align="center">
<img src="images/M365-19-policy-corrected.png" alt="Editing Win-Compliance-Baseline: minimum OS version changed to 10.0.22000.0"/>
</p>

I edited the policy (Properties › Compliance settings › Edit) and set the minimum OS version to **10.0.22000.0** (boxed), the first Windows 11 release, which CLOUD01 meets. In a real company the fix would normally be updating the device to meet the policy, not lowering the policy. I changed the policy here because I had set an impossible version on purpose.

<p align="center">
<img src="images/M365-20-sync-device.png" alt="Intune device overview: Sync CLOUD01? confirmation dialog"/>
</p>

Then I forced a check-in from Intune with **Sync**, instead of waiting for the device's next scheduled check-in.

### Step 14: The device is compliant again

<p align="center">
<img src="images/M365-21-device-compliant.png" alt="Intune device overview: CLOUD01 Compliant, last check-in 07:13 PM"/>
</p>

CLOUD01 is back to **Compliant** (boxed), about 12 minutes after it showed non-compliant.

---

<h2>Skills Demonstrated</h2>

- Setting up a Microsoft 365 tenant: creating users and assigning licences
- Configuring Entra ID sign-in settings, including the Temporary Access Pass
- Setting up automatic Intune enrolment for Windows devices
- Joining a Windows 11 device to Entra ID and checking it is managed by Intune
- Creating an Intune compliance policy and troubleshooting a non-compliant device
- Working cloud account tickets: a new starter, an MFA reset for a new phone and a sign-in lockout

<h2>What I Learned</h2>

- **One licence, several tools:** Business Premium brings the Office apps, email, Entra ID P1 and Intune together, which is what a small company's helpdesk works with every day.
- **Join once, managed automatically:** with automatic enrolment on, joining a PC to Entra ID also enrols it in Intune. There is no separate step for the user.
- **"Not compliant" is a symptom, not the cause:** the per-setting view shows exactly which rule failed.
- **Cloud changes aren't instant:** force a sync from Intune or the device, then give it a few minutes before troubleshooting further.
- **Keep secrets out of tickets and screenshots:** temporary passwords and access codes go to the user by a separate channel.

<h2>Next Steps</h2>

Not done yet:

- **Entra Connect:** sync users from my on-prem AD (`corp.local`) into this tenant, so the lab becomes hybrid
- **Windows Autopilot:** register CLOUD01's hardware hash so a reset device sets itself up
- **Conditional Access:** require a compliant device before Office apps can be used
