[Português](README.md) | **English**

# Dell Inspiron 5510 — Intel Tiger Lake / Iris Xe / MX450 Hackintosh

Technical documentation for a real-world Hackintosh and experimental development project using OpenCore, macOS Tahoe, 11th-generation Intel Iris Xe, and NVIDIA GeForce MX450.

**Documented status: December 24, 2026.** This is not a generic ready-to-install EFI. Hardware observations, controlled experimental tests, and unfinished features are distinguished throughout. macOS on this hardware is not officially supported by Apple.

## Reference hardware

| Component | Specification |
|---|---|
| Laptop | Dell Inspiron 15 5510 |
| BIOS used in audits | Dell 2.42.0 |
| CPU | Intel Core i7-11390H, Tiger Lake-H35, 4 cores / 8 threads |
| RAM | 32 GB |
| Integrated GPU | Intel Iris Xe, 8086:9A49 rev. 03 |
| Discrete GPU | NVIDIA GeForce MX450, TU117, 2 GB, 10DE:1F97 |
| Internal display | eDP, 1920 × 1080 observed in the current configuration |
| Wi-Fi | Intel CNVi, 8086:A0F0 |
| Bluetooth | Intel |
| Audio | Realtek ALC236 (10EC:0236), Intel SST (8086:A0C8), two DMICs |
| Fingerprint reader | Goodix 27C6:639C, Match-on-Chip |
| Storage | Two 512 GB NVMe drives: ADATA (macOS) and Kioxia (Fedora) |
| Main OS | macOS Tahoe 26.7.3 (25G342), OpenCore 1.0.8, MacBookPro16,2 SMBIOS |
| History | macOS Sequoia 15.8.2; independent Fedora dual boot |

## Two graphics paths

- **Reference profile: WhateverXe 0.9.0 Custom Dell V5.4**, Graphics 0.4.6, NullMoth + NVOffload hybrid NVIDIA platform. Physical HDMI video and audio were validated in the V5.3 line and preserved in V5.4. Intel driver stability issues remain under investigation.
- **Experimental profile: XeGfx 0.2.2-beta.1 + Dell HDMI V46A**, isolating Iris Xe with NVIDIA acceleration disabled. Native extended HDMI, audio, cold boot, hotplug and mode changes demonstrated. A zero-copy validated for 60 minutes and automatic admission in V44H; B for 15 minutes in V45F, with caching in V45G. V46A confirmed concurrent A+B zero-copy in a short hardware test (1,293 A flips, 868 B direct frames, no failures, safe handback). V46B built and loaded for a combined one-hour trial; continuous concurrent use remains pending. This is not an official release.

The two profiles are not interchangeable. The reference and test EFIs use different boot arguments and GPU policies; XeGfx kexts also reside in the macOS auxiliary kernel collection.

## Compatibility matrix

| Feature | WhateverXe reference | Experimental XeGfx |
|---|---|---|
| UEFI / macOS boot | Working | Working via F12 test profile |
| Internal display / brightness | Working | Working; keyboard brightness responds |
| Intel acceleration | Working with stability caveats | Metal 4 advertised; compute 16/16 correct; stage 7 |
| MX450 / hybrid rendering | Validated via NullMoth and NVOffload | Disabled for isolation; integration pending |
| HDMI video | Working on multiple displays | **V43–V46A: extended desktop, EDID modes, short concurrent A+B zero-copy test** |
| HDMI audio | V5.3 playback and reconnect validated | Audible native HDMI audio; reconnect and mode-change rearm validated |
| HDMI hotplug / boot | Validated in reference profile | Boot with cable, first post-boot connection and hotplug across tested displays |
| USB-C DisplayPort video | Previously worked with WhateverXe | V1C: AUX/DPCD validated; video still pending |
| USB-C data / USB audio | MTP and USB-C headset tested | Working; independent of DP Alt Mode |
| Home Wi-Fi / 802.1X | Validated with ForbiddenItlwm | ForbiddenItlwm 0.8.0-alpha.2: home connection and initial AWDL validation; 802.1X on this version pending |
| Bluetooth stereo | Validated with Bluetooth headsets | BTLEAdvFixup 0.9.15; Bluetooth/HDMI/internal audio switching confirmed |
| Internal digital microphone | Validated with TGLDmic + HAL | Configuration preserved |
| Analog audio | Layout 69 / AppleALC + SimpleHDA | Separate from HDMI; preserve |
| Fingerprint | Goodix 1.0.0 app: enrollment and recognition validated | Not native Touch ID |
| CPU / iGPU power | Idle and RC6/RPS audited; remaining limitations | 0.2.2-beta.1 port and zero-copy show lower observed power; PSR/DC and sleep pending |
| Full sleep / wake | Not declared stable; intentionally disabled during some tests | Pending |
| Webcam, SD reader, Thunderbolt/docks, Continuity | Individual validation incomplete | Pending specific tests |

## Documentation

- [EFI, OpenCore, boot profiles and backups](en/docs/efi-and-boot.md)
- [Hybrid graphics: WhateverXe, NullMoth and NVOffload](en/docs/whateverxe-nvidia.md)
- [HDMI and XeGfx: development V1–V46A](en/docs/hdmi-xegfx.md)
- [Wi-Fi, Bluetooth, audio, microphone and fingerprint](en/docs/peripherals.md)
- [Power, stability, methodology and roadmap](en/docs/power-and-roadmap.md)
- [Checkpoints and verification](en/docs/checkpoints.md)

## Source patches

- [XeGfx 0.1.6 — Dell 5510 V16 patch set](patches/xegfx-0.1.6-dell5510-v16/): three source patches, pinned base, checksums, attribution and licenses. Clean replay verified; no binaries or EFI. The WhateverXe patch chain will be published separately after provenance and reproducibility review.

- [Upstream HDMI proposal #11](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/11) and [PR #12](https://github.com/rodgod-rr/XeGfx-intel-drivers/pull/12): standalone helpers and portable tests reviewed by the maintainer; PR ready for review, not yet merged. Other local changes remain experimental.

## Security and distribution

This public repository contains technical documentation, not a machine's personalized EFI. It does not publish serial numbers, SMBIOS Serial/MLB/ROM/SystemUUID, partition identifiers, credentials, private networks, biometric data, complete system logs, signing keys, proprietary firmware or Apple binaries. A sanitized generic EFI may be provided after individually checking configuration and licenses. The personal EFI remains outside the repository.

## Upstream projects

- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [WhateverXe](https://github.com/b00t0x/WhateverXe) and [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics)
- [XeGfx Intel Drivers](https://github.com/rodgod-rr/XeGfx-intel-drivers)
- [WTLIntelGfx](https://github.com/watchthelight-labs/WTLIntelGfx)
- [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [AppleALC](https://github.com/acidanthera/AppleALC)
- [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm), [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware), [BrcmPatchRAM / BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM)
- [SimpleHDA](https://github.com/laobamac/SimpleHDA), [TGLDmic](https://github.com/labrouss/TGLDmic), [SOF](https://github.com/thesofproject/sof)

Credit goes to the upstream authors and community contributors. Dell-specific improvements are kept in distinct development branches/forks and documented here, rather than presented as official upstream releases.
