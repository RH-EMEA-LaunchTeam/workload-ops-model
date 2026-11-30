---
title: "Metrics"
description: "How to know whether you are getting faster and safer."
---

Capabilities are a means. These metrics show whether they are working, and they are a good way to open a conversation.

## Delivery performance (DORA)

The four key metrics from the DORA research programme (*Accelerate*, Forsgren, Humble & Kim):

| Metric | Question |
|---|---|
| **Lead time for changes** | How long from commit to running in production? |
| **Deployment frequency** | How often do you deploy to production? |
| **Change failure rate** | What share of deployments cause a failure? |
| **Time to restore service** | How long does it take to recover from a failure? |

## Exposure window

**The time between a vulnerability becoming known and the fix running everywhere it is needed.** This is the security view of lead time, and the metric that matters most against fast, automated attackers. Measure it per severity, and compare it with your agreed fix deadlines.

## Mapping to maturity levels

| Level | Lead time | Typical exposure window for a critical CVE |
|---|---|---|
| Baseline | > 3 months | Months |
| MVP | {{< wom "leadtime" "mvp" >}} | Weeks |
| 2.0 | {{< wom "leadtime" "twozero" >}} | Days |
| Advanced | {{< wom "leadtime" "advanced" >}} | Hours |
