---
title: "1. Before: organisational context"
description: "Short intake questions to frame the conversation."
weight: 2
aliases: ["/org-context/"]
---

Ask these before diving into capabilities. They show which parts of the model matter most and how much standardisation pays off.

## Size and shape

* How many **developers** build software for the organisation, including partners and suppliers?
* How many **applications** are actively developed? How many are in maintenance only?
* Which **languages and frameworks** are supported?
* How **centralised is the build**? One shared pipeline platform, or one per team?

## Ownership

* Do you have direct say over the **code** you run, or is some of it delivered by partners as finished images or packages?
* Do you have direct say over the **platform** it runs on?
* Is there a team that owns the delivery platform as a product?

## Speed and risk today

* How long does a one-line change take to reach production? (> 3 months · < 1 month · < 1 week · < 1 day)
* When a critical vulnerability is announced, how long until the fix is live everywhere?
* How many manual approvals or checks does a change pass through?

## Regulation and compliance

* Which regulations apply (e.g. EU DORA, NIS2, CRA, sector-specific rules)?
* Are SBOMs or provenance evidence already required by customers or regulators?
* How much effort goes into producing audit evidence each year?
