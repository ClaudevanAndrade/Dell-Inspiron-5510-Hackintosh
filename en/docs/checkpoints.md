[Português](../../docs/checkpoints.md) | [English index](../../README.en.md)

# Checkpoints and verification

These are **software binary identifiers**, not machine identifiers. Original files remain in the development environment; this repository does not redistribute the packages.

## WhateverXe reference

| Component | Identity |
|---|---|
| WhateverXe 0.9.0 Custom Dell V5.3 (working HDMI) | UUID AD14AA7E-5DEE-3843-A85A-0383410733D9 |
| WhateverXe 0.9.0 Custom Dell V5.4 RecoveryFallback | UUID 64EE0C8E-BAD4-3D36-B778-29336F1B5CA0 |
| WhateverXe Graphics | 0.4.6 |
| NVIDIA kernel | NullMoth NVRM 3.3 Power-Fix V2.0 A6 |
| NVK | V1.4-GMEM-T1 |
| NVMTLDriver | 3.4.1 |
| NVOffload | 2.3.3 |
| Networking | ForbiddenItlwm 0.7.0-beta.3 + BTLEAdvFixup 0.9.12 |

V5.3 confirmed complete HDMI on three displays. V5.4 keeps V5.3 HDMI and adds an experimental recovery fallback; Intel scheduler stability remains open. Historical checkpoints include Dell5510-DualGPU-Stable and DualGPU-FenceV2-Network (December 7).

## Experimental XeGfx HDMI V16 reference

Base: XeGfx upstream 0.1.6, commit 4fdb44ff7dc65bc4749e7ed1acc0b71b35009c06.

| Bundle | Executable UUID | Verified executable SHA-256 |
|---|---|---|
| XeGfxIntelFB V15-Handoff | 5B01E288-F7CB-3B28-AAFA-81110B6F7502 | 9d24a4386bf7ba79a9adbefebea359ea0144a236d4b16977cc83511eabe58dbb |
| XeGfxAccel V14-DeliveryTrace | 6553D8C1-053D-3A30-8BCF-4353D1B30E81 | 1e72ba1fb0217af1da5f8e59945acd010e2f595f039322ff6be287cf73013e46 |
| XeGfxAGDC V16 | E7808265-A58D-3E5D-9B2F-884C1435E589 | dda8a379ef4dc5ccdff207318a1240800ba836075d726cde48d7b5432b9d2d73 |

Internal bundle versions may still be 0.15/0.9/0.1.1; the above UUIDs distinguish the customized builds. Treat these three as one checkpoint together with the auxiliary collection backup and normal boot profile. Do not mix unknown builds or replace the macOS kernel.

### Read-only experimental-profile verification commands

~~~bash
sysctl debug.xegfx_stage
kmutil showloaded | grep -Ei 'XeGfx|WhateverXe|NVRM|NVAccel'
system_profiler SPDisplaysDataType
sysctl debug.xegfx_agdc_maxfb debug.xegfx_agdc_k5_asked
sysctl debug.xeaccel_iop_ok_h3 debug.xeaccel_iop_ok_h4
sysctl debug.xeaccel_hdmi_validate debug.xeaccel_hdmi_perform debug.xeaccel_hdmi_fail
~~~

Custom sysctls require corresponding builds. Never upload raw output to a public repository without sanitization. The final V16 test reached stage 7, two AGDC framebuffers, extended Samsung 1080p60, 253 HDMI frames and zero presentation failures.

## December 23–24 checkpoints — V43 through V44H

Historical V43 base: `4fdb44ff7dc65bc4749e7ed1acc0b71b35009c06`. Beta.1 port base: `8e1199654c066591b98cd0ad8136d62ab754f164`. Software identifiers, not machine identifiers:

