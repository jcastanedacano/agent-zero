---
name: govern-pim-agent-roles
version: "1.0"
pillar: govern
subdomain: ms-entra
description: >-
  Implements Privileged Identity Management (PIM) for AI agents: eligible Azure
  resource roles and app roles for agents and agent identities (preview), time-bound
  assignments for other service principals, and just-in-time activation with audited
  justification.
tags: [govern, entra, pim, privileged-identity, just-in-time, agent-identity]
atlas_techniques: [AML.T0012]
d3fend_techniques: [D3-UAP, D3-APA]
nist_ai_rmf: [GOVERN-2.1, MANAGE-1.3]
nist_csf: [PR.AA-05]
ms_license: [Microsoft 365 E7 (PIM for agents and agent identities, preview), Microsoft Entra ID P2 or Entra ID Governance (PIM for users and groups)]
effort_hours: 8
---

## When to use

- Agents with high-privilege Azure RBAC roles (Contributor, Owner, User Access Administrator)
- Agents with sensitive Graph API permissions that do not need continuous access
- When the Pillar 1 risk register identifies agents with excessive permanent access

## License constraint

PIM for users and groups needs Microsoft Entra ID P2 or Microsoft Entra ID Governance.
Eligible assignments for **agents and agent identities** (Azure resource roles, PIM for groups and PIM for app roles) are in preview and need a Microsoft 365 E7 license plan; for app roles Learn says the licensing requirements have not been announced.
A service principal that is not an agent identity, and a managed identity, cannot be made eligible: the Azure RBAC page says eligible role assignments are not available for applications, service principals or managed identities because they cannot perform the activation steps.
PIM for Microsoft Entra roles does not support agents or agent identities at all (PIM overview, December 2026).
Verify licensing and that the preview is available in the tenant before starting.

## From permanent role to just-in-time access

```mermaid
flowchart TB
    A["Step 1: agent with a permanent role<br/>always active, global scope is the highest risk"]
    Q{"Which identity, and which access?"}
    S1["Steps 2 and 3: agent or agent identity, Azure RBAC role<br/>preview, E7<br/>set duration, justification and approval<br/>add an Eligible assignment, remove the permanent one"]
    S2["Step 3: other service principal or managed identity<br/>no Eligible assignment exists<br/>use a time-bound Active assignment"]
    S3["Step 4: Entra ID role, or Graph API permission<br/>Entra roles: not supported for agents<br/>app roles: Eligible for agents (preview, E7)"]
    E["Eligible assignment<br/>no standing privilege"]
    R["Activation request: justification, and approval<br/>for Contributor+ roles by the security team group<br/>(MFA for the approving human, not the agent)"]
    W["Role active only during the window<br/>recommended maximum 1 to 4 hours"]
    M["Step 5: Sentinel monitors activations<br/>alert on off-hours activations"]
    T["Role active only until the end date<br/>remove it when the work ends"]
    A --> Q
    Q -- "Agent, Azure RBAC role" --> S1
    Q -- "Other service principal" --> S2
    Q -- "Entra role or app role" --> S3
    S1 --> E
    S3 --> E
    S2 --> T
    E --> R
    R --> W
    W -- "Window ends" --> E
    W --> M
    classDef blue fill:#0078D4,stroke:#333,color:#fff
    classDef purple fill:#5E2750,stroke:#333,color:#fff
    classDef green fill:#107C10,stroke:#333,color:#fff
    classDef orange fill:#FF8C00,stroke:#333,color:#24292f
    class A orange
    class Q,S1,S2,S3,R purple
    class E green
    class W,M,T blue
```

**How to read it.** Follow the permanent role down to what replaces it: an eligible assignment that is active only for the activation window. The branch depends on the identity first and the access second: agents and agent identities can be eligible for Azure roles and app roles (preview), other service principals can only get a time-bound active assignment, and Entra roles are out for agents. The loop between the eligible state and the active window is what removes standing privilege, and Sentinel watches each activation.

