<div align="center">

<img src="https://raw.githubusercontent.com/atoll-ide/atoll/main/docs/atoll-icon.png" width="96" alt="Atoll icon">

# Atoll IDE plugin catalog

</div>

This is where [Atoll IDE](https://github.com/atoll-ide/atoll) gets its plugins: languages, server sync, AI agents and more.
They are installed from the IDE itself: **Settings → Plugins**. Nothing is downloaded silently: before installing, the IDE
shows what will be downloaded and how much.

<table>
  <tr>
    <td width="50%"><img src="screenshots/sftp/plan.webp" alt="Server Sync: the plan of a sync"></td>
    <td width="50%"><img src="screenshots/lang-typescript/completion.webp" alt="TypeScript: completion of properties"></td>
  </tr>
  <tr>
    <td align="center">Server Sync: the plan before anything changes</td>
    <td align="center">TypeScript: completion</td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/wordpress/hooks.webp" alt="WordPress: the hooks of the folder"></td>
    <td width="50%"><img src="screenshots/lang-python/hint.webp" alt="Python: a hint and a wrong type underlined"></td>
  </tr>
  <tr>
    <td align="center">WordPress: the hooks of the folder</td>
    <td align="center">Python: hints and type errors</td>
  </tr>
</table>

## Plugins

| Plugin | What it does |
|---|---|
| **Git** | Changes, staging, commits, branches, history with a graph, conflicts. Comes with the IDE |
| **Markdown Preview** | The page next to the code, export to HTML. Comes with the IDE |
| **Server Sync** | A project folder and a folder on a server, over SFTP or FTPS: only what changed, with a plan first |
| **AI Agents** | Codex in a chat, other agents of the ACP registry, Claude Code in a terminal tab |
| **ESLint, Prettier, Biome, Emmet** | The linter and formatter of the project, Emmet abbreviations |
| **WordPress** | Hints for functions and hooks, the WordPress Coding Standards, WP-CLI, the hooks of the folder |
| **Xray** | A proxy for the IDE only: subscriptions, vless, vmess, trojan and ss links |
| **Russian Language Pack** | The interface in Russian |

**Languages:** C/C++, C#, CSS, SCSS, Less, Shaders: HLSL, GLSL, WGSL, HTML, JSON, Markdown, PHP, PowerShell, Python, TOML, TypeScript and JavaScript, XML, YAML.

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
