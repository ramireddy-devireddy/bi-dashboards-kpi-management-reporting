# Business Intelligence Dashboards — KPIs and Management Reporting

**Organisation:** UBS Business Solutions
**Role:** Business Data Analyst
**Period:** Jul 2022 – Aug 2024
**Location:** Hyderabad, India
**Stack:** Power BI · Tableau · SQL · Dashboard Development · Data Visualization · KPI Development · KPI Reporting · Executive Reporting · Management Reporting · Stakeholder Reporting · Trend Analysis · Variance Analysis · Root-Cause Analysis

---

## Case Study Snapshot

**Outcome headline:** Definition-first dashboards became the management reporting standard — disputes moved from "your number vs. mine" to decisions.

**Business question:** Why do managers argue about KPI values instead of acting on them, and what makes a dashboard actually get used?

**Recommendation (adopted):** No dashboard without a named business question and a stakeholder-agreed KPI definition; embed trend, variance, and root-cause analysis in the cycle so explanations arrive with the numbers.

**Impact — before / after:**

| Aspect | Before | After |
|--------|--------|-------|
| KPI definitions | Per-request, unshared | Agreed and documented before each build |
| Performance changes | Spotted late, explained ad hoc | Trend/variance views with root-cause follow-up |
| Ad-hoc requests | Disposable spreadsheets | Answered inside the KPI framework; reusable views |

## Executive Summary

The Power BI and Tableau dashboards UBS Business Solutions managers used to follow KPIs, operational performance, and portfolio trends. The operating rule of this project: **every dashboard is tied to a defined business question, and the KPI definition is agreed with stakeholders before the build.** That discipline — definitions first, dashboards second — is why these dashboards were trusted and used for management reporting, and it shaped the trend, variance, and root-cause analysis practice that ran on top of them.

---

## Business Context

- Managers needed a consistent view of KPIs and operational performance, but reporting was assembled per-request, with no shared definitions between teams.
- The same KPI could be computed differently by different people, so management discussions opened with reconciliation instead of decisions.
- Performance changes were spotted late and explained ad hoc — trend and variance analysis happened only when someone thought to ask.
- Ad-hoc requests landed one at a time, each answered from scratch, with nothing reusable left behind.

## Objectives

1. Establish **agreed KPI definitions** with business stakeholders — before building anything.
2. Deliver interactive **Power BI and Tableau dashboards** for KPIs, operational performance, business trends, and management reporting.
3. Embed **trend, variance, and root-cause analysis** into the reporting cycle.
4. Turn ad-hoc requests into **clear recommendations**, not just numbers.
5. Leave behind dashboards managers actually use in recurring management reporting.

## Stakeholders

- **Business managers** — KPI and operational-performance consumers
- **Senior stakeholders** — management reporting and trend reviews
- **Business teams** — requirements providers and KPI definition owners

## End-to-End Workflow

1. **Requirements gathering** — structured conversations with stakeholders: what decision does this dashboard support? What is the exact business question?
2. **KPI definition** — each KPI's formula, grain, and inclusion rules agreed and documented with its business owner before the build started.
3. **Data preparation** — SQL extraction and shaping behind the dashboards; data quality checks, reconciliation, and validation across datasets.
4. **Dashboard build** — interactive Power BI and Tableau dashboards: headline KPIs, trend views, and drill-down to the detail behind a movement.
5. **Analysis layer** — trend analysis (direction over time), variance analysis (actual vs. expected), and root-cause analysis (why it moved) run as part of the cycle, not on request.
6. **Communication** — findings delivered to management as recommendations in plain language, with ad-hoc analysis for specific stakeholder questions.

## Technical Deep-Dive

- **Power BI & Tableau:** parallel fluency in both tools — dashboards built in whichever the audience used; consistent KPI presentation across both.
- **SQL:** the extraction and aggregation layer behind the dashboards, with validation queries reconciling dashboard figures to source data.
- **Dashboard design:** headline KPI → trend → detail structure; every visual answers part of the agreed business question; nothing decorative.
- **Variance analysis practice:** movements beyond agreed thresholds triggered root-cause investigation automatically, so explanations arrived with the numbers, not after them.

## Key Findings

1. **Most reporting disputes are definition disputes.** Agreeing the KPI formula with stakeholders before the build eliminated the majority of "your number vs. my number" arguments — the data had rarely been the problem.
2. **Trend and variance views change the conversation.** Managers who saw movements early, with explanations attached, acted on performance changes instead of debating them after the fact.
3. **Dashboards scoped to a named question get used; general-purpose ones don't.** After the first builds, every dashboard was scoped to a specific business question with a named owner — adoption followed scope.
4. **Ad-hoc analysis compounds when it's structured.** Answering stakeholder questions through the same KPI framework turned one-off requests into reusable views instead of disposable spreadsheets.

## Results & Business Impact

| Outcome | Detail |
|---------|--------|
| Management reporting | KPI, operational-performance, and portfolio-trend dashboards in regular management use |
| KPI consistency | Agreed, documented definitions shared across teams |
| Analysis practice | Trend, variance, and root-cause analysis embedded in the reporting cycle |
| Decision support | Ad-hoc analysis delivered as clear recommendations to management and stakeholders |
| Reporting efficiency | Supported by the automation work in [Project 5](05-reporting-automation-python.md) — turnaround −20% |

## Challenges & How They Were Solved

| Challenge | Solution |
|-----------|----------|
| Conflicting KPI calculations across teams | Definition-first rule: formula agreed and documented before any build |
| Performance changes spotted late | Trend/variance views with thresholds triggering root-cause analysis |
| Low trust in dashboard numbers | Reconciliation and validation of dashboard figures against source data |
| One-off ad-hoc requests leaving nothing reusable | Requests answered inside the KPI framework; useful answers became standing views |

## What This Project Demonstrates

- BI development as a stakeholder discipline: requirements, definitions, and trust — not just tool skills
- Dual-tool fluency: Power BI and Tableau in production management reporting
- Analytical depth behind the dashboards: trend, variance, and root-cause analysis
- Executive communication: complex data translated into clear recommendations for management
- The definition-first method that later scaled to the Cabinetworks BI work ([Project 2](02-operations-bi-dashboards.md))

## Tech Stack

| Area | Technologies |
|------|--------------|
| BI / Visualization | Power BI, Tableau |
| Data layer | SQL |
| Analysis | KPI development, trend analysis, variance analysis, root-cause analysis |

## Key KPIs

| Outcome | Result |
|---------|--------|
| KPI definitions | Agreed & documented before each build |
| Change detection | Trend/variance cycle with root-cause follow-up |
| Management reporting | Dashboards in regular management use |

## Project Structure

```
bi-dashboards-kpi-management-reporting/
├── README.md        ← this case study
└── images/          ← charts and visuals
```

## Visuals

![chart](images/p6_method.png)

![chart](images/p6_variance.png)

## How to Review This Project

This is a production-work case study from UBS Business Solutions. Internal dashboards and data are not published; the repo documents the definition-first method and results, with charts in `images/`.

## Limitations

Dashboard figures ran on internal UBS data; the trend/variance chart illustrates the dashboard pattern with an indexed example.
