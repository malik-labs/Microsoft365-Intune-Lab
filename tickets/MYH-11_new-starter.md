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
