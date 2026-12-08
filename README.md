# Energietracker for Home Assistant

**English** · [Deutsch](#deutsch)

**Home Assistant measures, Energietracker settles the bill.** Energietracker
in your Home Assistant sidebar: advance payment, bill, switching and your
rights for electricity, gas, water, heat and PV. Sign-in with your Home
Assistant users, data in Home Assistant backups.

[![Add the repository to your Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FBingerminger%2Fenergietracker-ha)

![Energietracker: Home Assistant measures, Energietracker settles the bill](https://bingerminger.github.io/energietracker/assets/img/vorschau.en.png)

- **Will I get money back?** The balance per contract: measured up to the
  last reading, expected at the bill, with a range and a suggested advance
  payment.
- **Is the bill right?** **Check a bill** recalculates your supplier’s bill
  section by section. The inbox reads supplier mail as a PDF.
- **No missed deadline:** To do gathers deadlines, appointments and mail, and
  Energietracker reports them to Home Assistant by itself.
- **Sensors without YAML:** the integration from the Marketplace (formerly
  HACS), [energietracker-integration](https://github.com/Bingerminger/energietracker-integration),
  creates them. Search for **Energietracker** there; on Home Assistant 2026.3
  to 2026.10 use HACS instead and search the same way.

**Try it first:** the [demo](https://bingerminger.github.io/energietracker/demo/)
runs entirely in your browser, with invented sample households.

This repository brings [Energietracker](https://github.com/Bingerminger/energietracker)
to Home Assistant OS as an app (formerly "add-on"). The button above adds it.
Or by hand: **Settings → Apps → Install app**, menu **⋮ → Repositories**, add
`https://github.com/Bingerminger/energietracker-ha`.

**After installing:** **Settings → Apps → Energietracker**, tab **Info**,
switch on **Show in sidebar**, and **Auto update** to stay current.

## Apps

### [Energietracker](./energietracker)

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

The app runs the regular multi-arch image
`ghcr.io/bingerminger/energietracker`; its version is the Energietracker
release. How to use it: [DOCS.md](./energietracker/DOCS.md).

Running Home Assistant without the app store (Container or Core)? Run
Energietracker with Docker next to it:
[Docker guide](https://github.com/Bingerminger/energietracker/blob/main/docs/en/betrieb/docker.md).

Questions and bugs: [issues of the main project](https://github.com/Bingerminger/energietracker/issues).

**Like Energietracker? A star on GitHub helps others find it:**
[github.com/Bingerminger/energietracker](https://github.com/Bingerminger/energietracker).

---

## Deutsch

**Home Assistant misst, der Energietracker rechnet ab.** Der Energietracker
in der Seitenleiste von Home Assistant: Abschlag, Rechnung, Wechsel und deine
Rechte für Strom, Gas, Wasser, Wärme und PV. Anmeldung mit deinen
Home-Assistant-Benutzern, Daten in den Sicherungen von Home Assistant.

[![Repository in Home Assistant hinzufügen](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FBingerminger%2Fenergietracker-ha)

![Energietracker: Home Assistant misst, der Energietracker rechnet ab](https://bingerminger.github.io/energietracker/assets/img/vorschau.de.png)

- **Bekomme ich Geld zurück?** Der Saldo je Vertrag: gemessen bis zur
  letzten Ablesung, erwartet bei der Abrechnung, mit Spanne und einem
  Vorschlag für den Abschlag.
- **Stimmt die Rechnung?** **Rechnung prüfen** rechnet die Rechnung deines
  Versorgers Abschnitt für Abschnitt nach. Der Posteingang liest Versorgerpost
  als PDF aus.
- **Keine Frist verpasst:** Zu tun sammelt Fristen, Termine und Post, und der
  Energietracker meldet sie von sich aus an Home Assistant.
- **Sensoren ohne YAML:** die Integration aus dem Marketplace (ehemals HACS),
  [energietracker-integration](https://github.com/Bingerminger/energietracker-integration),
  legt sie an. Dort nach **Energietracker** suchen; in Home Assistant 2026.3
  bis 2026.10 heißt der Weg HACS, ebenfalls über die Suche.

**Erst ansehen:** Die [Demo](https://bingerminger.github.io/energietracker/demo/)
läuft ganz im Browser, mit erfundenen Beispielhaushalten.

Dieses Repository bringt den [Energietracker](https://github.com/Bingerminger/energietracker)
als App (früher „Add-on“) in Home Assistant OS. Der Knopf oben fügt es hinzu.
Von Hand: unter **Einstellungen → Apps** den App-Store öffnen, im Menü
**⋮ → Repositories** die Adresse
`https://github.com/Bingerminger/energietracker-ha` hinzufügen.

**Nach der Installation:** **Einstellungen → Apps → Energietracker**, im
Reiter **Info** **In Seitenleiste anzeigen** einschalten, dazu **Automatische
Updates**, damit die App aktuell bleibt.

Die App nutzt das normale Image `ghcr.io/bingerminger/energietracker`
(amd64 und arm64), ihre Version ist die Energietracker-Version.
Anleitung: [im Handbuch](https://github.com/Bingerminger/energietracker/blob/main/docs/anleitungen/home-assistant.md#als-app-in-home-assistant-os).
Home Assistant ohne App-Store (Container oder Core)? Dann den Energietracker
mit Docker daneben betreiben:
[Docker-Anleitung](https://github.com/Bingerminger/energietracker/blob/main/docs/betrieb/docker.md).

Fragen und Fehler: [Issues des Hauptprojekts](https://github.com/Bingerminger/energietracker/issues).

**Gefällt dir der Energietracker? Ein Stern auf GitHub hilft anderen, ihn zu
finden:** [github.com/Bingerminger/energietracker](https://github.com/Bingerminger/energietracker).

## Support · Unterstützen

Energietracker is free and stays free. If it helps you, you can support its
development: [buymeacoffee.com/bingerminger](https://buymeacoffee.com/bingerminger).

Der Energietracker ist kostenlos und bleibt es. Wenn er dir hilft, kannst du
die Weiterentwicklung unterstützen:
[buymeacoffee.com/bingerminger](https://buymeacoffee.com/bingerminger).

## License · Lizenz

GNU Affero General Public License v3.0 or later, like Energietracker itself
([LICENSE](LICENSE)).

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
