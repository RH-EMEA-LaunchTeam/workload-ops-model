---
title: "Operationalised"
description: "A trusted, standardised supply chain."
weight: 2
aliases: ["/twozero/", "/model/levels/twozero/"]
---

**Target lead time: {{< wom "leadtime" "operationalised" >}}.** {{< wom "summary" "operationalised" >}}

Once the basics work, the focus moves to **trust and standardisation**. Every artifact gets an SBOM and a signature, dependencies are pinned and refreshed automatically, and security rules become code. Developers consume golden paths and managed pipelines instead of building their own. This investment pays off in maintenance effort and in onboarding speed.

Reaching Operationalised in the Build and Artifact Security columns means reaching the ★ **readiness threshold**.

This level contains {{< wom "count" "operationalised" >}} capabilities.

## Capabilities

{{< capability-list level="operationalised" >}}

## Typical blockers at this stage

* Every team maintains its own pipeline, so security controls are inconsistent.
* SBOMs are generated but not stored or queried.
* Manual approval is still required even when all automated gates pass.
