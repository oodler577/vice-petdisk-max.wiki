# How it works

## Why this is useful for PETSGI

The PET is a thin client with standard Commodore BASIC and disk I/O. A request may be a named program or directory. Perl generates the tokenized BASIC PRG targeted to PET memory layout ($0401), sends it back over ordinary HTTP, and the PET loads and executes it. Native PET applications do not need an HTTP library, a bespoke web browser, or a PETSGI-specific network driver.

    Vintage PET BASIC LOAD / IEEE-488 disk operation
        |
    VICE virtual filesystem device (PET only)
        |
    PETdisk MAX V2 firmware source state machine
        |       original filename handling, directory formatting,
        |       GET queries, file length and paged byte ranges
    Host HTTP via libcurl
        |
    Apache / CGI::Tiny / Dispatch::Fu / PETSGI::Binding::PETdiskMax
        |
    Perl application / tokenized BASIC or existing PRG

## What is original firmware?

The V2.0 firmware source from commit 2479b4c (Michael Hill / Bitfixer) is pinned and imported in a separate pristine commit 1140e2c. PETdisk::loop(), filename processing, directory generation, NetworkDataSource, Settings and the CSV line parser are compiled as native host C++. The emulation feeds synthetic byte-level LISTEN, LOAD, UNLISTEN, TALK and READ commands with ATN/EOI markers into its state machine.

HTTP(SDK), EEPROM and GPIO hardware interfaces are host adapters. Actual ESP32 boot, Wi-Fi, physical SD card, NVS, GPIO timing and firmware flashing are not emulated; this is not a CPU-level ESP32 emulation. The original firmware is retained so that the directory and request behavior are testable against actual source rather than solely reverse-engineered assumptions.

See [source](https://github.com/oodler577/vice-petdisk-max/tree/petdisk-max/vice/src/fsdevice/petdisk-firmware), [firmware adaptation commit](https://github.com/oodler577/vice-petdisk-max/commit/0e8a1b3871cb92c4fc2307664b047b9aa7b65e28) and [upstream firmware](https://github.com/bitfixer/petdisk-max).

## HTTP protocol

- Directory: GET ?d=1&p=0, increment p until a single newline is returned. Names are newline-delimited and each page ends with a blank line.
- File length: GET ?file=HELLO.PRG&l=1; decimal length plus CRLF.
- File data: GET ?file=HELLO.PRG&s=0&e=70; range end exclusive. A larger file is retrieved in 512-byte chunks by the original firmware.
- The application generates a particular version of a response upon STAT/length and caches it for the range sequence. This matters for dynamic output.
- Actual physical firmware may issue PUT operations for writes. These are deliberately not exposed by this first host release; do not simulate write operations as accidental side effects of length queries.

The separate older compatibility bridge implements the same wire protocol independently. It is useful for fallback and comparison but is not original firmware execution.

## Bounds

The host validates URLs and limits file bytes to 64 KiB, directory entries to 250 and firmware filename input to 16 characters (also constrained by escaped buffer size). An individual PET BASIC PRG still needs to fit the PET's approximately 31 KiB free RAM. Only plain HTTP is used by the firmware source adapter.
