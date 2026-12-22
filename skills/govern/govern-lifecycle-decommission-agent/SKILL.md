---
name: govern-lifecycle-decommission-agent
version: "1.0"
pillar: govern
subdomain: ms-copilot-studio
description: >-
  Manages the full lifecycle of AI agents from approval through
  decommission, including detection of orphaned agents with active access,
  permission revocation, and deletion of service principals in Entra ID.
tags: [govern, copilot-studio, entra, lifecycle, decommission, agent-hygiene]
atlas_techniques: [AML.T0012]
d3fend_techniques: [D3-UAP, D3-AM]
nist_ai_rmf: [GOVERN-1.7, MANAGE-4.1]
nist_csf: [PR.AA-01, ID.AM-08]
ms_license: [M365 E3, Power Platform]
ms_roles: [AI Administrator, Power Platform Administrator, Application Administrator]
effort_hours: 4
---

## When to use

- Periodic (monthly/quarterly) audit of active agents
- When an employee who created an agent leaves the organization
- Post-project: agents created for temporary use cases
- Detection of agents with no activity in 30+ days that still have active connectors

## Prerequisites

- Pillar 1 agent list (with owner and creation date)
- Microsoft 365 admin center (AI Administrator) and Power Platform admin center access
- Graph API to revoke permissions in Entra ID
- An offboarding process that includes reviewing the departing employee's agents

## Lifecycle at a glance

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Approved: admin approval
    Approved --> Active
    Active --> Candidate: no activity 30 days, owner gone, use case done
    Candidate --> OwnerNotified: notify owner, manager, business owner
    OwnerNotified --> Active: still needed, reassign the owner
    OwnerNotified --> Blocked: no answer in 5 business days
    Blocked --> Active: unblock, it is reversible
    Blocked --> Revoked: after 7 days
    Revoked --> Deleted: consent grants, app roles, then the identity
    Deleted --> [*]: recoverable for 30 days
```

**How to read it.** The reversible part ends at `Blocked`: blocking an agent can be undone and is held for 7 days as the rollback window. After that the steps remove access (consent grants, app role assignments) and then the identities, and deleting is soft: the objects can be restored for 30 days. Record the grants and role assignments before deleting an agent that has an Entra Agent ID, because deleting the agent also deletes its agent identity.

## Workflow

### Step 1 — Identify decommission candidates

Criteria:
- No activity in the last 30 days (cross-reference with the KQL in `queries/`)
- Owner/creator no longer with the organization (verify in Entra)
- Original use case completed (verify with the business owner)
- The project it was associated with has ended

```kql
// See queries/sentinel-inactive-agents.kql
```

For an agent with a Microsoft Entra Agent ID, read Query 4 together with Query 6. Query 4 only sees the service principal sign-ins of the agent identity. An agent that has a user
account (an agent user) also signs in as that user, in `AADNonInteractiveUserSignInLogs`, and can be busy there while its agent identity signs in rarely: in the validation tenant
the agent identity had 13 service principal sign-ins on 9 of the last 30 days, with up to 7 days from one of those days to the next, and its agent user 6,126 sign-ins, every day. Treat an agent
identity as inactive only when Query 6 shows that its agent user is inactive too.

### Step 2 — Notify the owner and confirm

Before decommissioning, confirm with:
- The agent's direct owner
- The owner manager if the owner is no longer with the organization
- The use case's business owner

Response window: 5 business days. No response = proceed with decommission.

If the owner has left and the agent is still needed, reassign it instead: **Assign a new owner** in the Microsoft 365 admin center (Agents → All agents, for ownerless agents), or the
Power Platform API operation to reassign ownership of orphaned agents (Microsoft Learn).

### Step 3 — Block the agent (reversible)

Choose the control that matches the platform; all of them can be undone:

```
Microsoft 365 admin center → Agents → All agents → [Agent] → Block
```

Blocking an agent built with Agent Builder or Copilot Studio stops it in Microsoft Copilot and in other host products such as Outlook and Teams. Blocking a SharePoint or Foundry agent only
affects its availability in Microsoft Copilot Chat.

```
Power Platform admin center → Manage → Inventory (or Manage → Copilot Studio) → [Agent] → Block
```

Applies only to published agents; makers can still see and test the agent in Copilot Studio, but it cannot be used in any other channel. The same action through the Power Platform API:

```http
POST https://api.powerplatform.com/copilotstudio/environments/{environment-id}/bots/{bot-id}/api/botQuarantine/SetAsQuarantined?api-version=1
```

It takes a user token (Global, AI or Power Platform administrator, scope `CopilotStudio.AdminActions.Invoke`) and does not support classic chatbots (405). `SetAsUnquarantined` reverses it.

For a Microsoft Foundry agent, use **Stop** in the Microsoft 365 admin center (the **Azure AI Owner** role is required; it deallocates the Azure compute of the deployment) or **Block** in the Foundry Control Plane.

Keep it blocked or stopped for 7 days before deleting (rollback window). A delete in the Microsoft 365 admin center is also reversible: it is a soft delete with a 30-day recovery window.

### Step 4 — Revoke OAuth consent grants in Entra ID

Applies to agents that run on a service principal or an app registration. For an agent that has a Microsoft Entra Agent ID, deleting the agent also deletes its agent identity (Microsoft Learn,
Power Platform API agent deletion): capture the grants and role assignments (Steps 4 and 5) before the delete.

```http
# Get the service principal's consent grants
GET https://graph.microsoft.com/v1.0/servicePrincipals/{sp-id}/oauth2PermissionGrants

