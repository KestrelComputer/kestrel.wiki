# Device Families

Device IDs are always written in hexadecimal.  All device IDs are scoped by the Kestrel-3 project's vendor ID of `$C0C21E6D3B1EDF88`.

|Device  |Type        |Description|
|:------:|:-----------|:----------|
|00000001|Interconnect|The `e` emulated Kestrel-3 "motherboard" or SoC.  The `version` field for this device indicates the version of `e` currently running the environment, written as $mmMMMrrr, where $mm is the major version in hexadecimal, $MMM is the minor version, and $rrr is the revision.  The *lowest* supported value is $00003000, since any version prior to 0.3.0 lacks support for SDB emulation.|
|00000002|Device      |Reserved for the Kestrel-2's S16X4-family processing device.  These are 16-bit processor cores capable of addressing 64KiB of RAM, with 4-bit opcodes packed 4-wide in a 16-bit instruction word.  This reservation is made to support possible future re-application as I/O coprocessors.  Version 0 is the original S16X4, version 1 is the S16X4A, version 2 is a future S16X4B, and so on.|
|00000003|Device      |The Kestrel-3 emulator, `e`, virtual "Red Tail Subset" microprocessor family.  These processors offer a substantial subset of the RV64IS instruction set compatibility.  Check specific device versions for known compatibility issues.  `e`'s virtual CPUs are intended to be upward compatible with standard RV64 instruction sets in general, and Red Tail CPUs in particular.|
|00000004|Device      |Kestrel-3 "Red Tail" family of processors.  Red Tail describes a Verilog soft-core family of processors that is backward compatible with `e`'s processor.  Whereas device 3 CPUs are proper subsets of the RISC-V specifications, all Red Tails **must** conform with RISC-V specs as precisely as experience will allow.|
|00000005|Interconnect|"Feather-1" family of SoC architectures.  This interconnect is similar to device 1, except it describes an actual FPGA implementation of the Kestrel-3 computer design.|


# Classes

|Class|Description|
|:---:|:----------|
|0001|Processor core (or HART, for HARdware Thread).  Exactly one HART device is required for each independently running core (physical or emulated).  Device ID and optionally version fields indicates the make/model/compatibility of the core.|
|0002|