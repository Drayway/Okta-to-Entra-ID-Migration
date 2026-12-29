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

## Detailed implementation walkthrough

37 screenshots across six phases. All screenshots are embedded directly within their respective phases. Screenshots were redacted and reviewed by the project owner.

### Phase 1 — Okta baseline

**Objective:** Inventory the source identity environment before migrating application access.

#### Step-by-step implementation

1. Reviewed the Okta group inventory to identify existing access groups.
2. Identified the pilot group and the Employee Portal application as the migration scope.
3. Kept Salesforce outside the application cutover scope.

**Result:** Established the source baseline for comparing access in Entra ID.

#### Screenshot evidence

**Okta group inventory**

![okta group inventory](Okta-Entra-Sanitized-Evidence/screenshots/01-okta-baseline/12-03-okta-group-inventory.png)



### Phase 2 — Okta OIDC and PKCE

**Objective:** Establish working OIDC authentication and verify access boundaries in Okta.

#### Step-by-step implementation

1. Reviewed the Employee Portal OIDC application assignments.
2. Configured the OIDC Debugger for authorization code flow with PKCE.
3. Tested an assigned user and confirmed successful authorization.
4. Reviewed and corrected pilot group membership.
5. Tested an unassigned user and confirmed access denial.
6. Reviewed Okta System Log entries for successful and denied authentication.

**Result:** Confirmed that application access depended on the intended assignments.

#### Screenshot evidence

**Oidc application assignments**

![oidc application assignments](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/13-04-oidc-application-assignments.png)

**Oidc authentication success**

![oidc authentication success](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/14-05-oidc-authentication-success.png)

**Corrected pilot group membership**

![corrected pilot group membership](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/17-09-corrected-pilot-group-membership.png)

**Oidc pkce authentication success**

![oidc pkce authentication success](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/40-oidc-pkce-authentication-success.png)

**Oidc successful authentication system logs**

![oidc successful authentication system logs](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/41-oidc-successful-authentication-system-logs.png)

**Oidc unauthorized access denied**

![oidc unauthorized access denied](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/42-oidc-unauthorized-access-denied.png)

**Oidc unauthorized access system logs**

![oidc unauthorized access system logs](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/43-oidc-unauthorized-access-system-logs.png)



### Phase 3 — Salesforce SAML

**Objective:** Validate a separate SAML application that will remain in Okta.

#### Step-by-step implementation

1. Configured Salesforce SAML single sign-on and reviewed group-based access.
2. Tested unauthorized access and verified denial.
3. Investigated a SAML assertion audience mismatch during testing.
4. Reviewed the service provider audience configuration and retested SSO.
5. Confirmed successful Salesforce SAML login.

**Result:** Established a working SAML integration before the Employee Portal cutover.

#### Screenshot evidence

**Unauthorized salesforce access denied**

![unauthorized salesforce access denied](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/19-10-unauthorized-salesforce-access-denied.png)

**Verified group based access**

![verified group based access](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/20-10-verified-group-based-access.png)

**Saml assertion audience mismatch**

![saml assertion audience mismatch](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/23-13-saml-assertion-audience-mismatch.png)

**Successful salesforce saml login**

![successful salesforce saml login](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/24-14-successful-salesforce-saml-login.png)



### Phase 4 — Entra migration

**Objective:** Recreate the Employee Portal identity integration and pilot access in Microsoft Entra ID.

#### Step-by-step implementation

1. Reviewed the target Entra group inventory and security groups.
2. Registered the OIDC application in Entra ID.
3. Reviewed the corresponding enterprise application access properties.
4. Assigned the pilot group and verified its members.
5. Encountered an administrator consent requirement, reviewed the permission request and granted admin consent.
6. Prepared the target integration for authentication testing.

**Result:** Established the target application and pilot access without retiring the source integration prematurely.

#### Screenshot evidence

**Migration target entra group inventory**

![migration target entra group inventory](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/08-migration-target-entra-group-inventory.png)

**Entra admin consent granted**

![entra admin consent granted](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/26-entra-admin-consent-granted.png)

**Migration entra admin consent required**

![migration entra admin consent required](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/34-migration-entra-admin-consent-required.png)

