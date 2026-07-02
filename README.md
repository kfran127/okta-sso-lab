# 🔐 Okta SSO Lab

**A production-style Okta tenant simulating enterprise IAM for a regulated banking environment, covering SSO, MFA enforcement, and inbound federation with Microsoft Entra ID.**

> Built by **Kency Francois** | Security+ Certified | SC-300 (In Progress)  
> Tools: Okta · SAML 2.0 · OIDC · Microsoft Entra ID · MFA · Identity Federation

---

## 📋 Project Overview

Okta SSO Lab is a hands-on portfolio project that simulates how a regulated bank, SecureBank, would deploy Okta as its identity provider. It covers building a department-based directory, configuring SSO into two banking applications, enforcing MFA on every sign-in, and federating inbound from Microsoft Entra ID so a bank's existing Microsoft accounts can log into Okta-protected apps without a second set of credentials.

**Okta Tenant:** trial-1289048.okta.com

---

## 📁 Phase 1: Directory Foundation

### Why this matters

Before Okta can enforce SSO, MFA, or any access policy, it needs a clean directory of who the bank's employees are and what department they belong to. A bank's IAM team cannot assign app access by job function if the directory itself is messy or incomplete. This phase builds that foundation: department groups that mirror the bank's real org structure, and a full set of users imported the same way a real onboarding pipeline would do it.

### Step-by-step

1. Created 5 department security groups in Okta: SB-RetailBanking, SB-Compliance, SB-ITSecurity, SB-LoanOfficers, SB-Executive
2. Built a CSV file with all 15 employees using the Okta import template format
3. Imported all 15 users into Okta using the CSV import tool
4. Assigned each user to their correct department group
5. Kept all users in staged status instead of activating them, since the trial tenant has a 10 active user limit and staged users do not count against it

Screenshot: [Okta Directory showing all 5 department groups]
<img width="1232" height="589" alt="Screenshot 2026-06-28 at 11 39 44 AM" src="https://github.com/user-attachments/assets/5febb79f-a8ad-4182-b32e-e773496568e3" />




Screenshot: [User list showing all 15 imported users in staged status]
<img width="530" height="714" alt="Screenshot 2026-06-28 at 11 48 32 AM" src="https://github.com/user-attachments/assets/61ff8a3c-2416-4ea5-af8e-67cc894d663d" />


---

## 🔐 Phase 2: SSO Configuration

### Why this matters

A bank typically runs more than one application that holds sensitive data, and each one needs to trust the same identity provider instead of maintaining its own separate login system. SAML and OIDC are the two protocols that make this possible. Configuring SSO correctly means an employee logs in once through Okta and reaches their banking apps without re-entering credentials, while access to each app is still restricted to the department that actually needs it.

### Step-by-step

1. Created the SecureBank-CoreBanking application in Okta and configured it with SAML 2.0
2. Set the SSO URL to https://securebank-corebanking.com/sso/saml
3. Set the Audience URI to https://securebank-corebanking.com/metadata
4. Set the Name ID format to EmailAddress so Okta passes the user's email as their identity
5. Assigned the SecureBank-CoreBanking app to the SB-RetailBanking group only
6. Created the SecureBank-LoanSystem application in Okta and configured it with OIDC
7. Set the sign-in redirect URI to https://securebank-loansystem.com/authorization-code/callback
8. Set the sign-out redirect URI to https://securebank-loansystem.com/logout
9. Assigned the SecureBank-LoanSystem app to the SB-LoanOfficers group only

Screenshot: [SecureBank-CoreBanking SAML configuration showing SSO URL and Audience URI]
<img width="803" height="605" alt="Screenshot 2026-06-28 at 1 42 03 PM" src="https://github.com/user-attachments/assets/96d01d1e-133a-43d7-b4b8-ad90a3a98708" />
<img width="722" height="404" alt="Screenshot 2026-07-02 at 1 58 22 AM" src="https://github.com/user-attachments/assets/ee26e4b0-b52a-4971-b1b4-2b65a4da99a3" />


Screenshot: [SecureBank-LoanSystem OIDC configuration showing redirect URIs]
<img width="2052" height="996" alt="image" src="https://github.com/user-attachments/assets/c6ac09fc-d1ec-4cb9-9cb3-9ac090c60bb2" />



Screenshot: [App assignments confirming each app is scoped to its department group]
<img width="771" height="516" alt="Screenshot 2026-06-28 at 1 43 40 PM" src="https://github.com/user-attachments/assets/05647242-5b84-43c5-9a3c-1c1c2eda6fbd" />

<img width="777" height="518" alt="Screenshot 2026-06-28 at 1 51 45 PM" src="https://github.com/user-attachments/assets/12534c7e-292c-4dde-bfbe-ec5bfb337947" />


---

## 🛡️ Phase 3: MFA Enforcement

### Why this matters

A password alone is not enough to protect access to banking applications. If a password is stolen or guessed, MFA is the control that stops an attacker from actually getting in. A bank's IAM team needs every sign-in to both banking apps to require a second factor, every time, not just on the first login from a new device.

### Step-by-step

1. Created an authentication policy named SecureBank-MFA-Policy
2. Configured the catch-all rule to require 1 factor type
3. Set Okta Verify as the only allowed factor and disallowed password-only access
4. Set re-authentication to occur on every sign-in instead of remembering the device
5. Assigned the SecureBank-MFA-Policy to both SecureBank-CoreBanking and SecureBank-LoanSystem

