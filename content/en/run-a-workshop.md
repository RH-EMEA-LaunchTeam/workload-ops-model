---
title: "Run a workshop"
description: "Benchmark, prioritise and plan with the interactive workshop tool."
ShowToc: false
---

The **WOM Workshop Tool** is an interactive tree of every capability in the model. It is designed for facilitated sessions: share your screen and walk through it with the customer.

<p><a class="wom-cta" href="../workshop/" target="_blank">Open the Workshop Tool →</a></p>

## What it does

* **Two views.** A **grid** with the same layout as the model overview, or a **tree**. Card colours always show the maturity level, and tags appear as small badges, so the picture stays readable as you go.
* **Guidance for every capability.** Click a capability to open it in the side panel, which shows its description and **three discussion prompts**, so you can run a session outside your own speciality.
* **Tag and take notes.** Tag each capability as *Have this*, *Planned*, *Risk*, *Not considered* or *Not relevant*, and capture the customer's own words in a note. Walk the whole model with the keyboard (↓ for the next capability, 1–5 to tag). A progress bar shows how much has been discussed.
* **Custom topics.** Add organisation-specific capabilities that are not in the base model.
* **Snapshots.** Download named JSON snapshots and drag them back in to continue in a follow-up session. You can also compare two sessions.
* **Prioritise and export.** The *Prioritise* tab lists the gaps. Drag them into order, then export as CSV, JSON, text, draw.io, a Miro import or a print view, ready for the engagement report.

Everything stays in your browser (local storage and downloaded files). Nothing is sent to a server.

## Then plan: Reliance Map

Once the gap is prioritised, open the **[Reliance Map](../workshop/reliance-map/)** and import the workshop snapshot. Draw the hard, soft and parallel dependencies between items to turn the list into a realistic, sequenced roadmap. MVP, 2.0 and Advanced map to *In scope*, *Stretch* and *Out of scope*. See the [Reliance Mapping practice guide](../workshop/reliance-map/guide.html).

## Suggested flow

1. Fill in the [organisational context](../org-context/) questions.
2. Start at the column where the customer's pain point lives, then follow the path of a change left and right.
3. Aim to tag every capability by the end, possibly across several sessions. Pay attention to the ★ readiness threshold capabilities.
4. Prioritise, export, and plan with the Reliance Map.

## Offline use

The tool needs to be served over HTTP. To run it without the hosted site, build the site locally (`hugo server`) and open `/workload-ops-model/workshop/`. It loads two small libraries (d3, js-yaml) from a CDN on first use.

<small>The workshop tool and Reliance Map are adapted, under Apache-2.0, from the [OMA Workshop Tool](https://github.com/ansible-ops-model/oma-workshop) by the Red Hat EMEA Ansible Launch Team.</small>
