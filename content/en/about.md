---
title: "About & contribute"
description: "Who maintains the model, where it comes from, and how to improve it."
aliases: ["/contribute/"]
---

## About

The Workload Operational Model is maintained by the **Red Hat EMEA Launch Team**, a group of technology adoption specialists. Through our daily conversations with customers we see recurring patterns of success, and common pitfalls, in how organisations deliver software. This model shares what we have learned.

Every organisation's path is unique. Treat everything here as inspiration: proposals to discuss, not rules to follow.

## Credits

- The model's structure and this site are adapted from the [Operational Model for Ansible Automation Platform](https://ansible-ops-model.gitlab.io/) by the Red Hat EMEA Ansible Launch Team.
- The workshop tool and Reliance Map are adapted, under Apache-2.0, from the [OMA Workshop Tool](https://github.com/ansible-ops-model/oma-workshop) by the same team.
- The capability areas draw on the [CNCF Secure Software Factory](https://github.com/cncf/tag-security/blob/main/community/assessments/Use-Case-Secure-Software-Factory/secure-software-factory.md) reference architecture.

## Contribute

This model is open source and should be maintained by people with first-hand experience of what works and what does not.


### Via GitHub issues

Missing a capability, disagree with a level, or have a better description? [Open an issue](https://github.com/RH-EMEA-LaunchTeam/workload-ops-model/issues).

### Via pull request

The site is generated with [Hugo](https://gohugo.io/). **All capabilities live in one file:** [`data/capabilities.yaml`](https://github.com/RH-EMEA-LaunchTeam/workload-ops-model/blob/main/data/capabilities.yaml). The overview, the perspective, area and level pages **and the workshop tool** are all generated from it. (Adding a whole new area also needs a small page in `content/en/model/areas/`.)

To add or move a capability, edit its entry in `sections`, then add its `id` to at least one domain under `perspectives` (the build fails otherwise):

```yaml
- id: artifact-signing    # stable, never change it: workshop sessions are keyed by it
  name: Artifact Signing
  level: operationalised  # minimum | operationalised | advanced
  readiness: true       # optional: part of the readiness threshold
  desc: Every artifact and image is signed at build time.
  prompts:              # three open questions for facilitators (workshop tool)
    - "Are artifacts and images signed at build time?"
    - "Who manages the signing keys, and what happens if a key is compromised?"
    - "Is anything checking those signatures before deployment?"
```

Guidelines:

* **Capabilities, not tools.** No product or vendor names. Open standards (SBOM, SLSA, SPDX, CycloneDX) are fine.
* Keep descriptions to one or two sentences.
* Explain in the pull request why a capability belongs at its level, ideally with a field example.

Narrative text lives in the `.md` files in `content/en/`: `model/` for the model, `guide/` for the facilitator guide. The workshop tool code lives in `static/workshop/` (see `UPSTREAM.md` there before changing it).

### Preview locally

```shell
hugo mod get -u github.com/adityatelange/hugo-PaperMod
hugo server
```
