# E-Mail-Setup

> Stand: 29.10.2026. Google Workspace, ein Hauptkonto mit Aliasen. Gelesen wird in Apple Mail (Mac + iPhone), Gmail-Labels erscheinen dort als Ordner.

## Adressen

Die Mail-Domain ist **fotoatelier-yvonne.com** (nicht .at).

| Adresse | Art | Gmail-Label / Ordner | Posteingang |
|---|---|---|---|
| fotocoach@fotoatelier-yvonne.com | Hauptkonto | `fotocoach` | bleibt im Posteingang |
| info@fotoatelier-yvonne.com | Alias (u. a. WordPress-Kontaktformular) | `info` | überspringt Posteingang |
| team.fotocoach@fotoatelier-yvonne.com | Alias | `team.fotocoach` | überspringt Posteingang |
| fotoyvonne@outlook.com | Weiterleitung von Outlook | `Outlook` | überspringt Posteingang |

Mails, die zusätzlich an fotocoach@ gehen, bleiben immer im Posteingang.

## Filter

- Filter-Datei zum Import: `outputs/gmail/gmail-filter-postfaecher.xml`
- `to:` + `deliveredto:` greifen für info@ und team.fotocoach@. Für fotocoach@ nur `to:` verwenden, `deliveredto:fotocoach@` trifft jede Mail im Konto. Für Outlook greift nur `to:`.
- Claudes Gmail-Connector kann Labels anlegen und Mails sortieren, aber keine Filter anlegen.

## Bestehende Ordner aus der Migration

`fotocoach`, `info`, `team.fotocoach` und `Outlook` enthalten die übernommenen alten Postfächer mit Unterordnern (z. B. `info/Posteingang`, `Outlook/Archiv`). Daneben gibt es eigene Labels wie `Rechnungen`, `Coachingverträge`, `Kurszugänge`, `Mails löschen`.
