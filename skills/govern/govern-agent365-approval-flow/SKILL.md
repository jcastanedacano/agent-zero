---
name: govern-agent365-approval-flow
version: "1.0"
pillar: govern
subdomain: ms-copilot-studio
description: >-
  Operates the admin approval queue for agents in the Microsoft 365 admin center
  (Agents > All agents > Requests) and closes the Agent Builder sharing path with
  the controls Microsoft Learn documents: who can share agents, blocking agents, and
  who can access agents.
tags: [govern, copilot-studio, agent365, approval-flow, shadow-ai-prevention]
atlas_techniques: [AML.T0103]
d3fend_techniques: [D3-UAP, D3-APA]
nist_ai_rmf: [GOVERN-1.4, GOVERN-2.1]
nist_csf: [GV.PO-01, PR.AA-05]
ms_license: [M365 Copilot, M365 E3]
ms_roles: [AI Administrator, Global Administrator]
effort_hours: 6
---

## When to use

- After identifying shadow AI in Pillar 1 (agents in the registry that nobody reviewed)
- When the tenant has no formal agent approval process
- As a preventive control before Agent Builder usage proliferates

## Critical gap to close

An Agent Builder agent reaches other users by two paths (Microsoft Learn, Agent Builder, Dec 2026):

- **Sharing.** By default every user can share an agent with the whole organization, with no admin
  review, and updates apply at once. The shared agent shows in the agent registry as **Shared by
  creator**. An admin can restrict who can share it with the whole organization (all users by default,
  specific users or groups, or no users). Restricting this does not add an approval step and does not stop
  direct sharing with specific individuals: with **No users**, owners can still share with named people.
  The restriction applies to new sharing actions: agents already shared stay accessible until
  their owner changes the sharing settings, and an owner whose agent is no longer compliant must change
  its sharing before updating it. The shared version and the Agent Store version are managed separately.
- **Organization catalog.** Submitting the agent to the organization catalog (Agent Store) sends it to an
  admin review in the Microsoft 365 admin center.

The **Requests** queue (Agents > All agents > Requests) holds agents submitted for admin approval: agents
published from Copilot Studio, and agents from Microsoft Foundry or the Microsoft 365 Agents Toolkit that are
submitted for approval. Sharing never creates a request. The gap this skill closes is the sharing path, and it is a
configurable control, not a fixed product limit.

## Prerequisites

- Microsoft 365 admin center with the **AI Administrator** or **Global Administrator** role: only these two
  can approve requests and manage agent configurations (Global Reader and AI Reader are read-only; Microsoft
  Learn, agent management roles and permissions)
- An organizational decision: restrict sharing now, or review shared agents after the fact?
- Agent risk signals and the unmanaged-agents count in the registry need an E7 or Agent 365 license (Microsoft
  Learn); the controls below do not depend on them

```mermaid
flowchart TB
    AB["Agent Builder agent<br/>created by a user"]
    P{"Which path?"}
    GATE{"Sharing restricted?<br/>(Option A)"}
    CAT["Submit to the organization catalog<br/>(Agent Store)"]
    REG["Registry: Shared by creator<br/>no request, no admin review<br/>updates apply at once"]
    APR["Org-wide sharing limited to chosen users<br/>or turned off; direct sharing with<br/>named people still works<br/>(new sharing actions only)"]
    REQ["Requests queue (Pending review,<br/>Pending update, Pending activate)<br/>open the request: check owner,<br/>data sources, tools, custom actions"]
    D{"Publish?"}
    REVIEW["Step 5: monthly registry review<br/>compare each Shared by creator agent<br/>with your sharing policy<br/>keep, require catalog submission, or block"]
    BLK["Block the agent<br/>removed from Copilot, Outlook, Teams"]
    PUB["Publish to store<br/>narrowest audience, policy template"]
    REJ["Reject submission<br/>with documented justification"]
    LOG["Step 4: record the decision<br/>governance log (SharePoint list or custom table)"]
    AB --> P
    P -->|"Share with the organization"| GATE
    P -->|"Submit for admin review"| CAT
    GATE -->|"No (default: all users can share)"| REG
    GATE -->|"Yes"| APR
    CAT --> REQ
    REQ --> D
    D -->|"Yes"| PUB
    D -->|"No"| REJ
    PUB --> LOG
    REJ --> LOG
    REG --> REVIEW
    REVIEW -->|"block"| BLK
    classDef blue fill:#0078D4,stroke:#333,color:#fff
    classDef purple fill:#5E2750,stroke:#333,color:#fff
    classDef green fill:#107C10,stroke:#333,color:#fff
    classDef orange fill:#FF8C00,stroke:#333,color:#24292f
    class AB,REQ blue
    class P,GATE,CAT,D,REVIEW,LOG purple
    class REG orange
    class APR,BLK,PUB,REJ green
```

**How to read it.** Follow an Agent Builder agent down its two paths. Sharing never creates a request: by default the agent shows only in the registry as Shared by creator, while the Requests queue holds submissions to the organization catalog. The control that closes the sharing path is restricting who can share (Option A), backed by the monthly registry review and the Block action.

