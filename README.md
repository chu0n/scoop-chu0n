# scoop-chu0n

Personal bucket for [Scoop](https://scoop.sh), the Windows command-line installer.
The bucket is registered under the name `chu0n` (repository `scoop-chu0n`, following the `scoop-<name>` convention).

[![Tests](https://github.com/chu0n/scoop-chu0n/actions/workflows/ci.yml/badge.svg)](https://github.com/chu0n/scoop-chu0n/actions/workflows/ci.yml) [![Excavator](https://github.com/chu0n/scoop-chu0n/actions/workflows/excavator.yml/badge.svg)](https://github.com/chu0n/scoop-chu0n/actions/workflows/excavator.yml)

## How do I add this bucket?

From GitHub, once this repository is pushed:

```pwsh
scoop bucket add chu0n https://github.com/chu0n/scoop-chu0n
```

From this local checkout:

```pwsh
scoop bucket add chu0n file:///I:/Data/Projects/scoop-chu0n
```

Then install apps with:

```pwsh
scoop install chu0n/<manifestname>
```

## How do I add a new app?

1. Copy `bucket/app-name.json.template` to `bucket/<app-name>.json` and fill in the manifest (see the [App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) wiki page).
2. Check it locally: `.\bin\test.ps1 <app-name>` and `.\bin\checkver.ps1 <app-name>`.
3. Commit and push.

To have this bucket indexed on https://scoop.sh, add the topic `scoop-bucket` to the GitHub repository.

## Contributing

To contribute new manifests to the official buckets, please read the [Contributing Guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md) and the [App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) wiki page.
