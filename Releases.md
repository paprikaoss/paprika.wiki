🇺🇸 English | [🇧🇷 Português](Lancamentos)

# Releases

Paprika is released **by hand**: nothing tags or publishes on its own, and a release is cut only when the maintainer says so for that version.

- Versions follow [Semantic Versioning](https://semver.org); the tag is `v<version>`. `paprika --version` and the MCP `initialize` answer report it.
- [`CHANGELOG.md`](https://github.com/leonardo-moraes360/paprika/blob/main/CHANGELOG.md) keeps an **Unreleased** section; the release PR turns it into the version's section and bumps every `package.json`.
- Before the cut: full `pnpm check`, GPU parity on a real GPU, performance budgets, and an image build that reports the right version.
- Pushing the tag runs `release-image.yml`, which publishes the image to GHCR (`ghcr.io/leonardo-moraes360/paprika`) with an SBOM and a keyless cosign signature.

Download a version from the [Releases page](https://github.com/leonardo-moraes360/paprika/releases). Running Paprika can tell you when there is a new version, opt-in and off by default ([install guide](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/install.md)).

## Read more

- [Releases: the full checklist](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/release.md)
- [Docker: published images and how to verify them](https://github.com/leonardo-moraes360/paprika/blob/main/docs/en-US/docker.md#published-images)
- [Changelog](https://github.com/leonardo-moraes360/paprika/blob/main/CHANGELOG.md)
