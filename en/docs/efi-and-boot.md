[Português](../../docs/efi-e-boot.md) | [English index](../../README.en.md)

# EFI and boot profiles

## Current organization

| Profile | Location | Use |
|---|---|---|
| OpenCore / WhateverXe | ADATA macOS NVMe ESP | Reference configuration; MX450 and HDMI with audio |
| Fedora | Kioxia NVMe ESP | Independent OS and Linux hardware reference |
| XeGfx TESTE | Separate OpenCore directory on the Kioxia ESP and its own UEFI entry | F12-selectable Iris Xe laboratory with NVIDIA acceleration disabled |

On December 22, 2026 the test configuration was prepared under Fedora while preserving normal boot. The macOS drive retained its original EFI and the Fedora ESP retained its bootloaders. Both ESPs were backed up and the UEFI BootOrder was recorded. Never blindly restore another machine's boot order or partition UUID.

The experimental config is a copy of the reference config with WhateverXe and competing Intel drivers disabled, no IONDRVSupport block, and experimental GPU device ID 0xffff. The OpenCore picker remains visible and LauncherOption is disabled in the test copy.

Initial test-specific arguments (December 22): -xegfxteste xegfxboot=1 xegfxdual=0 -nvoff nvfb=0 nvaccel=0 -v. Earlier WhateverXe/NVIDIA acceleration arguments were removed only from the experimental copy. These are not a complete configuration or instructions to copy another computer's security settings.

On December 23, only the experimental profile gained `-xegfxnoflip` to start in copy mode. V44E validates gated flip admission after the guards clear. V44F validated automatic expiry/handback and was disabled before the update. V44H is an optional local supervisor using V44G binaries, one attempt per boot, admission after both guards clear and a 20 s heartbeat with a 90 s lease. First automatic boot confirmed. No EFI change, not required for native HDMI; no same-boot rearm after a transition or failure.

Installed XeGfx components reside in /Library/Extensions, GPU userspace bundles in /Library/GPUBundles, and loading partly depends on /Library/KernelCollections/AuxiliaryKernelExtensions.kc. EFI alone does not capture the whole working macOS configuration. Auxiliary collection installation was dry-run tested before replacement, preserving other bundle IDs (including com.apple.nke.rvi). Backup the replaced kexts and collection.

## OpenCore and identification

- OpenCore 1.0.8; MacBookPro16,2 SMBIOS in the Tahoe profile.
- Lilu, VirtualSMC, SMCProcessor and SMCBatteryManager are core components; historical inventory recorded Lilu 1.7.2 and VirtualSMC 1.3.8.
- AppleALC + SimpleHDA for analog audio; TGLDmic + HAL for DMIC.
- Custom USBMap, BrightnessKeys and VoodooPS2 / VoodooI2C in the historical inventory.
- The exact currently enabled EFI files and versions must be confirmed by a fresh audit. Previously inventoried entries are not necessarily enabled today.

### ACPI (historical inventory, November 2026)

| Table | Purpose |
|---|---|
| SSDT-AWAC | Classic RTC |
| SSDT-EC-USBX | EC and USB power properties |
| SSDT-PMC | PMC/NVRAM |
| SSDT-PNLF | Internal panel backlight |
| SSDT-XOSI | ACPI compatibility for I2C touchpad |
| SSDT-dGPU-OFF | Historical MX450 disablement; not the current hybrid profile |

Dell BIOS 2.42.0 ACPI tables were recovered from Fedora during the power investigation. The approach is to preserve the firmware and use small, verifiable changes rather than arbitrarily replacing the original DSDT. No machine-specific AMLs are distributed here.

## Backup and update workflow

1. Identify the target ESP by drive model/size using diskutil list internal physical on macOS or lsblk/findmnt in Fedora. Never assume device names.
2. Mount read-only for inventory. Make a complete ESP backup and, where relevant, a backup of the auxiliary kernel collection on separate storage.
3. Check each package SHA-256, ZIP integrity, Info.plist and Mach-O UUID. Stage the package separately.
4. Validate OpenCore config.plist with ocvalidate from the same OpenCore version. Check kext dependency order. Do not use somebody else's populated SMBIOS identifiers.
5. For XeGfx, dry-run the new AuxKC, compare bundle IDs to the previous collection and preserve rollback. Update only authorized components.
6. First boot the ADATA control profile to retain recovery, then the experimental profile.
7. Record boot evidence and restore the previous version if needed. Keep checkpoints until real hardware validation.
8. Keep the ESP tidy; place backups/source kits elsewhere. Preserve the active EFI tree and Fedora loaders.

Independent ADATA boot was confirmed without a USB drive. December boot timing improved from about 3m12s to 56s in one investigation; the December 22 XeGfx boot was manually estimated at about 42s including the picker. These are measurements of different profiles/conditions, not a controlled benchmark.

## Safe publication

The actual EFI has not been attached to this repository. Publishing a sanitized example requires removing SystemSerialNumber, MLB, SystemUUID, ROM, other platform and partition identifiers; removing credentials/signing keys and machine-specific boot entries; reviewing DeviceProperties, NVRAM, ACPI, scripts, paths and maps; confirming redistribution rights; and instructing users to generate their own identifiers and test without replacing their working EFI.

UEFI Secure Boot, OpenCore Vault, Apple Secure Boot, SIP and AMFI are different mechanisms. Experimental graphics profiles use particular signing and compatibility settings; this does not claim security equivalent to a supported Mac. Do not give general-purpose instructions to disable security protections.
