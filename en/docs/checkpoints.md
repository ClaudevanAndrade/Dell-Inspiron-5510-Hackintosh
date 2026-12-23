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

## Maintenance

- README shows recent functional status; subsystem docs keep history and limitations.
- Create separate EFI-change branches and review diffs before merging. Tag checkpoints **after** real testing.
- Independent components should have their own source, manifests, tests, changelog, releases, attribution and license. Do not publish proprietary firmware or Apple bundles obtained locally.
- Record version, hardware, build, reproducible evidence and rollback with each change.
- No public EFI or file may contain serial, MLB, ROM, SystemUUID, disk UUIDs, MAC/SSID, tokens, keys, private messages or biometrics. Keep complete backups private and local.
