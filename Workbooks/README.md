# Workbooks

## Agent inventory and privileges

A Microsoft Sentinel (Azure Monitor) workbook that answers three questions from the Entra logs already in the workspace: which agents exist, what they can do, and how they sign in. A fourth tab covers the sign-ins of agent users. It only reads. File: [agent-inventory-and-privileges.workbook.json](./agent-inventory-and-privileges.workbook.json).

```mermaid
flowchart TB
    subgraph SRC["Logs in the workspace"]
        S1["AADServicePrincipalSignInLogs<br/>Agent column"]
        S2["AuditLogs"]
        S3["MicrosoftGraphActivityLogs"]
        S4["AADNonInteractiveUserSignInLogs<br/>Agent column"]
    end
    X["Extra ids parameter<br/>agents that never signed in,<br/>or ordinary service principals"]
    K["Agent keys<br/>service principal id, app id<br/>and blueprint app id"]
    subgraph TAB["Workbook tabs"]
        T1["Inventory"]
        T2["Privileges"]
        T3["Sign-in behavior"]
        T4["Agent users"]
    end
    S1 -->|"agentType is an agent<br/>instance or a blueprint principal"| K
    X --> K
    S1 --> T1
    S1 --> T3
    K -->|"match the ids in events"| S2
    K -->|"match the token caller"| S3
    S2 --> T1
    S2 --> T2
    S3 --> T2
    S4 -->|"agentSubjectType is agentIDuser"| T4
    S1 -->|"name of the parent agent"| T4

    classDef blue fill:#0078D4,stroke:#333,color:#fff
    classDef purple fill:#5E2750,stroke:#333,color:#fff
    classDef green fill:#107C10,stroke:#333,color:#fff
    classDef orange fill:#FF8C00,stroke:#333,color:#24292f
    class S1,S2,S3,S4 blue
    class K purple
    class T1,T2,T3,T4 green
    class X orange
```

**How to read it.** An agent is a service principal whose sign-ins carry an agent type in the `Agent` column. The ids of those agents are the keys the workbook uses to find them in `AuditLogs` and `MicrosoftGraphActivityLogs`. An agent that never signs in has no keys, so it must be added by hand in the **Extra ids** parameter. An agent user is a different case: it is the agent's own user account, its sign-ins are in `AADNonInteractiveUserSignInLogs`, and only the **Agent users** tab reads them.

### What each tab shows

| Tab | Panel | Source | Question it answers |
|---|---|---|---|
| Inventory | Agents by type, sign-ins per day | Sign-in logs | How many agent identities and blueprint principals are active, and when |
| Inventory | Agent identities and blueprint principals that signed in | Sign-in logs | Per agent: blueprint app id, first and last sign-in, IPs, countries, resources, Conditional Access outcome |
| Inventory | Agents with no sign-in in the selected range | Sign-in logs | Which agents seen in the last 90 days went quiet |
| Inventory | Objects created by an agent blueprint | `AuditLogs` | Which agent identities a blueprint created, and when |
| Privileges | Roles and scopes the agent tokens carried on Microsoft Graph | `MicrosoftGraphActivityLogs` | What each agent token could do and what it called, including permissions inherited from the blueprint, which only appear in the token claims at runtime |
| Privileges | Role assignments, app roles and consents involving agent objects | `AuditLogs` | Which roles, app roles, delegated scopes and consents were granted, and by whom |
| Privileges | Credential, owner and sponsor changes on agent objects | `AuditLogs` | Who changed credentials, owners or sponsors on an agent object |
| Privileges | Agent identities creating applications or service principals | `AuditLogs` | Agent spawning: an agent identity creating other identities |
| Sign-in behavior | IP addresses an agent used for the first time | Sign-in logs | A new IP for an agent that had signed in before, or an agent with no history |
| Sign-in behavior | Agents that signed in from more than one country | Sign-in logs | Candidates for impossible travel |
| Sign-in behavior | Conditional Access outcome by resource | Sign-in logs | Which agent sign-ins Conditional Access evaluated |
| Agent users | Agent users that signed in, with their parent agent | `AADNonInteractiveUserSignInLogs` | Per agent user: parent agent identity, first and last sign-in, sign-ins, failed ones, how many an agent requested, IPs, countries, resources |
| Agent users | Conditional Access outcome, by application and resource | `AADNonInteractiveUserSignInLogs` | Which agent user sign-ins Conditional Access evaluated, and how many it blocked |
| Agent users | Conditional Access policy results | `AADNonInteractiveUserSignInLogs` | How many policies returned each result, and on how many sign-ins; sign-ins with no policy list get their own row |
| Agent users | Policies that evaluated the agent user sign-ins | `AADNonInteractiveUserSignInLogs` | Which policy returned which result: the place to check the policy for agent users |
| Agent users | Failed agent user sign-ins, by error code | `AADNonInteractiveUserSignInLogs` | Which errors the failed sign-ins carry, and whether they have a policy list |

The panels follow the same logic as the detections in [detect-agent-identity-abuse](../skills/detect/detect-agent-identity-abuse/SKILL.md) (new IP, spawning, more than one country), [secure-ca-policy-agents](../skills/secure/secure-ca-policy-agents/SKILL.md) (Conditional Access outcome) and Q12 and Q13 of [P03-Access-Anomalies.kql](../KQL-Library/P03-Access-Anomalies.kql) (credential, owner, sponsor, consent and app-role changes). The difference is the source of the agent list: those queries join `AgentsInfo`, which is empty in a workspace without the Defender XDR connector, and the workbook uses the ids of agents that signed in. The **Agent users** tab follows Queries 4 and 5 of [secure-ca-policy-agents](../skills/secure/secure-ca-policy-agents/SKILL.md).

