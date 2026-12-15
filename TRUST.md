# Trust

KiT is a local Windows companion. It keeps the machine awake when you ask, can darken the room without putting the PC to sleep, and otherwise stays out of the way. This is the honest account of what it does — and what it refuses to do.

## Posture

Quiet. Efficient. Under your control. No account. No cloud dashboard. No “engagement.” Trust is earned by staying small and saying no.

## What it does

- Holds the session awake in **Light** and **Night**
- In **Night**, darkens the display over your windows without moving or closing them; a touch of activity returns you, and **Escape** or **Space** always does, even with **Hold Night** on
- Offers global hotkeys for Light, Night, Off, and flip — chords only, never a record of what you type
- Draws its Night faces and control bar locally
- Checks for updates when it starts and when you choose **Check for updates…**, and asks before installing anything. **Settings → Allow update checks** in the tray turns that off
- Sends anonymous counts: a note when KiT starts, another about every 6 hours while it runs, and one a day with which modes, faces and options were used. Each carries only the KiT version and Windows 10 or 11 (the daily one adds your install type and a rough age of your copy). No ID, no name, no files. **Settings → Send anonymous usage count** in the tray turns them off
- Runs as a single instance

## What it never does

- Record keystrokes or clipboard
- Fake mouse or keyboard input
- Store, send, or type credentials
- Send anything that identifies you or your PC, or open the network beyond those two paths
- Demand administrator rights for ordinary use

## Official source

Prefer the [latest release](https://github.com/SPRIC76/KIT/releases/latest). Both launches live there: [`KIT-Setup.exe`](https://github.com/SPRIC76/KIT/releases/latest/download/KIT-Setup.exe) and [`KIT.exe`](https://github.com/SPRIC76/KIT/releases/latest/download/KIT.exe). Each file has a matching SHA-256 digest on the release page. The program carries ordinary product identity — name, version, publisher.

Windows may look once at a new publisher. That is ordinary, not a verdict. If a locked-down PC refuses to run it, that is publisher policy, not a corrupt file — see [Download](docs/DOWNLOAD.md). To check a file against its digest, see [Verifying a download](SECURITY.md#verifying-a-download).

KiT · [Freeware](LICENSE)

<p align="center"><a href="https://mk1made.us">Mk1 made</a></p>