Screenshot: [SecureBank-MFA-Policy catch-all rule configuration]
<img width="993" height="652" alt="Screenshot 2026-06-26 at 10 11 48 PM" src="https://github.com/user-attachments/assets/4a0d0aa6-30cc-4f28-8b58-899db42568c6" />


Screenshot: [Policy assignment showing both apps covered by the MFA policy]
<img width="1183" height="398" alt="Screenshot 2026-06-28 at 2 00 49 PM" src="https://github.com/user-attachments/assets/1f789831-504d-4816-b5e4-f1246de8419b" />

---

## 🔗 Phase 4: Inbound Federation with Microsoft Entra ID

### Why this matters

Most banks already run Microsoft 365 and manage their employee accounts in Microsoft Entra ID before they ever bring in a second identity provider like Okta. Instead of creating a duplicate set of credentials for every employee, inbound federation lets a bank's existing Microsoft accounts log into Okta directly. This is what a real hybrid identity rollout looks like: one identity, recognized by both platforms, with new accounts created automatically the first time someone logs in.

### Step-by-step

1. Created an app registration in Microsoft Entra ID named Okta-Inbound-Federation
2. Recorded the client ID: a4523bcf-861e-4d76-bd45-17de60b266ff
3. Set the redirect URI to https://trial-1289048.okta.com/oauth2/v1/authorize/callback
4. Configured the app registration as multi-tenant under Authentication settings
5. Granted API permissions for User.Read and email, with admin consent
6. Configured a Microsoft identity provider in Okta using the client ID and client secret from the app registration
7. Enabled Just-In-Time (JIT) provisioning so a new Okta user is created automatically the first time someone signs in with their Microsoft account
8. Created a routing rule restricting Microsoft sign-in to the slatterals.onmicrosoft.com domain only
9. Documented the bypass URL https://trial-1289048.okta.com/login/default to keep native Okta login accessible
10. Ran an end-to-end test confirming the Microsoft login redirect worked and a JIT user was created automatically in Okta

Screenshot: [Entra ID app registration overview showing client ID and multi-tenant setting]
<img width="2012" height="832" alt="image" src="https://github.com/user-attachments/assets/3f9f0209-7eac-431d-815a-df0b1430695b" />
<img width="853" height="458" alt="Screenshot 2026-07-02 at 1 44 26 AM" src="https://github.com/user-attachments/assets/4cbe949d-4d84-4b1a-8dca-0d7093b74082" />


Screenshot: [Okta Identity Provider configuration showing the Microsoft IdP]
<img width="2034" height="592" alt="image" src="https://github.com/user-attachments/assets/51a02907-009b-4571-9fb5-5ac2c16bed55" />


Screenshot: [Routing rule restricting federation to the slatterals.onmicrosoft.com domain]

<img width="775" height="622" alt="Screenshot 2026-06-28 at 3 17 36 PM" src="https://github.com/user-attachments/assets/b8025077-5f9d-4ee2-b114-fd3a383fc1a9" />


Screenshot: [JIT-provisioned user created in Okta after first Microsoft login]

> **🔑 Bypass URL Tip**
>
> Always bookmark https://trial-1289048.okta.com/login/default before configuring routing rules. This URL bypasses all routing rules and goes straight to native Okta login.

---

## 🛠️ Troubleshooting and Lessons Learned

### Issue 1: Error AADSTS50194, single tenant vs multi-tenant

**What happened:** The Entra ID app registration was configured as single tenant, but Okta uses the /common endpoint, which requires multi-tenant. Every authentication attempt failed with error AADSTS50194.

**Fix:** Changed the app registration to multi-tenant under Authentication settings in Entra ID.

**Lesson:** When Okta federates with Entra ID, it uses the /common endpoint by default. The app registration must be multi-tenant.

### Issue 2: Consent screen on first federation attempt

**What happened:** After fixing the multi-tenant issue, Microsoft showed a consent screen asking the user to approve permissions.

**Fix:** Clicked Accept. This only appears once per user, on their first login.

**Lesson:** For production deployments, grant admin consent in the Entra ID app registration so users never see this screen.

---

## 📊 Skills Demonstrated

| Skill | Implementation |
|---|---|
| SSO Configuration (SAML 2.0 and OIDC) | SecureBank-CoreBanking (SAML) and SecureBank-LoanSystem (OIDC) |
| MFA Enforcement | SecureBank-MFA-Policy with Okta Verify required on every sign-in |
| Identity Federation | Inbound federation from Microsoft Entra ID into Okta |
| JIT Provisioning | Automatic user creation on first Microsoft login |
| Group-based Access Control | App assignment scoped to SB-RetailBanking and SB-LoanOfficers |
| Routing Rules | Domain restriction limiting federation to slatterals.onmicrosoft.com |
| Authentication Policy Configuration | Catch-all MFA rule applied across both banking apps |
| Cross-platform Identity Integration | Okta and Microsoft Entra ID working together as one identity layer |

---

## 🔗 Related Projects

- [SecureBank IAM Lab](https://github.com/kfran127/securebank-iam-lab) - cloud-native IAM environment in Microsoft Entra ID
- [Hybrid Identity Lab](https://github.com/kfran127/hybrid-identity-lab) - on-premises Active Directory integrated with Microsoft Entra ID

---

## 🔗 Connect

[LinkedIn](https://linkedin.com/in/kency-francois) • [Email](mailto:kfran127@fiu.edu) • [GitHub](https://github.com/kfran127)

**Open to:** IAM Analyst and IAM Administrator roles | Remote and Hybrid | Available Immediately
