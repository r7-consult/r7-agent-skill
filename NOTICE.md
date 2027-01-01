# NOTICE

## R7 Agent Skills (`r7-agent-skill`)

Copyright (C) 2026 R7 Consulting.

This project is licensed under the **GNU Affero General Public License v3.0 only**
(`AGPL-3.0-only`). The full license text is in [`LICENSE`](LICENSE).

## Upstream project

R7 Agent Skills is adapted from
[ONLYOFFICE/agent-skills](https://github.com/ONLYOFFICE/agent-skills),
Copyright Ascensio System SIA, licensed under the Apache License, Version 2.0.

- Upstream commit used as the base: `e6a5115` (release 0.3.0).
- The skills, manifests and tooling in this repository were changed for R7-Офис and are
  distributed under AGPL-3.0-only; the original Apache-2.0 terms remain recorded here for
  attribution.
- Apache-2.0 license text: <https://www.apache.org/licenses/LICENSE-2.0>
- The original upstream Apache-2.0 license text is preserved in [`LICENSE-APACHE-2.0`](LICENSE-APACHE-2.0).

## R7 Office API testing data provenance

Two distinct things are in play:

- **Original R7 Consulting test observations.** The method notes, test statuses and examples
  collected under `tmp/Tested/` were produced by testing the methods against a licensed
  R7-Офис build with the R7 bridge/test harness. This is original work of R7 Consulting.
- **Referenced public documentation.** Method descriptions and doc links in those notes cite
  the public R7-Офис API documentation (<https://support.r7-office.ru/>), which remains the
  work of its authors and is not redistributed here.

Distribution:

- `tmp/Tested/` is an untracked working dump: it is not committed and is **not distributed**
  with this repository.
- Only the curated summary `skills/doceditor-plugins/references/r7-office-api.md` ships, under
  the same AGPL-3.0-only license as the rest of the repository.
- Statuses such as `ПРОВЕРЕНО` reflect tests run on a specific R7-Офис build and date; they
  are not a guarantee for other versions.
- R7-Офис, R7 Office and related marks are trademarks of their respective owners; this
  project is not affiliated with or endorsed by Ascensio System SIA or ONLYOFFICE.
