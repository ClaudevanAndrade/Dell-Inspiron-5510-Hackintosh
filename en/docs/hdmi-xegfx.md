[Português](../../docs/hdmi-xegfx.md) | [English index](../../README.en.md)

# XeGfx Intel Drivers — Dell 5510 HDMI

**Historical hardware checkpoint: December 23, 2026, V16-AGDC + V15-Handoff + V14-DeliveryTrace.** Based on XeGfx 0.1.6, upstream commit 4fdb44ff7dc65bc4749e7ed1acc0b71b35009c06. The first result is a real extended 1920×1080 @ 60 Hz desktop with NVIDIA acceleration disabled. The goal is practical use, including startup, hotplug, audio, mode selection and resume.

## Initial Iris Xe tests on December 22

- Native XeGfx reached debug.xegfx_stage=7.
- System Profiler advertised Intel Xe Graphics, device ID 0xffff, 24 GB dynamic VRAM, and Metal 4. This is shared/dynamic memory, not dedicated physical VRAM.
- Simple Metal buffer compute produced 16/16 correct values; this confirms execution, not full Metal 4 conformance.
- VideoToolbox advertised H.264, HEVC, VP9 and AV1 support. Capability queries do not prove real hardware decoding for each codec.
- Geekbench 7 Metal GPU benchmark completed; WhatsApp media scrolling, a video call and browsing passed short tests.
- OrcaSlicer initially showed no plate or object; disabling 4x MSAA restored the picture. Multisampled OpenGL rendering remains an issue.
- Asphalt froze and required rebooting. The boot guard refused acceleration on the next boot; acceleration was recovered. Investigation remains open.
- Keyboard brightness control worked. USB-C MTP and digital headset worked; USB-C video did not.
- HDMI initially had no signal, although the same TV and cable worked in Fedora.

## Development chain

Each experimental version was built separately, verified and installed with backups of the auxiliary collection and replaced bundles. Code-level tests were not equated with real hardware evidence.

| Version | Main result |
|---|---|
| V1 EDID / R4 | Cable HPD, real VBT DDI B / DDC 2, GMBUS ownership fix, 256-byte EDID read |
| V2 Clock | Isolated DPLL1 lock and restoration verified |
| V3 Signal | Eight-second white field on TV, proving physical transmission |
| V4 Mirror / R2 | Experimental mirrored picture; incorrect initial colors corrected |
| V5 Continuous / R2 Multi | Continuous experimental mirror, 1080p60 TV and Samsung monitor, separate EDID hotplug |
| V6 Native | Native HDMI AVI/GCP infoframes at 1080p60; physical video without working audio |
| V7 Audio | ELD and Intel audio presence, PCM48 capability; no Core Audio output |
| V8 Surface | Independent mapped B surface, visible color bars, internal screen preserved |
| V9 Register | Secondary IOFramebuffer published in IOKit, but no real desktop presentation |
| V10 Bind | HDMI associated with head 3 / pipe 1, no fallback to primary surface |
| V11 Power | Provider/framebuffer PM operational, WindowServer opens secondary after restart |
| V12 Resume | Samsung appears as native 1080p60 extended display; physical screen remains bars |
| V13 VBL | Secondary VBL corrected; macOS captures real desktop but TV still shows bars |
| V14 DeliveryTrace | Per-head diagnosis: resource initialization works but validate/submit/perform are zero |
| V15 Handoff | Bounded one-time logical identity preservation across WindowServer transition (90 s); resources initialize but no transactions |
| **V16 AGDC** | **Two-display compositor map fixed. Real extended picture; 253 delivered frames, zero failures in the test.** |
| V17 BootAssist | Temporary pre-login automation without kext replacement; safety guard aborted before activation. Not a final solution or V16 requirement |

### V16 presentation bottleneck

The hardware was already sending TMDS; Samsung was enumerated as a separate screen, and screencapture -D 2 captured the full extended desktop. The physical framebuffer still showed the initial pattern or black.

V14 proved secondary resource initialization occurred, but presentation transactions never arrived at head 3. V15 preserved logical initialization through restart, without fixing presentation. AGDC was then inspected: the response advertised maxFramebuffers=1, a single-display fallback map. Upstream code documents this symptom when the compositor receives only one framebuffer.

