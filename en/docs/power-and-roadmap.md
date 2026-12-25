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

WhateverXe freezes and panics involving RCS, fences, scheduler recovery and WindowServer watchdog drove Fence Trace, Reset Poll, Completion Cache and RecoveryFallback patches. V5.4 has not resolved every freeze. XeGfx V16 achieved HDMI video; the longer V44D/E tests are documented below. Asphalt froze on the initial XeGfx profile; disabling 4x MSAA worked around an OrcaSlicer rendering issue.

## Development strategy

- Change one subsystem at a time; validate compilation, offline tests, loading, real function and stability before promoting a reference version.
- Preserve Intel/NVIDIA/AGDC protocol versions, audio, networking and other dependencies; protect the normal ADATA recovery path when testing XeGfx.
- Distinguish binary UUID, internal bundle version, repository tag and full package version.
- Use physical picture plus screenshots, EDID/ELD, per-head counters, compute, audible playback and repeated hotplug evidence.
- Keep scripts, source patches, UUIDs, checksums and results in appropriate component repositories; document and link them here. Do not redistribute third-party binaries/configs without license review.

## XeGfx measurements — December 24, 2026

| Profile and context | Average estimated package power | Observed temperature |
|---|---:|---:|
| Local XeGfx 0.1.6, HDMI active, short sample | 15.57 W | 86–92 °C |
| WhateverXe 0.9.0, no HDMI, short settled sample | 3.80 W | 52–54 °C |
| XeGfx beta.1 port, HDMI/audio active, short sample | 3.75 W | 57 °C |
| V44C copy (A) | 3.80 W | 62.4 °C |
| V44C primary direct flip (B) | 2.52 W | 58.2 °C |
| V44C return to copy (A) | 3.36 W | 58.1 °C |

The first three captures have different background workloads/configurations and do not isolate the cause. A/B/A used 25 two-second samples per phase, showing lower package power during flip (~30% relative to the average of the two copy phases) while HDMI/audio remained active with zero fallback. Temperature has inertia; this is not a controlled runtime, wall-power or universal savings measurement. B was still copied in that V44C test. PSR, DC5/DC6/DC9 and restoration after unplug are not validated; `debug.xefb_power=0` stays in the test profile.

V44D 15 minutes and V44E 60 minutes passed with zero fallback and safe handback. V44F confirmed an automatic 60-minute session (28,404 flips); V44G validated six renewals and autonomous expiry (3,519 flips). V44H confirmed the first automatic boot and maintains A zero-copy in normal use when admitted; supervisor overhead and extended stability have not yet been quantified. Screensaver and unlock tested; actual sleep remains disabled.

V45F demonstrated B direct scanout for 15 minutes without failures, but measured package power in the copy/direct/copy test was 3.12/3.96/3.36 W with uncontrolled video workload and ambient temperature. V45G reduced maps per frame in a short test (89 maps for 529 frames, 440 hits), without proving power saving. V46A confirmed short concurrent A+B operation; V46B one-hour combined test and matched-workload power evaluation remain pending.

## Updated roadmap

| Priority | Task | Completion criterion |
|---|---|---|
| 1 | Continuous zero-copy | V46A: concurrent A+B confirmed; V46B 60-minute validation, then guarded automatic continuous admission |
| 2 | HDMI power/scanout | Matched-workload A/B/A power measurements, B cache verification, PSR/DC and restoration without disrupting primary panel |
| 3 | HDMI compatibility | More sinks, multi-extension EDID, color/range, HDMI 2.0, resolutions/refresh, audio as advertised and latency |
| 4 | Upstream integration | Follow [#11](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/11) and [#12](https://github.com/rodgod-rr/XeGfx-intel-drivers/pull/12); await next beta |
| 5 | USB-C DisplayPort | Build on AUX/DPCD V1C, EDID via AUX, link training, video and reconnect when test monitor is available |
| 6 | Wi-Fi/Bluetooth | 0.8.0-alpha.2/0.9.15 in XeGfx TESTE, connection and audio switching confirmed; 802.1X/Continuity pending |
| 7 | Hybrid graphics/stability | Smoothness, media, MX450/NVOffload, both GPUs without regression; avoid duplicating upstream work |
| 8 | Power/sleep | Comparative audit, sleep/wake and display recovery when safe to test |
| 9 | Fingerprint and peripherals | Secure Goodix integration, webcam, SD, docks, Continuity |
| 10 | Generic EFI | Inventory, sanitization, OpenCore validation and license/reproducibility review |

Native boot, hotplug, image, sound and mode switching have been demonstrated on the tested displays but do not establish universal compatibility.
