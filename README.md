# CEO Operating Dashboard — tech-enabled services

A single-file management operating system for the CEO of a tech-enabled services company. Open `index.html` in any browser — no build, no server, no dependencies to install (Chart.js is inlined).

**Live:** https://moeljartin.github.io/ceo-operating-dashboard/

> All figures, names, initiatives and escalations are **fictional and illustrative**. This is a framework demo, not company data.

## The company it models

"Meridian" — roughly $187M run-rate revenue across three P&Ls with deliberately different margin profiles, because the whole point is that a blended number hides the story:

| Segment | Share of revenue | Gross margin |
|---|---|---|
| Platform subscription (SaaS) | ~$60M | ~84% |
| Clinical services delivery | ~$92M | ~39% |
| Fee-for-service collections | ~$35M | ~55% |

## Three screens

**Operating Dashboard** — the numbers, arranged as a cascade from slowest to fastest signal:

- *FY26 Guidance Tracker* (lagging, quarterly) — actuals against guided ranges
- *Growth Engine* (leading, weekly) — ARR movement, churn, NRR, CAC payback
- *Delivery Economics & Quality* (lagging, month-end close) — cohort cost ratios and delivery load
- *Platform, Service & Revenue Cycle Ops* (leading, weekly) — SLA table tagged by domain

**Priorities & Decisions** — force-ranked initiatives, decisions awaiting the CEO, and escalations. Items arrive by BLUF-format email (parsed on receipt) or manual entry. Drag to re-rank; promote any item onto a meeting agenda.

**Operating Cadence** — the meeting rhythm itself: daily huddle, weekly ops review, monthly business review, quarterly board cycle. Each forum has a standing agenda plus whatever got promoted from the queue.

## Design principles

**Every direct metric is paired with a balancing metric.** Growth is shown with churn and CAC payback. Delivery cost is shown with SLA attainment and CSAT. Collections speed is shown with denial rate. A number that can only move one direction without consequence is a number someone will game.

**Leading vs. lagging is labeled, not assumed.** ARR is real-time; cohort gross margin lands at month-end close; FFS collections complete ~60 days in arrears. Badges mark which is which so nobody argues about a number that isn't in yet.

**Cohort splits over averages.** First-year accounts run ~1,160 bps hotter on delivery cost than mature ones. The blended line shows none of that. The YoY dumbbell charts plot current year against the same month a year earlier so seasonality can't masquerade as progress.

**Decisions arrive with a recommendation.** Every item in the decision queue carries options and a recommended one. Open questions are not decisions.

**Owners get nudged; the CEO doesn't nag.** Weekly BLUF refresh requests auto-queue for active items. Anything blocked or waiting on a CEO decision is skipped automatically — never chase someone who is waiting on you.

## BLUF email format

The intake parser expects:

```
[INITIATIVE | DECISION | ESCALATION] [Sev 1-3] Problem-first title
From: Owner Name (Role)
Status: Active | Blocked | Waiting on CEO
Due: 2026-09-15
Metrics: clean_claim, days_ar
Bottom line: One paragraph. The problem, first.
Background: ...
Ask: ...
Timeline: ...
```

Anything after `Bottom line:` becomes the expandable drilldown. If `Due:` is omitted, the parser pulls the first date it finds in `Timeline:`. Metric keys are listed in the item drilldowns and map to the chips shown on each card.

## State

Queue state persists to `localStorage` under `ceoops_tes_v1`. **Reset demo** restores the seeded scenario.

## Adapting it

The data lives in plain objects at the top of the `<script>` block: `D` (time series), `GUIDANCE`, `GROWTH`, `QUALITY`, `OPS`, `EXCEPTIONS`, `METRICS`, `FORUMS`, and `SEED` (the initiative/decision/escalation queue). Swap those and the rest follows.
