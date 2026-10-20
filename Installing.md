# Installing

ProLeak runs on BepInEx 5. The installers put both into the game folder, verify every
download against a SHA-256 sum, and can run again over an existing install to upgrade it.

**Contents**

- [Linux (Proton)](#linux-proton)
- [Windows](#windows)
- [Switches](#switches)
- [Updates](#updates)
- [What goes where](#what-goes-where)
- [Uninstalling](#uninstalling)

## Linux (Proton)

    ./install.sh

Then set the game's launch option in Steam (Properties, General):

    WINEDLLOVERRIDES="winhttp=n,b" %command%

Proton loads its own `winhttp.dll` by default; the override makes it load BepInEx's.

## Windows

    powershell -ExecutionPolicy Bypass -File install.ps1

## Switches

| [install.sh](https://github.com/LegionTD2-Modding/ProLeak/blob/main/install.sh) | [install.ps1](https://github.com/LegionTD2-Modding/ProLeak/blob/main/install.ps1) | Effect |
|---|---|---|
| `--game DIR` | `-Game DIR` | Game folder. Without it, the installer reads Steam's `libraryfolders.vdf`. |
| `--version vX.Y.Z` | `-Version vX.Y.Z` | Release to install. The default is the latest release. |
| `--uninstall` | `-Uninstall` | Remove the files the installer put in place. |
| `--purge` | `-Purge` | With uninstall: remove the whole `ProLeak` folder too. |

## Updates

At startup ProLeak checks GitHub for a newer ProLeak release and for newer releases of the
plugins installed from the registry. The Mods menu title then reads "ProLeak x.y.z
available", and the About tab shows the address of the release notes and an **Update
ProLeak** button.

The update downloads `SHA256SUMS` and its signature `SHA256SUMS.sig` and checks the
signature against the release keys built into ProLeak; it stops there when the signature does
not match. It then downloads the release zip, refuses it when its hash differs from the one in
`SHA256SUMS`, and replaces the ProLeak files that changed: the assemblies in
`BepInEx/plugins/ProLeak/`, `ProLeak/lib/proleak/`, `ProLeak/python/` and the installers.
Each replaced file stays as `<name>.old` until the next launch. A failure halfway puts every
file back. The new version takes effect when the game restarts. The update leaves plugins,
settings, data and logs alone. The downloads, the hash check, the extraction and the file swap
run off the game's main thread.

Plugin updates are covered in [Publishing plugins](Publishing-plugins#updates).

## What goes where

    <game>/
      winhttp.dll, doorstop_config.ini, .doorstop_version   BepInEx (Doorstop)
      BepInEx/plugins/ProLeak/    ProLeak assemblies, pythonnet, YamlDotNet
      ProLeak/
        python/                   embeddable CPython 3.12 (Windows build)
        lib/proleak/              the Python API plugins import
        plugins/<id>/             your plugins
        config/proleak.yml        core settings and the disabled plugin list
        config/<id>.yml           settings of each plugin
        data/<id>/                files a plugin writes (ctx.data_dir)
        data/stream.json          port and token of the leak stream, while it listens
        logs/                     core.log and <id>.log
        cache/registry.json       registry and release lookups, kept for an hour
        .installed                the list of installed files

The installer installs BepInEx only when `winhttp.dll` is missing. It records which files it
installed in `ProLeak/.installed`, so uninstalling removes BepInEx too when the installer
put it there, and leaves a BepInEx you installed yourself in place.

The installer also sets `HideManagerGameObject = true` in `BepInEx/config/BepInEx.cfg`.
This keeps BepInEx's manager object hidden from the game's scene, so scene loads and object
searches in the game leave it alone.

## Uninstalling

    ./install.sh --uninstall           # keeps ProLeak/plugins and ProLeak/config
    ./install.sh --uninstall --purge   # removes ProLeak/ entirely

Uninstalling puts `BepInEx.cfg` back as the installer found it: a file the installer created
is removed, and a `HideManagerGameObject` it switched on is switched off again. BepInEx's logs
stay.

---

[Previous: Home](Home) | [Next: Settings](Settings)
