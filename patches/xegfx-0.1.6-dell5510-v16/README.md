# Dell 5510 HDMI — patch set V16 / conjunto de patches V16

**English:** This source-only patch set reconstructs the tested Dell 5510 combination of XeGfxIntelFB V15-Handoff, XeGfxAccel V14-DeliveryTrace and XeGfxAGDC V16, based on [XeGfx Intel Drivers v0.1.6](https://github.com/rodgod-rr/XeGfx-intel-drivers/tree/4fdb44ff7dc65bc4749e7ed1acc0b71b35009c06). No compiled kexts, firmware, Apple binaries or personalized EFI files are included.

**Português:** Este conjunto de patches de código-fonte reconstrói a combinação testada no Dell 5510: XeGfxIntelFB V15-Handoff, XeGfxAccel V14-DeliveryTrace e XeGfxAGDC V16, a partir do commit indicado. Não inclui kexts compiladas, firmware, binários Apple nem EFI personalizada.

## Scope / Escopo

| Patch | Changes |
|---|---|
| 01-XeGfxIntelFB-V15.patch | DDC/EDID, DPLL, physical HDMI signal, independent B scanout, second framebuffer registration, power and VBL, bounded logical handoff. Includes the experimental audio implementation from earlier probes, **not** a validated Core Audio output. |
| 02-XeGfxAccel-V14.patch | Secondary pipe binding, independent scanout geometry/copy path and read-only delivery trace counters. |
| 03-XeGfxAGDC-V16.patch | Two-display AGDC slot map, exact 1080p60 timing/plane capability, controlled rescan, SDKROOT build override. |

All three patches are needed for the combined checkpoint. This is model-specific experimental code, not a general-purpose Intel GPU configuration. The previous BootAssist user-space experiment is not included.

## Apply / Aplicar

Use a **clean source checkout**, not an existing modified driver installation:

~~~bash
git clone https://github.com/rodgod-rr/XeGfx-intel-drivers.git
cd XeGfx-intel-drivers
git switch --detach 4fdb44ff7dc65bc4749e7ed1acc0b71b35009c06
# Replace /path/to/patches with the directory containing the downloaded patches.
for patch in /path/to/patches/0[123]-*.patch; do
  git apply --check "$patch" || exit 1
  git apply "$patch" || exit 1
done
git diff --check
~~~

The three patches apply cleanly to the pinned upstream commit. On 2026-12-23, comparison with the hardware-tested V15 source identified a reconstruction omission: the original R3 physical OpRegion mapping and R4 GMBUS debug-read guard were missing. Both fixes have been restored in patch 01; a fresh source replay passed. Full comparison with the hardware-built tree is still pending.

Em 23/12/2026, a comparação com a fonte V15 testada identificou uma omissão na reconstrução: as correções R3 do mapeamento físico do OpRegion e R4 de proteção da leitura de depuração do GMBUS. Ambas foram restauradas no patch 01 e a reaplicação limpa foi verificada. A comparação integral com a fonte compilada no Dell ainda está pendente. The documented Mac hardware results come from the individual builds, not a new binary compiled from this exported patch set. Recompile and verify before installation; follow upstream build instructions and matching dependencies/SDK. No installer or EFI is supplied.

Hardware-validated result / Resultado validado: Samsung extended desktop at 1920×1080 60 Hz; AGDC maxFramebuffers=2; 253 successful head 3 presentations, zero presentation failures in the recorded test. Automatic driver boot integration, dynamic modes, full hotplug, HDMI audio and dual-GPU compatibility remain pending.

See [Português: HDMI e XeGfx](../../docs/hdmi-xegfx.md) / [English: HDMI and XeGfx](../../en/docs/hdmi-xegfx.md) and the checkpoint documentation.

## Attribution and licensing / Créditos e licenças

Upstream: watchthelight, rodgod-rr, gupaixao and contributors to XeGfx / WTLIntelGfx; NullMoth Systems for the accelerator and AGDC lineage; Acidanthera contributors for applicable WhateverGreen code.

The patches keep the licenses of the files/folders they modify, as described by the original [XeGfx NOTICE](https://github.com/rodgod-rr/XeGfx-intel-drivers/blob/4fdb44ff7dc65bc4749e7ed1acc0b71b35009c06/NOTICE):
- XeGfxIntelFB and build scripts: BSD 2-Clause (existing WhateverGreen-derived code retains BSD 3-Clause terms).
- XeGfxAccel and XeGfxAGDC: PolyForm Noncommercial 1.0.0 (noncommercial use only).
- Required Notice: Copyright (c) 2026 NullMoth Systems (https://nullmothsystems.com).
- License and notice copies are included in [LICENSES](LICENSES/). No blanket license supersedes upstream terms.

No warranties; experimental kernel code can cause kernel panics or display failure. Maintain backups and a separate known-working EFI.
