---
name: discover-purview-dspm-ai
version: "1.0"
pillar: discover
subdomain: ms-purview
description: >-
  Activates and configures Purview DSPM for AI to map agent interactions
  with sensitive data in Microsoft 365, generating visibility into what
  data agents access and what exposure risks exist before scaling.
tags: [discover, purview, dspm, ai-hub, data-classification, oversharing]
atlas_techniques: [AML.T0036, AML.T0057]
d3fend_techniques: [D3-DI, D3-AM]
nist_ai_rmf: [GOVERN-1.1, MAP-1.1, MEASURE-2.10]
nist_csf: [ID.AM-05, ID.RA-01]
ms_license: [Microsoft 365 E5, Microsoft 365 E5 Compliance]
ms_roles: [Compliance Administrator, Security Reader]
effort_hours: 2
---

## When to use

- As a first step before enabling SharePoint retrieval on any agent
- When oversharing is suspected in existing agent knowledge sources
- In periodic audits of data exposure accessed by agents
- After deploying a new agent, to validate it does not index unexpected sensitive data

## Prerequisites

- Active M365 E5 or M365 E5 Compliance license in the tenant
- Compliance Administrator role
- At least one active Copilot Studio or Microsoft Foundry agent in the tenant
- Access to the Microsoft Purview portal: purview.microsoft.com

```mermaid
flowchart TB
    subgraph PORTAL["Purview portal"]
        ACT["Step 1: enable DSPM for AI<br/>needs Copilot or Copilot Studio data"]
        DASH["Step 2: exposure dashboard<br/>sensitive data accessed, overshared content,<br/>unlabeled files, users with sensitive data"]
    end
    subgraph SENT["Sentinel workspace"]
        OA["OfficeActivity<br/>FileAccessed, FileDownloaded<br/>agent traffic is a UserAgent guess"]
        MP["MicrosoftPurviewInformationProtection<br/>label events: changes, not the current label"]
        Q3["Step 3: at-risk site query<br/>RiskScore = unlabeled accesses / total accesses"]
        Q4["Step 4: NOT VERIFIED<br/>not runnable as written, design sketch"]
        OUT["Sites ranked by RiskScore<br/>above 50: document the site<br/>above 70: remediate before enabling<br/>retrieval on new agents"]
    end
    subgraph XDR["Defender Advanced Hunting"]
        AI["AgentsInfo<br/>DeclaredDataSources: what an agent<br/>is set up to read, not what it read"]
        Q5["Step 5: agents that declare<br/>a site flagged in Step 3"]
    end
    ACT --> DASH
    OA -->|"file access"| Q3
    MP -->|"labeled objects (left join)"| Q3
    MP -.->|"reads columns it does not have"| Q4
    Q3 --> OUT
    OUT -->|"paste the Site_Url values"| Q5
    AI --> Q5
    DASH ~~~ OA
    DASH ~~~ MP
    classDef blue fill:#0078D4,stroke:#333,color:#fff
    classDef purple fill:#5E2750,stroke:#333,color:#fff
    classDef green fill:#107C10,stroke:#333,color:#fff
    classDef orange fill:#FF8C00,stroke:#333,color:#24292f
    class ACT,Q3,Q5 purple
    class DASH,OA,MP,AI blue
    class Q4 orange
    class OUT green
```

**How to read it.** The Purview portal group holds the dashboard, the Sentinel group holds the Step 3 and Step 4 queries, and the Advanced Hunting group holds Step 5. Step 3 joins file access in OfficeActivity with label events and ranks the sites by RiskScore. Step 4 is marked NOT VERIFIED because it reads columns that the table does not have, so confirm your tenant before relying on it. Step 5 takes the sites that Step 3 flags and lists the agents that are set up to read them.

## Workflow

### Step 1 — Activate DSPM for AI in Purview

1. Go to **Microsoft Purview** → **Solutions** → **DSPM** (the current version; the previous one is listed separately as **DSPM for AI (classic)**), then **Actions** → **Setup tasks**
2. Enable AI interaction scanning (requires the tenant to have M365 Copilot or Copilot Studio data)
3. Wait for initial ingestion (can take up to 24h for tenants with extensive history)

### Step 2 — Review the exposure dashboard

In DSPM, use **Discover** → **Apps and agents** (for Agent 365 agents use **AI observability** instead) and **Discover** → **Data risk assessments** to identify:

| Metric | What it indicates |
|---------|------------|
| Sensitive data accessed by AI | Volume of sensitive data the agents have retrieved |
| Overshared content | Files accessible to agents that should be restricted |
| Unlabeled files in AI scope | Files without a sensitivity label in the agent corpus |
| Users interacting with sensitive data via AI | People accessing sensitive data through prompts |

### Step 3 — Export the at-risk site inventory

> **Column names, validated on a Sentinel workspace (October 2026).** `MicrosoftPurviewInformationProtection` has no `Activity`, `UserAgent`, `SiteUrl` or `LabelId` column: it holds label events. File access is in `OfficeActivity` (`Operation`, `OfficeObjectId`, `Site_Url`, `UserAgent`). Agent traffic is guessed from `UserAgent` (no rows on the validation tenant) and label events record changes, not the current label.

