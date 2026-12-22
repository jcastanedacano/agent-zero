---
name: detect-anomalous-agent-behavior
version: "1.0"
pillar: detect
subdomain: ms-sentinel-aisoc
description: >-
  Detects deviations of Entra agent identities, service principals and agent users from
  their own baseline (Microsoft Graph call volume or sign-in volume, first access to a
  resource, sign-ins outside their usual hours), and reads the agent risk that Entra ID
  Protection and Sentinel UEBA already compute.
tags: [detect, sentinel, behavioral-analytics, anomaly, baseline, aisoc, ueba]
atlas_techniques: [AML.T0012, AML.T0086]
d3fend_techniques: [D3-RAPA, D3-UBA, D3-ANET]
nist_ai_rmf: [MEASURE-2.4, MEASURE-3.1]
nist_csf: [DE.CM-03, DE.AE-02]
ms_license: [Microsoft Sentinel, Microsoft Entra ID Protection]
ms_roles: [Microsoft Sentinel Contributor]
effort_hours: 6
---

## When to use

- Post-deployment of basic rules (prompt injection) — adds behavioral detection
- When the agent identities have enough history (minimum 14 days) to establish a baseline
- To detect compromised agents that do not use known injection techniques
- When the tenant has agent users (agents that act as users): their sign-ins are in `AADNonInteractiveUserSignInLogs`, not in the service principal table, so Queries 1 to 4 never see them. Queries 7 to 9 read them

## Detection logic

A compromised or misconfigured agent identity manifests as:
- Microsoft Graph call volume 3x+ over its daily baseline
- Access to a resource (the service a token is requested for) it had never used before
- Sign-ins outside the hours in which it normally runs
- A risk detection that Entra ID Protection already raised for the agent (unfamiliar resource access, sign-in spike, failed access attempts)

How to tell agent identities from other service principals: `AADServicePrincipalSignInLogs` has an `Agent` column, a JSON string with
`agentType` (`agenticAppInstance`, `agentIdentityBlueprintPrincipal`, or `notAgentic` for everything else). Queries 1 to 4 filter on it.

An agent user is not in that table. It signs in as a user, so its sign-ins are in `AADNonInteractiveUserSignInLogs`, where the `Agent` column
carries `agentSubjectType` = `agentIDuser` and `agentSubjectParentId`, the agent identity it is paired with. Queries 7 to 9 filter on
`agentSubjectType` and cover the same three deviations for an agent user, with one difference: the volume they measure is sign-ins, not
Microsoft Graph calls (see the implementation notes).

```mermaid
flowchart LR
    subgraph SIG["Signal and its source"]
        S1["Graph call volume at 3x or more of its baseline<br/>MicrosoftGraphActivityLogs<br/>baseline from Query 1: 14 days of daily calls"]
        S2["A resource it never requested a token for<br/>AADServicePrincipalSignInLogs"]
        S3["Sign-ins outside its usual hours<br/>AADServicePrincipalSignInLogs"]
        S4["A risk detection raised by ID Protection<br/>AADAgentRiskEvents"]
        S5["A behavioral anomaly on service principal sign-ins<br/>BehaviorAnalytics, UEBA (preview)"]
        S6["An agent user: a new resource, unusual hours or<br/>sign-in volume at 3x or more of its baseline<br/>AADNonInteractiveUserSignInLogs"]
    end
    subgraph OUT["What turns it into an alert"]
        R1["Analytics rule, Step 2<br/>Query 2"]
        R2["Analytics rule, Step 3<br/>Query 3"]
        R3["Analytics rule, Step 4<br/>Query 4"]
        R4["Step 5, Query 5<br/>reads the platform's own detection"]
        R5["Step 6, Query 6<br/>reads the UEBA scores"]
        R6["Analytics rules, Steps 7 to 9<br/>Queries 7, 8 and 9"]
    end
    BL["Blocks the agent only if a Conditional Access<br/>policy on Agent risk exists"]
    S1 --> R1
    S2 --> R2
    S3 --> R3
    S4 --> R4
    S5 --> R5
    S6 --> R6
    R4 -.-> BL

    classDef blue fill:#0078D4,stroke:#333,color:#fff
    classDef purple fill:#5E2750,stroke:#333,color:#fff
    classDef green fill:#107C10,stroke:#333,color:#fff
    classDef orange fill:#FF8C00,stroke:#333,color:#24292f
    class S1,S2,S3,S4,S5,S6 blue
    class R1,R2,R3,R4,R5,R6 green
    class BL orange
```

**How to read it.** Each row is one signal, where it is read, and the step that turns it into a rule or a query. The last row groups the three signals of an agent user, which are read in a different table. Only Query 5 reads a detection the platform already computed, and a risk level blocks the agent only if a Conditional Access policy on Agent risk exists.

## Prerequisites

