# Atoll IDE plugin catalog

This is where [Atoll IDE](https://github.com/atoll-ide/atoll) gets its plugins: languages, server sync, AI agents and more.
They are installed from the IDE itself: **Settings → Plugins**. Nothing is downloaded silently: before installing, the IDE
shows what will be downloaded and how much.

The source code of the plugins lives in the IDE repository: [atoll-ide/atoll](https://github.com/atoll-ide/atoll), folder `plugins/`.

## What is here

- `index.json` — the list of plugins: name, description, version, compatibility (`apiVersion`), size, package link and its SHA-256.
- `index.json.sig` — the signature of `index.json` made with the catalog key (ECDSA P-256, SHA-256).
- `.zip` packages — in [Releases](../../releases): one archive per plugin, with `plugin.json` at its root.

## How the IDE checks plugins

1. The `index.json.sig` signature: the catalog's public key is built into the IDE; the private key is not stored on GitHub.
   The IDE rejects a changed or unsigned list, even if it is in this repository.
2. The SHA-256 of every downloaded package is checked against the signed list.
3. A plugin that needs a newer IDE (`apiVersion`) is not installed.

## Installing a plugin by hand

Download a `.zip` from [Releases](../../releases) and choose **Plugins → Install from file…** in the IDE.

## Licenses

Atoll plugins are MIT (see `LICENSE`). Third-party files and libraries in the packages come with their own licenses
(`THIRD-PARTY.md` and the `licenses/` folder inside each archive). Language servers are not part of the packages: the IDE
installs them separately, with the user's consent and with their license shown.