```kql
let LabelLookback = 90d;
let LabeledObjects = MicrosoftPurviewInformationProtection
    | where TimeGenerated > ago(LabelLookback)
    | where Operation in ("FileSensitivityLabelApplied", "SensitivityLabelApplied")
    | distinct ObjectId;
OfficeActivity
| where TimeGenerated > ago(30d)
| where RecordType == "SharePointFileOperation"
    and Operation in ("FileAccessed", "FileDownloaded")
| where UserAgent has_any ("copilot", "agent", "assistant", "bot")
| join kind=leftouter LabeledObjects on $left.OfficeObjectId == $right.ObjectId
| summarize
    TotalAccesses = count(),
    UnlabeledAccesses = countif(isempty(ObjectId)),
    LastAccess = max(TimeGenerated)
    by Site_Url, OfficeObjectId
| extend RiskScore = round(toreal(UnlabeledAccesses) / TotalAccesses * 100, 1)
| sort by RiskScore desc
| project Site_Url, TotalAccesses, UnlabeledAccesses, RiskScore, LastAccess
```

### Step 4 — Identify the most frequent sensitive data types

> **Not verified, and not runnable as written.** `MicrosoftPurviewInformationProtection` has no `Activity` or `ApplicationId` column (validated on a Sentinel workspace, October 2026), and that table held no DLP events and no `AIInteractions` workload there. DLP rule matches that exist are in `OfficeActivity` (`ComplianceDLP*`). Confirm where DLP for AI interactions lands in your tenant before using this query.

```kql
MicrosoftPurviewInformationProtection
| where TimeGenerated > ago(30d)
| where Activity == "DLPRuleMatch"
    and Workload == "AIInteractions"
| extend SensitiveType = tostring(SensitiveInfoTypeData[0].SensitiveInfoTypeName)
| summarize
    Matches = count(),
    AffectedUsers = dcount(UserId),
    AffectedAgents = dcount(tostring(ApplicationId))
    by SensitiveType
| sort by Matches desc
```

### Step 5 — Correlate with the agent inventory

> **Runs in Advanced Hunting (December 2026).** The earlier version joined `AgentsInfo` to `MicrosoftPurviewInformationProtection` on an agent id and read `Activity`, `LabelId` and `ApplicationId` from it. That table has none of those columns, carries no agent id, and `AgentsInfo` had no rows in the Sentinel workspace, so a per-agent count of unlabeled accesses cannot be built from these tables: file events in `CloudAppEvents` carry neither an agent id nor a sensitivity label either. This version matches what an agent is configured to read against the sites that Step 3 flags. `DeclaredDataSources` is what the agent is set up to use (Learn: the data repositories and knowledge sources the agent can access), not an access history: a declared site may never have been read, and content outside the declared sources is not covered by this query. Paste the `Site_Url` values with a `RiskScore` above 50 from Step 3 into `AtRiskSites`. The query compiled and ran against a tenant, but it returned no rows there because none of its agents declares a SharePoint source; the site matching was checked on sample URLs (a site and its sub-paths match, `FinanceArchive` does not match `Finance`).

```kql
// Replace the example with the Site_Url values that have a RiskScore above 50 in Step 3.
let AtRiskSites = dynamic(["https://contoso.sharepoint.com/sites/Finance"]);
AgentsInfo
| where Timestamp > ago(30d)
| summarize arg_max(Timestamp, *) by AgentId
| mv-expand DataSource = DeclaredDataSources
| extend DataSource = tostring(DataSource)
| where DataSource has "sharepoint.com"
| extend OnAtRiskSite = DataSource has_any (AtRiskSites)
| summarize
    DeclaredSharePointSources = make_set(DataSource),
    AtRiskSources = countif(OnAtRiskSite)
    by AgentId, Name, Platform, LifecycleStatus
| sort by AtRiskSources desc, Name asc
```

## Verification

- [ ] DSPM for AI enabled and showing data in the dashboard
- [ ] List of SharePoint sites with risk > 50% (RiskScore) documented
- [ ] Top 5 sensitive data types accessed by agents identified
- [ ] Agents with `AtRiskSources` above 0 reviewed: remove the source from the agent, or fix the site's labels and permissions first
- [ ] Result incorporated into the Discover pillar's agent inventory

## Implementation notes

- DSPM for AI requires that Copilot or agent interactions have already occurred — it does not generate retroactive data; the first results appear 24-48h after activation
- Learn no longer labels DSPM as preview (the previous versions are DSPM for AI (classic) and DSPM (classic)); only parts of it are, such as Dynamic agent risk on the AI observability page. Start from Setup tasks to see what your tenant has turned on
- Combine with `discover-inventory-agents-copilot-studio` to correlate data exposure against the agent inventory
- Prioritize remediating sites with `RiskScore > 70` before enabling retrieval on new agents
