# NOTICE

`smbios_dmi` (`Blood-Libs/smbios-dmi`) is an independent, clean-room pure Blood
implementation of the DMTF System Management BIOS (SMBIOS) / DMI Reference
Specification (DSP0134, versions 2.1 through 3.7+), featuring 32-bit (`_SM_` / `_DMI_`)
and 64-bit (`_SM3_`) Entry Point codecs with dual/single mod-256 checksum verification,
zero-allocation structure and string table views, typed `@derive(Copy)` views for
Types 0–43 and 127, SMBIOS 2.6+ mixed-endian RFC 4122 UUID formatting, zero-alloc
hardware summary scanning, and a canonical binary table writer.

## Upstream Reference Studied

- **Project:** `jrgerber/smbios-lib` (crate `smbios-lib` `0.9.4`, library name `smbioslib`)
  - **Repository:** <https://github.com/jrgerber/smbios-lib>
  - **Published Crate Commit SHA (`0.9.4`):** `59ff3058beddd30c474408c6bd7402ca9457e05f`
  - **Repository HEAD Studied:** `3e9a877a9994b8b2c4c05ca2ac93b22f9542c331`
  - **Original Authors & Copyright:** Copyright (c) 2021 jrgerber (Jeffrey R. Gerber, Ante Čulo, Juan Zuluaga)
  - **Original License:** `MIT`

## Specifications Implemented

- **DMTF System Management BIOS (SMBIOS) Reference Specification (DSP0134, v2.1 – v3.7+):**
  - 32-bit Entry Point Structure (`_SM_` 31 bytes, intermediate `_DMI_` 15-byte anchor and
    checksum, SMBIOS 2.1 `0x1E` length errata compatibility).
  - 64-bit Entry Point Structure (`_SM3_` 24 bytes, mod-256 checksum, 64-bit table address).
  - Structure table framing (4-byte header + formatted area + `\0`-separated 1-based UTF-8
    string section terminated by `\0\0` + Type 127 End-of-Table termination).
  - Typed structures: Type 0 (BIOS Information + Extended ROM Size), Type 1 (System
    Information + SMBIOS 2.6+ mixed-endian RFC 4122 UUID), Type 2 (Baseboard), Type 3
    (Chassis + variable contained elements), Type 4 (Processor + `0xFF -> core_count2 /
    thread_count2` & `0xFE -> family2`), Type 7 (Cache + `0xFFFF -> max_size2 /
    installed_size2`), Type 9 (System Slots), Type 11 (OEM Strings), Type 16 (Physical
    Memory Array + `0x80000000 -> ext_max_capacity`), Type 17 (Memory Device DDR3/DDR4/DDR5/
    HBM3/MRDIMM + `0x7FFF -> extended_size` & `0xFFFF -> extended_speed`), Type 19 (Memory
    Array Mapped Address 32-bit & 64-bit), Type 22 (Portable Battery), Type 32 (System Boot
    Information), Type 38 (IPMI Device), Type 41 (Onboard Devices Extended), Type 43 (TPM
    Device), Type 126 (Inactive), and Type 127 (End-of-Table).

This repository contains no code copied verbatim from any upstream crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under
the MIT License (see `LICENSE`).
