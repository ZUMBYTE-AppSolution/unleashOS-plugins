<p align="center"><img src="logo.svg" width="88" height="88" alt="unleashOS"></p>
<h1 align="center">unleashOS Plugins</h1>
<p align="center">Katalog und Vorlage für Erweiterungen von unleashOS</p>
<p align="center"><b>Deutsch</b> · <a href="README.en.md">English</a> · <a href="https://github.com/ZUMBYTE-AppSolution/unleashOS">unleashOS</a></p>

> [!IMPORTANT]
> **Plugins lassen sich noch nicht installieren.** Das Pluginsystem ist für Version 0.7 geplant, der Katalog ist deshalb noch leer. Das hier beschriebene Format ist ein Entwurf und kann sich bis dahin ändern.

## Inhalt

| Datei | Zweck |
|---|---|
| [`katalog.json`](katalog.json) | Liste der Plugins. unleashOS liest sie ohne Konto und ohne API-Schlüssel |
| [`docs/manifest.md`](docs/manifest.md) | Aufbau eines Plugins, Angaben im Manifest und Rechte |
| [`schema/`](schema) | JSON-Schemas zum Prüfen von Manifest und Katalog |
| [`vorlage/`](vorlage) | Manifest als Ausgangspunkt für ein eigenes Plugin |

## So sind Plugins gedacht

- Ein Plugin ist ein signiertes Archiv mit der Endung `.ulp`. Es enthält ein Manifest und bei Bedarf eine Oberfläche und einen Dienst.
- Plugins laufen getrennt vom System. Sie bekommen nur Rechte, die im Manifest stehen und bei der Installation bestätigt wurden.
- Updates kommen aus den Releases des jeweiligen Repositorys.
- Jedes Plugin bleibt im Repository seines Entwicklers. Hier steht nur der Verweis darauf.

## Plugin vorschlagen

Öffne ein [Issue](https://github.com/ZUMBYTE-AppSolution/unleashOS-plugins/issues) mit der Adresse des Repositorys und einer kurzen Beschreibung. Aufgenommen wird erst, wenn das Pluginsystem fertig ist.
