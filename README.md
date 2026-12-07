# A320 Hub Updates

Ordner pro Programm:

- `updates/display` — A320 Display
- `updates/speak` — Fenix Speak (eigener Update-Ordner)
- `updates/overview` — A320 Überblick (eigener Update-Ordner)
- `updates/toggle` — Fenix Toggle

In jedem Ordner liegt `latest.json`:

- `url` / `installer` / `ready` — Inno-Setup nur für den Button Installieren
- `updateUrl` / `update` / `updateReady` — Update-Paket (Zip) nur für den Button Update

Toggle und Speak bleiben aus, bis Inno und Update-Paket fertig sind.
