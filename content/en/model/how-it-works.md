---
title: "How it works"
description: "Why speed matters for security, how the model is structured, and how progress is measured."
weight: 1
aliases: ["/metrics/"]
---

## Why speed is a security topic

Attackers now find and exploit vulnerabilities in hours, often with AI assistance. Many organisations still need weeks or months to get a fix to production. The cause is usually manual hand-offs, approval boards and fragile pipelines rather than technology.

The time between a vulnerability becoming known and your fix running everywhere is your **exposure window**. Shrinking it is the main goal of this model, and faster feature delivery comes as a side effect.

## How the model is structured

The model has three dimensions: areas, perspectives and maturity levels.

**Areas** follow the path of a change from left to right: the platform it runs on, the supply chain before and during the build, deployment, and the people and processes around it.

| Area | What it covers |
|---|---|
| [Infra & Platform Foundations]({{< relref "areas/foundations" >}}) | The platform everything runs on |
| [Developer Experience]({{< relref "areas/devex" >}}) | Making the secure path the easy path for developers |
| [Software Supply Chain (Pre-Build)]({{< relref "areas/prebuild" >}}) | Dependencies and source going into the build |
| [Software Supply Chain Core (Build)]({{< relref "areas/build" >}}) | The build and the artifacts it produces |
| [Software Deployment (Post-Build)]({{< relref "areas/postbuild" >}}) | Getting artifacts to production and proving compliance |
| [People & Process]({{< relref "areas/people" >}}) | Ownership, metrics, feedback and change processes |

**Perspectives** slice the same capabilities by concern rather than by position in the flow. Each one has its own domains and suits a different audience, and a capability can belong to several. Pick the perspectives that match the people in the room; everything else stays in the model and can be brought in later.

| Perspective | Flow | Builds confidence in |
|---|---|---|
| [Organisational Governance]({{< relref "perspectives/governance" >}}) | Strategy · Risk · Policy · Accountability | Decisions |
| [Software Supply Chain Security]({{< relref "perspectives/supplychain" >}}) | Dependency trust → Build trust → Runtime trust | The software |
| [Application Delivery]({{< relref "perspectives/delivery" >}}) | Develop → Build → Test → Release → Operate | Delivery |
| [Platform Reliability]({{< relref "perspectives/reliability" >}}) | Provision → Configure → Observe → Sustain | The platform |

**Maturity levels** describe how far an organisation has come. Each level is tied to an outcome: how long a change, including a security fix, takes to reach production.

| Level | Lead time | In short |
|---|---|---|
| Baseline | > 3 months | Manual, fragile, person-dependent |
| [Minimum]({{< relref "levels/minimum" >}}) | {{< wom "leadtime" "minimum" >}} | {{< wom "summary" "minimum" >}} |
| [Operationalised]({{< relref "levels/operationalised" >}}) | {{< wom "leadtime" "operationalised" >}} | {{< wom "summary" "operationalised" >}} |
| [Advanced]({{< relref "levels/advanced" >}}) | {{< wom "leadtime" "advanced" >}} | {{< wom "summary" "advanced" >}} |

Most organisations are a mix of levels, and that is fine. The model shows what to aim for next, not a score.

**Pillars.** Every capability is also either about **People**, **Process** or **Technology**. Looking at how far each pillar has come often reveals the real blocker. Modern tooling held back by manual approvals and siloed ownership delivers little; a collaborative culture without the technical means to verify what it ships is exposed. When the pillars are out of balance, that imbalance is itself a finding.

## The readiness threshold ★

Capabilities marked ★ make up the **readiness threshold**. This is the minimum foundation an organisation needs before more advanced, accelerated or AI-assisted delivery approaches start to pay off. In short, the build pipeline and artifact security capabilities should be at Operationalised. If they are not, that gap is the first thing to close.

## What good looks like: a critical vulnerability

A critical vulnerability is announced in a library used across many applications. In a mature organisation, no single tool saves the day; the three pillars work together:

| Pillar | What happens |
|---|---|
| **People** | The team that owns each affected application owns the fix, and has the skills and the authority to act within agreed guardrails. Nobody waits for a central team. |
| **Process** | Policy already defines the fix deadline for this severity, the evidence required, and when the change counts as pre-approved. No change board is needed for a standard fix. |
| **Technology** | The software inventory lists every affected application, where it runs and who owns it. A fixed version is available from a trusted source; pipelines rebuild, test, sign and attest; deployment gates verify the evidence; the fix rolls out progressively. |

The result is measured in hours, not weeks: that is the exposure window shrinking.

## Overarching principles

The model is based on the [CNCF Secure Software Factory](https://github.com/cncf/tag-security/blob/main/community/assessments/Use-Case-Secure-Software-Factory/secure-software-factory.md) reference, extended with developer-experience, people and process capabilities from our own field experience. Four principles run through every area:

{{< principles >}}

## Measuring progress

Capabilities are a means. These metrics show whether they are working, and they are a good way to open a conversation.

### Delivery performance (DORA)

The four key metrics from the DORA research programme (*Accelerate*, Forsgren, Humble & Kim):

| Metric | Question |
|---|---|
| **Lead time for changes** | How long from commit to running in production? |
| **Deployment frequency** | How often do you deploy to production? |
| **Change failure rate** | What share of deployments cause a failure? |
| **Time to restore service** | How long does it take to recover from a failure? |

### Exposure window

**The time between a vulnerability becoming known and the fix running everywhere it is needed.** This is the security view of lead time, and the metric that matters most against fast, automated attackers. Measure it per severity, and compare it with your agreed fix deadlines.

| Level | Lead time | Typical exposure window for a critical CVE |
|---|---|---|
| Baseline | > 3 months | Months |
| Minimum | {{< wom "leadtime" "minimum" >}} | Weeks |
| Operationalised | {{< wom "leadtime" "operationalised" >}} | Days |
| Advanced | {{< wom "leadtime" "advanced" >}} | Hours |

### Adoption indicators

Simple ratios that show the capabilities are actually being used, not just installed:

| Indicator | Good direction |
|---|---|
| Applications built from golden paths or managed pipelines | Up |
| Dependencies consumed from approved sources | Up |
| Artifacts with signed provenance | Up |
| Production workloads with a known composition (SBOM) | Up |
| Long-lived credentials used by pipelines and workloads | Down |
| Unverified artifacts admitted to production | Towards zero |
| Time from vulnerability disclosure to knowing which workloads are affected | Down |
| Time to show compliance evidence to an auditor | Down |