Microsoft Entra diagnostic settings sending these categories to the Sentinel workspace: `ServicePrincipalSignInLogs`,
`MicrosoftGraphActivityLogs`, for Queries 7 to 9 `NonInteractiveUserSignInLogs`, and, for Query 5, `RiskyAgents` and `AgentRiskEvents`.

## Workflow

### Step 1 — Establish a per-agent baseline (minimum 14 days)

```kql
// See queries/sentinel-agent-baseline.kql — Query 1
// Run first to verify there is enough history
```

If an agent identity has fewer than 7 days of data: document it and wait before activating the baseline-based rules.

### Step 2 — Create rule: anomalous Graph call volume

```kql
// See queries/sentinel-agent-baseline.kql — Query 2
// Threshold: > 3x daily baseline
```

Sentinel rule configuration:
- **Name**: `AISEC-Agent-Anomalous-Volume`
- **Frequency**: hourly
- **Lookback**: last 24 hours
- **Severity**: Medium (escalate to High if the agent has High-risk connectors)

### Step 3 — Create rule: access to new resources

```kql
// See queries/sentinel-agent-baseline.kql — Query 3
// Resources the identity requested a token for during the last day and not in the previous 30 days
```

Configuration:
- **Name**: `AISEC-Agent-New-Resource-Access`
- **Frequency**: every 15 minutes
- **Lookback**: last 24 hours
- **Severity**: High (if the resource is Microsoft Graph and the agent has file or mail permissions)

### Step 4 — Create rule: off-hours operation

```kql
// See queries/sentinel-agent-baseline.kql — Query 4
```

Configuration:
- **Name**: `AISEC-Agent-Off-Hours-Operation`
- **Frequency**: hourly
- **Lookback**: last 24 hours (the baseline needs 20 sign-ins before it judges an hour)
- **Severity**: Medium

### Step 5 — Read the agent risk Entra ID Protection computes

```kql
// See queries/sentinel-agent-baseline.kql — Query 5
```

ID Protection for agents flags unfamiliar resource access, sign-in spikes and failed access attempts, among other detections, and they
are offline detections. It needs the `AgentRiskEvents` diagnostic category exported to the workspace. It requires Microsoft 365 E7, or a Microsoft Agent 365 license paired with at least Entra ID P2 or Microsoft 365 E5 (Learn, December 2026). A risk level only blocks the agent if a Conditional Access policy on Agent risk exists.

### Step 6 — Enable UEBA and read its scores for service principals

```
Defender portal → System → Settings → Microsoft Sentinel → SIEM workspaces → [workspace] → Anomalies → Detect Anomalies = On
(or the UEBA tab: Entity behavior configuration)
```

UEBA generates the `BehaviorAnalytics` table. Learn lists `AADServicePrincipalSignInLogs` and `AADManagedIdentitySignInLogs` as UEBA sources (preview):

```kql
// See queries/sentinel-agent-baseline.kql — Query 6
```

### Step 7: Create rule, agent user access to a new resource

```kql
// See queries/sentinel-agent-baseline.kql, Query 7
// Resources an agent user requested a token for during the last day and not in the previous 30 days
```

Configuration:
- **Name**: `AISEC-AgentUser-New-Resource-Access`
- **Frequency**: every 15 minutes
- **Lookback**: last 24 hours
- **Severity**: High (if the resource is Microsoft Graph and the agent user has file or mail permissions), as in Step 3
- **Alert grouping**: group by `UserId` and `ResourceDisplayName`. The query returns one row per agent user and resource, and a sign-in stays in the 24-hour window, so without grouping it alerts at every run

`ParentId` is the agent identity the agent user is paired with: look it up in the `ServicePrincipalId` column of `AADServicePrincipalSignInLogs`.
An agent user with no sign-in before the last day returns one row per resource, as a new agent identity does in Step 3.

### Step 8: Create rule, agent user off-hours operation

```kql
// See queries/sentinel-agent-baseline.kql, Query 8
```

Configuration:
- **Name**: `AISEC-AgentUser-Off-Hours-Operation`
- **Frequency**: hourly
- **Lookback**: last 24 hours (the baseline needs 20 sign-ins before it judges an hour)
- **Severity**: Medium
- **Alert grouping**: group by `UserId`

This rule only helps for an agent user that runs on a schedule. One that signs in around the clock, like the agent user of the validation
tenant, has the 24 hours of the day in its baseline and can never match.

### Step 9: Create rule, agent user sign-in volume

```kql
// See queries/sentinel-agent-baseline.kql, Query 9
// Threshold: > 3x the daily average of sign-ins over the full UTC days of the previous 14 days
```

Configuration:
- **Name**: `AISEC-AgentUser-Anomalous-SignIn-Volume`
- **Frequency**: hourly
- **Lookback**: last 24 hours
- **Severity**: Medium
- **Alert grouping**: group by `UserId`

This is the volume signal for agent users. Step 2 counts Microsoft Graph calls by `ServicePrincipalId`, which leaves out an agent user:
see the implementation notes.

