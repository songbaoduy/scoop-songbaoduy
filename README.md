# scoop-songbaoduy

[![Tests](https://github.com/songbaoduy/scoop-songbaoduy/actions/workflows/ci.yml/badge.svg)](https://github.com/songbaoduy/scoop-songbaoduy/actions/workflows/ci.yml) [![Excavator](https://github.com/songbaoduy/scoop-songbaoduy/actions/workflows/excavator.yml/badge.svg)](https://github.com/songbaoduy/scoop-songbaoduy/actions/workflows/excavator.yml)

Personal [Scoop](https://scoop.sh) bucket maintained by [@songbaoduy](https://github.com/songbaoduy).

## Usage

Add the bucket:

```pwsh
scoop bucket add songbaoduy https://github.com/songbaoduy/scoop-songbaoduy
```

Install a package:

```pwsh
scoop install songbaoduy/ardia
```

## Available Packages

| Package | Description |
| --- | --- |
| [`ardia`](bucket/ardia.json) | Portable Chromium browser ([Ardia](https://ardia.dev)) with Arc's sidebar, built-in uBlock Origin, and persistent `UserData` stored inside Scoop. |

## Contributing

To add or update a manifest, please read the [Scoop Contributing Guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md) and the [App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) wiki page.

You can use [`bucket/app-name.json.template`](bucket/app-name.json.template) as a starting point for new manifests.