V16 retains the internal panel reference as slot 0 and registers the validated HDMI instance on the same Intel PCI device with IOAccelIndex 1 as slot 1. It supplies timing/plane capabilities matching the fixed CTA VIC16 mode (148.5 MHz; 1920×1080, totals 2200×1125).

December 23 result:
~~~text
debug.xegfx_agdc_maxfb: 2
debug.xegfx_agdc_k5_asked: 3
debug.xegfx_agdc_k5_link_mask: 3
debug.xegfx_agdc_k5_caps_mask: 3
debug.xeaccel_hdmi_validate: 253
debug.xeaccel_hdmi_submit: 253
debug.xeaccel_hdmi_perform: 253
debug.xeaccel_iop_ok_h3: 253
debug.xeaccel_hdmi_fail: 0
debug.xeaccel_hdmi_gpu_wait: 0
debug.xeaccel_hdmi_copy_skip: 0
~~~

The physical image was confirmed by the operator. The internal panel remained primary, Metal 4 active, and Samsung online at 1080p60 with Mirror Off. The auxiliary submit_ok count remained zero despite successful perform/complete/iop_ok counters, so it must not be interpreted as a failure in isolation. At that milestone, audio and longer-term use still required validation.

## Engineering and safety

- Match this hardware specifically: 9A49 rev.03, Dell subsystem 1028:0B24.
- Real VBT confirms DDC pin 2; read each connected EDID instead of hardcoding another TV's ID.
- Reserve DPLL1, DDI B/pipe B and independent display buffer while preserving panel A registers and allocation. Do not force clocks/PHY on unknown hardware.
- Check transmission health and restore saved state. If cleanup fails, keep resources protected until reboot.
- Do not free mapped memory while IOGraphics may reference it. One publication per boot in this phase.
- Accept only validated timings; refuse unexpected modes or EDID rather than guessing.

The validated manual sequence involves XeGfx TESTE, EDID/clock probes, temporarily disabling direct flips, preparing/publishing the framebuffer, accelerator bind, two-head AGDC map, controlled session handoff and physical resume. It can interrupt WindowServer and is not a production installer. Have a recovery profile and save work first.

## Hardware update — December 23–24, 2026

| Local milestone | Evidence and limitation |
|---|---|
| V18–V39 | Driver-integrated startup, EDID/CTA modes, hotplug, native audio and primary panel protection; initial first-plug failures remained. |
| V41–V43 | Readiness wait, conditional link recovery and safe linear GOP snapshot with a valid zero address. V43 confirmed cold boot and hotplug with picture and audio on tested supported sinks, including Samsung and Odyssey; audio is not assumed on a monitor without audio capability. |
| V43 port 0.2.2-beta.1 | Port to upstream commit `8e1199654c066591b98cd0ad8136d62ab754f164`, official beta.1 core/userspace and local FB/Accel; cold boot, post-boot connection, modes and audio confirmed; much lower observed thermal load. |
| V44A | Read-only admission diagnostic: `ready=1 gates=7f writes=0`, separate A/B buffers. |
| V44B | Manual primary A direct-flip trial: 340 flips in 15 s, zero fallback; safe GOP handback. B remains an independent copied surface. |
| V44C | Guarded idle-B clock normalization; normal state unchanged, observed abnormal state repaired with one write. Mode change (202 flips) and unplug (95 flips) ended the trial with safe handback; reconnection and audio resumed. |
| V44D | 900 s: 20,617 flips, zero fallback, safe expiry and handback, picture and sound confirmed. |
| **V44E** | **3,600 s: 36,379 flips, zero fallback, `failed=0`, expiry `return=1` before manual cleanup, picture and audio confirmed.** |
| V44F | Optional local startup service, no kext/EFI changes. Automatic 3,600 s session: 28,404 flips, zero fallback, expiry `return=1`, picture and audio preserved. |
| V44G | Renewable 90 s lease; six physical renewals every 20 s, 3,519 flips, zero fallback. With heartbeat withheld, autonomous expiry and safe handback preceded script cleanup. |
| **V44H** | **Automatic boot supervisor using unchanged V44G binaries. First boot: 14 renewals, 491 flips, `armed=1 failed=0`, active HDMI and audio. Later: 72 renewals and 18,325 flips; verified safe manual stop.** |
| V45A–V45C | B telemetry, 1,056-page mapping and first isolated B flip; original surface restored and unmapped without errors. |
| V45D–V45E | B stream: 164 and 1,396 direct frames respectively; V45E park/resume; safe handback. |
| V45F | B-only 900 s: 26,014 direct frames, 26,021 maps/unmaps, zero failures; 52 parks, safe expiry, HDMI/audio active. |
| V45G | Short B cache test: 529 direct frames, 440 hits, 89 maps/unmaps, no failures, cache drained after stop. Not proof of power savings. |
| **V46A** | **Concurrent A+B for 25 s: 1,293 A flips, 868 B direct frames, 811 hits; 57 balanced maps/unmaps, no failures. Both progressed in the same 17-second interval (+925 A, +556 B) with distinct addresses; both original surfaces restored, picture/audio confirmed.** |
| V46B | Built, signed and loaded; explicit 3,600-second paired admission. Physical one-hour test pending. |