Skip Steps 7 to 9 in a tenant with no agent users, or in a workspace that does not receive `AADNonInteractiveUserSignInLogs`: Queries 7 to 9
fail when the table does not exist.

## Verification

- [ ] Baseline computed with a minimum of 7 days of data (14 recommended) for the agent identities in scope
- [ ] The three analytics rules of Steps 2 to 4 created and in Enabled state, and the three of Steps 7 to 9 if the tenant has agent users
- [ ] If the tenant has agent users: `AADNonInteractiveUserSignInLogs` has rows where the `Agent` column carries `agentSubjectType` = `agentIDuser`
- [ ] `AgentRiskEvents` exported to the workspace, and the agent risk Conditional Access policy exists, if you rely on Query 5
- [ ] UEBA enabled and `BehaviorAnalytics` holds rows with `NativeTableName` equal to `AADServicePrincipalSignInLogs`
- [ ] Test: artificially raise the Graph call volume of a test agent and verify it generates an incident
- [ ] Agent user: request a token for a resource the agent user never used and verify the Step 7 alert

## Implementation notes

- On the validation tenant only 2 agent identities signed in during 30 days, with almost no Graph calls, so Queries 1 to 4 return no
  rows for agents there. Their logic was exercised on all service principals: Query 2 returned one service at 3.03x its baseline
  and Query 4 returned two with off-hours sign-ins. Replace the agent filter by your own list of service principal object IDs to apply the same logic to
  agents that run on service principals without an Entra agent identity
- Queries 5 and 6 returned no rows: `AADAgentRiskEvents` exists and is empty because the Entra diagnostic settings of the tenant do not export the `RiskyAgents` and `AgentRiskEvents` categories (checked Oct 2026) and the Graph API for the same data answers "not licensed" for the tenant, and `BehaviorAnalytics` holds no rows from service principal sign-ins. Both are NOT VERIFIED
- UEBA needs the Entra Security Administrator role plus Microsoft Sentinel Contributor and Log Analytics Contributor (least privileged), and it adds data
  storage charges. `BehaviorAnalytics` is not available until it is enabled (Learn)
- `ActivityInsights` holds True or False indicators such as `FirstTimeUserAccessedResource`, not text
- Anomaly rules have a higher false positive rate than signature rules — tune thresholds against observed behavior
- Start with one agent platform (for example Copilot Studio agents with Entra agent identities) to validate the baseline before extending to all agents
- Removed in this version, because the source does not exist or Learn does not support it: baselines on `CopilotStudio_CL` and `FoundryAgents_CL` (custom
  tables that do not exist in the validation workspace), the UEBA match on agent-like names and on the text "Anomalous", and the "latency" signal (no table in this skill measures it)
- **Agent users** (added December 2026, validated through advanced hunting on 30 days of data). The validation tenant has 1 agent user with 6,118 sign-ins, always to the same 3 resources and spread over the 24 hours of the day, none of them visible to Queries 1 to 4. An agent user is selected by `agentSubjectType`, not by `agentType`, which says who requested the token (`notAgentic` and `agenticAppInstance` both appear on its rows)
- Queries 7, 8 and 9 returned 0 rows as written. Query 7: the 201 successful sign-ins of the last day went to the 3 resources of the baseline. Query 8: the baseline of this agent user (2,652 sign-ins) covers the 24 hours, so it can never match. Query 9: 203 sign-ins in 24 hours against an average of 204 per day (ratio 1.0, threshold 612), and with the factor lowered from 3 to 0.5 it returned the agent user. The positive case of each query was checked with a test datatable (repeated rows, failed sign-ins, a person who is not an agent user, an agent user with too little baseline), which returned only the expected rows
- Queries 1 and 2 do not cover agent users. They count `MicrosoftGraphActivityLogs` rows by `ServicePrincipalId`, and a call made with a user token carries `UserId` instead (no row of the validation workspace has both). The agent user requested 757 tokens for Microsoft Graph in 30 days and the table holds no row for it, by `UserId` or by token id (`SignInActivityId` against `UniqueTokenIdentifier`), while the same two joins return rows for ordinary users. Whether it makes no Graph calls with those tokens or the calls are not logged is not known, so a Graph volume query for agent users could not be validated. Query 9 counts sign-ins instead
- UEBA and ID Protection for agent users: the UEBA data sources that Learn lists do not include `AADNonInteractiveUserSignInLogs`, and `BehaviorAnalytics` holds no row for the agent user in 30 days. Whether Entra ID Protection raises risk for an agent user is not stated in Learn's "Risky agents (preview)" page, and the risk tables of the validation tenant hold no row for it, which proves nothing either way. Treat both coverages as unknown: Queries 5 and 6 are not a substitute for Queries 7 to 9
- Not verified with real data: a new resource, an unusual hour and a sign-in spike of an agent user. The rules of Steps 7 to 9 were not created in Sentinel for this validation, and the queries ran through advanced hunting, not in the workspace directly
