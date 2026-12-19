# MYH-9: Nina Patel: new phone, can't approve MFA sign-in

**Type:** Account / MFA (Entra ID) | **Priority:** Medium | **Time taken:** 20 minutes | **Status:** Resolved (Done)

**Environment:** Microsoft 365 Business Premium trial tenant `adminmaliklabs.onmicrosoft.com`. Microsoft Entra admin center and the user's My Account security info page.

## The report
User: Nina Patel (Sales). She has a new phone and no longer has her old one, so she can't approve the Microsoft Authenticator prompt and is locked out of Microsoft 365 (email, Teams, OneDrive). Impact: one user unable to use any Microsoft 365 service. Priority Medium: one user fully blocked, but no wider outage.

<p align="center">
<img src="../images/MYH-9/T09a-ticket-open.png" alt="Ticket as raised"/>
<br/><sub>Ticket as raised</sub>
</p>

**How I set up the scenario.** Nina signed in for the first time, changed her temporary password and registered Microsoft Authenticator on my phone (boxed). I then removed her account from the Authenticator app to simulate the lost phone.

<p align="center">
<img src="../images/MYH-9/T09b-mfa-registered-before.png" alt="Nina's Security info before: password and Microsoft Authenticator"/>
<br/><sub>Before: Authenticator registered on the old phone</sub>
</p>

## Diagnosis
The password is fine. The problem is the second factor: the only MFA method she has is on a phone she no longer has. A password reset wouldn't help, because she would still get stuck at the Authenticator prompt.

**Verify identity first.** Resetting someone's MFA is exactly what an attacker would ask a helpdesk for, so I confirm who I'm speaking to before changing anything. In the lab this was simulated: my note records a call-back on her registered number.

## Fix
**1. Remove the old method.** Entra admin center › Users › Nina Patel › **Authentication methods**: deleted the old Microsoft Authenticator entry. The page now shows **no usable authentication methods** (boxed). My note also records revoking her MFA sessions, so the old phone can't approve anything (not screenshotted).

<p align="center">
<img src="../images/MYH-9/T09c-old-method-removed.png" alt="Entra Authentication methods for Nina Patel: no usable authentication methods"/>
<br/><sub>Old Authenticator removed</sub>
</p>
