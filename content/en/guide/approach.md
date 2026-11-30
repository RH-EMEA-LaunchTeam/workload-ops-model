---
title: "Approach"
description: "Start from the customer's problem, not the questionnaire."
weight: 1
aliases: ["/how-to-use/"]
---

Most organisations come to us with **one problem they want solved**. Examples: "our pipelines are slow", "auditors want SBOMs", "patching takes us two months". A full-day discovery session that ignores that problem loses them. So the model is used as a **map and a checklist**, not as a script.

## A typical flow

1. **Understand the context (15 minutes).** Use the [organisational context questions]({{< relref "before" >}}) to learn the size and shape of the organisation: number of developers, applications and languages, how centralised builds are, and which regulations apply.
2. **Locate the pain point on the map.** Find the column in the [overview]({{< relref "/" >}}) where the problem lives, and start the conversation there.
3. **Walk the neighbouring columns.** Problems rarely stay in one box. A slow patch process touches dependency management, build pipelines, promotion and change approval. Follow the path of a change left and right of the pain point.
4. **Benchmark.** Use the [workshop tool]({{< url "workshop/" >}}) to tag what is in place, planned or at risk. Each capability has discussion prompts to guide the conversation. Pay attention to the ★ readiness threshold.
5. **Prioritise and plan.** Order the gap in the tool, then sequence it by dependency in the [Reliance Map]({{< url "workshop/reliance-map/" >}}). Agree on the next three to five capabilities and plan follow-ups. See [After the workshop]({{< relref "after" >}}).

## Format

Whether this happens in one day, in four two-hour sessions, or across several existing conversations is an implementation detail. What matters is that every team member uses the **same map and the same definition of "good"**.

## Tips

* Lead with the outcome (lead time, exposure window) instead of the capability list.
* Do not try to cover every box. Two well-understood columns beat thirteen skimmed ones.
* People and process blockers (approval boards, manual checks, hand-offs) are often bigger than technical ones. Ask about them explicitly.
* Write down the customer's own words. They make the final report credible.