| Bundle | Mach-O UUID | Executable SHA-256 |
|---|---|---|
| XeGfxIntelFB V43 (0.1.6) | 0AFAC3EE-0FCB-3B05-9D70-9C73EA239305 | 6d4dfa8f63d9c073f7b1071d511b3a29b32e8dc61e1614e36dacb9b662cf681b |
| XeGfx core beta.1 | 223E4235-3E1A-3C40-87BE-3769BFF21777 | — |
| XeGfxIntelFB V43 port | 5F84749E-4F5B-30D3-8317-4C4253DCBF2A | 8e2909001beb1eee80bc0cc7d410e48f7ca54fc0eb0985b94ea27fea82e31324 |
| XeGfxIntelFB V44C | 33CA83DB-EEEC-3155-8C9B-AAE84B3DD63B | 4cf3a0bebe1c418fcf1bd3bd42298175d047ab95bc7a81415835c87d0df2323e |
| XeGfxIntelFB V44D | 1A4D8ACB-D3EF-3466-AB37-413DC6543612 | 48b2a170a0a964501bbc1a67f03de0d18c4f6c8aff1b0462213a6f62a785057f |
| XeGfxIntelFB V44E | 18555C5E-58BA-332F-A198-BD71CEF0695A | 4566752110c385054d6b5f610feb8a34785e82ad5d08e202fbf2897a814c8aa9 |
| XeGfxIntelFB V44G (also V44H) | C4236A00-A7B1-3597-BB04-BB430095E7D5 | 2881b4a7213ec5c1f0d093fd5104c498e646960f5379a412de8aa3b04b24e341 |
| XeGfxAccel V44B–H | 504998A3-7549-3C0F-A2C3-0D2A08AD59A5 | c3bc15ad4a3aee71713d02dc7f71092927b10ea5ef0736fe7ddd9bd1c44c168c |
| XeGfxAGDC beta port | EE0F14B3-AEBD-34F9-9B16-10F4E477A961 | d0835c71d4ea0ae72ec82da232a05d04e51b11f29d5baecdf9dfc083018f861f |

V44E preserves the core, Accel and AGDC above; V44F uses the same binaries. Private checkpoints include AuxKC, kexts, hashes, patch and captures. V44E validated 3,600 s, 36,379 flips, fallback=0, return=1, active audio/video. V44F validated 28,404 flips in 3,600 s with safe expiry, zero fallback. V44G preserves core/Accel/AGDC and validates six renewals, 3,519 flips, zero fallback, expiry `return=1`. V44H uses unchanged V44G binaries; first boot confirmed 14 renewals and 491 flips with active audio and video. V44F and V44G checkpoints are preserved locally.

### Read-only diagnosis on V44x builds

~~~bash
sysctl debug.xegfx_stage debug.xeaccel_iop_xe_flip debug.xefb_hdmi_native debug.xefb_hdmi_audio
sysctl debug.xefb_hdmi_zerocopy_trial debug.xeaccel_iop_xe_flip_ok debug.xeaccel_iop_xe_flip_fallback
~~~

V44E proof includes `used=1 armed=0 failed=0 arms=36379`, `flipped=0 pending=0` and `stopped expiry return=1` before manual cleanup.

## V46A checkpoint and V46B candidate — December 24

| Bundle | Mach-O UUID | Executable SHA-256 |
|---|---|---|
| XeGfxIntelFB V46A | E73ECEC5-7B77-3895-96D1-13A077644887 | 44623a7b65c8a07c394c82967b7ba5c2a06b0514d8d66636884806505dcda309 |
| XeGfxAccel V46A/V46B | 1A060F9C-3BC1-3AD7-802A-484A7CFAB72A | 6d87c00df756c147f7cca0e27c550d5c5351817e8afb6c2f8cef3ed5837cd68d |
| XeGfxIntelFB V46B | EABF1E76-517B-32B3-BF33-91F8445C486B | 283b5ce4c63a6acb800da912369ae8487d86bb8a6ab8878c41c36915a987c519 |

The private V46A checkpoint followed physical confirmation of both screens: `arms=1293`, `frames=868`, 57 balanced maps/unmaps, 811 hits, zero failures, verified A and B handback. Scanout addresses were distinct in the concurrent window. V46B keeps the V46A Accel and changes only FB to allow a one-hour session; compilation and boot confirmed, sustained combined test pending. Backups preserve AuxKC, four kexts, patches and captures; no binaries or raw logs published.

Networking: previous binaries remain in the WhateverXe recovery EFI. XeGfx TESTE loaded ForbiddenItlwm 0.8.0-alpha.2 (bundle 0.8.0) and BTLEAdvFixup 0.9.15 with new IDs; EFI backed up and only these two kexts replaced.

## USB-C — DP V1C (separate research)

Base 0.1.6; AUX/DPCD validated, DP revision 1.4, HBR 2.7 Gb/s per lane, up to four lanes, ownership and power restored. Video not validated. Separate private checkpoint; do not mix with HDMI beta.1.

## Maintenance

- README shows recent functional status; subsystem docs keep history and limitations.
- Create separate EFI-change branches and review diffs before merging. Tag checkpoints **after** real testing.
- Independent components should have their own source, manifests, tests, changelog, releases, attribution and license. Do not publish proprietary firmware or Apple bundles obtained locally.
- Record version, hardware, build, reproducible evidence and rollback with each change.
- No public EFI or file may contain serial, MLB, ROM, SystemUUID, disk UUIDs, MAC/SSID, tokens, keys, private messages or biometrics. Keep complete backups private and local.
