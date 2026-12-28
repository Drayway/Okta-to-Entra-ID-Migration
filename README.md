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

Selected screenshots are prepared in six project-phase folders. Publication is pending final privacy review and upload.

## Skills demonstrated

IAM, SAML, OAuth 2.0, OpenID Connect, PKCE, application lifecycle management, group-based access, migration validation, audit log correlation and security documentation.
