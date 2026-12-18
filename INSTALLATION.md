# Installation Guide

## Prerequisites
- Linux kernel with headers installed (`kernel-devel` on Fedora/Nobara, `linux-headers-$(uname -r)` on Debian/Ubuntu)
- `dkms`, `gcc`, `make`, `pciutils` (`lspci`), and `systemd`
- NVIDIA CMP 30HX (`10de:2189`) detected via `./detect.sh`

## Standard Install
```bash
./detect.sh
sudo ./install.sh
```

## Safe Dry-Run (No Hardware Writes)
```bash
sudo ./diagnose.sh
# Or test the kernel module without writing PHY registers:
sudo insmod phy_gen2_injector.ko dry_run=1
dmesg | grep phy_gen2
sudo rmmod phy_gen2_injector
```

## Uninstall
```bash
sudo ./uninstall.sh
```
