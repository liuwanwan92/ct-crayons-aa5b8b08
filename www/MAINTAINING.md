# Maintaining the Crayons docs site (`www/`)

This is the guide for whoever keeps **https://crayons.freshworks.com** running. Read it before
you cut a component release if you're unsure how the site's **table of contents, live examples,
and package versions** are wired together — which files are generated, which you can hand-edit,
how a version flows onto the site, what happens when something is missing, and where to look
first when it breaks.

It deliberately documents the *real* pipeline in this repo, not generic VuePress usage. For
local setup see [`CONTRIBUTING.md`](../CONTRIBUTING.md#setup-the-local-environment); for the npm
branch / dist-tag strategy see [`RELEASE_PROCESS.md`](../RELEASE_PROCESS.md). This file fills the
gap those two leave: **how the website itself is built.**

---

## 1. Mental model (the one thing to internalize)

The site is **assembled from generated files**. Almost nothing under `www/` that looks like
component content is hand-written — Stencil generates it from the component source, two scripts
reshape it, and VuePress turns the result into a static site.

```
packages/crayons-core  ──(stencil build --docs)──►  generated markdown + metadata + runtime
        │
        ├─ www/core/components/<comp>/readme.md      component pages (docs-readme output target)
        ├─ dist/docs.json                            component metadata (@parent, usage, props…)
        └─ www/.vuepress/public/scripts/crayons/     the live web-component runtime the site loads
        ▼
www/scripts/reorganize.js   www/core/components/<c>  ──►  www/components/core/<c>/readme.md
                            nests @parent children using dist/docs.json
                            writes  www/components.json   ◄── sidebar source of truth
www/scripts/version.js      reads S3 version.json (via $VERSION_FILE)
                            renders template.txt + version-template.txt  ──►  www/versions/**
        ▼
vuepress build www          www/.vuepress/config.js reads components.json (Core sidebar),
                            $VERSION_FILE again (Versions sidebar — buckets HARDCODED),
                            public/scripts/* (head <script>s).   Output ──►  www-dist/
```

### "To change X, edit Y"

| You want to change…                                   | Edit this (the source)                                                                 | Do **not** edit (generated)                          |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------- |
| A component's docs / props / events / **examples**    | the component `.tsx` (JSDoc, `@Prop` docs, `usage` blocks) in `packages/crayons-core/src/components/<comp>/` | `www/core/**`, `www/components/**`, its `readme.md` |
| Whether a child component nests under a parent         | the `@parent` JSDoc tag in the child component `.tsx`                                   | `www/components.json`                               |
| A hand-written page (intro, frameworks, css-utils, i18n) | the committed markdown under `www/<section>/…/readme.md`                              | —                                                   |
| Top nav, sidebar sections, version buckets            | [`www/.vuepress/config.js`](./.vuepress/config.js)                                      | —                                                   |
| Which published versions appear under **Versions**    | the S3 `version.json` (via `addversion.js` → `version.js`) **and** the buckets in `config.js` | `www/versions/**`                            |
| The home page                                         | [`www/readme.md`](./readme.md) + `www/.vuepress/components/HomePageLayout.vue`          | —                                                   |
| Site-wide CSS / the embedded runtime                  | rebuild the packages (Stencil emits them)                                               | `www/.vuepress/public/css*`, `…/public/scripts*`    |

---

## 2. The build pipeline, end to end

All commands are npm scripts in the **root** [`package.json`](../package.json).

| Step | Command | Reads | Writes |
| ---- | ------- | ----- | ------ |
| 1. Build packages | `lerna run build` (or `npm run build:packages`) — runs Stencil `stencil build --docs` per [`stencil.config.ts`](../packages/crayons-core/stencil.config.ts) | component source | `www/core/components/<c>/readme.md`, `dist/docs.json`, `www/.vuepress/public/scripts/crayons/`, and (via `build:styles`) `www/.vuepress/public/css/crayons-min.css` |
| 2. Prepare docs | `npm run docs:prepare` = `node www/scripts/reorganize.js && node www/scripts/version.js` | step-1 output + `$VERSION_FILE` | `www/components/**`, `www/components.json`, `www/versions/**` |
| 3. Build site | `vuepress build www` (wrapped by `docs:build`) | everything above + `www/.vuepress/config.js` | `www-dist/` |

The convenience wrappers:

- **`npm run build`** — the full chain: `lerna run build` → `storybook:build` → `docs:build`. This
  is what produces a complete site. `docs:build` = `docs:prepare && vuepress build www`.
- **`npm run docs:dev`** — `lerna run build` → `docs:prepare` → `vuepress dev www`. **Self-contained**
  (it builds the packages first), so this is the right command for local iteration.
- **`npm run docs:build`** — `docs:prepare && vuepress build www`. **Assumes the packages were
  already built.** It does *not* run `lerna run build`. Running it on a fresh tree will crash in
  `reorganize.js` (see §7). Use `npm run build`, or build packages first.

### How the two prepare scripts work

- **[`reorganize.js`](./scripts/reorganize.js)** — Stencil drops readmes at
  `www/<package>/components/<comp>/`. This script flattens them to `www/components/<package>/<comp>/`
  for clean URLs. It reads `packages/crayons-core/dist/docs.json` to find components carrying a
  `@parent` tag and nests them (e.g. `accordion-body` → `accordion/accordion-body`). It **deletes
  `www/components` first**, then writes `www/components.json` — the list of component paths that
  `config.js` turns into the Core Components sidebar.
- **[`version.js`](./scripts/version.js)** — reads the version manifest pointed to by `$VERSION_FILE`,
  **deletes `www/versions` first**, then for each version renders [`template.txt`](./scripts/template.txt)
  (a per-version install/CDN page, with Subresource Integrity hashes baked in) to
  `www/versions/v<major>.x/<version>/readme.md`, and renders
  [`version-template.txt`](./scripts/version-template.txt) to `www/versions/readme.md` (the index table).

---

## 3. Generated vs. hand-editable (the boundary that bites people)

The authoritative list is [`www/.gitignore`](./.gitignore). Anything matched there is **generated
on every build and wiped before regeneration** — editing it by hand is pointless, your change
disappears on the next `docs:prepare`.

| Path (under `www/`)                       | Status                | Produced by                                  |
| ----------------------------------------- | --------------------- | -------------------------------------------- |
| `components*` (incl. `components.json`)    | **generated**         | `reorganize.js`                              |
| `core*`                                    | **generated**         | Stencil `docs-readme` target → `www/core`    |
| `crayons-custom-objects*`                  | **generated**         | Stencil (crayons-extended package)           |
| `versions*`                               | **generated**         | `version.js`                                 |
| `.vuepress/public/scripts*`               | **generated**         | Stencil `www` output target                  |
| `.vuepress/public/css*`                   | **generated**         | crayons-core `build:styles` copy             |
| `scripts/version.json`                    | **generated / local** | `addversion.js` (and/or downloaded from S3)  |
| `readme.md`, `introduction/**`, `frameworks/**`, `css-utils/**`, `utilities/**` | **hand-written** | you  |
| `.vuepress/config.js`, `*.vue`, `enhanceApp.js`, `constants.js` | **hand-written** | you                       |
| `scripts/*.js`, `scripts/*.txt`           | **hand-written**      | you                                          |

> ⚠️ **Two runtime copies, don't confuse them.** `.vuepress/public/scripts/crayons/` is the
> **generated** runtime that the built site actually loads (see `headScripts` in `config.js`).
> `.vuepress/public/crayons/build/` is a separate **committed** snapshot. When the live site shows
> stale component behavior, the generated `public/scripts` copy is the one to rebuild.

---

## 4. Where the examples come from

Component examples are **not** written in the site. They live with the component:

- The JSDoc and `usage` blocks in `packages/crayons-core/src/components/<comp>/` are captured by
  Stencil's `docs-readme` output target and emitted into the generated `readme.md`.
- The site makes those fenced code blocks **interactive** via the `live` plugin
  (`vuepress-plugin-live`) configured in [`config.js`](./.vuepress/config.js), using
  [`previewLayout.vue`](./.vuepress/previewLayout.vue) as the live preview wrapper, with the real
  component runtime loaded from `public/scripts/crayons/`.

So to fix or add an example: **edit the component source and rebuild.** Editing the generated
`readme.md` does nothing.

---

## 5. Version handling (how a package version reaches the site)

This is the part that's easy to get wrong, because the version data lives **outside the repo**.

**Source of truth for "current version":** the `version` field in
[`packages/crayons-core/package.json`](../packages/crayons-core/package.json).

**The manifest (`version.json`):** the list of every documented version plus the SRI integrity
hashes for its CDN assets. It lives in the Crayons **staging/production S3 bucket**, is **not
committed** (it's in `.gitignore`), and is consumed *twice*:

1. [`version.js`](./scripts/version.js) → generates the per-version pages + index.
2. [`config.js`](./.vuepress/config.js) → builds the **Versions** sidebar.

For a local build that includes the Versions section, download `version.json` into
`www/scripts/` and point the env var at it:

```bash
VERSION_FILE=www/scripts/version.json npm run docs:build   # or npm run build
```

**Adding a newly published version** ([`addversion.js`](./scripts/addversion.js), `npm run version:add`):
reads the current `crayons-core` version, fetches the `?meta` integrity hashes for
`crayons.esm.js`, `crayons.js`, and `crayons-min.css` from unpkg, dedupes, and appends the entry
to `version.json`. It only writes if esm + es5 hashes resolve (css optional), so the version must
already be **published to npm/unpkg** before you run it. The updated `version.json` then has to be
**uploaded back to S3** — committing it to the repo is explicitly discouraged.

**Release dist-tags** (root `package.json`): `npm run release-latest` publishes with dist-tag
`v4`; `npm run release-next` publishes with `next`. The full version-bump-and-release flows
(`update-latest` / `update-next`) run conventional-commit versioning, a GitHub release, changelog
cleanup, and the `scripts/update_*.sh` lock/tag commits. That npm machinery is documented in
[`RELEASE_PROCESS.md`](../RELEASE_PROCESS.md); the only docs-site touchpoint is that **after the
version is live on npm you run `version:add` and re-upload `version.json`** so it shows on the site.

---

## 6. Backward compatibility & legacy content

- **Nested components** rely on the `@parent` JSDoc tag, resolved through `dist/docs.json` in
  `reorganize.js`. Drop the tag and the child flattens to a top-level sidebar entry.
- **Old version pages are self-contained.** Each `www/versions/.../readme.md` is a static
  install/CDN page generated from `version.json` — it does **not** re-render old component source.
  An old version's docs keep working as long as (a) its entry stays in `version.json` and (b) S3 /
  the CDN still serves that version's assets. Don't prune entries from `version.json` unless you
  intend to drop those pages.
- **Version bucketing is hardcoded** in `config.js`: v2 is pinned to only `2.13.4`, v3 is `3.*`
  excluding `beta`, v4 is `4.*`. The sidebar and the top-nav `items` list are likewise hardcoded.
  **Introducing a new major (e.g. v5) is a code change** — add a `v5Components` bucket + branch in
  `versionMap`, a sidebar group, and a nav item in `config.js`. New majors do **not** appear
  automatically just because they're in `version.json`.
- **Migration guidance** for end users lives in the hand-written
  `www/introduction/migrating-to-v3/` and `migrating-to-v4/` pages. The repo-level breaking-changes
  log is [`BREAKING.md`](../BREAKING.md) — separate from the site; keep both in mind when you ship
  a breaking change.

---

## 7. Failure modes & fallbacks

| Situation | What actually happens | What to do |
| --------- | --------------------- | ---------- |
| `$VERSION_FILE` not set / file missing | `version.js` warns, then the read throws and is caught — so `www/versions` is **not** wiped and no version pages are generated; `config.js` catches too and the Versions sidebar renders **empty**. **The build still completes.** | Fine for local component work. Set `VERSION_FILE` (and supply the S3 file) only when you need the Versions section. |
| `docs:prepare` / `docs:build` run before packages are built | `reorganize.js` reads `dist/docs.json` and `www/core/*`, which don't exist yet → it throws (`ENOENT`) and the prepare step fails. | Run `npm run build:packages` first, or use `npm run docs:dev` / `npm run build`, which build packages for you. |
| You hand-edited something under `www/components`, `www/core`, or `www/versions` | Gone on the next `docs:prepare` — those dirs are `rmdir`'d before regeneration. | Edit the real source (component `.tsx`, templates, or `config.js`). |
| Fresh clone, generated dirs absent | Normal — `www/components`, `www/core`, `www/versions`, `public/scripts`, `public/css` are gitignored and only exist after a build. | Build before serving. |

---

## 8. Known gotchas

1. **`npm run version:add` used to fail with `MODULE_NOT_FOUND`** — the script pointed at
   `www/scripts/add-version`, but the file is `addversion.js`. Fixed in `package.json`. If you see
   a stale checkout do this, run `node www/scripts/addversion.js` directly. (Either way it needs
   `VERSION_FILE` and an npm-published version.)
2. **Version buckets are hardcoded** in `config.js` (see §6) — a new major needs a code edit.
3. **PR CI does not build the docs site.** [`.github/workflows/check.yml`](../.github/workflows/check.yml)
   runs only `code-sanity` (lint), `build:packages`, and `test:ci`. A broken docs pipeline (bad
   `config.js`, a `reorganize.js` crash, a malformed template) **will pass PR checks**. You must
   build the site locally before trusting it — see §9.
4. **`docs:build` ≠ `docs:dev`.** `docs:dev` builds packages first; `docs:build` does not. Don't
   run `docs:build` on a tree where packages haven't been built.
5. **Two runtime copies** (§3) — the generated `public/scripts/crayons` is what the built site loads.

---

## 9. Pre-launch self-check

Because PR CI skips the docs build, do this before you publish/deploy the site or trust a release's docs:

```bash
# From the repo root. Full build (packages → storybook → docs):
npm run build
#   …or, after packages are already built, docs only (with the S3 manifest for Versions):
VERSION_FILE=www/scripts/version.json npm run docs:build

# Then preview interactively:
npm run docs:dev          # serves with live reload
```

Then eyeball:

- [ ] **Lint passes** — `npm run lint` (this is the actual CI gate).
- [ ] **New/changed component is in the Core Components sidebar**, with correct nesting if it has `@parent`.
- [ ] `www/components.json` regenerated and contains the component's path.
- [ ] The component page renders **props / events / CSS variables**, and its **examples render and are interactive** (not just static code).
- [ ] **Versions**: the `/versions/` index and the Versions sidebar list the expected versions; opening an old version loads its CDN page and the integrity hash is present.
- [ ] No broken links on any hand-written pages you touched.
- [ ] If you added/bumped a version: ran `npm run version:add` with `VERSION_FILE` set, confirmed the new entry is in `version.json`, and **re-uploaded `version.json` to S3** (it is not committed).
- [ ] Site built to `www-dist/` without errors.

---

## 10. Troubleshooting: symptom → look here first

| Symptom | Look here first |
| ------- | --------------- |
| Component missing from the sidebar | Was it built? (`dist/docs.json` + `www/core/components/<c>` present.) Did `reorganize.js` run? Check `www/components.json`, then `getComponents()` in `config.js`. |
| Child component not nested under its parent | The `@parent` JSDoc tag on the child `.tsx`; the parentTag lookup in `reorganize.js` (it reads `dist/docs.json`). |
| Component page exists but examples are static, not live | The `live` plugin config and `previewLayout.vue`; the fenced-code format in the component's JSDoc/`usage`; whether `public/scripts/crayons` loaded. |
| "Versions" empty or a version is missing | `$VERSION_FILE` set? `version.json` present and uploaded? Version actually in it? Bucket rule in `config.js` (betas are excluded from v3; a new major needs its own bucket). |
| `version:add` errors | Was `MODULE_NOT_FOUND` (fixed → `addversion.js`); now needs `VERSION_FILE`; the version must be published to npm/unpkg (it fetches `?meta`). |
| `reorganize.js` crashes with `ENOENT` | Packages weren't built. Run `npm run build:packages` first, or `npm run docs:dev`. |
| Built site shows old component behavior | Stale generated runtime — rebuild packages (Stencil `www` target regenerates `public/scripts/crayons`). |
| CSS missing or outdated | `crayons-min.css` wasn't copied — rerun crayons-core `build:styles` (part of `npm run build`). |

---

## 11. Reference map

| File | Role |
| ---- | ---- |
| [`../package.json`](../package.json) | Root scripts: `build`, `docs:build`, `docs:dev`, `docs:prepare`, `version:add`, release/version flows |
| [`./scripts/reorganize.js`](./scripts/reorganize.js) | Flatten + `@parent`-nest component readmes; write `components.json` |
| [`./scripts/version.js`](./scripts/version.js) | Generate per-version pages + index from `version.json` |
| [`./scripts/addversion.js`](./scripts/addversion.js) | Append the current version's SRI hashes to `version.json` |
| [`./scripts/template.txt`](./scripts/template.txt), [`version-template.txt`](./scripts/version-template.txt) | Mustache templates for the per-version page and the index |
| [`./.vuepress/config.js`](./.vuepress/config.js) | Sidebar/nav, head scripts, plugins (incl. `live`), version buckets |
| [`../packages/crayons-core/stencil.config.ts`](../packages/crayons-core/stencil.config.ts) | Stencil output targets: `docs-readme` (→ `www/core`), `docs-json`, `www` runtime |
| [`../packages/crayons-core/customElementDocGenerator.ts`](../packages/crayons-core/customElementDocGenerator.ts) | Emits `custom-elements.json` (used by Storybook, not VuePress) |
| [`./.gitignore`](./.gitignore) | The generated-vs-committed boundary (authoritative) |
| [`../CONTRIBUTING.md`](../CONTRIBUTING.md) | Local setup, monorepo, component generation |
| [`../RELEASE_PROCESS.md`](../RELEASE_PROCESS.md) | npm branch (`master`/`next`) + dist-tag release strategy |
| [`../BREAKING.md`](../BREAKING.md) | Breaking-changes log across majors |

---

Built with ❤ at Freshworks
