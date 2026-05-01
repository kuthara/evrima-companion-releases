# Evrima Companion — release channel

This repository hosts published binaries and update manifests for [Evrima
Companion](https://github.com/kuthara/evrima-companion) (source is private).

End users don't need anything from this repo directly — the launcher
checks `latest.json` automatically and prompts for updates from inside
the app.

## Manual download

Browse the [Releases page](https://github.com/kuthara/evrima-companion-releases/releases/latest)
for `.exe`, `.msi`, and the asset pack `.zip`.

## Update flow

The launcher polls:
`https://github.com/kuthara/evrima-companion-releases/releases/latest/download/latest.json`

Each release attaches:

- `Evrima.Companion_<ver>_x64-setup.exe` &mdash; NSIS installer (new installs)
- `Evrima.Companion_<ver>_x64_en-US.msi` &mdash; MSI installer (IT/GPO)
- `Evrima.Companion_<ver>_x64-portable.zip` &mdash; portable launcher (in-place updater)
- `assets-pack-v<n>.zip` &mdash; dinosaur textures (downloaded once, re-fetched on version change only)
- `latest.json` &mdash; updater manifest (URLs + SHA256s for the above)