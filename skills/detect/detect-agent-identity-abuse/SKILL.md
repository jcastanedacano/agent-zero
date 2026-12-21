---
name: detect-agent-identity-abuse
version: "1.0"
pillar: detect
subdomain: ms-sentinel-aisoc
description: >-
  Detects abuse of AI agent identities in Entra ID, including token theft,
  unauthorized privilege escalation, agent service principals and agent users
  authenticating from unexpected locations or IPs, and creation of new agents by
  existing agents (agent spawning).
tags: [detect, sentinel, entra, identity-abuse, token-theft, privilege-escalation, agent-spawning]
atlas_techniques: [AML.T0012, AML.T0091.000, AML.T0103]
d3fend_techniques: [D3-UAP, D3-ANET, D3-UGLPA]
nist_ai_rmf: [MEASURE-2.4, MANAGE-4.1]
nist_csf: [DE.CM-03, DE.AE-02, RS.AN-03]
ms_license: [Microsoft Sentinel, Microsoft Entra ID P2]
ms_roles: [Microsoft Sentinel Contributor, Security Reader]
effort_hours: 5
---

## When to use

- After implementing CA policies (Pillar 2): they reduce the abuse but do not detect it
- When the `AADServicePrincipalSignInLogs` logs are active in Sentinel
- When the tenant has agent users (agents that act as users): their sign-ins are in `AADNonInteractiveUserSignInLogs`, not in the service principal table, so Queries 1 and 4 never see them. Queries 5 and 6 read them
- To cover the compromised-agent vector that escalates privileges or spawns sub-agents

## Abuse vectors

1. **Token theft**: an agent SP, or an agent user, authenticating from an IP it has not used before (stolen token)
2. **Privilege escalation**: an SP or an agent user acquiring roles it was not originally assigned
3. **Agent spawning**: an agent, or its agent user, creating new SPs or applications (sub-agents)
4. **Impossible travel**: the same SP, or the same agent user, authenticating from two countries in < 1 hour
5. **CA policy gaps**: a successful sign-in with no Conditional Access policy applied. This skill has no rule for it: read it with `secure-ca-policy-agents` (`queries/sentinel-ca-agents.kql`, Query 1). A report-only result is not a bypass, it only shows what the policy would have blocked

```mermaid
flowchart LR
    subgraph VEC["Abuse vectors"]
        V1["1 Token theft<br/>agent SP or agent user signs in from an unknown IP"]
        V2["2 Privilege escalation<br/>SP or agent user acquires roles it was not assigned"]
        V3["3 Agent spawning<br/>agent or agent user creates new SPs or applications"]
        V4["4 Impossible travel<br/>same SP or agent user in two countries in under 1 hour"]
        V5["5 CA policy gaps<br/>a success with no policy applied"]
    end
    subgraph RUL["Rules, enriched by the Step 5 watchlist"]
        R1["Step 1: AISEC-Agent-SignIn-Unknown-IP<br/>every 5 min, High"]
        R5["Step 6: AISEC-AgentUser-SignIn-Unknown-IP<br/>every 5 min, Medium"]
        R3["Step 3: AISEC-Agent-Privilege-Escalation<br/>every 15 min, Critical"]
        R2["Step 2: AISEC-Agent-Spawning-Detected<br/>every 15 min, Critical"]
        R4["Step 4: AISEC-Agent-Impossible-Travel<br/>hourly, High"]
        R6["Step 7: AISEC-AgentUser-Impossible-Travel<br/>hourly, High"]
        NR["Not a rule here:<br/>secure-ca-policy-agents, Query 1"]
    end
    V1 --> R1
    V1 --> R5
    V2 --> R3
    V3 --> R2
    V4 --> R4
    V4 --> R6
    V5 -.-> NR

    classDef blue fill:#0078D4,stroke:#333,color:#fff
    classDef purple fill:#5E2750,stroke:#333,color:#fff
    classDef green fill:#107C10,stroke:#333,color:#fff
    classDef orange fill:#FF8C00,stroke:#333,color:#24292f
    class V1,V2,V3,V4,V5 blue
    class R1,R2,R3,R4,R5,R6 green
    class NR orange
```

**How to read it.** Each abuse vector on the left is covered by the analytics rules on the right, and the rules enrich their incidents with the watchlist of known agent service principals from Step 5. Token theft and impossible travel have two rules each, one for service principals and one for agent users, because the two kinds of sign-in are in different tables. Privilege escalation and agent spawning have one rule each, which matches both a service principal and an agent user by id. Those two are the Critical rules, and spawning is the highest-risk vector because a compromised agent can create persistent sub-agents with inherited permissions. The fifth vector, CA policy gaps, has no rule in this workflow: the Verification section counts six rules, and the Conditional Access coverage is read with `secure-ca-policy-agents` (Query 1 for agent sign-ins, Query 4 for agent user sign-ins).