# Revoke each grant
DELETE https://graph.microsoft.com/v1.0/oauth2PermissionGrants/{grant-id}
```

### Step 5 — Revoke app role assignments

```http
GET https://graph.microsoft.com/v1.0/servicePrincipals/{sp-id}/appRoleAssignments

# For each assignment:
DELETE https://graph.microsoft.com/v1.0/servicePrincipals/{resource-sp-id}/appRoleAssignedTo/{assignment-id}
```

### Step 6 — Delete the service principal and app registration

```http
# Delete the service principal
DELETE https://graph.microsoft.com/v1.0/servicePrincipals/{sp-id}

# Delete the app registration (if applicable — confirm no other instances exist)
DELETE https://graph.microsoft.com/v1.0/applications/{app-object-id}
```

### Step 7 — Document in the governance registry

Record in the log:
- Decommission date
- Owner notified
- Reason
- Resources revoked
- Executed by

## Agent ID objects (blueprint, agent identities, agent users)

For agents that use Microsoft Entra Agent ID the objects form a chain: blueprint (an application), blueprint principal (a service principal, absent for a single-instance blueprint),
agent identity (a service principal) and the agent's user account, paired 1:1 with an agent identity. Microsoft Learn does not give one answer on what a delete takes with it
(read in December 2026), so treat each object as one to check by itself:

- Disable before deleting. Disabling a blueprint principal or its agent identities stops authentication and leaves every object in place (*Agent identity deletion*).
- Do not rely on a cascade. *Agent identity deletion* and *How to delete and restore agent identity objects* say that the Graph delete API references do not specify whether
  deleting a blueprint or its principal also deletes the child agent identities or the agent users, nor the timing of any cleanup. The Agent ID FAQ does describe an asynchronous
  cascade cleanup of the child agent identities and their user accounts. Record the object ids before deleting and check each object afterwards.
- The agent user is a separate step. The delete API of an agent identity does not specify what happens to its agent user: check the user object and, if it is no longer needed,
  delete it by itself (`DELETE https://graph.microsoft.com/beta/users/microsoft.graph.agentUser/{agent-user-id}`, permission `AgentIdUser.ReadWrite.IdentityParentedBy`). The Entra
  PowerShell cmdlets `Remove-EntraAgentIdentity` and `Remove-EntraAgentIdentityBlueprint` delete in this order: the agent users first, then the agent identities, then the blueprint.
- Deleted applications and agent identities can be restored for 30 days. Restore each object by its own id: restoring a blueprint application does not restore its principal,
  and Learn asks not to assume that restoring a parent restores its children.
- Limits and quota. The deletion pages say that the Graph references specify no maximum of agent identities per blueprint and not when a delete frees quota. The FAQ gives a limit
  of 250 agent identities per blueprint for non-Microsoft management platforms that use app-only permissions, and says that the permanent deletion of a blueprint principal is
  blocked until its 30 days end (the how-to page lists a call for it). Do not plan capacity on a soft delete freeing a slot.
- Audit log. The deletion pages name no internal cleanup actor and no audit sequence for the related objects. Review the deletions of agent objects in `AuditLogs` as you would
  any other deletion: the FAQ says that operations on agent identities and blueprints are logged in the ApplicationManagement category and those on agent users in User Management.

## Verification

- [ ] Agent blocked, quarantined or stopped (not deleted) for 7 days
- [ ] OAuth consent grants revoked (GET returns an empty array)
- [ ] App role assignments revoked
- [ ] Service principal deleted (GET returns 404; restorable from the recycle bin for 30 days)
- [ ] For an agent with an agent user: Query 6 showed the agent user inactive before the agent was treated as a candidate, and the user account was checked after the agent identity was deleted (and deleted by itself if it was no longer needed)
- [ ] Governance log entry created

## Implementation notes

- Do not delete production SPs during testing — use dedicated test agents to validate the decommission process
- The Power Platform API delete operation supports only Agent Builder agents; agents built in Copilot Studio need Power Platform environment admin permissions to delete (Microsoft Learn)
- Queries 1 and 3 returned no rows on the validation workspace (no inactive agent or account), Query 4 returned an agent identity, and Query 5 returned agents with a null owner id and no disabled owner account
- Query 6 (added December 2026, validated through advanced hunting, which reaches 30 days) returned the 1 agent user of the validation tenant with status Active. No inactive agent user and no silent agent identity exists there, so those two statuses were checked with a test datatable only, and the 90-day window was exercised up to 30 days
- The "Agent ID objects" section was rewritten in December 2026. It used to give, as taken from *Agent identity deletion*, a cascade that deletes the children in hours or days, a restore that leaves them untouched if it comes before the cascade, a limit of 250 agent identities per blueprint whose slots are freed only by a permanent delete, and the name of the actor of the cascade in the audit log. The page no longer says any of that: it says the Graph references do not specify it. The validation tenant has no deletion of an agent object in 30 days, so none of it could be observed either
- Removed in this version, because Microsoft Learn (Oct 2026) does not support them: the Copilot Studio path "Settings → General → Status → Disabled" and the Power Platform admin center path
  "Environments → [Env] → Copilot Studio → Agents → Disable", and the `CopilotStudio_CL` and `FoundryAgents_CL` tables (they do not exist in the validation workspace)
- Verify the SP is not shared with other applications before deleting it: `GET /servicePrincipals/{id}/appRoleAssignedTo` to see all assignments
- Graph API `DELETE /servicePrincipals/{id}` removes the SP at once, but Entra keeps deleted service principals and app registrations in the recycle bin and they can be restored for 30 days (Microsoft Learn); after that the deletion is permanent. Document the state before proceeding anyway
