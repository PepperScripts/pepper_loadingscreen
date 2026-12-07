# Changelog

Alle nennenswerten Änderungen. Format: [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionen: [SemVer](https://semver.org/lang/de/).

## [Unreleased]

## [1.1.1] - 2026-12-07

### Fixed

- Startet wieder auf normalen FiveM-Servern: das Cfx-Paket 1.1.0 verlangte GTA V Enhanced („does not support the current game“) und `server/handover.lua` brach mit „bad binary format“ ab · starts again on regular FiveM servers: the Cfx package 1.1.0 required GTA V Enhanced and `server/handover.lua` failed with “bad binary format”
- `server/handover.lua` bleibt jetzt offen (nicht verschlüsselt) · `server/handover.lua` is now left open (not encrypted)

## [1.1.0] - 2026-10-31

### Added

- Echter Ladefortschritt mit Balken, Prozent und Ladephasen · real loading progress with bar, percentage and loading phases
- Begrüßung mit Spielername und Spielerzahl beim Verbinden · welcome with player name and player count on connect
- Wechselnde Infokarten und optionaler QR-Code · rotating info cards and optional QR code
- Drei Layouts: classic, center, side · three layouts: classic, center, side
- Automatische Sprachwahl (`locale: "auto"`) · automatic language selection
- `html/custom.js` für eigene Einstellungen, die Updates überstehen · `html/custom.js` for own settings that survive updates

## [1.0.0] - 2026-09-26

### Added

- Intro-Video, das nahtlos in ein Loop-Video übergeht (beide austauschbar, auch als Bild) · intro video flowing seamlessly into a loop video (both replaceable, image possible)
- Servername, Untertitel und Ladeanzeige · server name, subtitle and loading indicator
- Wechselnde Tipps mit Zähler und Zeitbalken · rotating tips with counter and timer bar
- Deutsch und Englisch, Akzentfarbe, Abdunklung, Video-Ton · German and English, accent color, darkening, video sound