### Requirements

- The workspace receives `AADServicePrincipalSignInLogs` and `AuditLogs` from Entra diagnostic settings. The Privileges tab also needs `MicrosoftGraphActivityLogs`, a high-volume table: check the ingestion cost before enabling it (the validation workspace held about 1.9 million rows in 90 days).
- The **Agent users** tab needs `AADNonInteractiveUserSignInLogs` (the `NonInteractiveUserSignInLogs` category of the Entra diagnostic settings), another high-volume table: on the validation tenant it held 210,849 rows in 30 days, against 1,014 in `AADServicePrincipalSignInLogs`. Check the ingestion cost before enabling it. Without it only that tab fails: the other three do not read the table.
- Read access to the workspace to view it, and a role that can save workbooks (for example Workbook Contributor) to keep a copy.

### Import it

1. Open the workspace in Microsoft Sentinel (or Azure Monitor) and go to **Workbooks**, then **Add workbook** (New).
2. Select **Edit**, then the **Advanced Editor** (`</>`), and the **Gallery Template** tab.
3. Replace the content with the JSON file and select **Apply**, then **Save**, choosing the subscription, resource group and location.
4. Check the **Log Analytics workspace** (it defaults to **Any one**, so pick the right one if you have several), choose a **Time range** (7 to 90 days) and, if you have agents that do not appear in the sign-in logs, type their ids in **Extra ids** (comma separated). The default value is a placeholder that matches nothing.

### Limits

- Only agents that signed in during the last 90 days are listed (and within the retention of the workspace). An agent that never signed in, or that is an ordinary service principal, appears only if you type its id in **Extra ids**.
- A blueprint principal is not an agent: it holds the credentials and creates agent identities. It is listed with its own type.
- The Conditional Access panel is expected to show `notApplied` for sign-ins at the `AAD Token Exchange Endpoint: Public` and for the token a blueprint requests to create identities, because Conditional Access does not apply to them. Judge the policy on sign-ins to a real resource. For agent identities the only control is Block.
- Agent users appear only in the **Agent users** tab. The other three tabs list service principals, and **Extra ids** adds nothing to the Agent users tab. To see audit events about an agent user in the Privileges tab, type its object id in **Extra ids**: the panel of role assignments, app roles and consents and the panel of credential, owner and sponsor changes match any id in that list. This comes from reading the queries, not from a run: no audit event referenced the agent user of the validation tenant in 30 days.
- The Agent users tab selects a sign-in by its token subject (`agentSubjectType` of `agentIDuser`), not by its caller. On the validation tenant most of those sign-ins (5,418 of 6,037) were requested by another application for the agent user and carry an `agentType` of `notAgentic`, so a filter on `agentType` would miss them.
- `AADNonInteractiveUserSignInLogs` repeats rows for the same sign-in (12,777 rows for 6,037 sign-ins on the validation tenant), so the tab counts distinct sign-in ids. A failed sign-in can arrive with no policy list: the policy results panel shows those as `(no policy list)` and the per-policy panel leaves them out.
- The parent of an agent user comes from `agentSubjectParentId`. Its name appears only if that agent identity signed in during the last 90 days; otherwise the panel shows the id with `(not in the service principal sign-in log)`.
- The panels are for review. For alerting use the analytics rules in the skills above.

### Validation

Every query was run against a Sentinel workspace in October 2026 (90 days of data: 1 agent identity, 1 blueprint principal, 9 sign-ins, 1 Microsoft Graph call by the blueprint principal, 32 audit events that reference an agent). Each query ran without errors with the default parameters, with a 7-day range, and with an unrelated service principal in **Extra ids**, and both branches of the first-IP panel (a new IP for an agent with earlier sign-ins, and an agent with no history) returned rows. The workbook was then deployed as a test copy (a `Microsoft.Insights/workbooks` resource with the workspace as its source) and opened in the Azure portal: the three tabs, the parameters and all 12 panels rendered with the same rows as the queries, and the panels without results (dormant agents, more than one country, agent spawning) showed their no-data message. The first version left the workspace parameter unset, so every panel asked for a workspace; it now defaults to **Any one**.

The **Agent users** tab was added in December 2026 and was validated differently. Its five queries ran on December 20, 2026 in Defender advanced hunting, read only, on the validation tenant, with a 30-day and a 7-day range. In 30 days: 1 agent user with 6,037 sign-ins, 22 of them failed with error 700081 and with no policy list; its parent id matched the agent identity that the Inventory tab lists; every sign-in had a Conditional Access status of `notApplied` and none was blocked; 120 policies, with the results `notAppliedAgentIdUsers` (2), `reportOnlyNotAppliedAgentIdUsers` (116) and `notEnabled` (2), each on 6,015 sign-ins. Not verified: the queries were not run directly in the Log Analytics workspace, the tab was not opened in the Azure portal, the 90-day range was not exercised (the route used returns 30 days at most), and no policy was seen applying to an agent user, so the policy panels were only seen with not-applied results. The queries of the other 12 panels did not change.