## Workflow

### Step 1 — Identify agents' permanent roles

```http
GET https://graph.microsoft.com/v1.0/roleManagement/directory/roleAssignments
  ?$filter=principalId eq '{service-principal-object-id}'
  &$expand=roleDefinition
```

Look for assignments with `directoryScopeId: "/"` (global scope) — highest risk.

Also review Azure RBAC:
```bash
az role assignment list \
  --assignee {service-principal-app-id} \
  --include-inherited \
  --query "[].{Role:roleDefinitionName, Scope:scope}"
```

### Step 2 — Configure PIM for Azure resources (agents with RBAC roles)

```
Entra ID → Privileged Identity Management → Azure resources
→ [Target subscription / RG]
→ Roles → [Agent's role]
→ Settings → Edit
```

Recommended configuration for AI agents (these settings apply to eligible assignments, which exist for users, groups, agents and agent identities):
- **Activation maximum duration**: 1-4 hours (not 8h)
- **Require justification on activation**: Yes
- **Require approval**: Yes (for Contributor+ roles)
- **Approvers**: Security team group
- **On activation require**: MFA (for the approving human, not the agent)

### Step 3 — Convert the permanent assignment to eligible, or to time-bound

For an agent or an agent identity (preview, E7):

```
PIM → Azure resources → Assignments → [Role] → Add assignments
→ Assignment type: Eligible (not Active)
→ Member: [the agent or agent identity]
→ Duration: No expiration (or 6-12 months with renewal)
```

Remove the existing permanent assignment after creating the eligible one. Learn also lists "Active-to-eligible assignment conversion (preview)" for Azure resource roles, which converts an existing active assignment in place.

For a service principal that is not an agent identity, or a managed identity, an eligible assignment cannot be created. Replace the permanent assignment with an Active one that has an end date, at the narrowest scope the task needs, and remove it when the work ends (the Azure RBAC page lists time-bound assignments as a PIM capability and excludes only eligible ones for these identities).

### Step 4 — Entra ID roles and Graph API permissions

PIM for Microsoft Entra roles does not support agents or agent identities, so an agent that holds a directory role cannot be made eligible for it. Remove the directory role where the work allows it, or replace it with a narrower Graph application permission.

For Graph application permissions (app roles), PIM for app roles (preview, E7) supports Eligible assignments for agents and agent identities, and only Active assignments for other workload identities:
```
ID Governance → Privileged Identity Management → App Roles (Preview) → [application]
→ Roles → [app role] → Add assignments
→ Assignment type: Eligible
```

**Note**: Learn warns that completing a PIM activation of an app role does not necessarily change the application's access right away (see the app role activation considerations), so test the activation before relying on it. For critical Graph permissions, revoke-and-re-consent on demand remains an alternative to native PIM.

### Step 5 — Monitor activations in Sentinel

```kql
// See queries/sentinel-pim-activations.kql
```

## Verification

- [ ] Agents' and agent identities' permanent roles converted to eligible; other service principals' permanent roles replaced by time-bound active ones
- [ ] PIM settings configured (duration, justification, approval)
- [ ] Original permanent assignment removed
- [ ] Sentinel alert configured for off-hours activations
- [ ] Activation test performed successfully

## Implementation notes

- Eligible assignments for agents and agent identities are in preview and need a Microsoft 365 E7 license plan — verify availability in the tenant before designing the JIT flow
- Eligible and time-bound assignments of Azure resource roles are `Microsoft.Authorization/roleEligibilityScheduleRequests` and `roleAssignmentScheduleRequests` (Azure PowerShell `New-AzRoleEligibilityScheduleRequest` and `New-AzRoleAssignmentScheduleRequest`); `/roleManagement/directory/roleEligibilityScheduleRequests` in Microsoft Graph is for Microsoft Entra roles
- To demo JIT value: show the difference between an agent with a permanent role (always active) vs. an agent with an eligible role (active only during the window)
