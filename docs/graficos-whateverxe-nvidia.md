[English version](../en/docs/whateverxe-nvidia.md) | [Índice](../README.md)

# Gráficos: WhateverXe + NVIDIA GeForce MX450

## Perfil de referência

A iGPU Tiger Lake 8086:9A49 não possui suporte gráfico oficial da Apple comparável ao hardware Intel dos Macs. WhateverXe + WhateverXe Graphics permite uma rota de aceleração adaptada. O notebook tem a tela e as saídas relacionadas à Iris Xe; o HDMI físico é ligado à iGPU (verificado em Fedora e nos experimentos de DDI B).

O perfil anterior utilizou WhateverXe 0.8.x em várias etapas de diagnóstico. A referência recente foi migrada para WhateverXe 0.9.0, base oficial `6a92835`, mantendo os nossos patches e Graphics 0.4.6. A V5.4 RecoveryFallback é a configuração de controle registrada em 22/12/2026.

### Melhorias específicas Intel

| Trabalho | Descrição e evidências |
|---|---|
| Fence Trace V2 e Progress Trace V3 | Instrumentação de submissão, conclusão, fences e timeouts; útil para localizar perda de progresso |
| Completion Cache V1 / Reset Poll | Investigação de recuperação de GPU e polling; regressões offline aprovadas, estabilidade absoluta não demonstrada |
| Surface No-AUX | Teste de política de superfícies; preservar compatibilidade com apresentação e ponte híbrida |
| Media Power Gating | Gerenciamento de motores de mídia, VCS0 ativo, segundo motor não inicializado naquela coleta |
| CCS0 Wake / eDP Keep | Integração de recuperação e manutenção do painel, adaptada à plataforma |
| HDMI V1–V5.x | Detecção/EDID, topologia de áudio, associação nativa e retomada após reconexão |
| V5.4 RecoveryFallback | Base V5.3; fallback de recuperação ampliado, sem alterar Graphics ou NVIDIA. Não eliminou todos os congelamentos. |

A issue [WhateverXe #249](https://github.com/b00t0x/WhateverXe/issues/249) registra a investigação dos travamentos gráficos. Os testes offline e a evidência de kernel não equivalem a uma solução comprovada em hardware. Em 22/12 a V5.4 apresentou novo watchdog do WindowServer: repetidas tentativas de recuperação não avançaram a conclusão real dos comandos. Não há evidência suficiente para atribuir o incidente ao HDMI ou à MX450.

Os coletores antigos WhateverXe foram desativados de forma persistente via launchd em 22/12 para evitar carga extra durante a investigação do XeGfx. Podem ser reativados de maneira controlada em uma sessão de diagnóstico; não são requisito de funcionamento da GPU.

## NVIDIA híbrida

A MX450 TU117 (2 GB, 10DE:1F97) foi originalmente desativada para permitir o boot. Posteriormente, uma cadeia experimental NullMoth/Turing-Fix foi integrada e validada no hardware.

A referência mais recente registrada:
- **NVRM 3.3 Custom**, Power-Fix V2.0 A6.
- **NVK Turing-Fix V1.4-GMEM-T1**, bridge Vulkan.
- **NVMTLDriver 3.4.1** oficial (a versão interna do bundle pode ser diferente do número de release).
- **NVOffload 2.3.3**, controle de política híbrida e telemetria.
- Ajustes de sincronização Vulkan A7C, telemetria e investigação ASPM preservados.

A renderização na MX450 via bridge com apresentação pela Iris foi validada em testes de computação Metal e no Asphalt. Um checkpoint anterior preservou o boot integrado e resultados de compute corretos em ambas as GPUs. Não equivale ao suporte oficial da Apple, nem ao suporte integral de cada API e aplicativo.

O desenvolvimento NVOffload busca oferecer seleção automática/Intel/NVIDIA/padrão e perfis por aplicativo, bateria e alimentação externa; temperatura, clocks, VRAM, P-State, consumo, processos e link PCIe são áreas instrumentadas ou em investigação. Distinguir sempre estado IOKit anunciado de estado elétrico real da placa.

### Por que a MX450 está desativada no perfil XeGfx?

Em 22/12 a prioridade passou a ser validar a Iris Xe e suas saídas sem possíveis conflitos entre aceleradores. Os args experimentais desabilitam a aceleração NVIDIA; alguns módulos NullMoth ainda podem aparecer listados, mas o System Profiler não atribui aceleração à MX450. A EFI ADATA preserva a cadeia híbrida. A migração do NVOffload e a validação dual GPU no XeGfx são etapas posteriores, não conquistas da V16.

## HDMI no WhateverXe (linha V5.x)

O HDMI já foi solucionado no caminho WhateverXe com patches locais. Etapas relevantes:
- EDID/clock do hardware Tiger Lake, correção da leitura de registradores e verificação do caminho Intel.
- Codec de áudio HDMI Intel 8086:2812, associação com framebuffer/monitor, conversor e pinos verificados contra topologia Linux e AppleHDA.
- ELD, presença digital, rearmar a saída após reconexão e sequência de energia do pino.
- Correções V4.x de leitura/associação/PCM e V5.x de hotplug/rearme AppleHDA.
- V5.3: **imagem e som confirmados em três telas**, com reconexões repetidas sem reboot; suspensão posterior não validada.
- V5.4 preserva o caminho HDMI da V5.3 e acrescenta fallback gráfico experimental. A V5.3 é a referência para a parte de áudio a portar ao XeGfx.

A sequência do áudio não deve ser simplesmente copiada para o novo driver: a topologia física permanece, mas o framebuffer é diferente e exige associação válida no caminho nativo do macOS. Manter áudio interno ALC236 e DMIC intactos.

## Próximas validações

- Estabilidade WhatsApp (scroll de mídia e videocamada), App Store, Safari/Chrome, OrcaSlicer, benchmarks e jogos.
- Recuperação sem freeze permanente, logs específicos e causas reproduzíveis.
- Migrar patches úteis em pequenas unidades com revisão; comparar perfis A/B.
- Integrar novamente MX450/NVOffload depois de consolidar HDMI, áudio e USB-C no XeGfx.
