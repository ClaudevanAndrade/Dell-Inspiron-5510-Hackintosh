[English version](../en/docs/checkpoints.md) | [Índice](../README.md)

# Checkpoints e verificações

Este registro contém identificadores de **binários de software**, não identificadores únicos da máquina. Os arquivos originais permanecem no ambiente de desenvolvimento; este repositório não redistribui os pacotes.

## Referência WhateverXe

| Componente | Identidade |
|---|---|
| WhateverXe 0.9.0 Custom Dell V5.3 (HDMI funcional) | UUID AD14AA7E-5DEE-3843-A85A-0383410733D9 |
| WhateverXe 0.9.0 Custom Dell V5.4 RecoveryFallback | UUID 64EE0C8E-BAD4-3D36-B778-29336F1B5CA0 |
| WhateverXe Graphics | 0.4.6 |
| NVIDIA kernel | NullMoth NVRM 3.3 Power-Fix V2.0 A6 |
| NVK | V1.4-GMEM-T1 |
| NVMTLDriver | 3.4.1 |
| NVOffload | 2.3.3 |
| Rede | ForbiddenItlwm 0.7.0-beta.3 + BTLEAdvFixup 0.9.12 |

A V5.3 confirmou HDMI completo em três telas. A V5.4 acrescenta fallback experimental e conserva a correção HDMI; a estabilidade do scheduler Intel segue pendente. Checkpoints históricos incluem Dell5510-DualGPU-Stable e DualGPU-FenceV2-Network (07/12).

## Referência experimental XeGfx HDMI V16

Base: upstream XeGfx 0.1.6, commit `4fdb44ff7dc65bc4749e7ed1acc0b71b35009c06`.

| Bundle | UUID do executável | SHA-256 do executável validado |
|---|---|---|
| XeGfxIntelFB V15-Handoff | 5B01E288-F7CB-3B28-AAFA-81110B6F7502 | 9d24a4386bf7ba79a9adbefebea359ea0144a236d4b16977cc83511eabe58dbb |
| XeGfxAccel V14-DeliveryTrace | 6553D8C1-053D-3A30-8BCF-4353D1B30E81 | 1e72ba1fb0217af1da5f8e59945acd010e2f595f039322ff6be287cf73013e46 |
| XeGfxAGDC V16 | E7808265-A58D-3E5D-9B2F-884C1435E589 | dda8a379ef4dc5ccdff207318a1240800ba836075d726cde48d7b5432b9d2d73 |

As versões de bundles internas podem continuar em 0.15/0.9/0.1.1; os UUIDs acima distinguem as builds personalizadas. Os três componentes devem ser tratados como o conjunto de checkpoint, com backup da AuxKC e do profile normal. Não é recomendável misturar com builds desconhecidas ou substituir o kernel do macOS.

### Comandos somente de leitura para validar no perfil experimental

~~~bash
sysctl debug.xegfx_stage
kmutil showloaded | grep -Ei 'XeGfx|WhateverXe|NVRM|NVAccel'
system_profiler SPDisplaysDataType
sysctl debug.xegfx_agdc_maxfb debug.xegfx_agdc_k5_asked
sysctl debug.xeaccel_iop_ok_h3 debug.xeaccel_iop_ok_h4
sysctl debug.xeaccel_hdmi_validate debug.xeaccel_hdmi_perform debug.xeaccel_hdmi_fail
~~~

Os sysctls específicos exigem as builds correspondentes. Não enviar a saída bruta integral para um repositório público sem sanitização. A V16 no ensaio final apresentou stage 7, dois framebuffers AGDC, Samsung 1080p60 estendida, 253 quadros entregues ao head 3 e zero falhas.

## Checkpoints de 23–24/12 — V43 a V44H

Base histórica V43: `4fdb44ff7dc65bc4749e7ed1acc0b71b35009c06`. Base do port beta.1: `8e1199654c066591b98cd0ad8136d62ab754f164`. Identificadores de software, não da máquina:

