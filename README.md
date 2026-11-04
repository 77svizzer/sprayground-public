# SPRAYGROUND

Offline tactical FPS for Windows 10/11 x64.

This is the public distribution repository. It contains the game releases, documentation and issue tracker. The source code, private development files and working assets stay in a separate private repository owned by the developer.

## Download

Open [Releases](https://github.com/77svizzer/sprayground-public/releases/latest) and choose one of these files:

- `Sprayground-Setup-<version>-Windows-x64.exe` — normal per-user installation with Start Menu shortcut and uninstaller.
- `Sprayground-Windows-x64.zip` — portable version; extract and run `Sprayground.exe`.
- `SHA256SUMS.txt` — checksums.

No Python, Visual Studio, source checkout or internet connection is required to play. Windows 10/11 x64 and Direct3D 11 are required.

## What is public and what is private

The public repository is a release page and project home. It intentionally does not contain the private source tree, development assets, test data or build credentials. Game binaries and authored game assets are distributed through the release files so players can install the game.

This split is useful for small game projects: keep the development repository private, give trusted contributors access to it, and publish only approved builds here. Do not put secrets, signing keys, source archives or unreleased assets into this repository.

Anyone can copy a public release file after downloading it. A public repository cannot technically prevent that. The license and copyright notice define what others are allowed to do with it.

## Controls

WASD and mouse move and aim; left mouse fires; R reloads; 1/2/3 select weapons; E interacts with C4; Esc pauses; Tab opens the scoreboard; F11 or Alt+Enter toggles borderless fullscreen. Settings include display, audio, mouse, bindings, FPS limit, FOV, shadows, MSAA and crosshair options.

The game currently has Training, Deathmatch and Defusal modes with bots on the Courtyard map. Online multiplayer is not included yet.

## For other developers

To use this distribution model, create two repositories:

1. Keep the source and unreleased assets in a private repository. Add collaborators there and protect the main branch.
2. Create a public repository like this one with only documentation, release notes and approved release assets.
3. Build the game in the private repository, test it, then upload only the installer, portable archive and checksums to a tagged release in the public repository.
4. Keep keys, credentials, debug builds, source archives and unreleased content out of the public repository forever.

If you publish source code, choose a license deliberately. This repository uses a proprietary distribution notice; it is not an open-source license.

## License

See [LICENSE](LICENSE). Issues and feature suggestions are welcome, but copying, reselling or redistributing the game outside an official release requires permission.
