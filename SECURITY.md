# Security

KiT is a small local Windows program with no accounts. It goes online for two things: to look for a newer KiT, and to send a count of its use that carries no ID and nothing that identifies you or your PC. Each has its own switch under **Settings** in the tray. In the EU, the EEA and the UK the count stays off until you turn it on. The update check asks mk1made.us and this repository's GitHub Releases, and an update is downloaded only from GitHub Releases. The full account of what it does and refuses to do is in [Trust](TRUST.md).

## Reporting a problem

If you believe you have found a security issue in KiT, please report it privately through [Report a vulnerability](https://github.com/SPRIC76/KIT/security/advisories/new) with the version (tray menu shows it), what you saw, and how to reproduce it. Only you and the maintainer see it. Anything safe to discuss in public can go in a [GitHub issue](https://github.com/SPRIC76/KIT/issues/new).

You can expect an acknowledgement within a few days. Fixes ship as a normal release with SHA-256 digests beside the files.

## Verifying a download

Every release publishes `KIT-Setup.exe` and `KIT.exe` with matching `.sha256` files. Compare before you run: download the `.sha256` beside the file, then in PowerShell in that folder:

```powershell
(Get-FileHash .\KIT-Setup.exe).Hash -eq (Get-Content .\KIT-Setup.exe.sha256).Trim()
```

`True` means the file is the one the release published. For the portable, put `KIT.exe` in both places.

The tray updater refuses any download that is not served from GitHub Releases, enforces a size cap, and verifies the SHA-256 digest before it replaces the running copy.

## Scope

In scope: the shipped `KIT.exe` / `KIT-Setup.exe`, the updater, and the manifests published here (Scoop bucket, winget).  
Out of scope: Windows and other third-party software on your machine, and issues that require an already-compromised user account.

KiT · [Freeware](LICENSE)

<p align="center"><a href="https://mk1made.us">Mk1 made</a></p>