**Migration entra application access properties**

![migration entra application access properties](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/35-migration-entra-application-access-properties.png)

**Migration entra oidc app registration**

![migration entra oidc app registration](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/36-migration-entra-oidc-app-registration.png)

**Migration entra pilot group assignment**

![migration entra pilot group assignment](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/37-migration-entra-pilot-group-assignment.png)

**Migration entra pilot group members**

![migration entra pilot group members](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/38-migration-entra-pilot-group-members.png)

**Migration entra security groups**

![migration entra security groups](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/39-migration-entra-security-groups.png)



### Phase 5 — Entra validation

**Objective:** Validate target access before retiring the legacy application.

#### Step-by-step implementation

1. Tested the Entra OIDC integration using OIDC Debugger.
2. Confirmed successful authorization for pilot users, including Sarah.
3. Reviewed Entra sign-in logs and authentication details to corroborate successful access.
4. Tested an unassigned user and confirmed access denial.
5. Investigated failed sign-in evidence and compared it with successful pilot authentication.

**Result:** Confirmed both positive and negative access tests in the target environment.

#### Screenshot evidence

**Entra oidc authentication success**

![entra oidc authentication success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/02-entra-oidc-authentication-success.png)

**Entra pilot sarah authentication details**

![entra pilot sarah authentication details](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/05-entra-pilot-sarah-authentication-details.png)

**Entra authentication details success**

![entra authentication details success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/27-entra-authentication-details-success.png)

**Entra oidc unauthorized access denied**

![entra oidc unauthorized access denied](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/28-entra-oidc-unauthorized-access-denied.png)

**Entra pilot sarah oidc success**

![entra pilot sarah oidc success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/29-entra-pilot-sarah-oidc-success.png)

**Entra pilot sarah sign in success**

![entra pilot sarah sign in success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/30-entra-pilot-sarah-sign-in-success.png)

**Entra sign in failure investigation**

![entra sign in failure investigation](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/32-entra-sign-in-failure-investigation.png)



### Phase 6 — Legacy application retirement

**Objective:** Retire the legacy Employee Portal integration while preserving unrelated Okta access.

#### Step-by-step implementation

1. Reviewed the pre-cutover Okta group assignment.
2. Deactivated the legacy Employee Portal application in Okta and verified its inactive status.
3. During direct authorization testing, identified a placeholder tenant hostname that caused a DNS error; corrected the hostname and retried.
4. Observed HTTP 400 from the legacy authorization request. The exact rejection reason was not confirmed.
5. Signed in to the Okta dashboard as Alex and verified that Salesforce remained visible.
6. Reviewed successful dashboard authentication logs separately from the retired application.
7. Filtered the Okta System Log for `eventType eq "application.lifecycle.deactivate"`.
8. Expanded the successful deactivation event and matched its target to the legacy Employee Portal.

**Result:** Verified administrative retirement of the legacy integration without claiming a full Okta tenant shutdown or a fresh Salesforce login after cutover.

#### Screenshot evidence

**Oidc placeholder configuration**

![oidc placeholder configuration](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/01-oidc-placeholder-configuration.png)

**Placeholder dns error**

![placeholder dns error](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/02-placeholder-dns-error.png)

**Legacy app inactive**

![legacy app inactive](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/04-legacy-app-inactive.png)

**Alex dashboard**

![alex dashboard](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/05-alex-dashboard.png)

**Legacy oidc http 400**

![legacy oidc http 400](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/06-legacy-oidc-http-400.png)

**Dashboard success logs**

![dashboard success logs](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/08-dashboard-success-logs.png)

**Deactivation audit summary**

![deactivation audit summary](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/10-deactivation-audit-summary.png)

**Deactivation event details**

![deactivation event details](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/12-deactivation-event-details.png)

**Deactivation target verification**

![deactivation target verification](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/14-deactivation-target-verification.png)

**Okta pre cutover group assignment**

![okta pre cutover group assignment](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/44-okta-pre-cutover-group-assignment.png)



## Skills demonstrated

IAM, SAML, OAuth 2.0, OpenID Connect, PKCE, application lifecycle management, group-based access, migration validation, audit log correlation and security documentation.