### State and limitations

The test profile starts with `-xegfxnoflip`, `debug.xefb_power=0` and boot guards preserved. Zero-copy is only admitted after readiness, keeping B isolated; mode/connection transitions and expiry revoke the session. V44H renews kernel admission every 20 s with 90 s expiry if the supervisor stops; waits up to approximately five minutes for readiness at boot, with no same-boot rearm. Native HDMI does not require this service. V44H is historical and disabled during V45/V46. V46A only admits A and B together by explicit authorization using a shared nonrenewable deadline. Both paths check ownership, disjoint GGTT ranges, geometry and health; fault, transition or expiry revokes the session and returns to copy. Continuous A+B boot supervision is not yet validated. HDMI picture and audio were verified in real use, including Samsung TVs and an eDP + Odyssey configuration. High refresh, broad format coverage and multichannel audio are not fully validated. Actual sleep is intentionally disabled; screensaver is not sleep/wake.

V44C A/B/A test (25 two-second samples per phase): copy 3.80 W, flip 2.52 W, return to copy 3.36 W estimated package power. This is one sequence, not a battery-runtime claim or a fully isolated GPU benchmark. See [power and roadmap](power-and-roadmap.md).

### Upstream contribution

[Issue #11](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/11) and [PR #12](https://github.com/rodgod-rr/XeGfx-intel-drivers/pull/12): standalone EDID/modes, clock, infoframe and ELD helpers; six portable tests, multiple-CTA handling, RGB/QS policy and separation of the clock diagnostic. The maintainer confirmed the six tests and corrections; PR ready for review, not merged. Next parts: opt-in FB, Accel+AGDC, hotplug/audio with separate HDA companion; await next beta for hardware integration, preserve licenses and board-specific safeguards.

## Historical V16 backlog (partly superseded by the progress above)

1. **Native cold boot:** activate an already-connected HDMI display at startup without a LaunchDaemon, artificial wait or WindowServer restart. V17 failed; prefer driver integration. If installed, its temporary service can be disabled with sudo launchctl disable system/local.xegfx.hdmi-boot.
2. **Hotplug:** detect connect/disconnect, update connection/WindowServer, clean up and reactivate across repeated cycles.
3. **Resolutions and refresh rates:** derive modes from EDID/CTA, honor preferred mode (test Samsung has native 1360×768 and accepts 1080p), select correct timing/DPLL/DBUF, allow switching and test another 32-inch Samsung. V16 currently supports the experimental fixed 1080p60 mode only.
4. **Native HDMI audio:** port the V5.3 WhateverXe evidence for ELD, presence, Intel codec 8086:2812 and AppleHDA association; preserve ALC236 and DMIC.
5. USB-C DisplayPort, cursor/presentation on all outputs, sleep, stability and MX450/NVOffload compatibility.
6. Evaluate porting changes to upstream XeGfx 0.2.x after preserving this checkpoint. Tags/releases are not the installed version.

## Published patches

[Reproducible V16 patch set, base and licenses](../../patches/xegfx-0.1.6-dell5510-v16/).
