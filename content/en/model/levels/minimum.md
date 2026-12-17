---
title: "Minimum"
description: "Reproducible, automated basics."
weight: 1
aliases: ["/mvp/", "/model/levels/mvp/"]
---

**Target lead time: {{< wom "leadtime" "minimum" >}}.** {{< wom "summary" "minimum" >}}

Minimum is a common good-practice starting point. It is deliberately small: just enough automation and control to stop depending on manual steps and individual heroes, and to have a known path for getting a security fix to production. Organisations with a lead time of more than three months usually lack several of these capabilities.

This level contains {{< wom "count" "minimum" >}} capabilities. Capabilities marked ★ belong to the readiness threshold.

## Capabilities

{{< capability-list level="minimum" >}}

## Typical blockers at this stage

* Builds or deployments that depend on one person or one machine.
* Change approval boards that review every change, whatever its risk.
* No inventory of what runs where, so "are we affected?" takes days.
