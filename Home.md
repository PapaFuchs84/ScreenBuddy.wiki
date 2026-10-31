<p align="center"><img src="https://raw.githubusercontent.com/PapaFuchs84/ScreenBuddy/main/docs/logo/fuchslabs-logo.png" alt="FuchsLabs" width="96"></p>

# ScreenBuddy 2.7.0

**Deutsch** · [English](#english)

Dein Zusatzbildschirm zeigt Systemwerte, Freunde, Battlefield 6, Blogs, Home Assistant und eigene Plugins. Neu in 2.7: **mehrere Companion-Geräte gleichzeitig** (synchron oder unabhängig), sortier- und ausblendbare Plugin-Seiten, signierte Store-Vorschaubilder und die interaktive **Plugin-Werkstatt**. Store-Installationen bleiben ausgeschaltet, bis du sie aktivierst.

- [Download v2.7.0](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/v2.7.0): EXE (unsigniert, Prüfsumme in `SHA256SUMS.txt`); die Companion-APK 1.0.0 ist unverändert und ein separater Download
- [README](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/README.md) · [Schnellstart](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/ANLEITUNG.md) · [Dokumentation](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/DOKUMENTATION.md) · [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.md) · [Release-Notizen 2.7](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/RELEASE-NOTES-2.7.md)
- Doku-Übersicht: [Index](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/README.md) · [Funktionen](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/FUNKTIONEN.md) · [Architektur](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/ARCHITEKTUR.md) · [Prüfstand-Historie](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PRUEFSTAND-HISTORIE.md)
- Bebilderte Anleitung: im Menü des Fuchs-Symbols unter **Anleitung öffnen** (Deutsch und Englisch, in der EXE eingebettet).
- Plugins: [Plugin-System](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PLUGIN-SYSTEM.md) · [Autorenleitfaden](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PLUGIN-AUTOREN.md) · [Store-Repository](https://github.com/PapaFuchs84/ScreenBuddy-Plugins)

Plugin-Store nutzen: **Einstellungen → Plugin-Store**, suchen oder Kategorie wählen, Hosts vor der Installation prüfen, **Installieren**. Installierte Plugins bleiben zunächst aus; Hosts müssen einzeln zugestimmt werden. Abschalten: **Plugin-Store verwenden** ausschalten und **Speichern & anwenden**.

Grenzen: Die Mehrgeräteprüfungen sind teils Simulationen; ein echtes Store-Update zwischen zwei veröffentlichten Plugin-Versionen war nicht verfügbar. Online-Plugins und CRL/OCSP-Prüfungen bleiben experimentell. Vor dem Upgrade EXE, `config.toml` und `companion.json` sichern. Details in den Release-Notizen.

<a id="english"></a>
## English

Your extra screen shows system stats, friends, Battlefield 6, blogs, Home Assistant and your own plugins. New in 2.7: **several Companion devices at once** (synchronised or independent), sortable and hideable plugin pages, signed store preview images and the interactive **Plugin Workshop**. Store installations stay disabled until you enable them.

- [Download v2.7.0](https://github.com/PapaFuchs84/ScreenBuddy/releases/tag/v2.7.0): EXE (unsigned, checksum in `SHA256SUMS.txt`); Companion APK 1.0.0 is unchanged and a separate download
- [README](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/README.en.md) · [Changelog](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/CHANGELOG.en.md) · [Release notes 2.7](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/RELEASE-NOTES-2.7.md)
- Documentation overview: [Index](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/README.md) · [Features](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/FEATURES.en.md) (the index, architecture and test history are in German)
- Illustrated guide: in the fox icon menu under **Open guide** (German and English, embedded in the EXE).
- Plugins: [Plugin system](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PLUGIN-SYSTEM.en.md) · [Author guide](https://github.com/PapaFuchs84/ScreenBuddy/blob/main/docs/PLUGIN-AUTHORS.md) · [Store repository](https://github.com/PapaFuchs84/ScreenBuddy-Plugins)

Using the plugin store: **Settings → Plugin store**, search or pick a category, check the hosts before installing, **Install**. Installed plugins start switched off; each host needs separate consent. To switch off: turn off **Use the plugin store** and **Save & apply**.

Limits: the multi-device checks are partly simulations; a real store update between two published plugin versions was unavailable. Online plugins and CRL/OCSP checks remain experimental. Back up the EXE, `config.toml` and `companion.json` before upgrading. See the release notes for details.