| Bundle | UUID Mach-O | SHA-256 do executável |
|---|---|---|
| XeGfxIntelFB V43 (0.1.6) | 0AFAC3EE-0FCB-3B05-9D70-9C73EA239305 | 6d4dfa8f63d9c073f7b1071d511b3a29b32e8dc61e1614e36dacb9b662cf681b |
| XeGfx core beta.1 | 223E4235-3E1A-3C40-87BE-3769BFF21777 | — |
| XeGfxIntelFB V43 port | 5F84749E-4F5B-30D3-8317-4C4253DCBF2A | 8e2909001beb1eee80bc0cc7d410e48f7ca54fc0eb0985b94ea27fea82e31324 |
| XeGfxIntelFB V44C | 33CA83DB-EEEC-3155-8C9B-AAE84B3DD63B | 4cf3a0bebe1c418fcf1bd3bd42298175d047ab95bc7a81415835c87d0df2323e |
| XeGfxIntelFB V44D | 1A4D8ACB-D3EF-3466-AB37-413DC6543612 | 48b2a170a0a964501bbc1a67f03de0d18c4f6c8aff1b0462213a6f62a785057f |
| XeGfxIntelFB V44E | 18555C5E-58BA-332F-A198-BD71CEF0695A | 4566752110c385054d6b5f610feb8a34785e82ad5d08e202fbf2897a814c8aa9 |
| XeGfxIntelFB V44G (também V44H) | C4236A00-A7B1-3597-BB04-BB430095E7D5 | 2881b4a7213ec5c1f0d093fd5104c498e646960f5379a412de8aa3b04b24e341 |
| XeGfxAccel V44B–H | 504998A3-7549-3C0F-A2C3-0D2A08AD59A5 | c3bc15ad4a3aee71713d02dc7f71092927b10ea5ef0736fe7ddd9bd1c44c168c |
| XeGfxAGDC beta port | EE0F14B3-AEBD-34F9-9B16-10F4E477A961 | d0835c71d4ea0ae72ec82da232a05d04e51b11f29d5baecdf9dfc083018f861f |

V44E conserva core, Accel e AGDC acima; V44F usa os mesmos binários. Checkpoints privados incluem AuxKC, kexts, hashes, patch e coleta. V44E validou 3.600 s, 36.379 flips, fallback=0, retorno=1, áudio e imagem ativos. V44F validou 28.404 flips em 3.600 s com expiração segura, sem fallback. V44G preserva core/Accel/AGDC e valida seis renovações, 3.519 flips, zero fallback, expiração `return=1`. V44H usa os mesmos binários V44G; primeiro boot comprovou 14 renovações e 491 flips, com áudio e vídeo ativos. Checkpoints V44F e V44G preservados localmente.

### Diagnóstico somente leitura nas builds V44x

~~~bash
sysctl debug.xegfx_stage debug.xeaccel_iop_xe_flip debug.xefb_hdmi_native debug.xefb_hdmi_audio
sysctl debug.xefb_hdmi_zerocopy_trial debug.xeaccel_iop_xe_flip_ok debug.xeaccel_iop_xe_flip_fallback
~~~

A confirmação V44E inclui `used=1 armed=0 failed=0 arms=36379`, `flipped=0 pending=0` e `stopped expiry return=1` antes da limpeza manual.

## USB-C — DP V1C (investigação separada)

Base 0.1.6; AUX/DPCD validado, DP revision 1.4, HBR 2,7 Gb/s por lane, até quatro lanes, ownership e energia restaurados. Vídeo não validado. Checkpoint privado independente; não misturar com HDMI beta.1.

## Como manter o histórico

- O README indica estado funcional recente; docs por subsistema registram histórico e limitações.
- Criar um branch separado para uma mudança da EFI e revisar diff antes de integrar. Marcar checkpoints **após** os testes reais.
- Repositórios de componentes independentes: código-fonte, manifesto, testes, changelog e releases próprios, sempre com atribuições e licença. Não publicar firmware proprietário ou bundles Apple obtidos localmente.
- Migrar documentação junto de cada alteração: versão, hardware, build, evidência reproduzível, fallback.
- Não publicar uma EFI ou arquivo com serial, MLB, ROM, SystemUUID, UUID de discos, MAC/SSID, tokens, chaves, mensagens privadas ou dados biométricos. O repositório público é documentação; backups integrais são privados e locais.
