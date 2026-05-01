# Roku Storybook — public alpha builds

This repo exists so the **Roku Storybook** VS Code extension's `.vsix` can be downloaded by anyone with the link, without needing access to the private source repo.

The source lives at [eddyc/roku-storybook](https://github.com/eddyc/roku-storybook) (private during alpha).

## Install the latest alpha

Grab the `.vsix` from the [latest release](https://github.com/eddyc/roku-storybook-releases/releases/latest):

```bash
curl -L -o /tmp/roku-storybook.vsix \
  https://github.com/eddyc/roku-storybook-releases/releases/download/alpha/roku-storybook.vsix
code --install-extension /tmp/roku-storybook.vsix
```

Or download from the Releases page in your browser and drag the `.vsix` onto the VS Code Extensions panel.

Re-installing over the previous version is the upgrade path — same command, no uninstall needed.

## How releases work

Every push to the source repo's `main` branch triggers CI in the private repo, which:

1. Builds the extension into a `.vsix`
2. Uploads it as the asset of the rolling `alpha` release here

The `alpha` tag always points at the latest build. Bookmark [the release page](https://github.com/eddyc/roku-storybook-releases/releases/tag/alpha) — it updates in place.

## Reporting issues

Issues / feedback live in the source repo's issue tracker (request access if needed). This repo is artifacts-only.
