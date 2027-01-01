---
name: r7-office-fork-rules
description: >
  Rules for adapting this repository from upstream ONLYOFFICE/agent-skills to the R7 Office
  (Р7-Офис) fork and for acting on reviewer corrections in it: how far the rebrand goes (project,
  plugin and marketplace identity vs. preserved upstream facts, docs links, npm scope, Docker
  images and API identifiers), the AGPL-3.0-only / Apache-2.0 attribution split, what tmp/Tested
  evidence may and may not claim, and what the build and release paths must keep doing. Use when
  rebranding or renaming anything here, when a review correction lands on fork-specific text, when
  writing or judging a claim about R7 Office behaviour, when touching NOTICE.md, the licences,
  build-plugin.mjs or RELEASING.md, or when someone asks "can we call it api.r7-office.com" or
  "is this fact ours or ONLYOFFICE's". Repository-internal; not shipped in the plugin.
---

# R7 Office fork rules

This repository is a fork of [ONLYOFFICE/agent-skills](https://github.com/ONLYOFFICE/agent-skills)
(commit `e6a5115`, release 0.3.0), rebranded for R7-Офис. The rules below are the lessons of that
adaptation and of the corrections reviewers made to it; they exist so the same mistake is not made
twice. When a correction touches one of these areas, it lands here as well as in the file it
fixed.

## Rebrand: rename identity, preserve facts

**Rename** the fork's own identity: the repository/plugin `r7-agent-skill`, the marketplace
`r7-skills` (never `agent-skills` — it is on Claude Code's reserved list and `claude plugin
validate` does not catch it; see RELEASING.md → Names), the author/owner entries, the README, the
asset icon, the GitHub destination `r7-consult/r7-agent-skill`.

**Never rename what describes the world outside the fork.** The skills describe SDKs that keep
their upstream names and facts:

- Docs hosts stay `api.onlyoffice.com` (root `sources.json` `apiSite`), and upstream repos, npm
  packages (`@onlyoffice/*`, `@onlyoffice/doceditor-plugin-types`), `raw.githubusercontent.com`
  paths, `onlyoffice.github.io` runtime URLs and the `onlyoffice/documentserver` Docker image stay
  as upstream published them. The API identifiers an agent writes code against (`DocsAPI.DocEditor`,
  `Asc.plugin`, `callCommand`, `asc_*`, `c_oAsc*`) are upstream names; R7's own build is
  identified by `Api.GetVersion()` (e.g. `"2025.4.1"`), not by renaming them. The same covers
  config and API field names (e.g. `onlyofficeScheme`): renaming or replacing a valid upstream
  field during rebranding is forbidden unless there is hard evidence the R7 surface differs —
  missing evidence means no rename.
- **Do not invent hosts.** Nothing such as `api.r7-office.com` exists here; the R7 domains are
  `www.r7-office.ru` and `support.r7-office.ru` (root `sources.json` hosts `r7-office` and
  `support`). A new R7 site is a new host in the root `sources.json` first, then a source in the
  skill, then the link — and only after the page has been fetched and read. `support.r7-office.ru`
  pages are verified before linking (e.g. the API Tables path is `using-api-document-builder`, not
  the editor product name); an unfetched "obvious" URL is the classic fork mistake.
- A link still goes through `tools/sync-sources.mjs --check` and the root hosts; a host that is
  not declared there fails the check.

## Licence and provenance

- **AGPL-3.0-only** (`LICENSE`) is the licence of this fork and of everything added to it.
- **`LICENSE-APACHE-2.0` and `NOTICE.md` ship** (they are in `ROOT_FILES` of
  `tools/build-plugin.mjs`): they preserve the upstream Apache-2.0 attribution that the fork is
  legally required to keep. Do not drop them from the build, rewrite them to sound like original
  work, or re-licence upstream-derived passages.
- **`tmp/` stays untracked.** `tmp/Tested/` is the raw testing dump — uncommitted, not
  distributed. Only the curated summary (`skills/doceditor-plugins/references/r7-office-api.md`)
  ships. Never move raw test notes into `skills/` or `dist/`; never commit `tmp/`.
- **Distinguish the two kinds of content** in every reference that cites the test notes:
  original R7 Consulting test observations ("we called it on build X on date Y and saw Z") versus
  referenced public documentation (linked `support.r7-office.ru` pages, upstream ONLYOFFICE docs).
  A sentence that blurs them is wrong even when both halves are true; a rewrite fixes the
  attribution, not the fact.

## Evidence accuracy: R7 facts

- R7 API facts come from `tmp/Tested/` (via the curated reference), not from ONLYOFFICE docs or
  from what "should work" the same way. Parity is an assumption to check, never to state.
- **Scope every observation to its build and date.** The notes record `Api.GetVersion()`
  `"2025.4.1"` (30.12.2026) and build **2026.3.1** for some runs (24.11.2026), not one build for
  everything. Write the build/date into the sentence, and say "not in the R7 docs at test time;
  present in the build" where that distinction held.
- **Never overstate save evidence.** `Api.Save()` was tested saving a file; `Api.asc_Save()` was
  only feature-detected (`typeof Api.asc_Save === "function"`) and deliberately **not called** —
  the harness rule forbids calling it. Any text claiming `asc_Save` was exercised or that it
  "saves like Save()" is false. The plugin-level rule stands: do not call either; rely on autosave.
- **State exactly what the evidence shows for R7 `asc_*` / internal members.** Keep three
  levels distinct: *called and worked*; *existence-only* (`typeof` feature detection, not
  called); and *example/guidance text only* (no test). Never present an untested member as
  usable or documented.
- **Feature-detect at the point of use** with `typeof obj.Member === "function"` and fall back;
  absence is tested fact too (`GetFreezePanes`, the pivot classes, `ApiTextPr` getters are absent
  in R7 Tables) — but only for the build it was checked on.
- **Label the contract at the point of use.** A skill that describes an upstream contract
  (doceditor, web-builder, web-converter, and the upstream parts of doceditor-plugins) says so in
  its description and scope note, and rules derived from ONLYOFFICE are marked (e.g. "ONLYOFFICE
  10.0+ rule, not verified on R7 Office") where the agent reads them — not only in a README.
  Where R7 docs or `references/r7-office-api.md` differ, R7 wins.

## Build and release

- `tools/build-plugin.mjs` ships `LICENSE` + `LICENSE-APACHE-2.0` + `NOTICE.md` and rebuilds the
  root README into the plugin README (skill links → `SKILL.md`, contributor line dropped in both
  the English and the Russian wording). If a README edit no longer matches a `README_EDITS`
  pattern, the build fails — fix the pattern, not the build check.
- **Keep `sources.json` version patterns intact.** Versions are written through `versionPatterns`
  by `tools/sync-sources.mjs`; editing a version literal by hand produces a `VERSION` failure, and
  rewriting a `{version}` path into a literal breaks the next bump.
- **RELEASING.md must not overclaim.** The repository and its releases are *not confirmed publicly
  visible* (an unauthenticated GitHub API request to `github.com/r7-consult/r7-agent-skill`
  returns 404 at the time of writing); say "verify visibility after pushing", never "published".
  `plugin`-branch rules are conditional on the setup — describe the Gitea + push-mirror path and
  the GitHub-only path as alternatives (`git push --mirror` deletes any ref pushed to GitHub
  alone), and keep the pre-fork tags (`v0.2.0`, `v0.3.0`, upstream archives) documented, not
  re-pointed.
- Release gates live in RELEASING.md → Checklist; when a reviewer adds a check, it goes into the
  checklist and TESTING.md, not into a commit message.

## When a review correction lands

1. Fix the file the reviewer flagged.
2. Ask which rule was missing; if it fits a section above, add one line here, not an essay.
3. If the correction revealed a checked fact that was wrong, the fix names what was re-checked
   (which build, which page, which URL) — a correction without evidence is an opinion.
4. Run the offline checks of TESTING.md before the commit; `tmp/` must still be absent from
   `git status` as tracked, and `node tools/build-plugin.mjs` must still pass.
