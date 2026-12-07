# Energietracker

**Home Assistant measures, Energietracker settles the bill.** Advance
payment, bill, switching and your rights for electricity, gas, water, heat
and PV, right in your sidebar. Self-hosted, no account, your data stays with
you.

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

![Energietracker: Home Assistant measures, Energietracker settles the bill](https://bingerminger.github.io/energietracker/assets/img/vorschau.en.png)

- **Will I get money back?** The balance per contract: measured up to the
  last reading, expected at the bill, with a range and a suggested advance
  payment.
- **Is the bill right?** **Check a bill** recalculates your supplier’s bill
  section by section. The inbox reads supplier mail as a PDF and shows the
  passage behind every value.
- **No missed deadline:** To do gathers deadlines, appointments and mail.
  Energietracker reports them to Home Assistant as notifications by itself.
- **Readings arrive by themselves:** daily or per quarter hour from Home
  Assistant. Your history moves in too: meters and readings from the Home
  Assistant history, with a preview and a backup first.
- **Sensors without YAML:** balance, consumption, forecast and days since the
  reading per meter, plus To do, from the
  [Energietracker integration](https://my.home-assistant.io/redirect/hacs_repository/?owner=Bingerminger&repository=energietracker-integration&category=integration)
  in the Marketplace (formerly HACS).

**Made for Home Assistant OS:** opens in the sidebar, signs you in with your
Home Assistant users, keeps its data in Home Assistant backups.

![Will I get money back? The balance per contract, measured and expected at settlement. Sample household, all figures invented.](https://bingerminger.github.io/energietracker/assets/img/screens/saldo.en.webp)

**Try it first:** the [demo](https://bingerminger.github.io/energietracker/demo/)
runs entirely in your browser, with invented sample households.

## Get started

1. **Install** and **start** the app. On its **Info** tab (**Settings → Apps →
   Energietracker**), switch on **Show in sidebar**.
2. **Turn on automatic updates:** on the same tab, switch on **Auto update**.
   Home Assistant then waits at least one day after a new version and makes a
   backup before each update.
3. **Open Energietracker** in the sidebar (or with **Open Web UI**). The
   assistant asks a few short questions; **View a sample household** shows
   everything first, and you can leave it again.
4. **Add the sensors:** in the **Marketplace**, search for **Energietracker**
   and download the integration. On Home Assistant 2026.3 to 2026.10 the same
   search is in HACS.

**Like Energietracker? A star on GitHub helps others find it:**
[github.com/Bingerminger/energietracker](https://github.com/Bingerminger/energietracker).

Auf Deutsch: [Anleitung im Handbuch](https://github.com/Bingerminger/energietracker/blob/main/docs/anleitungen/home-assistant.md#als-app-in-home-assistant-os).

Everything else is on the **Documentation** tab. Nine utilities, seven
languages, open source (AGPL).

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
