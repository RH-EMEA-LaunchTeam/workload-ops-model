# Workload Operational Model

A capability-based, **tool-agnostic** operational model for delivering software securely and fast, from source code to production. It is organised in three maturity levels (Minimum, Operationalised, Advanced) across platform, supply chain, deployment, people and process.

Rendered site: https://rh-emea-launchteam.github.io/workload-ops-model/

Maintained by the Red Hat EMEA Launch Team.

## Credits

This project is a fork of the [Operational Model for Ansible Automation Platform](https://gitlab.com/ansible-ops-model/ansible-ops-model.gitlab.io) by the Red Hat EMEA Ansible Launch Team, whose structure and site we gratefully reuse. Its git history is preserved here.

The workshop tool and Reliance Map in `static/workshop/` are adapted from the [OMA Workshop Tool](https://github.com/ansible-ops-model/oma-workshop) by the Red Hat EMEA Ansible Launch Team, licensed under Apache-2.0. See `static/workshop/LICENSE`, `NOTICE` and `UPSTREAM.md`.

The capability grid draws on the [CNCF Secure Software Factory](https://github.com/cncf/tag-security/blob/main/community/assessments/Use-Case-Secure-Software-Factory/secure-software-factory.md) reference architecture.

## How the site works

| Path | What |
|---|---|
| `data/capabilities.yaml` | **Single source of truth.** Every capability (id, level, description, prompts), the full-model layout and the perspectives |
| `layouts/shortcodes/capability-grid.html` | Overview grid generated from the data file, with a tab per perspective |
| `layouts/shortcodes/perspective*.html` | Perspective pages and the stacked overview of all four perspectives |
| `layouts/_partials/wom-validate.html` | Build-time checks: unique ids, every perspective id exists, every capability is in a perspective |
| `layouts/_partials/workshop-data.html` | Generates `/workshop/data.yaml` for the workshop tool from the data file |
| `static/workshop/` | Workshop tool + Reliance Map (adapted from OMA Workshop Tool, Apache-2.0; see `UPSTREAM.md`) |
| `layouts/shortcodes/capability-list.html` | Per-level capability lists (Minimum / Operationalised / Advanced pages) |
| `content/en/model/` | The model: how it works, by perspective, by level, by area (rendered from the data file) |
| `content/en/guide/` | Facilitator guide: approach, before, during, after |
| `layouts/home.html`, `layouts/section.html` | Home page and section (chapter list) templates |
| `.github/workflows/hugo.yml` | Builds on PRs and deploys to GitHub Pages on `main` |

## Assessment file

**Export → Assessment file** in the workshop tool saves a session as JSON: engagement details plus one record per capability, keyed by the capability `id` from `data/capabilities.yaml`.

```json
{
  "format": "wom-assessment",
  "schemaVersion": 2,
  "engagement": { "customer": "Example", "date": "2026-12-17" },
  "capabilities": {
    "hermetic-builds": {
      "name": "Hermetic Builds",
      "status": "planned",
      "note": "Pilot in one team next quarter.",
      "evidence": [{ "text": "Builds still fetch from the internet.", "ref": "kick-off" }],
      "source": "facilitator",
      "updated": "2026-12-17T10:30:00Z"
    }
  }
}
```

Statuses: `have`, `planned`, `risk`, `not-considered`, `not-relevant`. Loading a file into a session that already has data asks whether to **merge** (the newer status wins; notes, evidence and teams are combined) or **replace**. Records whose `source` is not `facilitator` are shown with a dashed outline until someone confirms or changes them. The full schema is in [`static/workshop/assessment.schema.json`](static/workshop/assessment.schema.json). Older session exports and snapshots still load.

## Building locally

1. Install [Hugo](https://gohugo.io/installation/) (extended) and [Go](https://go.dev/doc/install).
2. Fetch the theme (PaperMod, as a Hugo module):

   ```shell
   hugo mod get -u github.com/adityatelange/hugo-PaperMod
   ```

3. Preview with `hugo server` and open http://localhost:1313/workload-ops-model/

## Contributing

See the [contributing page](https://rh-emea-launchteam.github.io/workload-ops-model/contribute/). In short: open an issue or a PR, edit `data/capabilities.yaml`, and keep it **capabilities, not products**.
