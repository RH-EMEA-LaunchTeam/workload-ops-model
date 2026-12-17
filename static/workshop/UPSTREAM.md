# Vendored: OMA Workshop Tool

This directory is an adapted copy of the **Operational Model for Ansible (OMA) Workshop Tool**
by the Red Hat EMEA Ansible Launch Team.

- Upstream: https://github.com/ansible-ops-model/oma-workshop
- Pinned commit: `33d7070c93e9dd6161816cebb73d1efbb4aad660` (v5.0.0)
- Licence: Apache-2.0 (see `LICENSE` and `NOTICE`)

## Local modifications

- `data.yaml` is **not** vendored. Hugo generates it at build time from `data/capabilities.yaml`
  (see `layouts/_partials/workshop-data.html`).
- `logo.svg`: WOM wordmark whose bars use the shared level palette.
- `index.html`:
  - Rebranded Ansible/AAP/OMA → Workload Operational Model / WOM (title, header, landing,
    help, export file names and headers, alerts) and pointed the links at the WOM site and repo.
  - The localStorage key is now `wom_model_state`.
  - The landing logo is now `logo.svg` (WOM wordmark) instead of an embedded image.
  - `PILLAR_GROUPS` and the "add topic" pillar options are derived from the loaded tree
    (`initPillarGroups`) instead of being hardcoded.
- **UI simplification (substantial divergence from upstream)** in `index.html`:
  - The 5-row toolbar, 12-item legend, status line and mode indicator are replaced by one bar:
    tabs (Assess / Prioritise / Summary), a compact progress bar (click for a per-pillar
    breakdown), and **Session ▾** and **Export ▾** menus.
  - **Modes removed.** Clicking a pillar or group expands or collapses it. Clicking a topic opens
    a **side drawer** with the description, discussion prompts, status buttons, a free-text
    **note**, team and "send to Reliance Map". Keyboard: ↑/↓ (j/k) next/previous topic, 1–5 tag,
    0 clear, / search, Esc close. The old 1/2/3 view shortcuts are gone.
  - **Reclassify removed.** It stored the level in the same field as the status, so it overwrote
    tags. Legacy reclassifications are migrated into the topic note ("Suggested level: …").
  - New `NOTES` state, included in local storage, snapshots, JSON import/export and the CSV,
    text, Miro and priority exports.
  - Panels → tabs. Prioritise defaults to gaps only (planned / risk / not considered). Filters
    are dropdowns. Version history is a dialog.
  - **Horizontal tree** (left to right), wider nodes, badges (note / mapped / team) to the right
    of topics. Hover tooltips are kept only for pillars and groups.
  - Fixed upstream bug: `this.node is not a function` in the SVG click handler.
  - **Status vs level colours:** the card fill always shows the level. The status is a round
    corner badge (green ✓ have, dark ◑ planned, orange ! risk, teal ? not considered), and
    "not relevant" fades the card. The progress bar and drawer use the same status palette.
  - **Grid view** (default, toggle **Grid | Tree**, remembered in `wom_view_mode`). It uses the
    same layout as the site's overview: flow strip, columns stacked by level, dark area bars,
    red section bars, threat labels and ★ readiness markers. It relies on the extra `meta` block
    (flow, levels, threats) and the `readiness` flag that Hugo adds to `data.yaml`.
  - **People / Process / Technology balance:** each topic carries a `pillar`. The progress
    pop-over and the Summary tab show the share of relevant capabilities in place per pillar,
    and flag a large imbalance. Pillar is included in the CSV and Miro exports and in the drawer.
    The visible labels for the six sections now say **Area** (as on the site) instead of "Pillar".
  - **Reliance Map hand-off:** the per-topic "Send to Reliance Map" (⑂ mapped) toggle is removed.
    The Prioritise tab has a Top N choice and an **Open in Reliance Map** button that passes the
    agreed gap list (priority order, teams, notes) through `localStorage` (`wom_rm_handoff`).
    `reliance-map/assets/rm-app.js` imports it on load (`?from=workshop`) and now also keeps notes.
    Snapshot file import still works for sharing between machines.
    Imported cards are spaced 170px apart (was 100, cards overlapped) and no longer repeat the area name.
  - **Mind map view** (third view: Grid | Tree | Mind map): radial layout of the whole model in
    two fans (right / left) with an empty 30° wedge at the top and bottom so no label is vertical
    (max tilt 60°), linkRadial branches, with one branch colour per area, level-coloured capability labels,
    tag badges, ✎ markers and ★. Scroll to zoom, drag to pan, double-click to reset. Clicking a
    capability opens the side panel; search and team filter dim non-matching capabilities.
  - **Note box** grows with its content (no manual resizing). Typing no longer loses focus: the
    delayed refresh after typing redraws only the view (for the ✎ marker), not the drawer.
  - **Levels renamed** to Minimum / Operationalised / Advanced (ids `minimum`, `operationalised`,
    `advanced`). `LV_LEGACY` maps the old `mvp` / `2.0` values in saved sessions.
  - **State keyed by capability id.** `nodePath()` returns the topic's `id` (custom topics:
    `custom-<slug>`), not the `Model|Area|Group|Topic` path, so a capability keeps one status,
    note and team list wherever it appears. `migrateSession()` (run from `normalizeAnn()`) maps
    old path keys to ids by name, including saved snapshots.
  - **Perspectives** (View chips in the top bar: Full model | Governance | Supply Chain Security |
    Application Delivery | Platform Reliability, multi-select, kept in `wom_perspectives`).
    `buildPerspData()` rebuilds the tree as perspective → domain → capability from `meta.perspectives`;
    every view, progress, Prioritise and Summary follow it. Counts de-duplicate capabilities that sit
    in several selected perspectives. With one perspective the mind map radiates its domains from
    the centre and the grid shows the perspective's flow. The side panel lists every perspective and
    domain a capability belongs to; the CSV export gains Id and Perspectives columns.
  - Snapshots and the Reliance Map hand-off carry a `labels` map (id → name, area, group);
    `rm-app.js` uses it to label imported cards.
  - **Assessment file (schemaVersion 2)**: Export → Assessment file writes engagement details and
    one record per capability id (status, note, teams, evidence, source, updated); see
    `assessment.schema.json`. `readSessionFile()` loads v2 files, v1 session exports and snapshots
    (file picker and drag-and-drop). A v2 file loaded into a session with data asks Merge / Replace.
    `CAPMETA` tracks per-capability source, last update and evidence; `touch()` marks facilitator
    changes. Imported items show a dashed outline and an Imported badge until confirmed.
    Session → Engagement details sets `ENGAGEMENT` (shown in the header).
  - `rm-app.js` also loads assessment files (`fromAssessment()`).
- `reliance-map/`: rebranded OMA → WOM, storage key `wom_reliance_map`, neutral sample item text.

## Pulling upstream fixes

Diff the upstream file against the pinned commit, then re-apply the changes listed above:

```shell
curl -s https://raw.githubusercontent.com/ansible-ops-model/oma-workshop/<NEW_SHA>/index.html > /tmp/oma-new.html
curl -s https://raw.githubusercontent.com/ansible-ops-model/oma-workshop/33d7070c93e9dd6161816cebb73d1efbb4aad660/index.html > /tmp/oma-old.html
diff /tmp/oma-old.html /tmp/oma-new.html
```
