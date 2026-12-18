# VICE PETdisk MAX

**Purpose:** a PET development and testing environment for [PETSGI](https://github.com/oodler577/p5-PETSGI), using an emulated Commodore PET and a network-backed virtual IEEE-488 disk. It lets a programmer test a normal PET BASIC program against the same Perl CGI disk service a physical PETdisk MAX uses, without needing the original PET hardware on the development machine.

This is an experimental VICE fork, not an official Bitfixer or VICE distribution.

## Versions

| Component | Version |
| --- | --- |
| This integration | 0.1.0-beta.1 |
| Upstream VICE | 3.10 (3.10.0 build number) |
| Target | Commodore PET 4032, 40 columns, BASIC 4.0, 31,743 bytes free at boot |
| Firmware reference | Bitfixer PETdisk MAX V2.0, original ESP32 generation |
| Firmware source commit | [2479b4c96d26d568a28625613cfa2bce30139895](https://github.com/bitfixer/petdisk-max/commit/2479b4c96d26d568a28625613cfa2bce30139895) |
| Windows CI build source | [3e6fb43](https://github.com/oodler577/vice-petdisk-max/tree/3e6fb438affe5edb20cc1ca694b38ff83a324713) |
| Windows package | Portable x64 ZIP (SDL2 UI, MSYS2 UCRT64) |

## Download

- [0.1.0-beta.1 release](https://github.com/oodler577/vice-petdisk-max/releases/tag/petdisk-max-0.1.0-beta.1) — experimental release notes and SHA-256 checksum.
- [VICE-PETdisk-MAX-win64.zip](https://github.com/oodler577/vice-petdisk-max/releases/download/petdisk-max-0.1.0-beta.1/VICE-PETdisk-MAX-win64.zip) — portable Windows package.
- [Verified Windows CI artifact](https://github.com/oodler577/vice-petdisk-max/actions/runs/50261977538/artifacts/17212170867) — exact build, GitHub sign-in required.
- [Source and build instructions](https://github.com/oodler577/vice-petdisk-max/blob/petdisk-max/README-PETDISK-MAX.md).

Extract the ZIP into a writable folder. Double-click **PETSGI-FIRMWARE.bat**, then at the PET's READY prompt:

    LOAD"$",10
    LIST

The directory should identify **PETDISK MAX V2.0** and **BUILD 2479B4C**. Next:

    LOAD"HELLO",10
    RUN

The greeting comes from a live Perl CGI, not a file packaged inside the emulator.

The [PETSGI application development guide](PETSGI-Application-Development) also includes the tested pilot and read-only Santa SQLite application.

[Getting Started](Getting-Started) · [How It Works](How-It-Works) · [PETSGI Application Development](PETSGI-Application-Development) · [Test Evidence and Limitations](Test-Evidence-and-Limitations) · [Building and Releases](Building-and-Releases)

## Licensing and credit

Original VICE source, ROM/data notices, and GPL terms are retained. Bitfixer's PETdisk MAX firmware is GPLv3; the original source and author notices are preserved, with the host adaptation and its changes identified in Git history. Credit Michael Hill / [Bitfixer](https://github.com/bitfixer/petdisk-max) and the VICE contributors. This project is independent of both upstream projects.
