# GSM Pulse — releases

Distribution point for **GSM Pulse**, the Windows tray app that shows GSM Logistics Hub activity
(an internal tool of Global Strategic Materials Inc). This repository holds **no source code**,
only the installers and the update feed that installed copies read.

It is public for one reason: installed copies can check for updates without carrying any
credential. The app does nothing without a personal GSM Hub administrator key.

## Downloads

The current version is always on the [latest release](../../releases/latest).

Installed copies update themselves. They check 2 minutes after starting and every 6 hours,
download in the background, verify the file, and restart once no notification is on screen.
Tray menu → *Rechercher les mises à jour* checks right away.

## What each release contains

| File | Purpose |
| --- | --- |
| `GSMPulse-Setup-<version>.exe` | The installer. Per-user, so no administrator rights are needed. |
| `GSMPulse-<version>-portable.zip` | Portable copy (does not update itself). |
| `latest.json` | The update feed: version, installer URL and SHA-256. Without it, nothing updates. |

## Notes

The installer is unsigned, so Windows SmartScreen warns on first run: *Informations
complémentaires → Exécuter quand même*.

Issues go to the internal project, not here.
