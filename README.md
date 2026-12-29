# Okta to Microsoft Entra ID — Identity Migration Lab

An end-to-end personal IAM engineering case study: build a source identity environment, establish SAML and OIDC integrations, troubleshoot federation and access entitlement failures, migrate an OIDC integration to Microsoft Entra ID, and retire the legacy application only after validating target access.

**Business scenario:** Drayway is a simulated organization adopting Entra ID in phases. The Employee Portal is the pilot migration; Salesforce remains federated with Okta to preserve coexistence. The project uses synthetic test identities and an OIDC test client rather than a production application.

## Project at a glance

| Area | Implementation |
|---|---|
| Source identity provider | Okta |
| Target identity provider | Microsoft Entra ID |
| Pilot application | Drayway Employee Portal (OIDC test integration) |
| Application retained in Okta | Salesforce (SAML SSO) |
| Authorized pilot users | Alex Carter and Sarah Mitchell |
| Negative-test user | Jordan Davis |
| Outcome | Target pilot access validated; legacy Employee Portal integration deactivated and audited |

**Why this matters:** A phased identity migration reduces the risk of disrupting unrelated applications. The lab demonstrates how to establish a working source baseline, recreate application access in the target identity provider, test access boundaries, and retire only the integration in scope.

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

## Implementation roadmap

