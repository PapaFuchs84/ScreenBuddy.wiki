<p align="center"><img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/v2.10.0/docs/logo/fuchslabs-logo.png" alt="FuchsLabs" width="96"></p>

# ScreenBuddy 2.19.1

**Deutsch** · [English](#english)

ScreenBuddy zeigt Systemwerte, Freunde, Spielstände, Blogs, Smart-Home-Werte, Streaming-Neustarts, Fußball und Spotify auf USB-Display, Monitor und Companion-Geräten.

[Download 2.19.0](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/v2.19.0) · [Schnellstart](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/ANLEITUNG.md) · [Dokumentation](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/DOKUMENTATION.md) · [Game-Mode](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/GAME-MODE.md) · [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.md)

**Neu in 2.19.1 (16.12.2026):** Autostart-Fix: Ein zweiter Bildschirm bleibt nach dem Windows-Start nicht mehr leer; ScreenBuddy sucht ihn selbst erneut. **Neu in 2.19.0 (12.12.2026):** Die Game-Mode-Ansicht kann als **dauerhafte Seite** mit Live-Daten im Seitenwechsel bleiben (**Seiten › Game-Mode › Modus**); ohne Spiel steht dort „Kein Spiel“. **Neu in 2.18.1 (11.12.2026):** Weniger Hintergrundlast (Spielerkennung 36 → 14 ms je Durchlauf) und kein Bildkopieren mehr je Companion-Versand. **Neu in 2.18.0 (09.12.2026):** **Mehrere Ausgabegeräte gleichzeitig:** beliebige Kombinationen aus USB-Displays (auch mehrere), Monitoren (HDMI/USB, Touch je Monitor) und Netzwerk-Companions, verwaltet unter Anzeige → Ausgabegeräte (bis 8). Fällt ein Gerät aus, laufen die anderen weiter. Alte Einstellungen werden übernommen. [Details](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/FUNKTIONEN.md#mehrere-ausgabegeräte-gleichzeitig) **Neu in 2.17.3 (07.12.2026):** Battlefield-6-Rangliste findet auch bisher fehlende Konten, korrigiert falsche IDs und zeigt bei Ausfall die letzten Werte mit „Stand …“. **Neu in 2.17.2 (07.12.2026):** FuchsDeck-Seite im gewählten Farbdesign, Editor unter Seiten → Deck-Tasten. **Neu in 2.17.1 (07.12.2026):** FuchsDeck-Tasten in 3D, Statuspunkte in der Seitenleiste. **Neu in 2.17.0 (07.12.2026):** **FuchsDeck**, eigene Tastenseiten für Touch-Bildschirm und Companion-App (Seiten → Deck-Tasten). [FuchsDeck](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/FUNKTIONEN.md#fuchsdeck-eigene-tasten-ab-2170) **Neu in 2.16.1 (06.12.2026):** Fußball-Seite kennt jetzt die **Premier League** (Liga wählbar, Favoriten, Live-Stand, Tabelle; Daten von OpenLigaDB, ohne Anmeldung). **Neu in 2.16.0 (05.12.2026):** Seite **Fußball** mit bis zu fünf Lieblingsvereinen (nächstes Spiel mit Live-Stand und Torschützen, Tabelle, voraussichtlicher Sender; Daten von OpenLigaDB, ohne Anmeldung) unter Einstellungen → Fußball, und das Theme **Taktik-HUD** unter Farben & Design. [Fußball](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/DOKUMENTATION.md) · [Themes](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/THEMES.md)

**Davor, 2.15.2 (26.11.2026):** KI-Status-Seite mit der einheitlichen oberen Leiste. Davor, 2.15.1 (26.11.2026): Einheitliche obere Leiste auf Plugin-Seiten, eigenen Ansichten (inkl. Game-Mode-Ansicht) und im Hardware-HUD. Companion bleibt 1.2.0. Davor, 2.15.0 (22.11.2026): Theme „Vice Sunset" (Pastell-Retro-Dämmerung) unter Farben & Design: Display-Kopfzeile mit Sonne und Palmen, native und Web-Einstellungen, Game-Mode-Intro mit Comic-Szene, Titel in Bangers (SIL OFL). Companion bleibt 1.2.0. [Details](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/THEMES.md#vice-sunset-neu)

**Neu in 2.14.0 (21.11.2026):** Eigener Anzeigename pro Freund in der Freundesliste (Discord, Steam, Xbox, PlayStation): erscheint statt des Plattformnamens auf Display und Companion; Einstellungen → Freunde → Anzeigenamen.

**Vorher in 2.13.0 (18.11.2026) mit Companion 1.2.0:** Seitenübergänge werden direkt auf dem Gerät animiert (bildschirmsynchron, robust gegen WLAN-Schwankungen; Redmi 8 Frametime p99 23–24 → 18–21 ms, BeyondTV p99 ~60 → 25–35 ms), Animationsrate-Standard 60 Bilder/s, Store-Version übernimmt Einstellungen der EXE-Installation. Ältere Companion-Versionen funktionieren weiter.

**Neu in 2.12.1 (15.11.2026) mit Companion 1.1.2:** flüssigere Anzeige (am Redmi 8 gemessen: Hardware-HUD, KI-Status und eigene Ansichten von 14,7–22,9 auf rund 58–59 Bilder/s), Seitenübergang „HUD-Scan“ (Einstellungen → Anzeige → Animationen), Game-Intro im HUD-Stil, Game-Mode-Fixes nach dem Neukoppeln. Messprotokoll: [Animations-Runden](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/ANIMATION-RUNDEN.md). Das EXE-Release ist unsigniert, die Store-Version folgt nach Zertifizierung. [Release](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/v2.12.1) · [Companion 1.1.2](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/companion-v1.1.2)

**Neu in 2.12.0 (14.11.2026):** Hardware-HUD, HUD-Farben (Theme/Neon/eigene), CPU-Leistung in Watt, globale Animationsrate, eigener USB-Ausgabethread. [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.md)

**Neu in 2.11.0 (08.11.2026):** Game-Mode im Cockpit-Design (große FPS-Kachel, GPU/CPU mit Ring, Verläufe), FPS-Messung per Knopfdruck, Hinweise zu Anti-Cheat-Spielen. Das EXE-Release ist unsigniert. [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.md)

**Neu: Companion 1.1.0 (09.11.2026, eigenes Release):** dunkles Design und optionale Automatik, die die Anzeige beim PC-Start öffnet und beim Beenden schließt; für gesperrte Geräte gibt es einen TCP-Fallback. Am Redmi 8 gemessen: Auto-Aus nach ca. 2,5 Minuten, Auto-Auf nach ca. 74 Sekunden (Android drosselt Alarme). Der TV schließt nur die Anzeige; Das Pixel hat Basti selbst getestet (läuft); ein echter PC-Start/-Ende am TV ist nicht gemessen. [Release](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/companion-v1.1.0) · [Anleitung](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/COMPANION.md#automatik-companion-110)

**Neu in 2.10.0 (07.11.2026):** Plugin-Seiten mit Zonen-Layout (Manifest v2) und Seiten-Editor, Eigene Ansichten, Game-Mode mit Logo-Intro, KI-Status (Claude Code und Codex), Sperrzone pro Gerät, Standard-Theme Material Orange, Spotify mit zuletzt gespieltem Titel (Tipp aufs Cover öffnet Spotify am PC), BF6-Suche per Spieler-ID. Das EXE-Release ist unsigniert. [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.md)

## Game-Mode (ab 2.11.0)

Der Game-Mode zeigt beim Spielen automatisch eine eigene Ansicht auf dem Display. Ab 2.11.0 gibt es die **Cockpit-Ansicht**:

- große **FPS**-Kachel mit Verlauf, **Frametime** mit Kurve, **GPU** und **CPU** mit großer Zahl und Ring, **VRAM**, **Spielzeit**, **Ping**, Spiellogo
- Warnfarben: ab 80 % gelb, ab 90 % rot
- Anlegen: **Seiten › Eigene Ansichten › + Game-Mode › Übernehmen**, danach unter **Seiten › Game-Mode** den Modus **Game-Mode** und die Ansicht wählen (oder Modus **Dauerhafte Seite**: Ansicht bleibt immer im Seitenwechsel)

![Cockpit mit echten Werten (Battlefield 6)](https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.11/de/game-mode-cockpit.png)

### FPS-Messung

ScreenBuddy liest die Windows-Present-Ereignisse (ETW) ohne Eingriff in das Spiel. Dafür braucht der Benutzer einmalig die Gruppe „Leistungsprotokollbenutzer“:

1. **Seiten › Game-Mode › FPS-Messung aktivieren** klicken (einmal Windows-Abfrage, kein Dauer-Admin).
2. Einmal **ab- und wieder anmelden**.
3. **ScreenBuddy vor dem Spiel starten.** Spiele mit Anti-Cheat (z. B. Battlefield 6 / EA) lassen neue Messsitzungen nicht mehr zu, sobald sie laufen; eine vorher angelegte Sitzung funktioniert.

Grenzen: Microsoft-Store-/UWP-Spiele, Streaming-/Cloud-Spiele und Spiele ohne DXGI-Ereignisse (z. B. reine Vulkan/OpenGL-Pfade) zeigen `n/a`. Läuft HWiNFO und verfolgt es genau dieses Spiel, nutzt ScreenBuddy als Ersatz dessen „PresentMon“-Sensoren (nur lesend).

## Menü und Themes

- **Ansicht:** Übersicht, Anzeige, Seiten & Reihenfolge, **Farben & Design**.
- **Seiten:** System, Freunde, Discord, Battlefield 6, Blogs (RSS), Streaming-Neustarts, Fußball, Home Assistant, Spotify.
- **App:** Companion, Plugins, Plugin-Store, Plugin-Seite anordnen (ab 2.10.0), Updates & Autostart.

**Ansicht → Farben & Design → Themes aus dem Store**: signiertes Theme auswählen und installieren. Es ist danach automatisch ausgewählt; **Speichern & anwenden** übernimmt es. Der gemeinsame Abrufschalter bleibt unter **App → Plugin-Store**.

Cupertino blendet die Seitenliste mit ☰ ein; Fluent bietet Suche und Zurück. Material behält fünf Hauptziele: Übersicht, Ansicht, Seiten, Erweiterungen, App. Farben & Design steht dort unter Ansicht, Plugins unter Erweiterungen. Unterseiten erscheinen als Reiter oder Auswahlmenü.

[Menü- und Theme-Anleitung](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/NAVIGATION.md) · [Anonymisierte Hell-/Dunkel-Bildgalerie](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/screenshots/themes/README.md)

<img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/v2.10.0/docs/screenshots/themes/material-light.png" width="720" alt="Material Hell: Ansicht mit Farben & Design, anonymisierte Release-Aufnahme">

<p>
<img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.10/de/01-uebersicht.png" width="360" alt="Einstellungsfenster 2.10.0, Übersicht mit Live-Vorschau">
<img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.10/de/12-zonen-editor.png" width="360" alt="Zonen-Editor für Plugin-Seiten">
</p>
<p>
<img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.10/de/10-eigene-ansichten.png" width="360" alt="Eigene Ansichten: Kacheln zu eigenen Seiten kombinieren">
<img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.10/de/07-game-mode.png" width="360" alt="Game-Mode-Einstellungen">
</p>
<p><img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.10/game-mode-intro.gif" width="400" alt="Game-Mode-Intro beim Spielstart"></p>

Einstellungsfenster in 2.10.0 (Standard-Design Material Orange, Testinstanz mit Beispieldaten): Übersicht, Zonen-Editor, Eigene Ansichten, Game-Mode und das Game-Mode-Intro.

Die bebilderte DE/EN-Anleitung ist in der EXE eingebettet und über das Fuchs-Symbol → **Anleitung öffnen** erreichbar. Die neuen Bilder wurden während der Release-Prüfung aufgenommen und anschließend anonymisiert; private Rohbilder werden nicht veröffentlicht. Display-Demos verwenden Beispieldaten.

Companion ist jetzt **1.2.0** (separates Release [companion-v1.2.0](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/companion-v1.2.0)). Bei der 2.10.0-Abnahme liefen Game-Mode-Intro und KI-Status live am Redmi 8, die BF6-Rangliste am BeyondTV; das Pixel 10 Pro zeigte die Seitenrotation. Die Bildvergleichs-Suiten für eingebaute Seiten und Editor konnten ohne die Schrift Roboto nicht ausgewertet werden. USB-Display meldet Verbindung und liefert Vorschau; keine neue Kamera-/Fingerprüfung des seriellen Panels, keine serielle Bildratenmessung oder physische TV-Fernbedienungs-/Screenreader-Abnahme.

Weitere Themen: [Plugins](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PLUGIN-SYSTEM.md) · [Plugin-Tutorial](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PLUGIN-TUTORIAL.md) · [Themes](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/THEMES.md) · [Spotify](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/SPOTIFY.md) · [Companion](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/COMPANION.md) · [Alle Dokumente](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/README.md)

## English

**New in 2.19.1 (2026-12-16):** autostart fix: a second screen no longer stays empty after Windows startup; ScreenBuddy looks for it again by itself. **New in 2.19.0 (2026-12-12):** the Game Mode view can stay in the rotation as a **permanent page** with live data (**Pages › Game-Mode › Mode**); with no game it shows “No game”. **New in 2.18.1 (2026-12-11):** less background load (game detection 36 → 14 ms per pass) and no image copy per Companion frame. **New in 2.18.0 (2026-12-09):** **Several output devices at once:** any combination of USB displays (several allowed), monitors (HDMI/USB, touch per monitor) and network Companions, managed under Display → Output devices (up to 8). If one device fails, the others keep running. Old settings are migrated. [Details](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/FEATURES.en.md#several-output-devices-at-the-same-time) **New in 2.17.3 (2026-12-07):** the Battlefield 6 leaderboard finds previously missing accounts, corrects wrong IDs and keeps the last values with their date. **New in 2.17.2 (2026-12-07):** the FuchsDeck page follows your colour design; editor under Pages → Deck keys. **New in 2.17.1 (2026-12-07):** FuchsDeck keys in 3D, status dots in the sidebar. **New in 2.17.0 (2026-12-07):** **FuchsDeck**, your own key pages for touch screens and the Companion app. [Details](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/FEATURES.en.md) **New in 2.16.1 (2026-12-06):** the football page now supports the **Premier League** (selectable league, favourites, live score, table; data from OpenLigaDB, no login). **New in 2.16.0 (2026-12-05):** **Football** page with up to five favourite clubs (next match with live score and scorers, table, expected broadcaster; data from OpenLigaDB, no login) under Settings → Football, and the **Taktik-HUD** theme under Colors & design. [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.en.md)

**Earlier, 2.15.2 (2026-11-26):** AI Status page with the unified top bar. Before that, 2.15.1 (2026-11-26): Unified top bar on plugin pages, custom views (including the Game Mode view) and the Hardware HUD. Companion stays 1.2.0. Before that, 2.15.0 (2026-11-22): “Vice Sunset” theme (pastel retro dusk) under Colours & design: display header with sun and palms, native and web settings, game-mode intro with comic scene, titles in Bangers (SIL OFL). Companion stays 1.2.0. [Details](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/THEMES.md#vice-sunset-new)

**New in 2.14.0 (2026-11-21):** Custom display name per friend in the combined friends list (Discord, Steam, Xbox, PlayStation): shown instead of the platform name on display and Companion; Settings → Friends → Display names.

**Earlier in 2.13.0 (2026-11-18) with Companion 1.2.0:** page transitions are animated on the device (in sync with the display, robust against Wi-Fi jitter; Redmi 8 frame time p99 23–24 → 18–21 ms, BeyondTV p99 ~60 → 25–35 ms), default animation rate 60 frames/s, Store edition imports settings from the standalone install. Older Companion versions keep working.

**New in 2.12.1 (2026-11-15) with Companion 1.1.2:** smoother display (measured on the Redmi 8: hardware HUD, AI status and custom views from 14.7–22.9 to about 58–59 frames/s), "HUD scan" page transition (Settings → Display → Animations), HUD-style game intro, Game Mode fixes after re-pairing. Measurement log: [animation rounds](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/ANIMATION-RUNDEN.md) (German). The EXE release is unsigned; the Store version follows after certification. [Release](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/v2.12.1) · [Companion 1.1.2](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/companion-v1.1.2)

**New in 2.12.0 (2026-11-14):** hardware HUD, HUD colors (theme/neon/custom), CPU power in watts, global animation rate, dedicated USB output thread. [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.en.md)

**New in 2.11.0 (2026-11-08):** Game Mode in the Cockpit design (large FPS tile, GPU/CPU rings, history curves), FPS measurement at the click of a button, notes on anti-cheat games. The EXE release is unsigned. [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.en.md)

**New: Companion 1.1.0 (2026-11-09, separate release):** dark design and an optional automatic mode that opens the display when the PC starts and closes it when it ends; locked devices get a TCP fallback. Measured on the Redmi 8: auto-off after about 2.5 minutes, auto-on after about 74 seconds (Android throttles alarms). The TV only closes the display; Basti tested the Pixel himself (it works); a real PC start/stop on the TV was not measured. [Release](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/companion-v1.1.0) · [Guide](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/COMPANION.en.md#automatic-mode-companion-110)

**New in 2.10.0 (2026-11-07):** plugin pages with a zone layout (manifest v2) and page editor, custom views, Game Mode with logo intro, AI status (Claude Code and Codex), keepout per device, new default theme Material Orange, Spotify with last played track (tapping the cover opens Spotify on the PC), BF6 lookup by player ID. The EXE release is unsigned. [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.en.md)

[Download 2.19.0](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/v2.19.0) · [README](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/README.en.md) · [Menu and theme guide](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/NAVIGATION.en.md) · [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.en.md)

**View** contains Overview, Display, Pages & order and **Colors & design**. **Pages** groups data sources. **App** contains Companion, plugins, the plugin store, Arrange plugin page (from 2.10.0) and updates. Material keeps a separate **Extensions** destination for plugins; Colors & design is under **View**.

Install signed themes directly on **View → Colors & design → Themes from the store**. Installation selects the theme automatically; **Save & apply** keeps it. Cupertino offers a collapsible sidebar, Fluent search and Back, Material contextual subpages. The shared store-request switch remains on Plugin store.

The embedded bilingual illustrated guide and [light/dark gallery](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/screenshots/themes/README.md) use native release-test captures, anonymized afterwards. The 2.10.0 settings captures below are in English; the older gallery captures have German labels; display demos use synthetic data. The captures predate Companion 1.1.0 (separate release). Three-device navigation passed; physical USB-panel, TV-remote and screen-reader acceptance remains limited as described above.

<p>
<img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.10/en/01-uebersicht.png" width="360" alt="Settings window 2.10.0, overview with live preview">
<img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.10/en/12-zonen-editor.png" width="360" alt="Zone editor for plugin pages">
</p>
<p>
<img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.10/en/10-eigene-ansichten.png" width="360" alt="Custom views: combine tiles into your own pages">
<img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.10/en/07-game-mode.png" width="360" alt="Game Mode settings">
</p>
<p><img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.10/game-mode-intro.gif" width="400" alt="Game Mode intro when a game starts"></p>

Settings window in 2.10.0 (default Material Orange design, test instance with sample data): overview, zone editor, custom views, Game Mode and the Game Mode intro.

### Game Mode (since 2.11.0)

Game Mode automatically shows a dedicated view on your display while you play. Since 2.11.0 there is the **Cockpit view**:

- large **FPS** tile with history, **frametime** with a curve, **GPU** and **CPU** with a big number and ring, **VRAM**, **session time**, **ping**, game logo
- warning colours: yellow from 80%, red from 90%
- Set up: **Pages › Custom views › + Game-Mode › Apply**, then set **Pages › Game-Mode** to mode **Game-Mode** and choose the view (or mode **Permanent page**: the view always stays in the rotation)

![Cockpit with live values (Battlefield 6)](https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/screenshots/2.11/de/game-mode-cockpit.png)

#### FPS measurement

ScreenBuddy reads Windows present events (ETW) without touching the game. The user needs membership in the “Performance Log Users” group once:

1. Click **Pages › Game-Mode › Enable FPS measurement** (one Windows prompt, no permanent administrator).
2. **Sign out and back in** once.
3. **Start ScreenBuddy before the game.** Anti-cheat games (e.g. Battlefield 6 / EA) refuse new trace sessions once they run; a session created earlier keeps working.

Limits: Microsoft Store/UWP games, streamed/cloud games and games without DXGI events (e.g. pure Vulkan/OpenGL paths) show `n/a`. If HWiNFO runs and tracks exactly this game, ScreenBuddy uses its “PresentMon” sensors as a read-only fallback. The labels in the screenshot are German.