## Workflow

### Step 1 — Decide who can access agents

```
Microsoft 365 admin center → Agents → Settings → User access
Microsoft 365 admin center → Agents → Settings → Agent and plugin access
```

- Who can access and install agents and plugins (User access): **All users** (default), **No users** or **Specific users or groups**
- Which types are available (Agent and plugin access): agents and plugins built by Microsoft, by external publishers and by your organization

Select the narrowest option your organization accepts and save. This controls access to agents, not who can
share or publish them (Step 3).

### Step 2 — Operate the Requests queue

```
Microsoft 365 admin center → Agents → All agents → Requests
```

1. Filter by state: **Pending review**, **Pending update** or **Pending activate**
2. Open the request and check the agent's description, owner, data sources and the tools and custom actions
   it can invoke
3. **Publish to store** (the wizard sets the users or groups, the protection policy and the permissions) or
   **Reject submission**

The approval authority comes from the role (AI Administrator or Global Administrator). Approver groups,
auto-approve criteria and notification settings are not documented in the Learn pages reviewed (Oct 2026):
confirm them in your tenant before relying on them, and define the review cadence yourself.

### Step 3 — Close the Agent Builder sharing path

**Option A — Restrict who can share agents with the organization** (the direct control). In the Microsoft 365 admin
center go to Agents → Settings → Sharing and choose all users (default), specific users or groups, or no users
(Microsoft Learn, Agent Builder, "Governance and admin controls", and Agent settings, Sharing). The setting applies only
to agents built with Agent Builder. It limits org-wide sharing; it does not block sharing with named individuals and
it does not add an approval step, so pair it with the registry review in Step 5. Only publishing to the organization
catalog goes through admin review and approval.

**Option B — Block an agent.** Agents > All agents > select the agent > **Block**. For Agent Builder and Copilot
Studio agents it removes the agent from Copilot and from other host products such as Outlook and Teams.

**Option C — Limit who can create agents.** Learn says admins cannot disable agent creation in Agent Builder
separately while keeping agents enabled, and that the User access setting controls access to agents and plugins, not
Agent Builder creation on its own. Agent Builder is available to users with a Microsoft 365 Copilot
license, or in tenants with pay-as-you-go enabled for Copilot Studio, so license assignment alone does not restrict it
in a pay-as-you-go tenant. Treat creation as open and govern what happens after it: sharing, the catalog and the registry.

**Option D — Power Platform DLP policy** (for Copilot Studio agents):
```
Power Platform Admin Center → Policies → Data policies
-> Create a policy restricting connectors in production environments
-> Assign it to the environments where Copilot Studio agents are built
```
The Learn pages reviewed do not say that a Power Platform DLP policy covers Agent Builder agents.

### Step 4 — Operational approval process

Flow for each request received:

1. Review the agent's name, description and owner
2. Verify the creator (department, role)
3. Review the connectors and tools it can invoke (cross-reference with the `discover-classify-agent-connectors` skill)
4. Assess accessible data by sensitivity category
5. Publish with the narrowest audience and a policy template, or reject with documented justification
6. Record the decision in the governance log (SharePoint list or custom table)

### Step 5 — Monthly review of the registry

```
Microsoft 365 admin center → Agents → All agents → Registry
```

Filter by agent type **Shared by creator** (agents shared without a request), open the **Agents without owners**
card and, with an Agent 365 license, **Unmanaged agents**. A shared agent is not a process violation by itself: it
is the sharing path. Compare each one with your sharing policy and decide to keep it, require a catalog
submission, or block it.

For Copilot Studio, KQL Library P02-Q2 lists who created, published or shared agents (not verified: its table
has no rows on the validation workspace). No audit operation for sharing an Agent Builder agent is documented,
so there is no sharing alert to build: review the registry, and check the agent in use in `CopilotActivity`
(`AgentName`, `AgentId`).

## Verification

- [ ] Who can access agents is set under Agents → Settings → User access
- [ ] The Requests queue is reviewed by AI Administrator or Global Administrator role holders, with a defined cadence
- [ ] Org-wide sharing is restricted (Option A), or leaving it open is a documented decision, and the registry review covers direct sharing
- [ ] Operational process documented in a runbook
- [ ] Monthly registry review scheduled

## Implementation notes

- To demonstrate the sharing path: create an agent in Agent Builder, share it with the organization, and compare
  the registry (type **Shared by creator**) with the Requests queue (nothing there)
- Power Platform DLP complements the controls for Copilot Studio agents; it is not the control for Agent Builder
- Removed in this version, because Microsoft Learn (Dec 2026) documents none of them, and the earlier claim that restricting sharing makes an admin approve and deploy the agent (Learn now ties admin approval only to catalog publishing): a tenant policy named
  "Require admin approval" under Agent 365 settings, an approver group with auto-approve criteria, and a
  Conditional Access policy that targets Agent Builder (Conditional Access documents "Office 365" and "All
  resources" as targets, which would block Copilot as a whole, not agent creation)
