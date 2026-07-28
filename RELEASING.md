# Releasing this example

This plugin is a prototype/example (see README.md), not a published Obsidian
community plugin, so its release process is lighter-weight than a full
community plugin's: no build step, no community-store submission. There is
a small release workflow (`.github/workflows/release.yml`) — its only job is
packaging a tag into a GitHub Release for [BRAT](https://tfthacker.com/BRAT)
to install, since that's this plugin's one realistic distribution path.

## When to bump the version

Bump `manifest.json`'s `version` (semver) whenever you change this plugin's
*behavior* in a way a user installing this repo would notice:

- Settings added, removed, or changed meaning (e.g. a new default prompt)
- Request/response handling changes (endpoint path, payload shape, error
  handling)
- UI changes (Test connection button, progress notice, settings layout)

Skip the bump for pure comments/docs/internal refactors with no observable
change.

Just increment sensibly:

- **Patch** (`0.1.0` -> `0.1.1`): bug fixes, wording/prompt tweaks, no new
  settings or behavior a user has to opt into.
- **Minor** (`0.1.0` -> `0.2.0`): new settings or capabilities, backwards
  compatible.
- **Major** (`0.x.y` -> `1.0.0`): only if this ever graduates from prototype
  to something more official.

## How to bump it

Manual, no script — there's no `versions.json` or build tooling here:

1. Edit `manifest.json`'s `version` field directly.
2. Update README.md if the change affects setup steps, settings, or behavior
   described there.
3. Commit the version bump in the same PR as the change it corresponds to
   — don't queue up multiple changes under one bump.

## Compatibility with the Supernote plugin's hook

This plugin depends on `SupernotePlugin.registerPageTextProcessor` and the
`PageTextProcessorContext` shape from
[supernote-obsidian-plugin](https://github.com/philips/supernote-obsidian-plugin)
(`src/main.ts` there; contract documented in that repo's
[`ocr-plugins.md`](https://github.com/philips/supernote-obsidian-plugin/blob/main/ocr-plugins.md)).
That hook is explicitly undocumented/unstable, so there's no version-pinning
mechanism between this plugin and the Supernote plugin today. If a change to
the Supernote plugin's `src/main.ts` alters that contract (field
renamed/removed, semantics changed), this repo needs a follow-up update —
watch that repo's `registerPageTextProcessor` changes for anything that
breaks this plugin.

## Pre-release checklist

No build step means most of "release" is just "commit," but confirm before
tagging a version bump:

- `node --check main.js` passes (catches syntax errors; there's no
  bundler/TS to catch anything else — the release workflow also runs this
  as a gate before publishing).
- Manual smoke test in a real vault:
  - Fresh install (or reload) registers with the Supernote plugin —
    `app.plugins.plugins['supernote'].pageTextProcessors.size` is 1.
  - **Test connection** button reports success against a real local server.
  - Running an export/import that produces page text shows the progress
    notice and comes back with transcribed, reflowed Markdown text.
  - Disabling the plugin cleanly unregisters (no errors on next export).

## Cutting a release

1. Bump and commit `manifest.json`'s `version` (see above) on `main` first —
   the release workflow's stable-channel check fails the tag otherwise.
2. Tag the commit that carries that bump with the *exact* version string, no
   `v` prefix (matches `manifest.json`, and BRAT/Obsidian's own convention):

   ```
   git tag 0.2.0
   git push origin 0.2.0
   ```
3. `.github/workflows/release.yml` picks up the tag push, verifies it
   matches `manifest.json`, and publishes a GitHub Release with `main.js`
   and `manifest.json` attached — nothing else to do.

**Beta/pre-release tags**: a tag with a semver pre-release suffix (e.g.
`0.3.0-beta.1`) publishes as a GitHub pre-release instead, and skips the
"tag matches manifest.json" check — the workflow stamps that version into
the *release asset's* `manifest.json` only, never into the committed one on
`main`. That keeps a beta version from ever being what someone reading the
repo (rather than installing a specific beta via BRAT) sees.

## Distribution

Distributed via [BRAT](https://tfthacker.com/BRAT) (see README.md's Install
section) pointed at this repo, which installs the latest GitHub Release —
or by cloning/copying this repo directly, which tracks whatever's on `main`
instead of a tagged snapshot.
