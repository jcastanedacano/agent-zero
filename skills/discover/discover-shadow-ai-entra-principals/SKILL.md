---
name: discover-shadow-ai-entra-principals
version: "1.0"
pillar: discover
subdomain: ms-entra
description: >-
  Finds the service principals and applications created or consented in Entra ID
  that nobody has reviewed, with the permissions they hold and whether they are
  used, so that shadow AI agents and AI apps can be triaged. Entra cannot tell an
  AI app from any other, so the AI judgment is a manual step.
tags: [discover, entra, shadow-ai, service-principal, oauth, graph-permissions]
atlas_techniques: [AML.T0103, AML.T0012]
d3fend_techniques: [D3-AI, D3-UAP]
nist_ai_rmf: [GOVERN-1.6, GOVERN-2.1]
nist_csf: [ID.AM-02, PR.AA-01]
ms_license: [Microsoft Entra ID P1]
ms_roles: [Application Administrator, Security Reader]
effort_hours: 3
---

## When to use

- After the Copilot Studio and Foundry inventory, to detect surface not covered by it
- When there are reports of unrecognized OAuth applications in sign-in logs
- Periodic audit of Graph API permissions in the tenant

## Prerequisites

- Microsoft Graph access (Lokka-Microsoft MCP or Graph Explorer) with `Application.Read.All` and, for Step 4, `AuditLog.Read.All`
- Application Administrator role or higher to read applications, and a role that reads the sign-in activity report (Reports Reader, Security Reader or Security Administrator, Learn)
- Entra ID P1 for access to full sign-in logs
- For the KQL: the Entra `AuditLogs` and `ServicePrincipalSignInLogs` categories exported to the Sentinel workspace, and `NonInteractiveUserSignInLogs` for Query 4 (agent users)

## What the skill looks at

```mermaid
flowchart TB
    subgraph NEW["A new principal appears"]
        G1["Graph: service principals created in the window<br/>Step 1"]
        K1["AuditLogs: Add application and Add service principal<br/>Query 1"]
    end
    subgraph PERM["What it can do"]
        P1["Delegated permissions<br/>oauth2PermissionGrants (Step 2)<br/>Add delegated permission grant (Query 2)"]
        P2["Application permissions<br/>appRoleAssignments (Step 3)<br/>Add app role assignment (Query 2)"]
    end
    subgraph USE["Is it used"]
        U1["Sign-in logs: last sign-in, IPs, resources<br/>Query 3"]
        U2["Sign-in activity report: last sign-in per application<br/>Step 4"]
        U3["Agent users: user sign-in logs<br/>Query 4"]
    end
    D["Classification, Step 5<br/>revoke, review and document, or decommission"]
    NEW --> PERM --> USE --> D

    classDef blue fill:#0078D4,stroke:#333,color:#fff
    classDef purple fill:#5E2750,stroke:#333,color:#fff
    classDef green fill:#107C10,stroke:#333,color:#fff
    classDef orange fill:#FF8C00,stroke:#333,color:#24292f
    class G1,K1 blue
    class P1,P2 purple
    class U1,U2,U3 blue
    class D green
```

**How to read it.** Top to bottom: find what is new, find what it was allowed to do, find whether it is used, then classify it. The graph and log branches in each column are two views of the same thing: Graph shows the state now, the logs show who did what and when. Query 4 is the exception: an agent user is a user account, so none of the service principal views shows it.

## Workflow

### Step 1 — Recently created service principals

```http
GET https://graph.microsoft.com/v1.0/servicePrincipals
  ?$filter=createdDateTime ge {30d-ago-date} and servicePrincipalType ne 'ManagedIdentity'
  &$select=id,displayName,appId,appOwnerOrganizationId,verifiedPublisher,servicePrincipalType,createdDateTime,tags
  &$orderby=createdDateTime desc
  &$count=true
ConsistencyLevel: eventual
```

`$filter` on `createdDateTime` with `$orderby` needs the advanced query headers (`ConsistencyLevel: eventual` and `$count=true`): without them Graph answers "Sorting not supported for current query". Read `appOwnerOrganizationId`: an app owned by another tenant is a multitenant app you consented to, while an app owned by your own tenant is one that someone registered. An empty `verifiedPublisher` means the publisher is not verified. The tag `WindowsAzureActiveDirectoryIntegratedApp` appears on enterprise apps added from the gallery and is not a signal of AI.

