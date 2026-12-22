---
name: detect-respond-playbook-agent-containment
version: "1.0"
pillar: detect
subdomain: ms-sentinel-aisoc
description: >-
  Incident response playbook to contain a compromised AI agent: quarantine or
  disable the agent, mark it compromised in Entra ID Protection, block its
  identity, preserve forensic evidence and notify the security team,
  orchestrated via a Logic App linked to Sentinel analytics rules.
tags: [detect, respond, sentinel, playbook, logic-app, containment, incident-response, aisoc]
atlas_techniques: [AML.T0051, AML.T0086, AML.T0091.000]
d3fend_techniques: [D3-AL, D3-ANCI]
nist_ai_rmf: [MANAGE-2.4, MANAGE-4.1, MANAGE-4.3]
nist_csf: [RS.MA-01, RS.CO-02, RS.MI-01]
ms_license: [Microsoft Sentinel, Azure Logic Apps]
ms_roles: [Microsoft Sentinel Contributor, Logic Apps Contributor]
effort_hours: 8
---

## When to use

- As a playbook attached to any Pillar 5 analytics rule
- Trigger manually when a compromised agent is confirmed
- Automate for High and Critical severity incidents

## Playbook phases

```
Detection → Triage → Containment → Preservation → Notification → Remediation
```

This skill covers the first four phases (automatable).
Remediation requires human review.

## Playbook flow

```mermaid
flowchart TD
    subgraph TRIG["Trigger and enrichment"]
        direction LR
        INC["Sentinel incident<br/>from a Pillar 5 rule"] --> AR["Automation rule<br/>rule name or severity"]
        AR --> LA["Logic App playbook<br/>managed identity"]
        LA --> EN["Enrich the incident<br/>agent details, sign-ins, Graph activity"]
    end
    TRIG --> SEV{"Severity"}

    SEV -- "Low" --> NOTIFY
    SEV -- "Medium" --> MED["Quarantine or disable the agent"]
    SEV -- "High" --> HIGH["Disable the agent"]
    SEV -- "Critical" --> APC{"Human approval<br/>timeout 4 hours"}

    HIGH --> APH{"Approval for the<br/>identity steps"}
    APH -- "approved" --> HIGH2["Confirm compromised"]
    APH -- "rejected" --> NOTIFY
    APC -- "approved" --> CRIT["Block the service principal<br/>confirm compromised, remove credentials"]
    APC -- "rejected" --> NOTIFY

    MED --> PRES
    HIGH2 --> PRES
    CRIT --> PRES
    PRES["Preserve evidence<br/>export hunting results to storage"] --> NOTIFY
    NOTIFY["Notify the AISOC channel<br/>open a ticket, escalate when Critical"] --> REM["Human review and remediation"]

    classDef act fill:#0078D4,stroke:#333,color:#fff
    classDef gate fill:#FF8C00,stroke:#333,color:#24292f
    class MED,HIGH,HIGH2,CRIT act
    class APC,APH gate
```

**How to read it.** Severity decides how far automation goes without a person. Low only notifies, Medium acts at once, High and Critical stop at an approval gate before the identity-level steps (confirm compromised, block the service principal). If the approver rejects, the playbook notifies and does not block. Evidence is preserved after containment and before any deletion, because deleting an agent or its identity removes the objects the evidence points to. Remediation is always human.

## Containment actions by severity

| Severity | Automatic action | Requires approval |
|---|---|---|
| Low | Enrich incident + notify | No |
| Medium | Quarantine or disable the agent + notify + open ticket | No |
| High | Disable the agent + confirm it compromised + notify | Yes (for steps 5+) |
| Critical | Block the SP + confirm compromised + remove credentials + notify + escalate | Yes |

## What each action does and does not do

