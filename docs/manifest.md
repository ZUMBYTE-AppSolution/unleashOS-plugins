# Aufbau eines Plugins

Entwurf für Version 0.7. Änderungen sind bis dahin möglich.

```text
name-1.0.0.ulp
├── plugin.json     Manifest
├── ui/             Oberfläche (optional)
├── bin/            Dienst je Prozessor, z. B. bin/amd64/dienst (optional)
└── plugin.sig      Signatur über alle anderen Dateien
```

## Manifest

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `id` | ja | Eindeutig, Kleinbuchstaben, z. B. `de.example.luefter` |
| `name` | ja | Anzeigename |
| `version` | ja | Nach SemVer, z. B. `1.0.0` |
| `description` | ja | Kurzer Text in `de` und möglichst `en` |
| `repository` | ja | Adresse des GitHub-Repositorys. Von dort kommen Updates |
| `unleashos` | ja | Benötigte Version, z. B. `>=0.7.0` |
| `arch` | mit Dienst | `amd64`, `arm64` |
| `ui` | nein | Startseite unter `ui/`, z. B. `index.html` |
| `service` | nein | Programmname unter `bin/<Prozessor>/` |
| `permissions` | ja | Liste der Rechte, kann leer sein |

## Rechte

| Recht | Erlaubt |
|---|---|
| `ui` | Eigener Bereich in der Oberfläche |
| `network.out` | Ausgehende Verbindungen |
| `network.listen` | Einen eigenen Port öffnen |
| `system.read` | Messwerte des Servers lesen |
| `docker.read` | Container und deren Zustand lesen |
| `docker.control` | Container starten und stoppen |
| `storage:<Freigabe>` | Eine Freigabe lesen und schreiben |
| `storage:<Freigabe>:ro` | Eine Freigabe nur lesen |
| `notify` | Hinweise anzeigen |

Vollzugriff auf das System ist nicht vorgesehen.
