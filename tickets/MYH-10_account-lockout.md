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
