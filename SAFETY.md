# Safety & Hardware Risk Notice

This project performs direct BAR0 MMIO writes to NVIDIA TU116 PCIe PHY registers on CMP 30HX (`10de:2189`) GPUs.

## Built-in Protections
- **Strict PCI ID validation:** targets only `10de:2189` (CMP 30HX).
- **BAR0 bounds validation:** refuses MMIO if BAR0 is not a memory resource or is shorter than required.
- **Snapshot & Rollback:** saves original PHY registers and `LnkCtl` before any write and rolls back on failure.
- **Dry-run mode:** `dry_run=1` validates detection and BAR0 mapping without writing any hardware registers.
- **No VBIOS flashing:** never modifies GPU EEPROM/VBIOS.

## User Responsibilities
- Always run `./detect.sh` and `sudo ./diagnose.sh` before installing.
- Do not use on non-CMP GPUs or production systems without physical reboot access.
