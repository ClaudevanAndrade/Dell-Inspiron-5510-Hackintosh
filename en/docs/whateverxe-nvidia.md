[Português](../../docs/graficos-whateverxe-nvidia.md) | [English index](../../README.en.md)

# Graphics: WhateverXe + NVIDIA GeForce MX450

## Reference profile

Tiger Lake iGPU 8086:9A49 lacks official Apple graphics support comparable to Intel GPUs in Macs. WhateverXe and WhateverXe Graphics enable an adapted acceleration path. The laptop's panel and physical HDMI are attached to the Iris Xe; this was verified in Fedora and in DDI B experiments.

The earlier 0.8.x line was used for graphics diagnosis. The recent reference moved to WhateverXe 0.9.0, official base 6a92835, preserving local patches and Graphics 0.4.6. V5.4 RecoveryFallback is the December 22, 2026 control configuration.

| Intel-specific work | Description and evidence |
|---|---|
| Fence Trace V2 / Progress Trace V3 | Submission, completion, fences and timeout instrumentation to locate stalled progress |
| Completion Cache V1 / Reset Poll | GPU recovery and polling; offline regressions passed, absolute stability not demonstrated |
| Surface No-AUX | Surface policy experiment; preserve presentation and hybrid bridge compatibility |
| Media Power Gating | Media engine power; VCS0 active, second engine not initialized in that capture |
| CCS0 Wake / eDP Keep | Platform-specific recovery and panel maintenance |
| HDMI V1–V5.x | Detection/EDID, audio topology, native association and reconnect recovery |
| V5.4 RecoveryFallback | V5.3-based recovery fallback, no change to Graphics or NVIDIA; not a complete freeze fix |

[WhateverXe issue #249](https://github.com/b00t0x/WhateverXe/issues/249) tracks graphics stalls. Offline checks and kernel evidence do not establish a hardware fix. On December 22 a new WindowServer watchdog occurred with V5.4: repeated recovery attempts did not advance real command completion. The evidence does not establish HDMI or MX450 as the cause.

Legacy WhateverXe collectors were persistently disabled via launchd on December 22 to reduce additional XeGfx test load. They may be reenabled for controlled debugging, but are not GPU operating requirements.

## NVIDIA hybrid path

MX450 TU117 (2 GB, 10DE:1F97) was initially disabled for boot. The experimental NullMoth/Turing-Fix stack was later integrated and validated on the laptop.

Latest recorded reference:
- NVRM 3.3 Custom, Power-Fix V2.0 A6.
- NVK Turing-Fix V1.4-GMEM-T1, Vulkan bridge.
- Official NVMTLDriver 3.4.1 (internal bundle version may differ).
- NVOffload 2.3.3, hybrid policy and telemetry.
- Vulkan A7C synchronization work, telemetry and ASPM investigation preserved.

MX450 rendering through a bridge with Iris Xe presentation was confirmed by Metal compute and Asphalt tests. A previous checkpoint preserved integrated boot and correct compute on both GPUs. This is not official Apple support or full coverage of every application/API.

NVOffload development targets automatic/Intel/NVIDIA/default selection, per-application policy, battery/AC modes, temperature, clocks, VRAM, P-state, power, processes and PCIe link telemetry. Distinguish advertised IOKit power state from actual electrical state.

### Why NVIDIA is disabled in XeGfx

On December 22 Iris Xe and its display outputs became the priority, isolated from potential dual-driver conflicts. The test arguments disable NVIDIA acceleration; some NullMoth modules may still be loaded, but System Profiler shows no accelerated NVIDIA framebuffer. ADATA EFI keeps the hybrid chain. Porting NVOffload/dual GPU to XeGfx remains future work.

## WhateverXe HDMI (V5.x)

Custom fixes addressed:
- Tiger Lake EDID/clock, graphics register read path and Intel route verification.
- Intel HDMI codec 8086:2812, framebuffer/monitor association, converter and pins checked against Linux and AppleHDA topology.
- ELD and digital presence, audio output rearm on reconnect and pin power sequencing.
- V4.x read/association/PCM adjustments and V5.x hotplug/AppleHDA recovery.
- **V5.3: picture and sound confirmed on three displays** with repeated reconnects without reboot. Subsequent sleep/wake not validated.
- V5.4 preserves V5.3 HDMI and adds experimental GPU recovery. V5.3 is the audio reference for XeGfx.

The audio sequence cannot simply be copied into the new graphics driver. The hardware is the same, but the framebuffer is different and valid macOS association is required. Preserve internal ALC236 and DMIC.

## Next validation

- WhatsApp media and calls, App Store, Safari/Chrome, OrcaSlicer, benchmarks and games.
- Recovery without permanent freezes, focused logs and reproducible causes.
- Port useful changes in small auditable units, with A/B profile tests.
- Reintegrate MX450/NVOffload after consolidating HDMI, audio and USB-C in XeGfx.
