# Changelog

All notable changes to `smbios_dmi` (`Blood-Libs/smbios-dmi`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, DMTF DSP0134 Constants & Checksum Helpers (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `SmbiosError`, `SmbiosVersion`, `SmbiosLimits`, DMTF structure
    type constants (`TYPE_BIOS_INFO` .. `TYPE_END_OF_TABLE`), wrapping mod-256 checksum
    helpers (`checksum_sum_u8`, `verify_checksum`, `compute_checksum_byte`), and bounds-checked
    Little-Endian scalar loaders.
- **32-Bit & 64-Bit Entry Points (`entry_point.blood`):**
  - `SmbiosEntryPoint32` (`_SM_` / `_DMI_`, dual mod-256 checksums, SMBIOS 2.1 `0x1E` errata
    support), `SmbiosEntryPoint64` (`_SM3_`, mod-256 checksum), unified `parse_entry_point`
    autodetection, and zero-alloc `encode_to_array` / `encode_into` writers.
- **Zero-Alloc Structure Table & String Table Views (`table.blood`):**
  - `@derive(Copy)` `SmbiosHeader`, `StringTableView` (1-based lookup, UTF-8 validation,
    `StringIter`), `RawStructureView`, `SmbiosTableView` (`from_entry_point32`,
    `from_entry_point64`, `find_by_handle`, `find_first_type`, `count_structures`), and
    guaranteed-terminating `StructureIter` (`next` and strict `next_checked`).
- **Typed Zero-Alloc SMBIOS Views & Summary Scanner (`structs.blood`):**
  - `@derive(Copy)` views for Types 0 (`BiosInfoView`), 1 (`SystemInfoView` + mixed-endian
    RFC 4122 `SystemUuid` with zero-alloc `format_uuid_into`), 2 (`BaseboardInfoView`),
    3 (`ChassisInfoView`), 4 (`ProcessorInfoView` with `0xFF -> core_count2 / thread_count2`),
    7 (`CacheInfoView` with `0xFFFF -> max_size2 / installed_size2`), 9 (`SystemSlotView`),
    11 (`OemStringsView`), 16 (`PhysicalMemoryArrayView` with `0x80000000 -> ext_max_capacity`),
    17 (`MemoryDeviceView` DDR3/DDR4/DDR5/HBM3/MRDIMM + `0x7FFF -> extended_size_mb`),
    19 (`MemoryArrayMappedAddrView`), 22 (`PortableBatteryView`), 32 (`SystemBootInfoView`),
    38 (`IpmiDeviceView`), 41 (`OnboardExtendedView`), 43 (`TpmDeviceView`), and
    127 (`EndOfTableView`), unified `TypedStructureView`, and `scan_smbios_summary`.
- **Canonical Binary Writer (`writer.blood`):**
  - `SmbiosWriter` emitting raw or typed structures with automatic `\0\0`-terminated string
    tables, Type 127 End-of-Table markers, and checksummed 32-bit / 64-bit Entry Points.
- **Verification Suite (`entry_table_tests.blood`, `structs_writer_tests.blood`, `budget_property_tests.blood`):**
  - 51 BIR VM tests covering Entry Points 32/64, upstream byte vectors, all typed structures,
    extended indirections, writer round-trips, `@budget(max_heap_allocs: 0)` proofs,
    `std.Tape` property tests, and zero-trap fuzzing.
