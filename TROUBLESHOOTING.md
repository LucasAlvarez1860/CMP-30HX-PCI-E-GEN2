# Troubleshooting

## Link stays at Gen1 (2.5 GT/s) after install
1. Run `sudo ./diagnose.sh` and inspect `dmesg | grep phy_gen2`.
2. Verify the upstream Root Port supports at least 5.0 GT/s (`lspci -vv -s <root_bdf> | grep LnkCap`).
3. Ensure Secure Boot is disabled (unsigned DKMS modules are blocked when Secure Boot is enforced).
4. Check `systemctl status phy-gen2-injector.service` for boot-time errors.

## Recovery / Rollback
`phy_gen2_injector.c` saves a register snapshot (`PHY registers + LnkCtl`) before writing and restores it automatically on error. If a GPU becomes unresponsive after manual experiments, perform a full cold reboot (power off for 10 seconds) so the PCIe PHY resets cleanly.
