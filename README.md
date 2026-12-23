<p align="center">
  <img src="brand/icon.png" width="128" alt="Ray Layers icon: rounded squares one inside another, from dark indigo to white">
</p>

<h1 align="center">Ray Layers</h1>

<p align="center"><b>System diagrams whose components open into diagrams of their own, written in <a href="https://raylang.dev">raylang</a>.</b></p>

<p align="center">
  <a href="https://github.com/ray-language/ray-layers-releases/releases/latest"><img src="https://img.shields.io/github/v/release/ray-language/ray-layers-releases?label=release&color=4f46e5&labelColor=1e1b4b" alt="Latest release"></a>
</p>

Draw the architecture at the top level, then go into a service and draw what is inside it, and
into that. Zooming in reveals the inner levels where they are, so one document holds the overview
and the detail. Documents are plain JSON (`.rlay`), made to be kept next to the code they
describe, and the same program checks, arranges and exports them from the command line.

This repository holds the **published builds** and the files the app downloads to update itself.
The source lives in a private repository.

## Install

**macOS** and **Linux**:

```sh
curl -fsSL https://raw.githubusercontent.com/ray-language/ray-layers-releases/main/install.sh | sh
```

**Windows**, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/ray-language/ray-layers-releases/main/install.ps1 | iex
```

The script downloads the build for your machine, checks it against the release manifest, unpacks
it and registers the app. Each release lists the platforms it was built for.

| Platform | Installed to |
|---|---|
| macOS | `/Applications/Ray Layers.app` (or `~/Applications` when `/Applications` is not writable) |
| Linux | `~/.local/opt/ray-layers`, a desktop entry, and `~/.local/bin/ray-layers` |
| Windows | `%LOCALAPPDATA%\Programs\ray-layers`, a Start Menu shortcut, and the folder on your `PATH` |

`RAY_LAYERS_VERSION=0.1.0` installs that version instead of the latest; `RAY_LAYERS_DIR=<folder>`
installs it somewhere else. To install by hand, download the zip for your platform from the
[latest release](https://github.com/ray-language/ray-layers-releases/releases/latest) and unzip it.

## Updates

Ray Layers checks for a newer version once a day, and right away on *Ray Layers › Check for
Updates…*. It asks before installing, and installs an update only when the manifest's Ed25519
signature matches the key built into the app and the zip's size and SHA-256 match the manifest.

## From the command line

```sh
ray-layers validate docs/architecture.rlay
ray-layers layout docs/architecture.rlay
ray-layers export docs/architecture.rlay -o docs/architecture.svg
ray-layers llms        # how to write a document, for a language model
```
