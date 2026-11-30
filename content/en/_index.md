# A Workload Operational Model for secure and fast software delivery

Welcome. This is a good-practice operational model for **delivering software securely and fast**, from source code to production. It is for organisations that want to know where they stand, what "good" looks like, and what to do next.

The model is built on **capabilities, not tools**. It does not prescribe products. It describes what your platform, pipelines, people and processes need to be able to do, and at which level of maturity.

> Nothing gets in unverified. Nothing gets out unattested.

## Why now?

Attackers now find and exploit vulnerabilities in hours, often with AI assistance. Many organisations still need weeks or months to get a fix to production, mostly because of manual hand-offs, approval boards and fragile pipelines rather than technology. The time between a vulnerability becoming known and your fix being live is your **exposure window**. Shrinking it is the main goal of this model, and it delivers faster features as a side effect.

## The model at a glance

The model follows the path of a change: from the platform it runs on, through source code, dependencies, build and artifacts, to deployment. Each box is a capability, and its colour shows the maturity level where we typically see it introduced. Hover over a box to read its description.

{{< capability-grid >}}

It is based on the [CNCF Secure Software Factory](https://github.com/cncf/tag-security/blob/main/community/assessments/Use-Case-Secure-Software-Factory/secure-software-factory.md) reference, extended with developer-experience, people and process capabilities from our own field experience.

### Overarching principles

{{< principles >}}

## Three maturity levels

The model is split into three levels. Each one is tied to an outcome: how long a change, including a security fix, takes to reach production. Your organisation will most likely be a mix of levels, and that is fine.

### 1. Minimal Viable Product (MVP): lead time {{< wom "leadtime" "mvp" >}}

{{< wom "summary" "mvp" >}} Builds are automated, artifacts are stored centrally and scanned, secrets are out of git, and there is a known, fast path to patch.

[Read more here.](mvp/)

### 2. Two point zero (2.0): lead time {{< wom "leadtime" "twozero" >}}

{{< wom "summary" "twozero" >}} SBOMs, signing, pinned dependencies, policy as code, GitOps promotion and golden paths take the manual work out of secure delivery.

[Read more here.](twozero/)

### 3. Advanced: lead time {{< wom "leadtime" "advanced" >}}

{{< wom "summary" "advanced" >}} Hermetic builds, provenance verification at admission, progressive delivery and continuous compliance evidence.

[Read more here.](advanced/)

### ★ The readiness threshold

Capabilities marked with ★ make up the **readiness threshold**. This is the minimum foundation an organisation needs before more advanced, accelerated or AI-assisted delivery approaches start to pay off. In short, the build pipeline and artifact security columns should be at 2.0. If they are not, that gap is the first thing to close.

## How to use the model

The model is **not** a mandatory full-day questionnaire. Most conversations start with one concrete problem, and we start there too. [See how to use the model](how-to-use/), or [run a workshop](run-a-workshop/) with the interactive tool.

## Contribute to the model!

This model is open source and maintained by people with first-hand experience of what works and what does not. [Find out how to contribute.](contribute/)

## About us

This initiative is maintained by the Red Hat EMEA Launch Team, a group of technology adoption specialists. It is a sibling of the [Operational Model for Ansible Automation Platform](https://ansible-ops-model.gitlab.io/) created by the EMEA Ansible Launch Team, whose structure and site this project gratefully reuses.

Every organisation's path is unique. Treat everything here as inspiration: proposals to discuss, not rules to follow.
