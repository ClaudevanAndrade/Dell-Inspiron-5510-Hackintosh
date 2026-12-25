[Português](../../docs/perifericos.md) | [English index](../../README.en.md)

# Networking, audio, fingerprint and peripherals

## Intel Wi-Fi

The Intel CNVi 8086:A0F0 device uses the itlwm/AirportItlwm ecosystem. Following 802.1X authentication problems with earlier builds, ForbiddenItlwm enabled connection and reconnection on home and enterprise networks.

- November 2026: 0.7.0-alpha.4 validated WPA2-Enterprise PEAP/MSCHAPv2 (EAP-Success, RADIUS Access-Accept, DHCP and connectivity on reconnection).
- Historical checkpoint: **ForbiddenItlwm 0.7.0-beta.3** (bundle 0.7.0), verified AWDL and successful enterprise connection. On December 24, only XeGfx TESTE was updated to [ForbiddenItlwm 0.8.0-alpha.2](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.8.0-alpha.2) and BTLEAdvFixup 0.9.15; the WhateverXe recovery EFI retains the older binaries. Boot, home network connection, 10/10 local ping replies, verified AWDL build and zero initial firmware faults confirmed. 802.1X and full Continuity on this version still require testing; this short sample does not establish a latency or speed improvement. Avoid publishing credentials, SSIDs, authentication domains, certificates or IPs.
- Earlier itlwm/AirportItlwm builds remain comparison references; do not enable competing drivers simultaneously. Check the actual EFI before updating.
- The historical regional boot argument itlwm_cc=BR was preserved between profiles; reevaluate precise behavior and versions at every update.

References: [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm), [itlwm](https://github.com/OpenIntelWireless/itlwm).

## Intel Bluetooth

| Driver | Latest recorded reference |
|---|---|
| IntelBluetoothFirmware.kext | 2.5.1 |
| BlueToolFixup.kext | 2.7.2 |
| BTLEAdvFixup.kext | 0.9.12 (reference), 0.9.15 (XeGfx TESTE) |

Bluetooth connectivity and stereo audio were validated using Samsung/Sony headsets, including simultaneous internal digital microphone recording. After the XeGfx profile update, switching Bluetooth → HDMI → internal audio worked. Bundle IDs changed from `org.forbiddenitlwm.*` to `com.retropineaple.*`; declared dependencies and OpenCore configuration were checked before replacement, with no other EFI changes. Headset microphones, AirDrop, Handoff/Continuity and sleep recovery need dedicated testing. The exact source of the loaded 2.5.1 Bluetooth binary still requires comparison against its EFI manifest.

References: [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware), [BlueToolFixup / BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM), [ForbiddenItlwm / BTLEAdvFixup](https://github.com/retropineaple/ForbiddenItlwm).

## Audio: three separate paths

| Path | Hardware | Software/status |
|---|---|---|
| Analog | Realtek 10EC:0236 ALC236 | AppleALC 1.9.8 and SimpleHDA 1.0.1 in inventory, layout 69 |
| Internal microphones | Intel SST 8086:A0C8, 2 DMICs | TGLDmic 0.5.0 + HAL 0.5.0, SOF firmware |
| Digital HDMI | Intel HDA display codec 8086:2812 | WhateverXe V5.3 and XeGfx V43–V46A: native video/audio validated |

The microphones are connected to the Intel SST DSP rather than the Realtek analog path. AppleALC alone did not enable DMIC capture. TGLDmic exposed 48-kHz stereo recording (recorded gain +8 dB), validated using QuickTime, Safari and voice calls. On-demand DSP startup and shutdown after capture were investigated and validated in the power project.

IntelSSTDMIC was considered but did not automatically select a proven working Dell profile in the tests. Keep TGLDmic with HAL until comparative recording is validated. Do not confuse upstream changes with installed software.

XeGfx V43–V46A native audible HDMI output was confirmed on compatible displays, rearming after mode change or hotplug. Higher-capability audio formats and additional sinks still need tests. Internal audio is a separate path.

References: [AppleALC](https://github.com/acidanthera/AppleALC), [SimpleHDA](https://github.com/laobamac/SimpleHDA), [TGLDmic](https://github.com/labrouss/TGLDmic), [Sound Open Firmware](https://github.com/thesofproject/sof).

## Goodix fingerprint

- Goodix USB sensor **27C6:639C**, firmware 01010266 recorded, **Match-on-Chip** architecture.
- Custom **Goodix 1.0.0** application: sensor communication, enrollment and fingerprint recognition validated on the hardware.
- Matching occurs on the reader; this does not turn it into Touch ID or provide Apple's Secure Enclave guarantees.
- Native macOS unlock, LocalAuthentication, FileVault preboot, Apple Pay and system authorization are not validated. Future integration must respect legitimate security interfaces and undergo security review. Do not store user passwords in scripts, copy credentials or disclose fingerprint templates.
- Public documentation excludes fingerprint samples, sensor memory dumps, credentials and biometric logs.

Research references: [libfprint](https://gitlab.freedesktop.org/libfprint/libfprint), [LocalAuthentication](https://developer.apple.com/documentation/localauthentication), [Dell XPS13Plus IrisXe Tahoe (community reference)](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe). Different sensor models are not automatically interchangeable.

## USB, keyboard, display and other devices

- Custom USBMap in EFI inventory; each port/device needs individual test coverage.
- USB-C: phone MTP and Samsung AKG USB audio headset confirmed on XeGfx on December 22. These verify USB transport, not DisplayPort.
- USB-C/DP previously worked with WhateverXe; XeGfx V1C validated native AUX DPCD read (TC1, DP rev. 1.4, HBR 2.7 Gb/s/lane, up to four lanes), with cleanup and power restoration. Video not yet functional; separate research from HDMI beta.1.
- Internal keyboard and brightness tested; BrightnessKeys and SSDT-PNLF are relevant.
- Touchpad uses VoodooI2C/VoodooPS2 according to historical inventory; validate gestures, power states and the actual map.
- Webcam, card reader, Thunderbolt, docks and Continuity require dedicated validation.
- Sleep/wake must be tested separately after graphics stabilization.