| Action | What Learn documents | Limit |
|---|---|---|
| Quarantine a Copilot Studio agent | Power Platform API `SetAsQuarantined`: the agent stays visible, makers can test it, and it cannot be used in other channels | Takes a user token; not supported for classic chatbots (405) |
| Confirm the agent compromised | ID Protection `confirmCompromised`: risk level to High | Blocks only if a Conditional Access policy on Agent risk exists |
| Disable the service principal or agent identity | `accountEnabled` = false: new token requests fail with AADSTS7000112 | A token already issued stays valid until it expires (60 to 90 minutes by default); Continuous Access Evaluation for workload identities revokes it, for Microsoft Graph only, single-tenant apps only, not managed identities |
| Revoke sign-in sessions | `POST /users/{id}/revokeSignInSessions` | Exists for users only (agent user accounts included); there is no such call for a service principal or an agent identity |

## Which lever for which agent

```mermaid
flowchart LR
    subgraph KIND["What the compromised agent is"]
        K1["Copilot Studio agent<br/>(not a classic chatbot)"]
        K2["Entra agent identity<br/>or its blueprint"]
        K3["Agent with a user account"]
        K4["Service principal or app registration<br/>with a secret or certificate"]
    end

    subgraph LEV["What you can pull"]
        L1["SetAsQuarantined<br/>user token, CopilotStudio.AdminActions.Invoke"]
        L2["Disable the identity or the blueprint<br/>accountEnabled = false"]
        L3["revokeSignInSessions<br/>users only"]
        L4["Remove credentials<br/>removePassword, certificates"]
        L5["confirmCompromised<br/>risk level High"]
    end

    K1 --> L1
    K2 --> L2
    K2 --> L4
    K2 --> L5
    K3 --> L2
    K3 --> L3
    K4 --> L2
    K4 --> L4

    classDef kind fill:#5E2750,stroke:#333,color:#fff
    classDef lever fill:#e6f2fb,stroke:#0078D4,color:#24292f
    class K1,K2,K3,K4 kind
    class L1,L2,L3,L4,L5 lever
```

**How to read it.** Pick the lever by what the agent is, not by habit. Session revocation reaches only user accounts, so it is the right lever for an agent user and the wrong one for a service principal or an agent identity, which you stop by disabling and by removing what they authenticate with. `confirmCompromised` raises the risk level but blocks only where a Conditional Access policy on agent risk exists. A token already issued stays valid until it expires (60 to 90 minutes by default), so disabling stops new tokens, not the ones in flight.

## Workflow

### Step 1 — Create the Logic App in Azure

```bash
# Requires the logic extension: az extension add --name logic
az logic workflow create \
  --resource-group {resource-group} \
  --location centralus \
  --name "la-aisoc-agent-containment" \
  --definition @containment-definition.json
```

Turn on the system-assigned managed identity of the Logic App: Steps 3 to 6 use it.

### Step 2 — Trigger: Microsoft Sentinel incident

Use the **Microsoft Sentinel incident** trigger and attach the playbook through an automation rule filtered on the analytics rule
name or on severity. Sentinel incident tactics are MITRE ATT&CK tactics: an ATLAS ID such as `AML.T0051` is not a tactic you can filter on.

### Step 3 — Action 1: Enrich the incident with agent data

```http
# Get the involved agent's service principal details
GET https://graph.microsoft.com/v1.0/servicePrincipals/{sp-id}
  ?$select=displayName,appId,createdDateTime,tags&$expand=owners
```

Then run the sign-in and Graph activity queries (`queries/sentinel-ir-hunting.kql`, Queries 1 and 2) with the **Azure Monitor Logs: Run query and list
results** action, and add the result as a comment on the Sentinel incident (the Logic App identity needs Microsoft Sentinel Responder on the workspace).

