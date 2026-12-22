# MYH-10: Tom Reed: account blocked after repeated sign-in attempts

**Type:** Account / Sign-in (Entra ID) | **Priority:** Medium | **Time taken:** 19 minutes | **Status:** Resolved (Done)

**Environment:** Microsoft 365 Business Premium trial tenant `adminmaliklabs.onmicrosoft.com`. Microsoft Entra admin center.

## The report
Logged by the service desk after a call from the user. Tom Reed (IT): *"I couldn't remember my password and tried a few times. Now it says my account is blocked and I can't sign in to Microsoft 365."* Impact: one user unable to use email, Teams or OneDrive. Priority Medium: one user fully blocked, no wider outage.

<p align="center">
<img src="../images/MYH-10/T10a-ticket-open.png" alt="Ticket as raised, with the user's screenshot attached"/>
<br/><sub>Ticket as raised</sub>
</p>

This is the message Tom sees at sign-in (boxed): the account is **temporarily locked**.

<p align="center">
<img src="../images/MYH-10/T10b-locked-message.png" alt="Sign-in page: Your account is temporarily locked to prevent unauthorized use"/>
<br/><sub>What the user sees</sub>
</p>

*How this ticket happened: I genuinely forgot this test user's password during the lab, so I logged it and worked it like a real ticket.*

## Diagnosis
**1. Verify identity** before changing anything (lab: assumed verified).

**2. Read the sign-in logs.** Entra admin center › Users › Tom Reed › **Sign-in logs**. The first failures are error **50126**: *invalid username or password* (boxed).

<p align="center">
<img src="../images/MYH-10/T10c-signin-log-wrong-password.png" alt="Sign-in log: Failure, error 50126, invalid username or password"/>
<br/><sub>Wrong password</sub>
</p>

After several more attempts the error changes to **50053**: *the account is locked* because of too many sign-ins with a wrong password (boxed).

<p align="center">
<img src="../images/MYH-10/T10d-signin-log-lockout.png" alt="Sign-in log: Failure, error 50053, the account is locked"/>
<br/><sub>Locked out</sub>
</p>

## Cause
Repeated wrong passwords triggered **Entra smart lockout**. Smart lockout blocks sign-in for a short time and then lifts by itself, so the lockout is only the symptom. The real problem is that Tom has forgotten his password, so waiting would only lock him out again.

## Fix
**1. Check the account isn't disabled.** Tom's user page shows **Account status: Enabled (1)**, so the account hasn't been blocked by an admin. It is a lockout, not a disabled account.

**2. Reset the password.** On the same page, **Reset password**: Entra creates a temporary password that must be changed at the next sign-in. **Password has been reset (2)**. The temporary password goes to Tom by phone, never in the ticket. *(The temporary password and the user's object ID are hidden or replaced in this screenshot.)*

<p align="center">
<img src="../images/MYH-10/T10e-password-reset.png" alt="Entra user page for Tom Reed: account enabled, Reset password panel showing Password has been reset"/>
<br/><sub>Account enabled, password reset</sub>
</p>

**3. Tom signs in with the temporary password** and is made to set a new one straight away.

<p align="center">
<img src="../images/MYH-10/T10f-forced-password-change.png" alt="Update your password: forced change at first sign-in"/>
<br/><sub>Forced password change</sub>
</p>

He then reaches his account (boxed).

<p align="center">
<img src="../images/MYH-10/T10g-tom-signed-in.png" alt="My Account: Welcome back, Tom Reed"/>
<br/><sub>Tom signed in</sub>
</p>

## Verification
Back in the sign-in logs, the newest sign-in for Tom **(1)** shows **Status: Success (2)**, after the run of failures.

<p align="center">
<img src="../images/MYH-10/T10h-signin-log-success.png" alt="Sign-in log: newest sign-in for Tom Reed, status Success"/>
<br/><sub>Successful sign-in after the fix</sub>
</p>

## Resolution
Closed as Resolved / Done (boxed). I replied to Tom to say the password had been reset and the temporary one would come by phone, and logged an internal note: identity verified, sign-in logs checked, account confirmed not disabled, password reset with a change required at next sign-in, Tom signed in successfully. Time taken: 19 minutes.

<p align="center">
<img src="../images/MYH-10/T10i-resolved-note.png" alt="MYH-10 resolved, with internal note and reply to the user"/>
<br/><sub>Resolved ticket</sub>
</p>

## What I learned
- **The sign-in logs tell the story.** Error 50126 means a wrong password, and 50053 means smart lockout kicked in. That tells you what happened before you touch anything.
- **Locked out and disabled are different.** A lockout comes from failed attempts and clears by itself. A disabled account (Block sign-in) is an admin decision. Check which one it is.
- **Fix the cause, not the symptom.** Waiting for the lockout to lift wouldn't help someone who has forgotten their password.
- **This is the cloud version of my on-prem [MYH-6](https://github.com/malik-labs/ActiveDirectoryLab/blob/main/tickets/MYH-6_account-lockout.md).** On-prem, AD's lockout policy locks the account and I unlocked it in ADUC. In Entra, smart lockout handles it automatically and the fix is a password reset.

---

<p align="center">
<a href="MYH-9_mfa-reset-new-phone.md">← MYH-9: MFA reset</a> &nbsp;·&nbsp; <a href="../README.md#helpdesk-tickets">All tickets</a> &nbsp;·&nbsp; <a href="MYH-11_new-starter.md">MYH-11: New starter →</a>
</p>
