# `smbios_dmi` — Pure Blood Zero-Alloc DMTF SMBIOS / DMI Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/smbios-dmi/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/smbios-dmi/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/smbios-dmi@v0.1.0 --name smbios_dmi`
> **Docs & Benchmarks:** [blood-libs.github.io/smbios-dmi/](https://blood-libs.github.io/smbios-dmi/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.170 ms | 0.706 ms | **Blood 4.16× faster** |
| WASM32 `Oz` gz | 5.7 KiB | 21.4 KiB | -73% |
| Native ELF / RSS | 186.6 KiB / 1908 KiB | 318.0 KiB / 2244 KiB | -41% ELF |
| LLVM Tests | 51/51 passed (1.09s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary parser and canonical writer for the **DMTF SMBIOS / DMI
Reference Specification (DSP0134, versions 2.1 through 3.7+)** in pure **Blood `v0.0.26`**,
providing full in-memory parity with `jrgerber/smbios-lib` (`0.9.4`, MIT) with **0 heap
allocations** on every read path.

## Supported Specification Features

- **32-Bit & 64-Bit Entry Points (`entry_point.blood`):**
  - `SmbiosEntryPoint32` (`_SM_` 31B + intermediate `_DMI_` anchor, dual mod-256 checksum
    verification, SMBIOS 2.1 `0x1E` length errata support, `major`, `minor`, `max_struct_size`,
    `table_length`, `table_address`, `struct_count`, `bcd_revision`).
  - `SmbiosEntryPoint64` (`_SM3_` 24B, mod-256 checksum verification, `major`, `minor`,
    `docrev`, `table_max_size`, `table_address`).
  - Unified `parse_entry_point` (`_SM3_` vs `_SM_` autodetection) and zero-alloc
    `encode_to_array` / `encode_into` encoders with automatic checksum computation.
- **Zero-Alloc Structure & String Tables (`table.blood`):**
  - `@derive(Copy)` `SmbiosHeader`, `RawStructureView`, `StringTableView` (1-based lookup
    over `\0`-separated strings with index `0` -> empty slice, SIMD-backed `find_byte` scan,
    UTF-8 validation, and `StringIter`), `SmbiosTableView`, and loop-safe `StructureIter`
    (guaranteed termination on Type 127 End-of-Table, `SmbiosLimits.max_structures`, malformed
    headers, or buffer EOF — never loops infinitely).
- **Typed Zero-Alloc Views (`structs.blood`, `@derive(Copy)`):**
  - **Type 0 (`BiosInfoView`):** vendor, version, release date, standard & `0xFF -> extended_rom_size`
    (MiB/GiB), 64-bit characteristics, UEFI & VM flags, BIOS & EC major/minor releases.
  - **Type 1 (`SystemInfoView` + `SystemUuid`):** manufacturer, product, version, serial,
    16B UUID with SMBIOS 2.6+ mixed-endian RFC 4122 zero-alloc `format_uuid_into` /
    `format_uuid_array`, wake-up type, SKU, family.
  - **Type 2 (`BaseboardInfoView`):** strings, feature flags, chassis handle, board type,
    contained object handles.
  - **Type 3 (`ChassisInfoView`):** chassis type + lock-present bit, bootup/power/thermal/security
    states, OEM dword, U height, power cords, variable contained-element offset SKU lookup.
  - **Type 4 (`ProcessorInfoView`):** socket, type, `family=0xFE -> family2`, manufacturer,
    8B Processor ID, version, voltage, clocks/speeds, status/populated, L1/L2/L3 cache handles,
    serial/asset/part, and `0xFF -> core_count2 / core_enabled2 / thread_count2`.
  - **Type 7 (`CacheInfoView`):** 1 KiB, 64 KiB bit-15, and `0xFFFF -> max_size2 / installed_size2`
    bit-31 cache size decoding, cache level, SRAM, ECC, associativity.
  - **Type 9 (`SystemSlotView`):** designation, slot type/width/usage/length, slot ID, PCI
    segment/bus/device/function.
  - **Type 11 (`OemStringsView`):** declared count, 1-based lookup, `StringIter`.
  - **Type 16 (`PhysicalMemoryArrayView`):** location, use, ECC, `0x80000000 -> ext_max_capacity_bytes`,
    device count.
  - **Type 17 (`MemoryDeviceView`):** DDR/DDR2/DDR3/DDR4/DDR5/LPDDR5/HBM3/MRDIMM enum,
    `0x7FFF -> extended_size_mb`, `0xFFFF -> extended_speed_mts`, KiB/MiB sizing, rank,
    min/max/configured voltages, locator & SPD strings.
  - **Type 19 (`MemoryArrayMappedAddrView`):** 32-bit KiB & 64-bit `0xFFFF_FFFF` extended
    physical address ranges.
  - **Type 22 (`PortableBatteryView`)**, **Type 32 (`SystemBootInfoView`)**,
    **Type 38 (`IpmiDeviceView`)**, **Type 41 (`OnboardExtendedView`)**,
    **Type 43 (`TpmDeviceView`)**, **Type 126 (`Inactive`)**, **Type 127 (`EndOfTableView`)**.
  - Unified `TypedStructureView` dispatch enum and single-pass zero-alloc `scan_smbios_summary`.
- **Canonical Binary Writer (`writer.blood`):**
  - `SmbiosWriter` supporting typed or raw structures, automatic 1-based `\0\0`-terminated
    string table generation, Type 127 End-of-Table, and checksummed 32-bit & 64-bit Entry Points.

## Parity Coverage vs Upstream (`jrgerber/smbios-lib` `0.9.4`)

| Capability | `smbios-lib 0.9.4` (Rust) | `smbios_dmi 0.1.0` (Blood) |
|---|---|---|
| 32-bit Entry Point (`_SM_` + `_DMI_`, dual checksums) | Read only (`Vec<u8>`) | **Zero-alloc read & checksummed write** |
| 64-bit Entry Point (`_SM3_`, checksum) | Read only (`Vec<u8>`) | **Zero-alloc read & checksummed write** |
| Entry Point autodetection (`_SM3_` vs `_SM_`) | Manual | **Built-in `parse_entry_point`** |
| Structure & String Table traversal | Allocates `Vec<UndefinedStruct>` + `Vec<Vec<u8>>` | **Zero-alloc `@derive(Copy)` streaming views** |
| Core Hardware Types (0, 1, 2, 3, 4, 7, 9, 11, 16, 17, 19, 22, 32, 38, 41, 43, 126, 127) | Yes | **Full typed views + extended indirections** |
| SMBIOS 2.6+ Mixed-Endian RFC 4122 UUID | `fmt::Display` | **Zero-alloc `format_uuid_into` + `to_uuid_str`** |
| Hardware Inventory Summary (`scan_smbios_summary`) | Manual iteration | **Built-in zero-alloc single-pass summary** |
| Canonical Binary Table & Entry Point Writer | Not implemented | **Full `SmbiosWriter` with round-trip** |
| Remaining legacy/specialized Types (5, 6, 8, 10, 12–15, 18, 20–21, 23–31, 33–37, 39–40, 42, 44–46) | Typed wrappers | Accessible via `RawStructureView` field readers (`field_u8/16/32/64`, `field_string`) |
| OS Firmware Table Discovery (`/sys/firmware/dmi`, Win32 `GetSystemFirmwareTable`, macOS IOKit) | Platform modules | Out of scope for pure core (`caps: []`); callers pass byte slices from host layer |
| Purity & Freestanding WASM32 | `serde` + `serde_json` + `getopts` | **`caps: []`, `0 unsafe`, `0` deps, `0` host imports** |

## Installation

Add `smbios_dmi` to your `package.blood`:

```blood
Package {
    name: "my_firmware_app"
    src: "."
    deps: [
        Dep { name: "smbios_dmi", git: "https://github.com/Blood-Libs/smbios-dmi", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Entry Point & Hardware Inventory Inspection (`0` Heap Allocations)

```blood
let ep: smbios_dmi.SmbiosEntryPoint = smbios_dmi.parse_entry_point(entry_point_bytes)?
let tbl: smbios_dmi.SmbiosTableView = match ep {
    .V32(e32) => smbios_dmi.SmbiosTableView.from_entry_point32(e32, table_bytes),
    .V64(e64) => smbios_dmi.SmbiosTableView.from_entry_point64(e64, table_bytes),
}
let summary: smbios_dmi.SmbiosSummary = tbl.scan_summary()

let it: smbios_dmi.StructureIter = tbl.iter()
loop {
    let .Some(raw) = it.next() else { break }
    match raw.to_typed() {
        .SystemInfo(sys) => {
            if sys.uuid() is .Some(u) {
                let uuid_ascii: [u8; 36] = u.format_uuid_array()
            }
        }
        .ProcessorInfo(cpu) => {
            let cores: u16 = cpu.effective_core_count() ?? 0u16
        }
        .MemoryDevice(dimm) => {
            let mb: u64 = dimm.size_mb() ?? 0u64
        }
        _ => {}
    }
}
```

### Canonical SMBIOS Table & Entry Point Writer

```blood
let w: smbios_dmi.SmbiosWriter = smbios_dmi.SmbiosWriter.new()
w.write_bios_info(smbios_dmi.BiosInfoSpec {
    vendor: "EDK II",
    version: "2026.08",
    rom_size_raw: 0xFFu8,
    extended_rom_size_raw: 0x0020u16,
})?
w.write_end_of_table(0x007Fu16)
let ep64_bytes: [u8; 24] = w.encode_entry_point64(3u8, 6u8, 0u8, 0x7E00_0000u64)?
let table_bytes: Vec<u8> = w.into_vec()
```

## Verification & Gates

```bash
blood check
blood lint
blood test --engine vm
```

- `blood check`: `ok: check`
- `blood lint`: `ok: 0 lint findings`
- `blood test --engine vm`: `51/51` passing (`failed=0, refused=0`), including
  `@budget(max_heap_allocs: 0)` proofs across Entry Points, table iteration, string lookup,
  UUID formatting, all typed views, and `scan_smbios_summary`, plus `std.Tape` property tests
  and zero-trap fuzzing.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `smbios-lib` 0.9.4 using identical fixtures, identical FNV-1a 64-bit output checksums (`171333706018273227`), ABBA interleaving, and `5×` liveness gates. Full harness and all 260 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 253-smbios-dmi Benchmark Workload (DMTF SMBIOS / DMI 3.6 Firmware Tables)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.170 ms/call | 0.706 ms/call | **Blood 4.16× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1908 KiB | 2244 KiB | -15% |
| **Native ELF binary** (stripped release) | 186.6 KiB | 318.0 KiB | -41% |
| **Release build time** (cold) | 2.8s | 7.2s | 2.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.211 ms/call | 0.933 ms/call | **Blood 4.43× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 26.3 KiB / **6.5 KiB** | 66.2 KiB / 21.2 KiB | -70% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 13.8 KiB / **5.7 KiB** | 51.6 KiB / 21.4 KiB | -73% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=51 executed=51 passed=51 failed=0 skipped=0 refused=0` (1.09s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.16× faster natively** (`0.170 ms` vs `0.706 ms`) and **Blood is 4.43× faster in WASM32** (-73% `Oz` gz), with `0 unsafe`, `caps: []`, -41% native ELF, and -15% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Inspired by [`jrgerber/smbios-lib`](https://github.com/jrgerber/smbios-lib) (`smbios-lib 0.9.4`,
MIT) and the DMTF SMBIOS Reference Specification (DSP0134). Independent pure Blood
implementation licensed under the MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