If the agent has a user account (an agent user), run Queries 7 and 8 as well, with the object id and the user principal name of that account. Its sign-ins are user
sign-ins, in `AADNonInteractiveUserSignInLogs`, so Queries 1 and 2 do not return them: for the agent of the validation tenant, over the same 72 hours, Query 1 returned
2 rows and Query 7 returned 632. To find the agent user of an agent identity, look in that table for the rows whose `Agent` column carries `agentSubjectType` =
`agentIDuser` and the object id of the agent identity in `agentSubjectParentId`.

### Step 4 — Action 2: Quarantine the agent in Copilot Studio (if applicable)

```http
POST https://api.powerplatform.com/copilotstudio/environments/{environment-id}/bots/{bot-id}/api/botQuarantine/SetAsQuarantined?api-version=1
Authorization: Bearer {user-access-token}
```

The token is a **user** access token (Global administrator, AI administrator or Power Platform administrator), acquired with an app registration that has the
`CopilotStudio.AdminActions.Invoke` scope under the Power Platform API. A managed identity cannot call it: run this step from the on-call administrator's session or
from a connection that signs in as that administrator. `GET .../api/botQuarantine` returns `isBotQuarantined`; `SetAsUnquarantined` reverses it.

For a Microsoft Entra agent identity, disable it in the Entra admin center (Entra ID → Agents → Agent identities → Disable, role Agent ID Administrator), or disable
its blueprint to stop every identity derived from it.

### Step 5 — Action 3: Mark the agent compromised and remove what it can authenticate with

```http
POST https://graph.microsoft.com/beta/identityProtection/riskyAgents/confirmCompromised
{ "agentIds": ["{agent-object-id}"] }
```

Permission `IdentityRiskyAgent.ReadWrite.All`; Security Administrator is the least privileged role. It sets the risk level to High and blocks only where a
Conditional Access policy on Agent risk exists (template `aka.ms/CreateAgentRiskPolicy`).

Remove the credentials the agent can use: client secrets and certificates on its service principal or application, or on the blueprint for an agent identity
(`POST /servicePrincipals/{sp-id}/removePassword` removes a secret). If the agent has a user account, revoke its sessions:

```http
POST https://graph.microsoft.com/v1.0/users/{agent-user-id}/revokeSignInSessions
```

Check it with Query 9 of `queries/sentinel-ir-hunting.kql`, with `containment_time` set to the moment of the revocation. A `ResultType` 0 after that moment means the agent
user still obtains tokens, and `CallerType` says whether the paired agent identity (`agenticAppInstance`) or another client requested them. Query 9 has not been run against
a contained agent user: see the implementation notes.

### Step 6 — Action 4: Block the SP in Entra ID (Critical only)

```http
PATCH https://graph.microsoft.com/v1.0/servicePrincipals/{sp-id}
{
  "accountEnabled": false
}
```

Permission `Application.ReadWrite.All`. New sign-ins then fail with `AADSTS7000112` (Application is disabled), which is `ResultType` 7000112 in the logs; verify it with
Query 5 of `queries/sentinel-ir-hunting.kql`. Set `containment_time` in it to the moment you disabled the application: the default only looks at the last 24 hours.

### Step 7 — Action 5: Preserve forensic evidence

Run Queries 1 to 4 and 6 of `queries/sentinel-ir-hunting.kql` for the agent, and Queries 7 and 8 if it has a user account, and export the results to a Storage Account (the Log Analytics Export option or a Logic App
Azure Monitor Logs action that writes to Blob Storage), under a retention policy that meets your case requirements. Do it before the destructive steps
(deleting the agent or its identity), because they remove the objects the evidence refers to.

### Step 8 — Action 6: Notification

```
Teams webhook → AISOC-Alerts channel:
"🚨 COMPROMISED AGENT CONTAINED
Agent: {agent-name}
Incident: {incident-id} | Severity: {severity}
Actions taken: {actions-taken}
Requires human review: [link]"
```

### Step 9 — Configure human approval for Critical

For Critical incidents, insert an approval action before `accountEnabled: false`:

