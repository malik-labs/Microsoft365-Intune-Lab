# MYH-11: New starter: Omar Khan, joining Sales on Monday

**Type:** Account creation / Microsoft 365 | **Priority:** Low | **Time taken:** 12 minutes

**Environment:** Microsoft 365 Business Premium trial tenant `adminmaliklabs.onmicrosoft.com`. Microsoft 365 admin center and Microsoft Entra admin center.

## The report
Request from the line manager, Nina Patel: a new Sales Executive, Omar Khan, starts on Monday 21 December 2026 and needs setting up before then. He needs a Microsoft 365 account (email, Teams, OneDrive) and access to the Sales group. Priority is Low because it is planned work with a few days' notice, so the start date matters more than the priority.

<p align="center">
<img src="../images/MYH-11/T11a-ticket-open.png" alt="Ticket as raised"/>
<br/><sub>Ticket as raised</sub>
</p>

## Diagnosis
Nothing is broken. This is a standard new-starter request, the cloud version of my on-prem [MYH-2](https://github.com/malik-labs/ActiveDirectoryLab/blob/main/tickets/MYH-2_new-starter.md). Before creating anything, confirm the request really comes from the line manager (lab: assumed confirmed).

This ticket covers the account, the licence and the Sales group. The request also mentions the shared Sales Team mailbox and a laptop: the mailbox is handled separately, and the manager hasn't requested the laptop yet.

## Fix
**1. Create the account.** Microsoft 365 admin center › Users › Active users › **Add a user**: Omar Khan, username `omarkhan@adminmaliklabs.onmicrosoft.com`. I typed a temporary password instead of letting Microsoft 365 generate one, and ticked **Require this user to change their password when they first sign in** (boxed).

<p align="center">
<img src="../images/MYH-11/T11b-new-user-basics.png" alt="Add a user, basics: Omar Khan, require password change at first sign-in"/>
<br/><sub>Basics</sub>
</p>

**2. Assign a licence.** Location United Kingdom and **Microsoft 365 Business Premium** (boxed). This is what gives him a mailbox, Teams and OneDrive.

<p align="center">
<img src="../images/MYH-11/T11c-assign-licence.png" alt="Add a user, product licences: Microsoft 365 Business Premium"/>
<br/><sub>Licence</sub>
</p>

**3. Confirm.** Omar is added to active users with the **licence assigned** (boxed). The password stays hidden on screen and goes to the manager by phone, not in the ticket.

<p align="center">
<img src="../images/MYH-11/T11d-user-added.png" alt="Omar Khan added to active users, licence assigned"/>
<br/><sub>User added</sub>
</p>

**4. Add him to the Sales group.** Microsoft Entra admin center › Groups › **New group**: a **Security** group called **Sales-Cloud (1)**, with Omar added as a member **(2)**. I named it Sales-Cloud so it is clearly separate from the Sales-Team group in my on-prem AD.

<p align="center">
<img src="../images/MYH-11/T11e-add-to-sales-cloud.png" alt="Entra New Group: Security group Sales-Cloud, Omar Khan selected as member"/>
<br/><sub>New security group with Omar as a member</sub>
</p>

The group overview shows a cloud security group with **1 member** (boxed). *(The group's object ID in this screenshot is replaced with a made-up value.)*

<p align="center">
<img src="../images/MYH-11/T11f-sales-cloud-group.png" alt="Sales-Cloud group overview: Assigned, Cloud, Security, 1 member"/>
<br/><sub>Sales-Cloud group</sub>
</p>

## Verification
Signed in as Omar in a private browser window. His My Account page loads with his name and work address (boxed), so the account and licence work. *(The forced password change at first sign-in isn't screenshotted.)*

<p align="center">
<img src="../images/MYH-11/T11g-omar-signed-in.png" alt="My Account personal info page signed in as Omar Khan"/>
<br/><sub>Omar signed in</sub>
</p>

## Resolution
Work logged in an internal note: user created with a licence and temporary password, added to Sales-Cloud, sign-in tested. Time taken: 12 minutes.

<p align="center">
<img src="../images/MYH-11/T11h-internal-note.png" alt="Internal note on MYH-11"/>
<br/><sub>Internal note</sub>
</p>

## What I learned
- The checklist is the same as an on-prem new starter: account, temporary password with a forced change, the right group, then test. The cloud adds one step: **a licence**, without which there is no mailbox or Teams.
- A licence can't be assigned until the user has a location set.
- Read the whole request and split it up. The shared mailbox and the laptop are separate pieces of work with their own owners and timescales.

---

<p align="center">
<a href="MYH-10_account-lockout.md">← MYH-10: Account lockout</a> &nbsp;·&nbsp; <a href="../README.md#helpdesk-tickets">All tickets</a>
</p>
