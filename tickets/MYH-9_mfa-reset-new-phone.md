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

**2. Issue a Temporary Access Pass.** **Add authentication method › Temporary Access Pass (1)**, valid for **1 hour and one-time use (2)**. The pass lets her sign in once and set up MFA again without the old phone. The code itself goes to her by phone, never in the ticket or a screenshot.

<p align="center">
<img src="../images/MYH-9/T09d-tap-created.png" alt="Add authentication method: Temporary Access Pass, 1 hour, one-time use"/>
<br/><sub>Temporary Access Pass settings</sub>
</p>

**3. Nina signs in with the pass.** Instead of the Authenticator prompt, the sign-in page asks for the Temporary Access Pass.

<p align="center">
<img src="../images/MYH-9/T09e-tap-sign-in.png" alt="Sign-in page: Enter Temporary Access Pass for ninapatel"/>
<br/><sub>Signing in with the Temporary Access Pass</sub>
</p>

**4. She registers Authenticator on the new phone.** Her Security info page shows **Microsoft Authenticator** again (boxed).

<p align="center">
<img src="../images/MYH-9/T09f-mfa-re-registered.png" alt="Nina's Security info after: password and Microsoft Authenticator re-registered"/>
<br/><sub>Authenticator registered on the new phone</sub>
</p>

## Verification
Back in Entra, Nina's authentication methods show **Microsoft Authenticator as usable**, last used 16 Dec 2026 **(1)**, and the Temporary Access Pass as **non-usable: one time used (2)**. So the new phone works and the pass can't be used again.

<p align="center">
<img src="../images/MYH-9/T09g-entra-methods-after.png" alt="Entra Authentication methods: Microsoft Authenticator usable, Temporary Access Pass one time used"/>
<br/><sub>Admin view after the fix</sub>
</p>

## Resolution
Closed as Resolved / Done (boxed) with an internal note.

<p align="center">
<img src="../images/MYH-9/T09h-resolved-note.png" alt="MYH-9 resolved, with internal note"/>
<br/><sub>Resolved ticket</sub>
</p>

> **Internal note:** Nina reported she'd lost access to her old phone and couldn't approve MFA prompts. Called her back on her registered number to confirm identity. Removed the old Authenticator method in Entra, revoked her MFA sessions and issued a one-time Temporary Access Pass. Nina signed in with the TAP and registered Authenticator on her new phone. Confirmed sign-in works and Security info shows the new method. Advised her to keep Authenticator backup turned on. Closing. 20 mins.

## What I learned
- **Verify identity before touching MFA.** An MFA reset hands over the account, so it is a favourite trick of attackers.
- **Remove the old method and revoke sessions,** so a lost or stolen phone can't keep approving sign-ins.
- **A Temporary Access Pass is short-lived and one-time,** and it goes to the user by a separate channel, never in the ticket.
- **Check both sides:** the user's Security info, and the admin view in Entra, where the pass shows as used.

---

<p align="center">
<a href="../README.md#helpdesk-tickets">All tickets</a> &nbsp;·&nbsp; <a href="MYH-10_account-lockout.md">MYH-10: Account lockout →</a>
</p>