## Workflow

### Step 1 — Create rule: agent sign-in from an IP it has not used before

```kql
// See queries/sentinel-identity-abuse.kql — Query 1
// Compares each agent sign-in in the last hour with the IPs that service principal used in the previous 14 days
```

Configuration:
- **Name**: `AISEC-Agent-SignIn-Unknown-IP`
- **Frequency**: every 5 minutes
- **Severity**: High (`Baseline` = `New IP`, the agent has a baseline and this IP is not in it). Medium when the agent has no baseline in the previous 14 days (`no baseline`)
- **Alert grouping**: group by `ServicePrincipalId` and `IPAddress`. A sign-in stays in the 1-hour window, so without grouping it alerts at every run

### Step 2 — Create rule: agent spawning (agent creates new apps/SPs)

```kql
// See queries/sentinel-identity-abuse.kql — Query 2
// Detects when an agent identity or an agent user creates an application or a service principal
// (the AuditLogs initiator is an agent identity, in InitiatedBy.app, or an agent user, in InitiatedBy.user)
```

Configuration:
- **Name**: `AISEC-Agent-Spawning-Detected`
- **Frequency**: every 15 minutes
- **Severity**: Critical — highest-risk vector

### Step 3 — Create rule: agent privilege escalation

```kql
// See queries/sentinel-identity-abuse.kql — Query 3
// A directory role assigned to an agent service principal or to an agent user (the target is compared by id)
```

Configuration:
- **Name**: `AISEC-Agent-Privilege-Escalation`
- **Frequency**: every 15 minutes
- **Severity**: Critical

### Step 4 — Create rule: impossible travel for service principals

```kql
// See queries/sentinel-identity-abuse.kql — Query 4
// Two successful authentications of the same SP from different countries in < 60 min
```

Configuration:
- **Name**: `AISEC-Agent-Impossible-Travel`
- **Frequency**: hourly
- **Severity**: High

### Step 5 — Link to a watchlist of known agent SPs

Create a watchlist in Sentinel with the registered agent SPs:

```
Sentinel → Watchlists → New → Upload CSV
Columns: AgentName, ServicePrincipalId, AppId, RiskLevel, Owner
```

Use the watchlist in the rules to enrich incidents with
context from the Pillar 1 risk register. For an agent user, Query 5 returns `ParentId`,
the agent identity the agent user is paired with: look it up in the `ServicePrincipalId` column.

### Step 6: Create rule, agent user sign-in from an IP it has not used before

```kql
// See queries/sentinel-identity-abuse.kql, Query 5
// Compares the agent user sign-ins of the last hour with the IPs that agent user used in the previous 14 days
// Reads AADNonInteractiveUserSignInLogs, rows where the Agent column carries agentSubjectType = agentIDuser
```

Configuration:
- **Name**: `AISEC-AgentUser-SignIn-Unknown-IP`
- **Frequency**: every 5 minutes
- **Severity**: Medium (`Baseline` = `New IP`). Low when the agent user has no baseline in the previous 14 days (`no baseline`). It is lower than in Step 1 because on the validation tenant the agent user used 2 new IPs in 16 days with no known incident behind them. Raise it to High once the IPs of your agent users are known to be stable
- **Alert grouping**: group by `UserId` and `IPAddress`. The query returns one row per agent user and IP, and a sign-in stays in the 1-hour window, so without grouping it alerts at every run

### Step 7: Create rule, impossible travel for agent users

```kql
// See queries/sentinel-identity-abuse.kql, Query 6
// Two successful sign-ins of the same agent user from different countries in < 60 min
```

Configuration:
- **Name**: `AISEC-AgentUser-Impossible-Travel`
- **Frequency**: hourly
- **Severity**: High

Skip Steps 6 and 7 in a tenant with no agent users, or in a workspace that does not receive `AADNonInteractiveUserSignInLogs`: Queries 5 and 6 fail when the table does not exist. Queries 2 and 3 keep working without it.

## Verification

- [ ] `AADServicePrincipalSignInLogs` has data in the workspace
- [ ] If the tenant has agent users: `AADNonInteractiveUserSignInLogs` has rows where the `Agent` column carries `agentSubjectType` = `agentIDuser`
- [ ] The 6 analytics rules created and in Enabled state (4 in a tenant with no agent users)
- [ ] Agent SP watchlist loaded
- [ ] Test incident: authenticate an agent SP from an IP outside its 14-day baseline and verify the alert
- [ ] Agent spawning: manually create an app or SP from an agent identity (or from an SP listed in `known_agent_sps`) and verify detection
- [ ] Agent user: sign in as an agent user from an IP outside its 14-day baseline and verify the Step 6 alert

## Implementation notes

