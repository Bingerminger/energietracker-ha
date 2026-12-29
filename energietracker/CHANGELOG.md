# Changelog

The app version is the Energietracker version it runs. What changed in the
program itself is in the
[Energietracker changelog](https://github.com/Bingerminger/energietracker/blob/main/CHANGELOG.en.md).

## 3.15.1

- Runs Energietracker 3.15.1 (`ghcr.io/bingerminger/energietracker:3.15.1`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.15.1).

## 3.15.0

- Runs Energietracker 3.15.0 (`ghcr.io/bingerminger/energietracker:3.15.0`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.15.0).

## 3.14.0

- Runs Energietracker 3.14.0 (`ghcr.io/bingerminger/energietracker:3.14.0`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.14.0).
- **The app is no longer experimental.** New README and documentation: what it does at a glance, pictures, the
  demo, and after installing: switch on **Show in sidebar** (off by default) and **Auto update**.

## 3.13.0

- Runs Energietracker 3.13.0 (`ghcr.io/bingerminger/energietracker:3.13.0`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.13.0).

## 3.12.0

- Runs Energietracker 3.12.0 (`ghcr.io/bingerminger/energietracker:3.12.0`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.12.0).

## 3.11.0

- Runs Energietracker 3.11.0 (`ghcr.io/bingerminger/energietracker:3.11.0`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.11.0).

## 3.10.1

- Runs Energietracker 3.10.1 (`ghcr.io/bingerminger/energietracker:3.10.1`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.10.1).

## 3.10.0

- Runs Energietracker 3.10.0 (`ghcr.io/bingerminger/energietracker:3.10.0`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.10.0).

## 3.9.0

- Runs Energietracker 3.9.0 (`ghcr.io/bingerminger/energietracker:3.9.0`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.9.0).
- **New permissions:** the app now asks for access to the Home Assistant API, so
  Energietracker can send notifications through the Supervisor (only after you
  switch them on under Settings → Integrations), and for `/share` with write
  access, where it watches the inbox folder `/share/energietracker/posteingang`
  (drop a PDF there, for example through the Samba share app).

## 3.7.0

- Runs Energietracker 3.7.0 (`ghcr.io/bingerminger/energietracker:3.7.0`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.7.0).

## 3.6.0

- Runs Energietracker 3.6.0 (`ghcr.io/bingerminger/energietracker:3.6.0`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.6.0).

## 3.5.1

- Runs Energietracker 3.5.1 (`ghcr.io/bingerminger/energietracker:3.5.1`). What changed:
  [release notes](https://github.com/Bingerminger/energietracker/releases/tag/v3.5.1).

## 3.5.0

- First release as a Home Assistant app: sidebar via Ingress, sign-in with
  Home Assistant users, data in the app's storage and in Home Assistant
  backups, direct port off by default.
- Runs the multi-arch image `ghcr.io/bingerminger/energietracker:3.5.0`
  (aarch64, amd64).
