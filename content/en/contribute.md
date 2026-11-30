---
title: "Contributing"
description: "How to contribute to the Workload Operational Model"
tags: ["contribution"]
---

# Contribute to the model!

This model is open source and should be maintained by people with first-hand experience of what works and what does not.

## Contributing via GitHub issues

Missing a capability, disagree with a level, or have a better description? [Open an issue](https://github.com/RH-EMEA-LaunchTeam/workload-ops-model/issues).

## Contributing via pull request

The site is generated with [Hugo](https://gohugo.io/). **All capabilities live in one file:** [`data/capabilities.yaml`](https://github.com/RH-EMEA-LaunchTeam/workload-ops-model/blob/main/data/capabilities.yaml). The overview grid, the MVP / 2.0 / Advanced pages **and the workshop tool** are generated from it.

To add or move a capability, edit its entry:

```yaml
- name: Artifact Signing
  level: twozero        # mvp | twozero | advanced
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

Narrative text lives in the `.md` files in `content/en/`. The workshop tool code lives in `static/workshop/` (see `UPSTREAM.md` there before changing it).

## Preview locally

```shell
hugo mod get -u github.com/adityatelange/hugo-PaperMod
hugo server
```
