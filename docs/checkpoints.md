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

## Como manter o histórico

- O README indica estado funcional recente; docs por subsistema registram histórico e limitações.
- Criar um branch separado para uma mudança da EFI e revisar diff antes de integrar. Marcar checkpoints **após** os testes reais.
- Repositórios de componentes independentes: código-fonte, manifesto, testes, changelog e releases próprios, sempre com atribuições e licença. Não publicar firmware proprietário ou bundles Apple obtidos localmente.
- Migrar documentação junto de cada alteração: versão, hardware, build, evidência reproduzível, fallback.
- Não publicar uma EFI ou arquivo com serial, MLB, ROM, SystemUUID, UUID de discos, MAC/SSID, tokens, chaves, mensagens privadas ou dados biométricos. O repositório público é documentação; backups integrais são privados e locais.
