# Energietracker

**Energietracker keeps track of your home's energy and water costs:** meter
readings in; refund or back-payment, tariff check, notice deadlines and a
forecast out. This app runs the regular Energietracker image
(`ghcr.io/bingerminger/energietracker`) inside Home Assistant and puts it in
the sidebar. The program inside is the same as in every Docker installation.

Auf Deutsch: [Anleitung im Handbuch](https://github.com/Bingerminger/energietracker/blob/main/docs/anleitungen/home-assistant.md#als-app-in-home-assistant-os).
The complete handbook is also inside the app (**Help**).

## Installation

1. Add the repository `https://github.com/Bingerminger/energietracker-ha`:
   **Settings → Apps → Install app**, menu **⋮ → Repositories**.
2. Install **Energietracker** and start it. On the **Info** tab, switch on
   **Show in sidebar** (it is off after installing) and **Auto update** (see
   [Updates](#updates)).
3. Open it from the sidebar (**Energietracker**) or with **Open Web UI**.

The assistant starts by itself and asks one question per step. At **Look or
set up**, **View a sample household** shows right away what everything looks
like; **Leave** takes you back to the state before.

## Updates

**Turn on automatic updates:** **Settings → Apps → Energietracker**, tab
**Info**, switch on **Auto update**. Home Assistant then waits at least one day
after a new version is released and makes a backup before each update.
Without it, new versions appear on the **Settings** page and under
**Settings → System → Updates**, and you install them yourself.

## Sign-in

You do not need a separate password. The app takes over the Home Assistant
user who opens it:

- The **first** person to open the app manages the installation; everyone
  after that becomes a **member**. Roles can be changed under
  **Settings → Access and security**.
- A person is tracked by the Home Assistant user ID. Renaming the user in
  Home Assistant does not create a new person.
- Every Home Assistant user sees the sidebar entry and can open the app.

Only requests that come through Home Assistant's Ingress may name a person.
Everything else (another app, a device on your network) needs a token or an
API key, see below.

## Sending readings from Home Assistant

Home Assistant reaches the app inside its own network, without Ingress. Under
**Connections → Home Assistant** the app shows the templates with the right
address, which looks like `http://<host name of the app>/api.php/api/ingest`.
Because sign-in is on:

- the push (`rest_command`) needs a **token**; create it there (tab
  **Connect**);
- the sensors (balance, forecast) need a **read key** (**Connections → Keys**).

**Sensors without YAML:** with the integration
[Bingerminger/energietracker-integration](https://github.com/Bingerminger/energietracker-integration),
in the default list of the Marketplace (formerly HACS): search for
**Energietracker** in the Marketplace. On Home Assistant 2026.3 to 2026.10 use
HACS instead and search the same way. The integration asks for the
address shown under **Connections → Home Assistant** and the read key.

**Your history comes along (since 3.14):** in Home Assistant open **History**,
choose your meters and the period, then **⋮ → Download data**. In the app,
**Settings → Data and backup → Move from another app** takes over that file:
meters and readings, for several meters at once, with a preview and a backup
first. You add the contracts afterwards. Guide:
[Move from another app](https://github.com/Bingerminger/energietracker/blob/main/docs/en/anleitungen/umzug.md).

The step-by-step guide is in the handbook:
[Connecting Energietracker with Home Assistant](https://github.com/Bingerminger/energietracker/blob/main/docs/en/anleitungen/home-assistant.md).

## Notifications (since Energietracker 3.9.0)

Energietracker can report to Home Assistant by itself: appointments and
deadlines when they are due, warnings, and new documents in the inbox. In the
app no setup is needed: open **Connections → Notifications**, keep **Through
the Supervisor**, switch on **Send notifications** and press **Send a test
message**.

- By default the message appears under **Notifications** in Home Assistant
  (`persistent_notification.create`). For your phone enter
  `notify.mobile_app_<device>` as the action.
- Each message comes only once. The daily check runs from the hour you choose
  (default 8 o’clock); new documents are reported right after they arrive.
- For this the app may call Home Assistant through the Supervisor
  (`homeassistant_api: true`). Through that access an app acts as an
  administrator of Home Assistant; Energietracker only calls the notification
  action set on the card, and only when it is switched on.
- A “To do” sensor (number of due items and the next one) is in the handbook:
  [“To do” sensor](https://github.com/Bingerminger/energietracker/blob/main/docs/en/anleitungen/home-assistant.md#to-do-sensor-v390).

## Inbox folder in /share (since Energietracker 3.9.0)

The app mounts Home Assistant’s `/share` folder. **Its watched inbox folder is
`/share/energietracker/posteingang`;** the app creates it at start. With the
**Samba share** app it is on your network as
`\\<Home Assistant address>\share\energietracker\posteingang`.

- Put a PDF there: within five minutes at most it is in the inbox (the app
  reads the folder after requests; the health check asks every 30 seconds).
- Afterwards the file moves to `übernommen/`, a refused one (not a PDF, larger
  than 10 MB) to `fehler/`. The folder names are the same in every language.
- Files younger than 10 seconds wait (a copy might still be running), at most
  20 files per run.
- **Do not create these folders over the network.** A folder created through
  Samba share belongs to `root`, and the app cannot write in it. Then it reads
  nothing from the inbox folder, and the inbox shows a note. Delete such a
  subfolder over the network, the app creates it again on the next move; a
  restart of the app gives the `posteingang` folder itself back to the app.

Supplier mail by email works through Home Assistant’s IMAP integration; the
template is in the handbook
([Inbox → by email](https://github.com/Bingerminger/energietracker/blob/main/docs/en/anleitungen/posteingang.md#by-email-via-home-assistant)).
It has not been tested in a running Home Assistant yet; reports are welcome.

## Your data and backups

- The data lives in the app's own storage (`/data` inside the container).
  **Home Assistant backups include it;** restoring such a backup brings it back.
- Inside the app, **Settings → Data and backup → Backup and restore →
  Download backup** saves everything in one JSON file; snapshots are kept
  before risky steps.
- **Sign-in data (persons, token, keys) is not part of the JSON backup,** only
  of the Home Assistant backup. The same goes for a webhook ID or token of the
  notifications (3.9.0).
- The inbox folder in `/share` belongs to Home Assistant’s share, not to the
  app’s storage; include **Share** in the Home Assistant backup if you want
  files waiting there to be in it.

## Moving from a Docker installation

1. In the old installation: **Settings → Data and backup → Backup and
   restore → Download backup** (up to 3.13: **Download JSON backup**; up to
   3.11 under **Settings → Data**).
2. In the app: same card, **Restore a backup…** with that file. Uploads through
   Ingress are streamed, so large backups with receipts work (since 3.15.0 up
   to 1 GB, before 256 MB).
3. Create a new token under **Connections → Home Assistant** (and a read key
   under **Connections → Keys**) and change the address in Home Assistant's
   `rest_command` and sensors (or in the integration) to the one the app
   shows.
4. Stop the old installation once everything is there.

**The app must not be older than the installation the backup comes from.**

## Direct access (optional)

The port is off by default. If a device outside Home Assistant should reach
the app (a push from another machine, a calendar subscription on your phone,
an AI program), open the app's **Configuration → Network**, **Show disabled
ports** and enter a free port, for example `8095`. The address is then
`http://<Home Assistant address>:8095`. Without Home Assistant in front, the
app knows no person there: the push needs its token, the calendar link its
key. The interface itself stays in the sidebar.

**Your AI in the home network:** an AI program reaches the
interface (`/api/mcp`) only through this port, not through Ingress. It is off
by default; an administrator switches it on under **Connections → AI
assistants (MCP)** and creates an AI key there. Guide:
[Connect an AI assistant (MCP)](https://github.com/Bingerminger/energietracker/blob/main/docs/en/anleitungen/ki-assistent.md).

**Calendar:** under Ingress, **Subscribe in your calendar** shows the address
inside Home Assistant (for Home Assistant's own calendar integration). For a
phone, replace the start of the link up to `/api.php` with the direct
address.

## What is different from a Docker installation

| | App in Home Assistant OS | Docker |
|---|---|---|
| Opening | sidebar (Ingress) | own address and port |
| Sign-in | Home Assistant users, fixed | off, password or proxy, your choice |
| Offline use, install as phone app | no (Home Assistant owns the page) | yes |
| Updates | as an app update in Home Assistant | new image tag |
| Settings via environment | fixed by the app | all `ET_*` variables |
| Logs | **Log** tab of the app | `docker logs` |

The app sets `ET_DATA_DIR=/data`, `ET_AUTH=proxy`,
`ET_TRUSTED_PROXIES=172.30.32.2` and (3.9.0) `ET_INBOX_DIR=/share/energietracker/posteingang`.
Since 3.9.0 it asks for access to the Home Assistant API through the
Supervisor (`homeassistant_api`, for the notifications) and mounts `/share`
writable (for the inbox folder). It asks for no access to the Supervisor API
itself.

## Health and troubleshooting

- The image checks itself (`/api/health`). With **Watchdog** switched on
  (Info tab), Home Assistant restarts the app when that check fails. Since
  3.10.0 this is also the way back when nginx or php-fpm stops: the container
  then ends, and without Watchdog the app stays off until you start it again.
- **The app does not start or shows "unhealthy":** look at the **Log** tab.
- **`401` on push:** the token is missing or wrong; create a new one in the
  app.
- **Sensors `unknown`:** read key missing, or the key in the sensor does not
  match the meter.
- **Files stay in the inbox folder (3.9.0):** look at the **Log** tab; the app
  needs the folder writable, it moves every file it has read.

More in the handbook:
[Troubleshooting](https://github.com/Bingerminger/energietracker/blob/main/docs/en/betrieb/fehlersuche.md).

## License

Energietracker is free software under the GNU Affero General Public License
v3.0 or later, like this app.