```
Logic App → Add action → Approvals → Start and wait for an approval
→ Approvers: security-team@{tenant}
→ Timeout: 4 hours
→ On reject: notify only, do not block the SP
```

## Verification

- [ ] Logic App deployed and in Running state
- [ ] Trigger correctly connected to Sentinel
- [ ] Test: create a manual incident and verify the Logic App runs
- [ ] Enrichment appears as a comment on the Sentinel incident
- [ ] The Graph calls return success (204 for `confirmCompromised`, 204 for the `PATCH`) in the Logic App run history
- [ ] Query 5 shows `ResultType` 7000112 for sign-ins after containment, and no `ResultType` 0 once the issued tokens expire
- [ ] If the agent has a user account: Query 9 shows no `ResultType` 0 for it after containment
- [ ] Notification reaches the Teams AISOC-Alerts channel
- [ ] Containment action log available in the Logic App run history

## Implementation notes

- The Logic App's managed identity needs these Microsoft Graph application permissions, granted as app role assignments: `Application.ReadWrite.All` (disable the
  service principal, remove credentials), `IdentityRiskyAgent.ReadWrite.All` (confirm compromised), and `User.RevokeSessions.All` (agent user accounts). It also needs
  Microsoft Sentinel Responder on the workspace and Log Analytics Reader for the queries
- The Power Platform API takes a user access token, so a managed identity cannot call it
- `disabledByMicrosoftStatus` is set by Microsoft (`NotDisabled` or `DisabledDueToViolationOfServicesAgreement`): an admin cannot set it to disable an application
- For the notification channel: create a dedicated Teams channel for AISOC alerts before deploying the playbook
- Queries 1 to 6 ran on the validation workspace with real values; the agent-specific rows (Copilot Studio `AgentName`, agent sign-ins) were absent there
- **Agent users** (added December 2026, validated through advanced hunting on 30 days of data, read only). Queries 1 to 6 follow the agent by its service principal or its appId and never read `AADNonInteractiveUserSignInLogs`, where an agent user signs in. For the agent of the validation tenant, over the same 72 hours, Query 1 returned 2 rows (sign-ins of the agent identity) and Query 7 returned 632 (sign-ins of its agent user, 628 successful and 4 failed)
- Queries 7 and 8 returned only sign-in rows: the agent user has no row in `AuditLogs`, `MicrosoftGraphActivityLogs` or `OfficeActivity` in 30 days, although it obtained 759 tokens for Microsoft Graph in that time. Learn (Agent ID FAQ) says that what an agent's user account does appears as a user in the audit logs and that its Graph requests are logged with the agent user id in `UserId`, which is how those branches match it. They were checked with an ordinary user in place of the agent user (window widened to 30 days: the four branches returned rows) and with test datatables that returned only the expected rows. `OfficeActivity` is matched by user principal name because its `UserKey` is the object id only for some workloads
- Query 9 ran against an agent user that was not contained: 202 successful sign-ins and 4 rejected with 700081 (an expired refresh token) in 24 hours. Not verified: the result codes of a contained agent user. `ResultType` 50057 (account disabled) and 50173 (grant revoked) come from Learn's error reference for users. The validation tenant is read only, so no agent user was disabled or had its sessions revoked, and whether `revokeSignInSessions` stops the tokens that the agent identity requests for its agent user was not observed. Queries 7 to 9 ran through advanced hunting, not in the workspace directly
- Removed in this version, because Microsoft Learn (Oct 2026) does not document them: a Power Platform `.../appmanagement/.../bots/{bot-id}/disable` call, a PATCH of
  `disabledByMicrosoftStatus` to `DisabledDueToViolation`, `POST /servicePrincipals/{id}/revokeSignInSessions` (the action exists for users only), the ATLAS IDs as an
  incident trigger filter, `$select=owners` (owners is a navigation property: `$expand`), and the `CopilotStudio_CL`, `FoundryAgents_CL` and `PurviewAuditLog` tables in the evidence query
