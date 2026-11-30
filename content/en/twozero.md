---
title: "2.0"
description: "A trusted, standardised supply chain."
tags: ["twozero"]
---

# Introduction

**Target lead time: {{< wom "leadtime" "twozero" >}}.** {{< wom "summary" "twozero" >}}

Once the basics work, the focus moves to **trust and standardisation**. Every artifact gets an SBOM and a signature, dependencies are pinned and refreshed automatically, and security rules become code. Developers consume golden paths and managed pipelines instead of building their own. This investment pays off in maintenance effort and in onboarding speed.

Reaching 2.0 in the Build and Artifact Security columns means reaching the ★ **readiness threshold**.

This level contains {{< wom "count" "twozero" >}} capabilities.

## Capabilities

{{< capability-list level="twozero" >}}

## Typical blockers at this stage

* Every team maintains its own pipeline, so security controls are inconsistent.
* SBOMs are generated but not stored or queried.
* Manual approval is still required even when all automated gates pass.
