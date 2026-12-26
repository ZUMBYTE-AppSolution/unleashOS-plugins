<p align="center"><img src="logo.svg" width="88" height="88" alt="unleashOS"></p>
<h1 align="center">unleashOS Plugins</h1>
<p align="center">Catalogue and template for unleashOS extensions</p>
<p align="center"><a href="README.md">Deutsch</a> · <b>English</b> · <a href="https://github.com/ZUMBYTE-AppSolution/unleashOS">unleashOS</a></p>

> [!IMPORTANT]
> **Plugins cannot be installed yet.** The plugin system is planned for version 0.7, so the catalogue is still empty. The format described here is a draft and may change until then.

## Contents

| File | Purpose |
|---|---|
| [`katalog.json`](katalog.json) | List of plugins. unleashOS reads it without an account or API key |
| [`docs/manifest.md`](docs/manifest.md) | Structure of a plugin, manifest fields and permissions (German) |
| [`schema/`](schema) | JSON schemas for checking the manifest and catalogue |
| [`vorlage/`](vorlage) | Manifest as a starting point for your own plugin |

## How plugins are meant to work

- A plugin is a signed archive with the extension `.ulp`. It contains a manifest and, if needed, a user interface and a service.
- Plugins run separately from the system. They only get permissions that are listed in the manifest and confirmed during installation.
- Updates come from the releases of the plugin's own repository.
- Every plugin stays in its developer's repository. This one only links to it.

## Suggest a plugin

Open an [issue](https://github.com/ZUMBYTE-AppSolution/unleashOS-plugins/issues) with the repository address and a short description. Plugins will be added once the plugin system is ready.
