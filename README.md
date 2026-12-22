# WSG Oberhausen – Wasserball-Kalender

[![Kalender](https://github.com/SeSIx/WSG-Oberhausen-Calendar/actions/workflows/update-calendar.yml/badge.svg)](https://github.com/SeSIx/WSG-Oberhausen-Calendar/actions/workflows/update-calendar.yml)

Alle Spiele der WSG Oberhausen mit Uhrzeit, Bad und Ergebnis zum Abonnieren.
Die Daten kommen vom Deutschen Schwimm-Verband (DSV) und werden mehrmals täglich
automatisch aktualisiert.

## Abonnieren

Füge den Link als **Abo** hinzu, nicht als Import. Dann kommen neue Spiele,
Verlegungen und Ergebnisse von selbst.

| Mannschaft | Link |
|---|---|
| **Herren I + II und Vereinstermine** | `https://sesix.github.io/WSG-Oberhausen-Calendar/wsgo_termine.ics` |
| Herren I | `https://sesix.github.io/WSG-Oberhausen-Calendar/wsgo_herren_1.ics` |
| Herren II | `https://sesix.github.io/WSG-Oberhausen-Calendar/wsgo_herren_2.ics` |
| Masters | `https://sesix.github.io/WSG-Oberhausen-Calendar/wsgo_masters.ics` |
| Damen | `https://sesix.github.io/WSG-Oberhausen-Calendar/wsgo_damen.ics` |
| U16 | `https://sesix.github.io/WSG-Oberhausen-Calendar/wsgo_u16.ics` |
| U14 | `https://sesix.github.io/WSG-Oberhausen-Calendar/wsgo_u14.ics` |
| U12 | `https://sesix.github.io/WSG-Oberhausen-Calendar/wsgo_u12.ics` |
| U10 | `https://sesix.github.io/WSG-Oberhausen-Calendar/wsgo_u10.ics` |
| Nur Vereinstermine | `https://sesix.github.io/WSG-Oberhausen-Calendar/wsgo_vereinstermine.ics` |

- **iPhone:** Einstellungen → Apps → Kalender → Accounts → Account hinzufügen →
  Andere → Kalenderabo hinzufügen
- **Google Kalender:** am Computer auf [calendar.google.com](https://calendar.google.com)
  unter Einstellungen → Kalender hinzufügen → Per URL. Danach erscheint er auch auf
  dem Handy.

Wie schnell Änderungen ankommen, hängt von der Kalender-App ab. Bei Google kann es
bis zu einem Tag dauern.

## Technik

Dieses Repository enthält nur die Daten der WSG Oberhausen: die Einstellungen in
`club.toml`, die Vereinstermine in `custom_events.json` und die fertigen Kalender.
Der Code liegt in [SGW-Essen-Calendar](https://github.com/SeSIx/SGW-Essen-Calendar).
