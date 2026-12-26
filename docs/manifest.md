# Aufbau eines Plugins

Das Format kann sich bis Version 1.0 noch ändern.

```text
plugin.ulp          ZIP-Archiv, höchstens 100 MB, entpackt 300 MB
├── plugin.json     Manifest
├── ui/             Oberfläche (optional)
├── bin/            Dienst je Prozessor, z. B. bin/amd64/dienst (optional)
├── LICENSE         optional
├── README.md       optional
└── plugin.sig      Signatur über alle anderen Dateien
```

Andere Dateien lehnt unleashOS ab. Mindestens eine Oberfläche oder ein Dienst muss enthalten sein.

## Veröffentlichen

Hänge das Archiv unter dem Namen `plugin.ulp` an ein Release auf GitHub. Das Tag ist die Version, mit oder ohne `v`, zum Beispiel `v1.0.0`. unleashOS liest immer das neueste Release, Vorabversionen bleiben außen vor.

## Manifest

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `id` | ja | Eindeutig, Kleinbuchstaben, z. B. `de.example.luefter` |
| `name` | ja | Anzeigename |
| `version` | ja | Nach SemVer, z. B. `1.0.0` |
| `description` | ja | Kurzer Text in `de` und möglichst `en` |
| `repository` | ja | Adresse des GitHub-Repositorys. Von dort kommen Updates |
| `unleashos` | ja | Mindestversion, z. B. `>=0.1.0` |
| `arch` | mit Dienst | `amd64`, `arm64` |
| `ui` | nein | Startseite unter `ui/`, z. B. `index.html`. Braucht das Recht `ui` |
| `service` | nein | Programmname unter `bin/<Prozessor>/` |
| `port` | mit `network.listen` | Port im Heimnetz ab 1024, außer 3128 und 8080 |
| `settings` | nein | Einstellungen, die unleashOS als Formular anzeigt |
| `permissions` | ja | Liste der Rechte, kann leer sein |

Eine Einstellung hat `key`, `type` (`text`, `number`, `bool`, `select`, `secret`) und `label` mit `de` und `en`, wahlweise `default` und bei `select` die `options`. Alle Werte sind Texte, auch `"true"` und `"5"`.

## Rechte

| Recht | Erlaubt |
|---|---|
| `ui` | Eigener Bereich in der Oberfläche |
| `network.out` | Ausgehende Verbindungen ins Internet und ins Heimnetz, nicht zum Server selbst |
| `network.listen` | Einen eigenen Port öffnen |
| `system.read` | Messwerte des Servers lesen |
| `docker.read` | Container und deren Zustand lesen |
| `docker.control` | Container starten und stoppen, nur zusammen mit `docker.read` |
| `storage:<Freigabe>` | Eine Freigabe lesen und schreiben |
| `storage:<Freigabe>:ro` | Eine Freigabe nur lesen |
| `notify` | Hinweise anzeigen |

Vollzugriff auf das System ist nicht vorgesehen.

## Dienst

Der Dienst ist ein statisch gebundenes Linux-Programm, zum Beispiel aus Go mit `CGO_ENABLED=0`. Im Sandkasten gibt es weder Shell noch Bibliotheken. Höchstens 512 MB Speicher und 256 Prozesse sind möglich.

| Ort | Inhalt |
|---|---|
| `/data` | Eigene Daten, bleiben bei Updates erhalten |
| `/plugin` | Inhalt des Archivs, nur lesbar |
| `/storage/<Freigabe>` | Erlaubte Freigaben |
| `/tmp` | Zwischenablage, wird beim Beenden geleert |

| Variable | Bedeutung |
|---|---|
| `PORT` | Auf `127.0.0.1:PORT` erwartet unleashOS HTTP. Nur Pfade unter `/api/` sind erreichbar, und nur aus der eigenen Oberfläche |
| `UNLEASH_API` | Socket der Schnittstelle unten |
| `LISTEN_PORT` | Port aus dem Manifest. Anfragen aus dem Heimnetz kommen im Sandkasten auf demselben Port an |
| `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY` | Vermittler für ausgehende Verbindungen (HTTP und SOCKS5). Direkte Verbindungen und eigene DNS-Abfragen gehen nicht |

Beim Anhalten kommt `SIGTERM`, nach drei Sekunden wird das Programm beendet. Stürzt es fünfmal in zehn Minuten ab, bleibt es aus.

### Schnittstelle

HTTP über den Unix-Socket aus `UNLEASH_API`:

| Aufruf | Recht | Ergebnis |
|---|---|---|
| `GET /v1/plugin` | – | Kennung, Version, Rechte |
| `GET /v1/settings` | – | Werte der Einstellungen. Nach einer Änderung startet der Dienst neu |
| `GET /v1/system` | `system.read` | Prozessor, Arbeitsspeicher, Netz, Laufwerke |
| `GET /v1/containers` | `docker.read` | Name, Image und Zustand |
| `POST /v1/containers/{name}/{start,stop,restart}` | `docker.control` | |
| `POST /v1/notices` | `notify` | Hinweis mit `level` (`info`, `warn`, `crit`), `title`, `text` |

## Oberfläche

Die Seiten laufen in einem abgeschotteten Rahmen. Cookies, `localStorage` und fremde Adressen sind gesperrt, eigene Skripte und Stile gehören in eigene Dateien oder direkt in die Seite.

```html
<link rel="stylesheet" href="_unleash/unleash.css">
<script src="_unleash/unleash.js"></script>
<script src="app.js"></script>
```

`unleash.css` bringt das Aussehen von unleashOS mit, hell und dunkel. `unleash.js` stellt `unleash.lang` (`de` oder `en`), `unleash.theme` und `unleash.api(pfad, methode, daten)` bereit. `unleash.api('/geraete')` ruft `/api/geraete` im eigenen Dienst auf.

## Signatur

`plugin.sig` ist JSON mit `key` (öffentlicher Ed25519-Schlüssel, 32 Byte) und `sig` (Signatur, 64 Byte), beide in Base64. Unterschrieben wird dieser Text in UTF-8:

```text
unleashOS-Plugin 1
<SHA-256 in Hex, klein>  <Pfad>
<SHA-256 in Hex, klein>  <Pfad>
```

Enthalten sind alle Dateien außer `plugin.sig`, nach Pfad byteweise sortiert. Zwischen Prüfsumme und Pfad stehen zwei Leerzeichen, jede Zeile endet mit `\n`. Bewahre den privaten Schlüssel sicher auf: Ohne ihn sind keine Updates möglich.