1. [Okta baseline](#phase-1--okta-baseline) — Create identities and establish group-based access.
2. [Okta OIDC and PKCE](#phase-2--okta-oidc-and-pkce) — Configure and validate the source portal integration.
3. [Salesforce SAML](#phase-3--salesforce-saml) — Establish federation, troubleshoot failures and validate access.
4. [Entra migration](#phase-4--entra-migration) — Recreate the OIDC integration, assignments and consent.
5. [Entra validation](#phase-5--entra-validation) — Test pilot access and unassigned-user denial.
6. [Legacy application retirement](#phase-6--legacy-application-retirement) — Deactivate the source integration and verify audit evidence.

**Terminology:** IAM = identity and access management; IdP = identity provider; SSO = single sign-on; SAML = Security Assertion Markup Language; OIDC = OpenID Connect; PKCE = Proof Key for Code Exchange; SPA = single-page application.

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

OIDC Debugger was the test client; this is not a deployed production Employee Portal. Tenant-wide retirement, inbound federation, provisioning automation and existing-token revocation were not tested. Successful authorization responses are documented; independent token redemption and production application sessions are not established. Salesforce tile visibility after cutover does not establish a new Salesforce login test. The exact cause of the HTTP 400 response was not independently established.

## Detailed implementation walkthrough

The walkthrough contains 46 screenshots organized by implementation dependency and test sequence. It documents the configuration, observed outcomes and security significance of each stage.

### Phase 1 — Okta baseline

**Objective:** Inventory the source identity environment before migrating application access.

The source directory began with one administrator. Five test identities were added (Alex, Sarah, Jordan, Emily and Daniel), bringing the inventory to six accounts. Account activation and application entitlement were treated separately: an active account does not automatically receive access to an application. Alex and Sarah formed the intended pilot cohort; Jordan served as an unassigned negative-test identity.

#### Step-by-step implementation

1. Opened the initial Okta administrator console with one account.
2. Created five test identities and reviewed their activation states.
3. Created and inventoried security groups.
4. Established the intended pilot cohort and application access scope.

**Result:** Established the source baseline for comparing access in Entra ID.

#### Evidence in implementation order

**1. Initial Okta administrator console**

Started with a single administrator in the source Okta directory. This establishes the initial environment before introducing test identities or application entitlements.

![Initial Okta administrator console](Okta-Entra-Sanitized-Evidence/screenshots/01-okta-admin-console.png)

**2. Five test identities added**

Added five synthetic employees to represent the migration population. The directory inventory provides a baseline for tracking identity activation and subsequent access assignments.

![Five test identities added](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-user-inventory.png)

**3. Okta group inventory**

Organized identities into groups so application entitlement could be managed collectively rather than through individual assignments. These groups form the basis for pilot access.

![okta group inventory](Okta-Entra-Sanitized-Evidence/screenshots/01-okta-baseline/12-03-okta-group-inventory.png)


### Phase 2 — Okta OIDC and PKCE

**Objective:** Establish working OIDC authentication and verify access boundaries in Okta.

The Employee Portal integration used authorization code flow with PKCE and the OIDC Debugger callback `https://oidcdebugger.com/debug`. The requested identity scopes were `openid profile email`. The baseline established both successful authorization and denial for an unassigned user before recreating the integration in Entra. PKCE binds authorization code redemption to possession of the original code verifier; it is not a replacement for application assignment.

#### Step-by-step implementation

1. Reviewed the Employee Portal OIDC application assignments.
2. Configured the OIDC Debugger for authorization code flow with PKCE.
3. Tested an assigned user and confirmed successful authorization.
4. Reviewed and corrected pilot group membership.
5. Tested an unassigned user and confirmed access denial.
6. Reviewed Okta System Log entries for successful and denied authentication.

**Result:** Confirmed that application access depended on the intended assignments.

#### Evidence in implementation order

**1. Create the SPA integration**

Created the Employee Portal integration using the single-page application model. This establishes the source OIDC client for the authorization-code-with-PKCE test.

![Create the SPA integration](Okta-Entra-Sanitized-Evidence/screenshots/01-spa-creation.png)

**2. OIDC application assignments**

Reviewed application assignments to determine which identities were entitled to launch the portal. Authentication alone does not grant access to an assigned application.

![oidc application assignments](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/13-04-oidc-application-assignments.png)

**3. OIDC authentication success**

Performed an initial positive authentication test to establish that the source OIDC integration could complete authorization before migration.

![oidc authentication success](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/14-05-oidc-authentication-success.png)

**4. Corrected pilot group membership**

Corrected the pilot membership to reflect the intended Alex and Sarah cohort. This separates entitlement remediation from changes to the authentication protocol.

![corrected pilot group membership](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/17-09-corrected-pilot-group-membership.png)

**5. OIDC PKCE authentication success**

Tested the OIDC authorization request configured for PKCE using the test client. The successful authorization response establishes a source baseline; token redemption was not independently verified.

![oidc pkce authentication success](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/40-oidc-pkce-authentication-success.png)

**6. OIDC successful authentication system logs**

Reviewed Okta System Log evidence to corroborate the successful authentication test rather than relying solely on the client response.

![oidc successful authentication system logs](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/41-oidc-successful-authentication-system-logs.png)

**7. OIDC unauthorized access denied**

Tested an identity without the required assignment. The denied request demonstrates that the application access boundary is enforced.

![oidc unauthorized access denied](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/42-oidc-unauthorized-access-denied.png)

**8. OIDC unauthorized access system logs**

Correlated the denied request with Okta audit evidence. This helps distinguish an entitlement failure from an identity-provider outage or protocol configuration error.

![oidc unauthorized access system logs](Okta-Entra-Sanitized-Evidence/screenshots/02-okta-oidc/43-oidc-unauthorized-access-system-logs.png)


### Phase 3 — Salesforce SAML

**Objective:** Validate a separate SAML application that will remain in Okta.

Salesforce Developer Edition was configured as a service provider and Okta as the identity provider. A Standard User pilot account for Alex was created with a Federation ID corresponding to his Okta identity. The Salesforce catalog integration in Okta supplied IdP metadata, including issuer, SSO endpoint and signing certificate.

**Trust configuration:** SAML 2.0; imported IdP certificate; self-signed request signing certificate; RSA-SHA256 request signature method; Federation ID in the assertion Subject; HTTP Redirect for SP-initiated requests. Assertion encryption, single logout and just-in-time provisioning were not enabled in the lab.

**Troubleshooting and remediation:**

| Finding | Investigation and remediation | Validation |
|---|---|---|
| Metadata import rejected | Authorized the Okta HTTPS endpoint in Salesforce Remote Site Settings while retaining protocol security | Metadata imported successfully |
| Incorrect pilot entitlement | Removed Emily from the pilot group and added Sarah | Inherited application assignments reflected the intended cohort |
| SAML audience mismatch | Used Salesforce SAML Assertion Validator; corrected the Okta Salesforce Custom Domain configuration to align with the Salesforce Entity ID | Alex successfully launched Salesforce via IdP-initiated SSO |
| Unassigned user attempted access | Tested Jordan separately and reviewed the Okta unauthorized application access event | Access denied |

Salesforce Login History independently recorded Alex's successful SAML IdP-initiated SSO. This validates federation at the service provider, not just visibility of an application tile.

#### Step-by-step implementation

1. Configured Salesforce SAML single sign-on and reviewed group-based access.
2. Tested unauthorized access and verified denial.
3. Investigated a SAML assertion audience mismatch during testing.
4. Reviewed the service provider audience configuration and retested SSO.
5. Confirmed successful Salesforce SAML login.

**Result:** Established a working SAML integration before the Employee Portal cutover.

#### Evidence in implementation order

**1. Select SAML integration**

Selected SAML 2.0 for the Salesforce integration, establishing a separate federation protocol from the Employee Portal OIDC integration.

![Select SAML integration](Okta-Entra-Sanitized-Evidence/screenshots/05-saml-method-selection.png)

**2. Authorize metadata endpoint**

Addressed the Salesforce metadata import issue by authorizing the required Okta HTTPS endpoint in Remote Site Settings. This resolved the metadata retrieval dependency without disabling protocol security.

![Authorize metadata endpoint](Okta-Entra-Sanitized-Evidence/screenshots/06-remote-site-remediation.png)

**3. Establish Salesforce SAML trust**

Established the SAML trust configuration between Okta as identity provider and Salesforce as service provider. The metadata and certificate settings support assertion validation at Salesforce.

![Establish Salesforce SAML trust](Okta-Entra-Sanitized-Evidence/screenshots/07-salesforce-saml-trust-configuration.png)

**4. Verify Jordan is active before testing entitlement**

Verified that Jordan's directory account was active before using him as a negative access test. This isolates missing application entitlement from account activation status.

![Verify Jordan is active before testing entitlement](Okta-Entra-Sanitized-Evidence/screenshots/03-okta-jordan-active.png)

**5. Unauthorized Salesforce access denied**

Attempted Salesforce access as an unassigned identity and observed denial. This demonstrates that a valid Okta account is not sufficient to access Salesforce.

![unauthorized salesforce access denied](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/19-10-unauthorized-salesforce-access-denied.png)

**6. Verified group-based access**

Reviewed inherited group-based assignments to verify the intended pilot cohort. This provides an entitlement baseline for the subsequent federation tests.

![verified group based access](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/20-10-verified-group-based-access.png)

**7. SAML assertion audience mismatch**

Investigated a failed SAML assertion using the Salesforce validator. The audience mismatch indicated that the assertion audience did not align with the service provider configuration; the Okta custom domain setting was corrected before retesting.

![saml assertion audience mismatch](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/23-13-saml-assertion-audience-mismatch.png)

**8. Successful Salesforce SAML login**

Retested Salesforce SSO after correcting the audience configuration. The successful login establishes that the federation trust worked for an authorized pilot identity.

![successful salesforce saml login](Okta-Entra-Sanitized-Evidence/screenshots/03-salesforce-saml/24-14-successful-salesforce-saml-login.png)

**9. Confirm successful IdP-initiated SAML login in Salesforce audit history**

Reviewed Salesforce Login History to corroborate the successful IdP-initiated SAML login. Service-provider evidence confirms more than simply seeing an application tile in Okta.

![Confirm successful IdP-initiated SAML login in Salesforce audit history](Okta-Entra-Sanitized-Evidence/screenshots/15-salesforce-saml-login-audit.png)


### Phase 4 — Entra migration

**Objective:** Recreate the Employee Portal identity integration and pilot access in Microsoft Entra ID.

Registered the target OIDC integration with a single-page application callback matching the existing debugger. Enabled **Assignment required** on the enterprise application and mapped the pilot cohort to the target access group. Reviewed the administrator approval prompt and granted consent for Microsoft Graph delegated `User.Read` as documented in the lab. Consent and application assignment are separate controls; consent did not remove the assignment requirement.

#### Step-by-step implementation

1. Reviewed the target Entra group inventory and security groups.
2. Registered the OIDC application in Entra ID.
3. Reviewed the corresponding enterprise application access properties.
4. Assigned the pilot group and verified its members.
5. Encountered an administrator consent requirement, reviewed the permission request and granted admin consent.
6. Prepared the target integration for authentication testing.

**Result:** Established the target application and pilot access without retiring the source integration prematurely.

#### Evidence in implementation order

**1. Migration target Entra group inventory**

Reviewed the destination directory group inventory to establish the access model before recreating the Employee Portal integration.

![migration target entra group inventory](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/08-migration-target-entra-group-inventory.png)

**2. Migration Entra security groups**

Prepared Entra security groups to represent the intended access population. Group-based entitlement provides a consistent control across the source and destination environments.

![migration entra security groups](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/39-migration-entra-security-groups.png)

**3. Migration Entra OIDC app registration**

Registered the destination OIDC client in Entra ID using the test client's callback configuration. This recreates the integration rather than migrating an existing production application or its tokens.

![migration entra oidc app registration](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/36-migration-entra-oidc-app-registration.png)

**4. Migration Entra application access properties**

Reviewed enterprise application properties, including the assignment requirement. This control restricts access to entitled identities independently of OAuth permission consent.

![migration entra application access properties](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/35-migration-entra-application-access-properties.png)

**5. Migration Entra pilot group members**

Verified the intended pilot group membership before assigning the group to the enterprise application. This reduces the risk of unintentionally granting access to a non-pilot identity.

![migration entra pilot group members](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/38-migration-entra-pilot-group-members.png)

**6. Migration Entra pilot group assignment**

Assigned the pilot group to the destination enterprise application. This maps the intended source access population to the Entra integration.

![migration entra pilot group assignment](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/37-migration-entra-pilot-group-assignment.png)

**7. Migration Entra admin consent required**

Encountered an administrator approval requirement during authorization testing. This identified a consent dependency distinct from the application assignment control.

![migration entra admin consent required](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/34-migration-entra-admin-consent-required.png)

**8. Entra admin consent granted**

Granted administrator consent for the documented delegated permission. This resolves the consent requirement without removing the separate application assignment restriction.

![entra admin consent granted](Okta-Entra-Sanitized-Evidence/screenshots/04-entra-migration/26-entra-admin-consent-granted.png)


### Phase 5 — Entra validation

**Objective:** Validate target access before retiring the legacy application.

The validation matrix deliberately included both authorized and unauthorized identities. Alex and Sarah were positive tests; Jordan was the negative test. Successful authorization and sign-in details were compared with the unassigned-user failure. This provided evidence of target access enforcement before source retirement.

#### Step-by-step implementation

1. Tested the Entra OIDC integration using OIDC Debugger.
2. Confirmed successful authorization for pilot users, including Sarah.
3. Reviewed Entra sign-in logs and authentication details to corroborate successful access.
4. Tested an unassigned user and confirmed access denial.
5. Investigated failed sign-in evidence and compared it with successful pilot authentication.

**Result:** Confirmed both positive and negative access tests in the target environment.

#### Evidence in implementation order

**1. Entra OIDC authentication success**

Completed a positive authorization test against the Entra OIDC integration. This establishes that the target client can authorize an entitled identity before source retirement.

![entra oidc authentication success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/02-entra-oidc-authentication-success.png)

**2. Entra authentication details success**

Reviewed successful Entra authentication details to corroborate the positive client-side result and provide identity-provider evidence.

![entra authentication details success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/27-entra-authentication-details-success.png)

**3. Entra OIDC unauthorized access denied**

Tested an unassigned identity against the target integration. The access error demonstrates that migration did not simply open the application to every directory user.

![entra oidc unauthorized access denied](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/28-entra-oidc-unauthorized-access-denied.png)

**4. Entra sign-in failure investigation**

Investigated the failed Entra sign-in to correlate the negative client result with directory-side evidence. This supports troubleshooting and validation of the intended access boundary.

![entra sign in failure investigation](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/32-entra-sign-in-failure-investigation.png)

**5. Entra pilot Sarah OIDC success**

Performed a separate positive OIDC test with Sarah, demonstrating that the target integration works for another intended pilot user.

![entra pilot sarah oidc success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/29-entra-pilot-sarah-oidc-success.png)

**6. Entra pilot Sarah sign-in success**

Reviewed Sarah's successful Entra sign-in record to corroborate the client-side authorization result.

![entra pilot sarah sign in success](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/30-entra-pilot-sarah-sign-in-success.png)

**7. Entra pilot Sarah authentication details**

Examined Sarah's authentication details to provide additional evidence of the successful pilot test before retiring the source integration.

![entra pilot sarah authentication details](Okta-Entra-Sanitized-Evidence/screenshots/05-entra-validation/05-entra-pilot-sarah-authentication-details.png)


### Phase 6 — Legacy application retirement

**Objective:** Retire the legacy Employee Portal integration while preserving unrelated Okta access.

The cutover decision depended on successful target pilot tests and negative access validation. The rollback approach was to retain the source configuration until validation and, if necessary, reactivate the legacy integration and restore its intended assignments. Rollback execution was not tested. Salesforce was explicitly excluded from retirement.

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

#### Evidence in implementation order

**1. Okta pre-cutover group assignment**

Reviewed the original Okta application assignments before cutover. This records the source access population while the legacy integration is still available.

![okta pre cutover group assignment](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/44-okta-pre-cutover-group-assignment.png)

**2. Deactivate Drayway Employee Portal — confirmation dialog**

Initiated deactivation of the legacy Drayway Employee Portal after target validation. The confirmation dialog warns about two active user assignments; it documents the administrative action, not its completed outcome.

![Legacy application deactivation confirmation](Okta-Entra-Sanitized-Evidence/screenshots/03-legacy-app-deactivation-confirmation.png)

**3. Legacy app inactive**

Verified the legacy application was marked inactive after deactivation. This is the immediate administrative-state check following the confirmation dialog.

![legacy app inactive](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/04-legacy-app-inactive.png)

**4. OIDC placeholder configuration**

Reviewed the legacy OIDC request configuration during post-cutover testing. A placeholder hostname was identified as a separate test configuration issue.

![oidc placeholder configuration](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/01-oidc-placeholder-configuration.png)

**5. Placeholder DNS error**

Observed a DNS error caused by the placeholder hostname. Correcting the hostname was necessary before interpreting the legacy authorization response.

![placeholder dns error](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/02-placeholder-dns-error.png)

**6. Legacy OIDC HTTP 400**

Retried the legacy authorization request and observed HTTP 400. The response is recorded as observed evidence; its precise cause was not independently established.

![legacy oidc http 400](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/06-legacy-oidc-http-400.png)

**7. Alex dashboard**

Signed in to the remaining Okta dashboard as Alex and verified that Salesforce was still visible. This demonstrates continued dashboard access and tile visibility, not a fresh Salesforce SSO test.

![alex dashboard](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/05-alex-dashboard.png)

**8. Dashboard success logs**

Reviewed successful dashboard authentication logs separately from the retired portal. This helps distinguish continued Okta identity access from the status of the deactivated integration.

![dashboard success logs](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/08-dashboard-success-logs.png)

**9. Deactivation audit summary**

Filtered the Okta System Log for application lifecycle deactivation events. The audit summary provides administrative evidence beyond the inactive status displayed in the console.

![deactivation audit summary](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/10-deactivation-audit-summary.png)

**10. Deactivation event details**

Expanded the deactivation event to inspect the recorded outcome and supporting event details. This corroborates the administrative change.

![deactivation event details](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/12-deactivation-event-details.png)

**11. Deactivation target verification**

Matched the successful deactivation event target to the legacy Employee Portal. This closes the cutover evidence chain while keeping Salesforce and the wider Okta tenant outside the retirement scope.

![deactivation target verification](Okta-Entra-Sanitized-Evidence/screenshots/06-cutover/14-deactivation-target-verification.png)


## Engineering lessons

- Establish a working source baseline before changing identity providers.
- Validate federation trust at the service provider, not solely at the identity provider dashboard.
- Treat identity activation, application entitlement and OAuth consent as distinct controls.
- Test both successful and denied access and correlate results with audit records.
- Retire only the integration in scope; preserve unrelated applications during coexistence.

## Technical references

- [Okta: Salesforce SAML audience mismatch](https://support.okta.com/help/s/article/Salesforce-error-The-audience-in-the-assertion-did-not-match-the-allowed-audiences)
- [Salesforce: SAML login errors and assertion validation](https://help.salesforce.com/s/articleView?id=sf.sso_saml_validation_errors.htm&language=en_US&type=5)

## Skills demonstrated

IAM, SAML, OAuth 2.0, OpenID Connect, PKCE, application lifecycle management, group-based access, migration validation, audit log correlation and security documentation.
