<p align="center"><img src="logo.svg" width="88" height="88" alt="unleashOS"></p>
<h1 align="center">unleashOS Plugins</h1>
<p align="center">Katalog und Vorlage für Erweiterungen von unleashOS</p>
<p align="center"><b>Deutsch</b> · <a href="README.en.md">English</a> · <a href="https://github.com/ZUMBYTE-AppSolution/unleashOS">unleashOS</a></p>

> [!IMPORTANT]
> **Es gibt noch kein installierbares unleashOS.** Das Pluginsystem läuft in der Entwicklungsumgebung, der Katalog ist noch leer. Das Format kann sich bis Version 1.0 ändern.

## Inhalt

| Datei | Zweck |
|---|---|
| [`katalog.json`](katalog.json) | Liste der Plugins. unleashOS liest sie ohne Konto und ohne API-Schlüssel |
| [`docs/manifest.md`](docs/manifest.md) | Aufbau eines Plugins, Angaben im Manifest und Rechte |
| [`schema/`](schema) | JSON-Schemas zum Prüfen von Manifest und Katalog |
| [`vorlage/`](vorlage) | Manifest als Ausgangspunkt für ein eigenes Plugin |

## So funktionieren Plugins

- Ein Plugin ist ein signiertes Archiv mit der Endung `.ulp`. Es enthält ein Manifest und bei Bedarf eine Oberfläche und einen Dienst.
- Plugins laufen in einem eigenen Sandkasten. Sie bekommen nur Rechte, die im Manifest stehen und bei der Installation bestätigt wurden.
- Updates kommen aus den Releases des jeweiligen Repositorys und müssen mit demselben Schlüssel signiert sein.
- Jedes Plugin bleibt im Repository seines Entwicklers. Hier steht nur der Verweis darauf.

## Plugin vorschlagen

Öffne ein [Issue](https://github.com/ZUMBYTE-AppSolution/unleashOS-plugins/issues) mit der Adresse des Repositorys, dem öffentlichen Schlüssel und einer kurzen Beschreibung.