Agent identities are listed separately, on the beta endpoint, with the same query headers: `GET https://graph.microsoft.com/beta/servicePrincipals/microsoft.graph.agentIdentity?$filter=createdDateTime ge {30d-ago-date}&$count=true`.

Agent users are not service principals. An agent user is the user account some agents have, paired 1:1 with an agent identity, and it is listed with the users: `GET https://graph.microsoft.com/v1.0/users/microsoft.graph.agentUser` (least privileged permission `User.ReadBasic.All`, Learn).

### Step 2 — Delegated permissions with sensitive access

```http
GET https://graph.microsoft.com/v1.0/servicePrincipals/{id}/oauth2PermissionGrants
```

High-risk permissions to look for:
- `Mail.ReadWrite`, `Mail.Send`: email access
- `Files.ReadWrite.All`: SharePoint and OneDrive access
- `Calendars.ReadWrite`: calendar access
- `Directory.ReadWrite.All`: directory access

### Step 3 — App role assignments (application permissions)

```http
GET https://graph.microsoft.com/v1.0/servicePrincipals/{id}/appRoleAssignments
  ?$select=appRoleId,resourceDisplayName,creationTimestamp
```

This lists the application permissions the principal holds on other resources. `appRoleId` is a GUID: resolve it against the `appRoles` of the resource service principal (for Microsoft Graph, `servicePrincipals(appId='00000003-0000-0000-c000-000000000000')/appRoles`). Application permissions are more dangerous than delegated ones: the agent acts on its own, with no user present.

### Step 4 — Cross-reference with the logs

```kql
// See queries/sentinel-shadow-principals.kql
```

Query 1 lists creations (the creator, and whether it was a person or an app). Query 2 lists the grants of both kinds with their risk. Query 3 shows what signed in. Query 4 lists the agent users that signed in, with the agent identity each one is paired with and the clients that requested its tokens. A principal that never signs in does not appear in Query 3, so find the inactive ones with the sign-in activity report (beta, `AuditLog.Read.All`; it reports the last sign-in per application, as client or resource, delegated or app-only):

```http
GET https://graph.microsoft.com/beta/reports/servicePrincipalSignInActivities
```

### Step 5 — Classify by risk level

| Condition | Recommended action |
|---|---|
| SP with `Mail.ReadWrite` + created by a non-IT user | Revoke immediately |
| SP with `Files.ReadWrite.All` and no documented owner | Review and document |
| SP with no sign-in in 30 days (`lastSignInActivity`) and active permissions | Decommission candidate |

## Verification

- [ ] List of SPs created in the last 30/60/90 days, without managed identities
- [ ] Sensitive permissions identified per SP, delegated and application
- [ ] Application owners documented
- [ ] SPs with no recent sign-in flagged for review
- [ ] Agent users listed (Graph and Query 4), each matched to the agent identity it is paired with

## Implementation notes

- Use Graph Explorer (graph.microsoft.com) or an application with `Application.Read.All` to run the API calls in this workflow
- The Entra ID AuditLogs connector must be active in Sentinel to correlate service principal creation events
- SP sign-in logs are available in `AADServicePrincipalSignInLogs` in Sentinel: use it to detect anomalous activity post-inventory
- Agent users (added December 2026, validated through advanced hunting on 30 days of data, read only): the Graph list returned the 1 agent user of the validation tenant, and Query 4 returned it with 6,126 sign-ins from 7 IPs to 3 resources, through 3 callers. None of Queries 1 to 3 shows it. The creation of an agent user in `AuditLogs` was not checked: the validation tenant has none in 30 days
- Validated on the validation tenant (October 2026): 70 applications and service principals created in 90 days, excluding 15 managed identities, each with its app id recoverable; 24 delegated grants and 7 application grants in the same window; the sign-in activity report answers on the beta endpoint
- Removed in this version, because it does not match the logs of the validation workspace: the app id read at `modifiedProperties[0]` (its position changes; read it by the property name `AppId` or `AppPrincipalId`), the permissions read from `AdditionalDetails` (the scopes are in `DelegatedPermissionGrant.Scope` and the application roles in `AppRole.Value`), and an "inactive" status that could never be reached, because the window and the threshold were both 30 days
