# Technical Recruiting Partner

**An AI-powered workflow for technical sourcing, candidate verification, outreach preparation, and recruiting operations.**

Technical recruiting often starts with a job title, even when the right candidates describe their work differently. I built Technical Recruiting Partner to turn a hiring brief into a search plan and a shortlist backed by public evidence, so recruiters can explain why each person may fit the role.

## AI Recruiting Workflow

Start with a job description, hiring requirements, or a Boolean search query. The recruiter confirms the brief and search strategy, selects candidates, and reviews the drafts before sending.

```mermaid
flowchart TD
    input(["Job description, hiring requirements, or Boolean query"])
    brief["01 · Talent Search Brief"]
    strategy["02 · Sourcing Strategy"]
    leads["03 · Verified Leads"]
    outreach["04 · Personalized Outreach"]
    tracking["05 · Cumulative Tracking"]
    sync["06 · Daily Record Sync"]

    input --> brief
    brief -->|Confirm the brief| strategy
    strategy -->|Confirm the search direction| leads
    leads -->|Select candidates| outreach
    outreach -->|Recruiter reviews and sends| tracking
    tracking -->|Authorized daily sync| sync
    sync -.->|Refresh the same tracker| tracking

    classDef stage fill:#102635,stroke:#438c91,color:#f2fbfc,stroke-width:1.5px;
    class brief,strategy,leads,outreach,tracking,sync stage;
```

| Stage | What happens |
| --- | --- |
| **01 · Talent Search Brief** | Analyze the role and define a target profile. Separate must-haves from preferences. |
| **02 · Sourcing Strategy** | Identify target companies and teams, adjacent titles, public sources, and search queries. |
| **03 · Verified Leads** | Find, verify, and prioritize candidates using attributable public evidence. Flag gaps for review. |
| **04 · Personalized Outreach** | Prepare individual Outlook drafts for recruiter-selected candidates, grounded in verified work. |
| **05 · Cumulative Tracking** | Maintain one Excel tracker across roles for drafts, outreach, replies, and follow-up status. |
| **06 · Daily Record Sync** | Reconcile authorized email activity and recruiting status, then update the same tracker. |

Drafts and confirmed sends are recorded separately. Daily sync updates recruiting records.

## Example

For a hypothetical LLVM backend role, searching by title alone might miss a performance engineer. Public contributions to LLVM code generation give the recruiter a concrete reason to review that person’s fit.

[See the portfolio case study →](https://github.com/Echoxu101/Echoxu101/blob/main/projects/technical-recruiting-partner.md)
