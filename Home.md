<p align="center"><img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/logo/fuchslabs-logo.png" alt="FuchsLabs" width="96"></p>

# ScreenBuddy 2.8.0

**Deutsch** · [English](#english)

Dein Zusatzbildschirm zeigt Systemwerte, Freunde, Battlefield 6, Blogs, Streaming-Neustarts, Spotify, Home Assistant und eigene Plugins. Neu in 2.8: **Spotify-Seite** (Titel, Cover, Touch-Tasten), **Streaming-Neustarts** mit TMDB-Daten, Geräte-Karten mit Live-Vorschau in den Einstellungen, Schnellzugriff auf Anleitung und Plugin-Werkstatt sowie **Companion 1.0.1** mit randlosem Bild und sicherem Bereich vor Rundungen und Kamera-Ausschnitt. Neue Seiten erscheinen bei bestehenden Installationen erst nach dem Anhaken unter **Seiten & Reihenfolge**.

- [Download v2.8.0](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/v2.8.0): EXE (unsigniert, Prüfsumme in `SHA256SUMS.txt`); die Companion-APK 1.0.1 ist ein separater Download
- [README](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/README.md) · [Schnellstart](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/ANLEITUNG.md) · [Dokumentation](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/DOKUMENTATION.md) · [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.md) · [Release-Notizen 2.8](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/RELEASE-NOTES-2.8.md)
- Doku-Übersicht: [Index](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/README.md) · [Funktionen](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/FUNKTIONEN.md) · [Architektur](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/ARCHITEKTUR.md) · [Prüfstand-Historie](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PRUEFSTAND-HISTORIE.md)
- Bebilderte Anleitung: im Menü des Fuchs-Symbols unter **Anleitung öffnen** (Deutsch und Englisch, in der EXE eingebettet).
- Plugins: [Plugin-System](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PLUGIN-SYSTEM.md) · [Autorenleitfaden](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PLUGIN-AUTOREN.md) · [Store-Repository](https://github.com/PapaFuchs84/ScreenBuddy-Plugins)

Plugin-Store nutzen: **Einstellungen → Plugin-Store**, suchen oder Kategorie wählen, Hosts vor der Installation prüfen, **Installieren**. Installierte Plugins bleiben zunächst aus; Hosts müssen einzeln zugestimmt werden. Abschalten: **Plugin-Store verwenden** ausschalten und **Speichern & anwenden**.

Grenzen: Das TMDB-Logo ist noch nicht eingebunden, ein echtes Store-Update wurde nicht geprüft, Spotify wurde nicht am Pixel und per physischem Touch am USB-Display einzeln beobachtet; eine Pegel-/Amplifier-Anzeige gibt es noch nicht. Online-Plugins und CRL/OCSP-Prüfungen bleiben experimentell. Vor dem Upgrade EXE, `config.toml` und `companion.json` sichern. Details in den Release-Notizen.

<a id="english"></a>
## English

Your extra screen shows system stats, friends, Battlefield 6, blogs, new on streaming, Spotify, Home Assistant and your own plugins. New in 2.8: **Spotify page** (track, cover, touch buttons), **New on streaming** with TMDB data, device cards with live preview in the settings, shortcuts to the guide and Plugin Workshop, and **Companion 1.0.1** with an edge-to-edge picture and a safe area clear of rounded corners and the camera cut-out. On existing installations new pages only appear once ticked under **Pages & order**.

- [Download v2.8.0](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/v2.8.0): EXE (unsigned, checksum in `SHA256SUMS.txt`); Companion APK 1.0.1 is a separate download
- [README](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/README.en.md) · [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.en.md) · [Release notes 2.8](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/RELEASE-NOTES-2.8.md)
- Documentation overview: [Index](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/README.md) · [Features](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/FEATURES.en.md) (the index, architecture and test history are in German)
- Illustrated guide: in the fox icon menu under **Open guide** (German and English, embedded in the EXE).
- Plugins: [Plugin system](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PLUGIN-SYSTEM.en.md) · [Author guide](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PLUGIN-AUTHORS.md) · [Store repository](https://github.com/PapaFuchs84/ScreenBuddy-Plugins)

Using the plugin store: **Settings → Plugin store**, search or pick a category, check the hosts before installing, **Install**. Installed plugins start switched off; each host needs separate consent. To switch off: turn off **Use the plugin store** and **Save & apply**.

Limits: the TMDB logo is not included yet, a real store update was not checked, Spotify was not individually observed on the Pixel or via physical touch on the USB display; there is no level/amplifier display yet. Online plugins and CRL/OCSP checks remain experimental. Back up the EXE, `config.toml` and `companion.json` before upgrading. See the release notes for details.
