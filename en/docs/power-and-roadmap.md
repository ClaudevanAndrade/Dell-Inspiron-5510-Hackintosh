[Português](../../docs/energia-e-roadmap.md) | [English index](../../README.en.md)

# Power, stability and roadmap

## CPU / iGPU audit (November–December 2026)

Idle tests using WhateverXe demonstrated XCPM frequency management, Turbo Boost, Core C7, Package C2 and thermal protection. The audit used Fedora on the same platform for comparison.

| Historical metric | macOS Tahoe (phases 10B/10C) |
|---|---|
| Average idle package power | 2.738 W |
| Minimum package power observed | 2.66 W |
| Core C7 residency | 96.83% |
| Package C2 residency | 91.90% |
| iGPU idle RC6 | 99.946% |
| Fedora RC6 | 99.93–99.98% in reference tests |

These are historical package/counter estimates, not wall-power measurements or battery-runtime guarantees. One Fedora capture showed Package C3 average around 70%; comparable C3 was not observed in macOS. Effective macOS HWP, PCIe ASPM, NVMe APST, System Agent/LTR and deeper package states remain inconclusive. Fedora measured a 92°C thermal limit; do not alter voltage/PL1/PL2 without specific evidence.

Media Power Gating, RC6/RPS and Intel SST DSP shutdown after capture were validated in the WhateverXe laboratory. MX450 was initially disabled and later reactivated in the hybrid profile; distinguish NVIDIA telemetry from actual PCI electrical state. XeGfx uses a different architecture and warrants repeating measurements before assuming identical consumption/runtime.

## Stability and sleep

Full sleep was intentionally disabled during investigation because of black-screen incidents; complete Sleep/Wake is not declared functional. Historical pmset, screensaver and idle-brightness changes were system-level, not necessarily EFI changes. Inspect pmset -g custom and actual policy before modifying it. Do not apply another installation's power settings blindly.

WhateverXe freezes and panics involving RCS, fences, scheduler recovery and WindowServer watchdog drove Fence Trace, Reset Poll, Completion Cache and RecoveryFallback patches. V5.4 has not resolved every freeze. XeGfx V16 achieved HDMI video but has not undergone equivalent long-duration tests. Asphalt froze on the initial XeGfx profile; disabling 4x MSAA worked around an OrcaSlicer rendering issue.

## Development strategy

- Change one subsystem at a time; validate compilation, offline tests, loading, real function and stability before promoting a reference version.
- Preserve Intel/NVIDIA/AGDC protocol versions, audio, networking and other dependencies; protect the normal ADATA recovery path when testing XeGfx.
- Distinguish binary UUID, internal bundle version, repository tag and full package version.
- Use physical picture plus screenshots, EDID/ELD, per-head counters, compute, audible playback and repeated hotplug evidence.
- Keep scripts, source patches, UUIDs, checksums and results in appropriate component repositories; document and link them here. Do not redistribute third-party binaries/configs without license review.

## Roadmap

| Priority | Task | Completion criterion |
|---|---|---|
| 1 | Native XeGfx HDMI cold boot | Connected monitor works without helper or WindowServer restart |
| 2 | Hotplug and video modes | Repeated connect/disconnect; real EDID; choose native 1360×768/alternate 1080p and supported refresh rates |
| 3 | Native HDMI audio | macOS output, audible playback across supported screens, reconnect, internal audio preserved |
| 4 | USB-C DisplayPort | External DP Alt Mode display, supported resolution/audio |
| 5 | Multi-display cursor and stability | Correct rendering, pointer/windows, video and prolonged use without freezing |
| 6 | MX450/NVOffload in XeGfx | Compute both GPUs and offload rendering presented through Iris |
| 7 | Power and sleep | Comparative XeGfx audit, panel/HDMI/network/audio wake |
| 8 | Fingerprint | Secure supported-application integration without pretending to be Touch ID or exposing credentials |
| 9 | Remaining compatibility | Webcam, SD reader, Thunderbolt/docks, AirDrop/Continuity, bidirectional Bluetooth audio |
| 10 | Generic EFI publication | Complete inventory, sanitized identifiers, validated OpenCore, license review and reproducibility |

Next lab: test another 32-inch Samsung with its own EDID. Do not assume identical modes or capabilities to the previously tested TV.
