# Building and releases

## Build identity

The beta bundle is VICE 3.10, portable Windows x64 SDL2/UCRT64, integration version 0.1.0-beta.1 and pinned original PETdisk MAX firmware build 2479b4c. The release uses the **already verified** Windows CI artifact from commit 3e6fb43, rather than rebuilding an unverified ZIP for publishing. BUILD.txt records its source commit and the archive provides checksum manifests and licenses.

## Development

Repository: https://github.com/oodler577/vice-petdisk-max

Branch: petdisk-max

Use the [README-PETDISK-MAX.md](https://github.com/oodler577/vice-petdisk-max/blob/petdisk-max/README-PETDISK-MAX.md) for Linux source builds and the Windows CI workflows for reproducible Windows packages. The GitHub Actions job compiles only the PET emulator, builds its Windows resource and monitor line-editing library, tests the pinned firmware against a deterministic local HTTP fixture, then uploads a portable archive.

The emulator build can be tested independently of PETSGI using Bitfixer's original public server and the local fixture. The existing Perl CGI is unchanged by this emulator modification.

## Release process

- CI builds and tests the exact source, packaging executable, DLLs, PET ROM/data and launchers.
- The release workflow downloads the identified successful artifact, checks BUILD.txt and the internal file checksums, packages the same files as a release ZIP and attaches a ZIP SHA-256 checksum.
- This initial release is marked prerelease because of the listed scope and pending GUI/hardware verification.

[Releases](https://github.com/oodler577/vice-petdisk-max/releases) · [Actions](https://github.com/oodler577/vice-petdisk-max/actions) · [Handoff](https://github.com/oodler577/vice-petdisk-max/blob/petdisk-max/PETDISK-MAX-HANDOFF.md)
