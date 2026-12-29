# Okta to Microsoft Entra ID — Identity Migration Lab

A personal IAM lab demonstrating phased application migration in a simulated enterprise environment.

## Objective and architecture

Migrate the Drayway Employee Portal OIDC integration to Entra ID while retaining the Salesforce SAML integration in Okta. Both identity providers coexist.

```mermaid
flowchart LR
 U[Lab users] --> E[Microsoft Entra ID]
 E --> P[Employee Portal OIDC integration]
 U --> O[Okta]
 O --> S[Salesforce SAML integration]
 O -. Retired .-> L[Legacy Employee Portal]
```

## Implementation

1. **Okta baseline:** Inventory groups, configure pilot access, and test OIDC authorization code flow with PKCE and unassigned-user denial.
2. **Salesforce SAML:** Configure and test SAML SSO and unauthorized access. Salesforce remains in Okta.
3. **Entra migration:** Configure the application registration and enterprise application, review consent requirements, and assign the pilot group.
4. **Target validation:** Test authorized and unassigned users using OIDC Debugger and review Entra sign-in details.
5. **Cutover:** Deactivate the legacy Okta integration and verify the dashboard and administrative audit evidence.

## Validation results

| Test | Observed result |
|---|---|
| Original Okta OIDC | Successful authorization |
| Unassigned Okta user | Access denied |
| Salesforce SAML | Successful login and separate unauthorized access test |
| Entra pilot | Successful OIDC authorization |
| Entra unassigned user | Access error |
| Legacy application | Inactive; successful deactivation audit event |
| Direct legacy authorization | HTTP 400; precise rejection reason unconfirmed |
| Remaining Okta access | Dashboard accessible; Salesforce tile visible |

On December 28, 2026, the Okta System Log recorded a successful `application.lifecycle.deactivate` event whose target matched the Employee Portal.

## Scope and limitations

OIDC Debugger was the test client; this is not a deployed production Employee Portal. Tenant-wide retirement, inbound federation, provisioning automation and existing-token revocation were not tested. Salesforce tile visibility after cutover does not establish a new Salesforce login test. The exact cause of the HTTP 400 response was not independently established.

## Screenshot evidence

37 screenshots across six phases. Selected evidence is displayed below; expand each phase to browse the full set. Screenshots were redacted and reviewed by the project owner.

### Phase 1 — Okta baseline

**okta group inventory**

![okta group inventory](Okta-Entra-Sanitized-Evidence/screenshots/01-okta-baseline/12-03-okta-group-inventory.png)

<details>
<summary>All 1 screenshots for this phase</summary>

- [okta group inventory](Okta-Entra-Sanitized-Evidence/screenshots/01-okta-baseline/12-03-okta-group-inventory.png)

</details>

### Phase 2 — Okta OIDC and PKCE

**oidc pkce authentication success**

![oidc pkce authentication success](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/40-oidc-pkce-authentication-success.png)

**oidc unauthorized access denied**

![oidc unauthorized access denied](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/42-oidc-unauthorized-access-denied.png)

<details>
<summary>All 7 screenshots for this phase</summary>

- [oidc application assignments](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/13-04-oidc-application-assignments.png)
- [oidc authentication success](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/14-05-oidc-authentication-success.png)
- [corrected pilot group membership](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/17-09-corrected-pilot-group-membership.png)
- [oidc pkce authentication success](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/40-oidc-pkce-authentication-success.png)
- [oidc successful authentication system logs](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/41-oidc-successful-authentication-system-logs.png)
- [oidc unauthorized access denied](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/42-oidc-unauthorized-access-denied.png)
- [oidc unauthorized access system logs](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/43-oidc-unauthorized-access-system-logs.png)

</details>

### Phase 3 — Salesforce SAML

**saml assertion audience mismatch**

![saml assertion audience mismatch](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/23-13-saml-assertion-audience-mismatch.png)

**successful salesforce saml login**

![successful salesforce saml login](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/24-14-successful-salesforce-saml-login.png)

<details>
<summary>All 4 screenshots for this phase</summary>

- [unauthorized salesforce access denied](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/19-10-unauthorized-salesforce-access-denied.png)
- [verified group based access](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/20-10-verified-group-based-access.png)
- [saml assertion audience mismatch](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/23-13-saml-assertion-audience-mismatch.png)
- [successful salesforce saml login](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/24-14-successful-salesforce-saml-login.png)

</details>

### Phase 4 — Entra migration

**migration entra oidc app registration**

![migration entra oidc app registration](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/36-migration-entra-oidc-app-registration.png)

**migration entra pilot group assignment**

![migration entra pilot group assignment](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/37-migration-entra-pilot-group-assignment.png)

<details>
<summary>All 8 screenshots for this phase</summary>

- [migration target entra group inventory](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/08-migration-target-entra-group-inventory.png)
- [entra admin consent granted](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/26-entra-admin-consent-granted.png)
- [migration entra admin consent required](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/34-migration-entra-admin-consent-required.png)
- [migration entra application access properties](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/35-migration-entra-application-access-properties.png)
- [migration entra oidc app registration](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/36-migration-entra-oidc-app-registration.png)
- [migration entra pilot group assignment](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/37-migration-entra-pilot-group-assignment.png)
- [migration entra pilot group members](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/38-migration-entra-pilot-group-members.png)
- [migration entra security groups](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/39-migration-entra-security-groups.png)

</details>

### Phase 5 — Entra validation

**entra oidc unauthorized access denied**

![entra oidc unauthorized access denied](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/28-entra-oidc-unauthorized-access-denied.png)

**entra pilot sarah oidc success**

![entra pilot sarah oidc success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/29-entra-pilot-sarah-oidc-success.png)

<details>
<summary>All 7 screenshots for this phase</summary>

- [entra oidc authentication success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/02-entra-oidc-authentication-success.png)
- [entra pilot sarah authentication details](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/05-entra-pilot-sarah-authentication-details.png)
- [entra authentication details success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/27-entra-authentication-details-success.png)
- [entra oidc unauthorized access denied](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/28-entra-oidc-unauthorized-access-denied.png)
- [entra pilot sarah oidc success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/29-entra-pilot-sarah-oidc-success.png)
- [entra pilot sarah sign in success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/30-entra-pilot-sarah-sign-in-success.png)
- [entra sign in failure investigation](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/32-entra-sign-in-failure-investigation.png)

</details>

### Phase 6 — Legacy application retirement

**legacy app inactive**

![legacy app inactive](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/04-legacy-app-inactive.png)

**deactivation target verification**

![deactivation target verification](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/14-deactivation-target-verification.png)

<details>
<summary>All 10 screenshots for this phase</summary>

- [oidc placeholder configuration](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/01-oidc-placeholder-configuration.png)
- [placeholder dns error](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/02-placeholder-dns-error.png)
- [legacy app inactive](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/04-legacy-app-inactive.png)
- [alex dashboard](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/05-alex-dashboard.png)
- [legacy oidc http 400](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/06-legacy-oidc-http-400.png)
- [dashboard success logs](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/08-dashboard-success-logs.png)
- [deactivation audit summary](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/10-deactivation-audit-summary.png)
- [deactivation event details](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/12-deactivation-event-details.png)
- [deactivation target verification](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/14-deactivation-target-verification.png)
- [okta pre cutover group assignment](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/44-okta-pre-cutover-group-assignment.png)

</details>

## Skills demonstrated

IAM, SAML, OAuth 2.0, OpenID Connect, PKCE, application lifecycle management, group-based access, migration validation, audit log correlation and security documentation.