- `AADServicePrincipalSignInLogs` requires Entra ID P2 or the Entra ID data connector active in Sentinel
- **How the queries identify agents**: the `Agent` column of `AADServicePrincipalSignInLogs` (`agentType` of `agenticAppInstance` or `agentIdentityBlueprintPrincipal`, last 30 days), plus the `known_agent_sps` list at the top of each query for agents that are ordinary service principals. Fill `known_agent_sps` from the Step 5 watchlist. An agent that has not signed in for 30 days, and is not in `known_agent_sps`, is not covered
- **How the queries identify agent users**: an agent user signs in as a user, so it is never in `AADServicePrincipalSignInLogs`. Its sign-ins are in `AADNonInteractiveUserSignInLogs` (the `NonInteractiveUserSignInLogs` category of the Entra diagnostic settings), where the `Agent` column carries `agentSubjectType` = `agentIDuser` and `agentSubjectParentId`, the id of the agent identity it is paired with. Select by `agentSubjectType`, not by `agentType`: `agentType` says who requested the token, and both `notAgentic` and `agenticAppInstance` appear on agent user rows. Microsoft Learn places agent user activity in the non-interactive user sign-ins ("How to investigate Agent ID interactive sign-ins", read in December 2026). The table repeats rows per sign-in `Id`, so Queries 5 and 6 count or deduplicate by `Id`. An agent user that has not signed in for 30 days is not covered by Queries 2 and 3
- Queries 2 and 3 take the agent user ids through a fuzzy union, so they still run, with an empty list, in a workspace that does not receive `AADNonInteractiveUserSignInLogs`. Queries 5 and 6 need the table
- Whether Entra ID Protection raises risk for an agent user is not stated in Learn's "Risky agents (preview)" page, which describes detections on autonomous agent activity. On the validation tenant the risk tables held no row for the agent user in 30 days, which proves nothing either way: treat the coverage as unknown
- Query 2 counts only agent identities (`agenticAppInstance`) as initiators: creating agent identities is the documented function of a blueprint principal, so it is not spawning
- Query 3 reads Entra directory roles from `AuditLogs`. Azure RBAC assignments (Owner, Contributor) are written to `AzureActivity` and are not read by this query
- For impossible travel on service principals: agent SPs in Azure rarely have variable IPs — any IP geolocation change is suspicious
- Agent spawning is the highest-risk vector in multi-agent architectures: a compromised agent can create persistent sub-agents with inherited permissions
- Correlate with `AuditLogs` in Sentinel to detect new SP creation in the same interval as the compromised agent

### Validation and changes in this version

The queries were run against a Sentinel workspace in October 2026 (90 days of data: 1 agent identity and 1 blueprint principal, 9 sign-ins in total):

- Query 1, run with a 20-day window instead of 1 hour so there was data, returned 9 rows labeled `no baseline`. The `New IP` branch and Query 4 were checked with a test datatable (a new IP, and a US to DE move in 20 minutes)
- Query 2 returned 0 of 82 application-initiated creations from an agent identity. The earlier name-based filter returned 5 rows, all Microsoft services
- Query 3 read 47 role events with role and principal, none to an agent. Query 4 returned 0 rows (a single country)

Agent users, added in December 2026 (advanced hunting, 30 days of data: 1 agent user with 6,038 successful sign-ins from 6 IPs in 1 country, none of them visible to Queries 1 to 4 before this change):

- Query 5, as written, returned 0 rows: the 8 sign-ins of the hour came from an IP in the baseline. With a 16-day lookback against a 30-day baseline it returned 2 rows labeled `New IP` (1,060 and 96 sign-ins), and with no baseline it returned the 6 IPs labeled `no baseline`
- Query 6 returned 0 rows, as written and with a 7-day window (a single country). Its logic was checked with a test datatable (a repeated row, a failed sign-in, a person who is not an agent user, a pair 105 minutes apart and a US to DE pair 20 minutes apart, the only row returned)
- Queries 2 and 3 returned 0 rows, as written and with a 30-day window: 14 creations and 11 role events, none by or to an agent identity or an agent user. The ids match between the tables for ordinary users (the user of the one user-initiated creation, and the 11 role targets, are `UserId` values of the sign-in logs). The agent user branch was checked with a test datatable
- Not verified with real data: a creation by an agent user, a role assigned to an agent user and an agent user in two countries. The six rules were not created in Sentinel for this validation, and the queries ran through advanced hunting, not in the workspace directly

Removed in this version:

- **Matching agents by name** (`has_any "agent", "bot", "copilot", "sp-"`) in the four queries: it flags Microsoft services and misses agents with other names
- **Private IP prefixes in Query 1** (10., 172.16., 192.168.): Entra records the public address it sees, so the exclusion list never matched and the rule alerted on every sign-in of a name-matching service principal. It now compares against the IPs the same service principal used before
- **Severity from `ConditionalAccessStatus`**: dropped with the CA bypass query, see the note in the `.kql` header
