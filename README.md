# setup-ffmpeg

A GitHub Action that installs `ffmpeg` and `ffprobe` on Linux, macOS and Windows runners, getting them only from long-lived, institutionally maintained sources:

| Runner | Source | Version selectable |
|---|---|---|
| Linux (x64, arm64) | static binaries copied out of the [`mwader/static-ffmpeg`](https://hub.docker.com/r/mwader/static-ffmpeg) container image | yes: any image tag (`9.1`, `9.0.2`, …) |
| macOS (Apple Silicon) | [Homebrew](https://formulae.brew.sh/formula/ffmpeg) | no: always the latest |
| Windows | [Chocolatey](https://community.chocolatey.org/packages/ffmpeg) | yes: any package version (`9.1.0`, `8.0.1`, …) |

On Linux the binaries run directly on the runner, so later steps simply call `ffmpeg`. Jobs don't need to run in a container, and you aren't stuck with the ffmpeg version your Ubuntu release packages.

## Why another setup-ffmpeg?

Existing actions download macOS builds by scraping individual websites. When one of those sites goes away, macOS jobs break, and Apple Silicon has no static-build source equivalent to the GitHub-hosted ones used for Linux and Windows. This action relies only on a container registry and the platforms' standard package managers.

## Usage

```yaml
steps:
  - uses: DanySK/setup-ffmpeg@<sha> # pin a release
  - run: ffmpeg -version
```

With a specific version (applies on Linux and Windows; macOS warns and installs the latest):

```yaml
  - uses: DanySK/setup-ffmpeg@<sha>
    with:
      version: '9.0.2'
```

### Inputs

| Input | Default | Description |
|---|---|---|
| `version` | `latest` | ffmpeg version: an image tag on Linux, a Chocolatey version on Windows; ignored (with a warning) on macOS. |
| `linux-image` | `mwader/static-ffmpeg` | Image that provides static `/ffmpeg` and `/ffprobe` binaries on Linux. |

### Outputs

| Output | Description |
|---|---|
| `version` | First line of `ffmpeg -version`, e.g. `ffmpeg version 9.1 Copyright (c) 2000-2026 the FFmpeg developers`. |
| `path` | Directory containing the `ffmpeg` and `ffprobe` executables. |

## Notes

- **Speed:** the Linux install is a container pull and two file copies, a few seconds. Homebrew and Chocolatey take longer, typically up to a couple of minutes.
- **Intel macOS** is not supported: since September 2026 Homebrew no longer builds bottles for it, so `brew install ffmpeg` compiles ffmpeg and about twenty dependencies from source, which takes around an hour and often fails. The action still runs there, with a warning.
- **winget** would be preferable on Windows, but GitHub's Windows images don't ship it, and bootstrapping it adds a fragile step. Chocolatey is preinstalled.
- CI exercises the action on Ubuntu (x64 and arm64), macOS (Apple Silicon) and Windows, with pinned versions on Linux and Windows. It also runs weekly to catch changes in the upstream sources.

## Releases

Releases are automated with [semantic-release](https://semantic-release.gitbook.io), using the [`semantic-release-preconfigured-conventional-commits`](https://www.npmjs.com/package/semantic-release-preconfigured-conventional-commits) preset. Commit messages follow [Conventional Commits](https://www.conventionalcommits.org): `fix:` makes a patch release, `feat:` a minor one, and a breaking change a major one. Every successful push to the default branch that warrants a release gets a tag, a GitHub release and an updated `CHANGELOG.md`. The release job pushes with the `DEPLOYMENT_TOKEN` secret, a token of a user exempt from the default branch's ruleset, which otherwise requires the `success` check.

## License

[MIT](LICENSE)
