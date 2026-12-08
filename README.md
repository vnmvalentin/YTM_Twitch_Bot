# YTM Twitch Bot

**Twitch-Chatbot für Song Requests aus YouTube Music – inklusive OBS-Overlay.**

Zuschauer wünschen sich Songs per Chat-Befehl oder Kanalpunkte, der Bot sucht sie auf YouTube Music, reiht sie nach deinen Regeln in die Warteschlange ein und zeigt den aktuellen Song live als Overlay in OBS an. Läuft als schlanke Windows-Hintergrund-App, auf Deutsch und Englisch.

Neu in 3.0: Wunsch-Regeln für eine faire Reihenfolge, Gratis-Wünsche für Unterstützer, fünf Overlay-Stile und – wenn du willst – eine eigene Seite für deinen Kanal auf [vnmvalentin.de](https://vnmvalentin.de), auf der Zuschauer wünschen und deine Mods die Wiedergabe steuern.

![.NET](https://img.shields.io/badge/.NET-10-512BD4) ![Platform](https://img.shields.io/badge/Platform-Windows-0078D6) ![WPF](https://img.shields.io/badge/UI-WPF-2A9DF4)

<p align="center">
  <img src="assets/screenshot-dashboard.png" width="70%" alt="Dashboard">
</p>

---

## Inhalt

- [Features](#features)
- [Voraussetzungen](#voraussetzungen)
- [Installation](#installation)
- [Einrichtung](#einrichtung)
  - [1. Pear Desktop verbinden](#1-pear-desktop-verbinden)
  - [2. Mit Twitch verbinden](#2-mit-twitch-verbinden)
  - [3. Befehle & Berechtigungen](#3-befehle--berechtigungen)
  - [4. Kanalpunkte-Belohnungen](#4-kanalpunkte-belohnungen)
  - [5. OBS-Overlay einrichten](#5-obs-overlay-einrichten)
  - [6. Dual-PC-Setup (optional)](#6-dual-pc-setup-optional)
  - [7. Wunsch-Regeln & Gratis-Wünsche](#7-wunsch-regeln--gratis-wünsche)
  - [8. Kanalseite auf vnmvalentin.de (optional)](#8-kanalseite-auf-vnmvalentinde-optional)
- [Chat-Befehle](#chat-befehle)
- [Konfiguration & Daten](#konfiguration--daten)
- [Support](#support)

---

## Features

**Song Requests**
- Songwünsche per Chat-Befehl (`!sr`) **oder** per Kanalpunkte-Belohnung
- Erkennt YouTube-Links, YouTube-Music-Links **und** Spotify-Links (wird automatisch auf YouTube Music gesucht)
- Intelligentes Matching (Titel/Artist-Abgleich, erkennt Remixes/Live-Versionen/Karaoke & Co., damit nicht versehentlich die falsche Version läuft)
- Song wird automatisch direkt hinter den aktuell laufenden bzw. zuletzt gewünschten Song einsortiert
- Maximale Songdauer einstellbar
- Blockliste für Artists/Songs und für einzelne Nutzer
- Punkte werden bei Fehlern automatisch erstattet (Song nicht gefunden, blockiert, zu lang, YTM nicht erreichbar) – erfolgreiche Einlösungen bleiben zur manuellen Bestätigung stehen

**Wunsch-Regeln** *(neu in 3.0)*
- Höchstzahl offener Wünsche je Person (eigene Grenze für Abos und VIPs), Wartezeit zwischen zwei Wünschen
- Sperre für Songs, die gerade erst liefen oder schon in der Warteschlange stehen
- Abwechselnd nach Person: erst bekommt jede Person einen Song, dann jede ihren zweiten
- Vorrang für Abos und VIPs (in ihrer Runde oder vor allen anderen) – Mods, VIPs und Abos kommen direkt von Twitch
- Wünsche mit einem Schalter an- und abstellen; bei Kanalpunkten wird jeder abgelehnte Wunsch erstattet, mit Grund im Chat
- Gratis-Wünsche für Unterstützer: je verschenktem Abo ein Wunsch (wahlweise auch für Bits oder das eigene Abo), der auch dann geht, wenn `!sr` aus ist
- Offene Wünsche und Gratis-Wünsche überstehen einen Neustart der App

**Kanalseite auf vnmvalentin.de** *(neu in 3.0, optional, standardmäßig aus)*
- Eigene Seite `vnmvalentin.de/songs/<kanal>`: laufender Song, Wunschliste, Verlauf
- Zuschauer wünschen dort mit ihrer Twitch-Anmeldung und wählen den richtigen Treffer selbst aus
- Fernbedienung für deine Mods: überspringen, Pause, Wünsche verschieben/entfernen, sperren, Regeln ändern
- Statistik und ein Rückblick nach jedem Stream in deinen Discord (über eine Webhook-Adresse)

**Warteschlange**
- Dashboard mit aktuellem Song und den nächsten Titeln
- Songs per Drag & Drop in der Warteschlange verschieben oder entfernen
- Volle Warteschlangenansicht separat einsehbar

**OBS-Overlay**
- Fünf Stile: **Karte**, **Leiste** (schmale Zeile über die ganze Bildbreite), **Wunschliste** (laufender Song plus die nächsten 3–5 Wünsche mit Namen), **Nur Text** und **Einblender** (kommt bei jedem neuen Song kurz ins Bild)
- Zeigt Cover, Titel, Artist und einen Fortschrittsbalken mit sekundengenauer, flüssiger Zeitanzeige
- Reagiert auf die Musik: pulsiert im Takt und zeigt einen Equalizer (liest das gewählte Wiedergabegerät mit)
- Akzentfarbe passt sich automatisch dem Cover an, Cover als unscharfer Hintergrund
- „Wunsch von …“-Badge zeigt, wer den laufenden (und den nächsten) Song gewünscht hat
- "Als Nächstes"-Panel: dauerhaft sichtbar oder blendet sich automatisch kurz vor Songende ein
- Frei skalierbar, optional bei Pause automatisch ausblenden
- Vollständig im Browser konfigurierbar (Größe, Farben, Transparenz, Effekte …) mit Live-Vorschau – kein Editieren von Dateien nötig
- Läuft als eigener kleiner Webserver, URL wird einfach als Browser-Quelle in OBS eingefügt

<p align="center">
  <img src="assets/overlay-stile.png" width="85%" alt="Die fünf Overlay-Stile">
</p>

**Oberfläche** *(neu in 3.0)*
- Dashboard als Startseite: was läuft und wer es gewünscht hat, Pause und Überspringen, Stand aller Verbindungen, Wünsche mit einem Schalter auf und zu
- Fünf Farbvorlagen (unter **Allgemein**): Türkis, Koralle, Bernstein, Violett wie in 2.x, Hell
- Einrichtung in drei Schritten beim ersten Start (Pear Desktop, Twitch, Overlay), jederzeit wieder über das Dashboard

**Sonstiges**
- Deutsch und Englisch – App, Chat-Antworten, Overlay und Overlay-Einstellung (Sprache unter **Allgemein**); selbst geschriebene Antworttexte bleiben, wie sie sind
- Autostart mit Windows
- Automatische Updates
- Dual-PC-Unterstützung (Bot läuft auf einem PC, Musik auf einem anderen)

---

## Voraussetzungen

| Voraussetzung | Hinweis |
|---|---|
| **Windows 10/11 (x64)** | Der Bot ist eine WPF-Desktop-App |
| **[Pear Desktop](https://github.com/pear-devs/pear-desktop)** | YouTube-Music-Desktop-Client mit lokaler API – darüber steuert der Bot die Wiedergabe |
| **Ein Twitch-Account** | Für den Bot selbst – kann dein Hauptaccount oder ein separater Bot-Account sein |
| **OBS Studio** *(optional)* | Nur nötig, wenn du das Song-Overlay im Stream zeigen willst |

---

## Installation

1. Aktuellste Version aus den [Releases](https://github.com/vnmvalentin/YTM_Twitch_Bot/releases) herunterladen und entpacken.
2. `YtmTwitchBot.exe` starten – keine Installation nötig, läuft portabel.
3. Der Bot prüft beim Start automatisch auf Updates.

---

## Einrichtung

Beim ersten Start führt dich die App in drei Schritten durch Pear Desktop, Twitch und das Overlay (später wieder: **Dashboard → Einrichtung öffnen**). Die Schritte im Einzelnen:

### 1. Pear Desktop verbinden

1. [Pear Desktop](https://github.com/pear-devs/pear-desktop) installieren, öffnen und einen Song abspielen.
2. In Pear Desktop: **Einstellungen → Erweiterungen → API-Server → aktivieren**.
3. Autorisierungs-Methode auf **„Keine Autorisierung"** stellen.
4. Im Bot unter **YouTube Music** den Port eintragen (Standard: `26538`) – passt in der Regel ohne Änderung.

### 2. Mit Twitch verbinden

1. Im Bot zum Tab **Twitch** wechseln und **„Mit Twitch verbinden"** klicken.
2. Im sich öffnenden Browser-Fenster mit dem gewünschten Account einloggen und die Berechtigung bestätigen.
3. Der Bot verbindet sich danach automatisch mit deinem Chat (EventSub/IRC) – Status unten rechts in der App ("Twitch") wird grün.

> Ein eigener Twitch-Developer-App-Eintrag ist **nicht** nötig, die Anmeldung ist bereits im Bot integriert.

> Seit 3.0 fragt der Bot zusätzlich, ob er deine Mods, VIPs und Abonnenten lesen darf (für die Wunsch-Regeln und die Kanalseite). Wer von einer 2.x-Version kommt, meldet sich einmal neu an – eine Leiste oben in der App weist darauf hin.

### 3. Befehle & Berechtigungen

Unter **Befehle & Belohnungen → Befehle & Berechtigungen** lässt sich pro Befehl einstellen:
- Aktiv/Inaktiv
- Alias (z. B. `!sr`, mehrere Aliase mit `;` trennen)
- Wer den Befehl nutzen darf (Alle / Subs / VIPs / Mods)

Unter **Chat-Antworten** lassen sich alle Chat-Antworten frei anpassen (Platzhalter wie `{user}`, `{artist}`, `{title}` werden per Info-Symbol angezeigt).

### 4. Kanalpunkte-Belohnungen

1. Unter **Befehle & Belohnungen → Kanalpunkte Belohnungen** auf **„+ Neu erstellen"** klicken (für Song-Request und/oder Skip).
2. Name und Punktekosten festlegen.

> ⚠️ Belohnungen **müssen** über den Bot selbst erstellt werden (`+ Neu erstellen`), nicht manuell auf der Twitch-Seite. Twitch erlaubt das automatische Einlösen/Erstatten von Punkten nur bei Belohnungen, die von der jeweiligen App erstellt wurden.

### 5. OBS-Overlay einrichten

1. Unter **Overlay** den Webserver aktivieren.
2. Auf **„⚙️ Overlay-Konfiguration im Browser öffnen"** klicken.
3. Im Browser oben den **Stil** wählen, dann Farben, Größe etc. nach Wunsch einstellen (wirkt sofort in der Live-Vorschau) und rechts oben auf **„Link für OBS kopieren"** klicken.
4. In OBS: **Quelle hinzufügen → Browser-Quelle** → Link einfügen → Breite/Höhe so setzen, wie die Einstellungsseite sie unter der Vorschau nennt (die Größe hängt vom Stil ab; die Leiste ist so breit wie dein Bild).
5. Für Takt-Effekte und Equalizer unter **Overlay** bei **Audio** das Wiedergabegerät wählen, auf dem deine Musik läuft (Standard: Windows-Standardgerät).

<p align="center">
  <img src="assets/screenshot-songrequest.png" width="70%" alt="Song Request Einstellungen">
</p>

### 6. Dual-PC-Setup (optional)

Läuft die Musik (Pear Desktop) auf einem **anderen** PC als der Bot (z. B. separater Stream-PC), unter **Zwei PCs** die lokale Netzwerk-IP des Musik-PCs eintragen. Bei einem Single-PC-Setup bleibt hier `127.0.0.1` stehen.

### 7. Wunsch-Regeln & Gratis-Wünsche

Unter **Wunsch-Regeln** stellst du ein, wer wie oft wünschen darf und in welcher Reihenfolge Wünsche laufen. Drei Vorlagen (**Locker**, **Standard**, **Streng**) setzen die Grenzen auf einmal; darunter steht, was dein Chat an der Grenze liest. Die Regeln gelten gleich für Chat, Kanalpunkte und die Kanalseite. Standard: 3 offene Wünsche je Person (Abos und VIPs 4), 1 Minute Wartezeit, kein Song, der in den letzten 60 Minuten lief, abwechselnd nach Person, Abos und VIPs rücken in ihrer Runde nach vorne. Mods sind auf Wunsch ausgenommen. Jede Regel lässt sich einzeln abschalten, Änderungen gelten sofort.

Unter **Gratis-Wünsche** legst du fest, wofür Zuschauer einen Gratis-Wunsch bekommen (je verschenktem Abo, wahlweise Bits oder das eigene Abo) und wie lange er gilt. Ein Gratis-Wunsch wird nur verbraucht, wenn der normale Weg gesperrt ist (Befehl aus, keine Berechtigung, Grenze erreicht), und nur, wenn der Song wirklich in der Warteschlange landet. Die Antworten dazu stehen mit allen anderen unter **Chat-Antworten**.

### 8. Kanalseite auf vnmvalentin.de (optional)

Unter **Kanalseite** den Schalter **„Mit vnmvalentin.de verbinden"** einschalten. Der Bot meldet sich einmal mit deiner Twitch-Anmeldung, danach ist deine Seite unter `vnmvalentin.de/songs/<dein Kanal>` erreichbar. Dort siehst du als Streamer zusätzlich **Verwalten** (was die Seite zeigt, Discord-Rückblick, was deine Mods getan haben, Verlauf löschen, trennen).

- Der Bot baut die Verbindung selbst auf – du musst keinen Port freigeben.
- Aus (Standard) heißt: der Bot schickt **keine einzige** Anfrage an die Website, alles läuft wie bisher.
- Wünsche über die Seite kosten keine Kanalpunkte, zählen aber gegen dieselben Grenzen. Du kannst sie auf Abos und VIPs beschränken oder ganz abschalten.

---

## Chat-Befehle

| Befehl | Standard-Alias | Standard-Berechtigung | Beschreibung |
|---|---|---|---|
| Song Request | `!sr` *(standardmäßig deaktiviert)* | Alle | Song zur Warteschlange hinzufügen |
| Aktueller Song | `!song` | Alle | Zeigt aktuell laufenden Song (+ Wunsch-User, falls vorhanden) |
| Warteschlange | `!q`, `!queue` | Alle | Zeigt die nächsten Songs |
| Skip | `!skip` | Mods | Überspringt den aktuellen Song |
| Letzter Song | `!lastsong`, `!prev` | Alle | Zeigt den zuletzt gespielten Song |
| Wunsch zurück | `!undo`, `!wrongsong` | Alle | Entfernt den eigenen letzten Wunsch aus der Warteschlange (Kanalpunkte werden erstattet). Mods: `!undo @name` |
| Vote-Skip | `!voteskip`, `!vs` | Alle | Stimme zum Überspringen – ab der eingestellten Stimmenzahl (Standard 3) wird geskippt |
| Gratis-Wünsche | `!gutschein`, `!voucher` | Alle | Zeigt den eigenen Stand. Mods vergeben Gratis-Wünsche von Hand: `!gutschein @name 2` |

Aliase und Berechtigungen sind pro Befehl frei einstellbar (siehe [Befehle & Berechtigungen](#3-befehle--berechtigungen)).

---

## Konfiguration & Daten

Alle Einstellungen (inkl. Twitch-Zugangsdaten) werden lokal in `settings.json` neben der `.exe` gespeichert. Offene Wünsche und Gratis-Wünsche liegen in `requests.json` daneben.

> 🔒 **`settings.json` enthält deinen Twitch-Zugangs-Token und – wenn die Kanalseite verbunden ist – den Schlüssel deiner Kanalseite. Niemals teilen oder öffentlich hochladen** (z. B. in Screenshots, Support-Anfragen oder Backups).

---

## Support

Fragen, Probleme oder Vorschläge? Komm auf den **[Discord-Server](https://discord.gg/RUTPseGJBn)**.

Ein vollständiges Changelog aller Versionen findest du direkt in der App unter **System → Changelog**.

---

## English

YTM Twitch Bot takes song requests from Twitch chat (`!sr`) and channel points, finds them on YouTube Music and queues them in [Pear Desktop](https://github.com/pear-devs/pear-desktop) – with request rules (limits per person, wait time, take turns, priority for subs and VIPs), free requests for supporters, five OBS overlay styles and an optional channel page at `vnmvalentin.de/songs/<channel>` where viewers request with their Twitch login and your mods get a remote control. App, chat replies and overlay are available in English: **General → Language**. Download from the [Releases](https://github.com/vnmvalentin/YTM_Twitch_Bot/releases), no installation needed (Windows 10/11 x64).
