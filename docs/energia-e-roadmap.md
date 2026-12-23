[English version](../en/docs/power-and-roadmap.md) | [Índice](../README.md)

# Energia, estabilidade e roadmap

## Auditoria da CPU / iGPU (novembro–dezembro 2026)

Os testes de repouso do perfil WhateverXe demonstraram gerenciamento de frequência XCPM, Turbo Boost, residência Core C7, Package C2 e proteção térmica. A auditoria foi comparada com Fedora na mesma plataforma.

| Métrica histórica | macOS Tahoe (fase 10B/10C) |
|---|---|
| Consumo médio do pacote em repouso | 2,738 W |
| Mínimo do pacote observado | 2,66 W |
| Core C7 | 96,83% |
| Package C2 | 91,90% |
| RC6 iGPU em repouso | 99,946% |
| RC6 Fedora | 99,93–99,98% em medições de referência |

Esses valores são estimativas históricas do pacote/contadores e não medição da tomada ou garantia de autonomia. Em uma coleta Fedora, Package C3 médio de cerca de 70% foi observado; macOS não demonstrou C3 equivalente. HWP efetivo no macOS, PCIe ASPM, NVMe APST, System Agent/LTR e estados mais profundos permanecem inconclusivos. O limite térmico de 92 °C foi medido no Fedora; não alterar tensão/PL1/PL2 sem evidência específica.

Power Gating de mídia, RC6/RPS e desligamento do DSP Intel SST após captura foram validados no laboratório WhateverXe. A MX450 foi inicialmente desativada e depois reativada com o perfil híbrido; distinguir telemetria NVIDIA de estados elétricos PCI. O XeGfx tem arquitetura diferente e merece repetir as medições antes de assumir o mesmo consumo e autonomia.

## Estabilidade e suspensão

A suspensão total foi desativada deliberadamente durante a fase de investigação devido a episódios de tela preta; não declarar Sleep/Wake completo como funcional. Há registros históricos de ajustes de `pmset`, protetor de tela e brilho por ociosidade, aplicados no sistema, não necessariamente na EFI. Antes de mudar, coletar `pmset -g custom` e confirmar política atual. Não impor ajustes de energia de outra instalação.

Episódios de freeze e panics com WhateverXe (RCS, fences, recuperação do scheduler e WindowServer watchdog) motivaram os patches Fence Trace, Reset Poll, Completion Cache e RecoveryFallback. A V5.4 não resolveu todos os travamentos. A V16 XeGfx obteve vídeo HDMI, mas ainda não foi submetida à mesma duração de testes. Asphalt congelou no perfil inicial XeGfx; MSAA 4x do OrcaSlicer apresentou defeito de renderização, contornado ao desativar MSAA.

## Estratégia de desenvolvimento

- Mudar apenas um subsistema por vez. Validar compilação, testes offline, carregamento, teste funcional e estabilidade antes de promover para referência.
- Preservar versões do protocolo Intel/NVIDIA/AGDC, áudio, rede e demais dependências. Proteger o caminho normal ADATA quando experimentar no XeGfx.
- Não confundir um UUID de binário, uma versão interna de bundle ou uma tag de repositório com a versão completa do pacote.
- Usar evidência real: captura e imagem física, EDID/ELD, contadores por head, compute, áudio reproduzido e registro de hotplug.
- Guardar scripts, source patches, UUIDs de binários, hashes e resultados em repositório apropriado do componente; aqui manter documentação e links. Não redistribuir binários nem configurações de terceiros sem revisão de licença.

## Roadmap

| Prioridade | Tarefa | Critério de conclusão |
|---|---|---|
| 1 | Boot HDMI nativo XeGfx | Monitor pré-conectado funciona sem script auxiliar ou reinício do WindowServer |
| 2 | Hotplug e modos de vídeo | Conectar/desconectar repetidamente; EDID real; selecionar modo preferencial 1360×768/alternativo 1080p e Hz suportados |
| 3 | Áudio digital HDMI | Saída aparece no macOS, reprodução audível em telas compatíveis, reconexão; áudio interno preservado |
| 4 | USB-C DisplayPort | Segundo monitor via DP Alt Mode, resolução e áudio conforme capacidade |
| 5 | Cursor e estabilidade multi-display | Renderização correta, cursor e janelas, vídeo, sem congelamento; teste prolongado |
| 6 | MX450/NVOffload no XeGfx | Computação em ambas GPUs e renderização offload com apresentação pela Iris |
| 7 | Energia e suspensão | Auditoria comparativa em XeGfx, retomada do painel/HDMI/rede/áudio |
| 8 | Biometria | Serviço seguro para aplicativos compatíveis, sem simular Touch ID ou expor credenciais |
| 9 | Compatibilidade residual | Webcam, leitor SD, Thunderbolt/docks, AirDrop/Continuity e áudio bidirecional Bluetooth |
| 10 | Publicação de EFI genérica | Inventário completo, sanitização de identificadores e validação de OpenCore, licenças e reprodutibilidade |

Próximo laboratório: testar uma segunda TV Samsung de 32 polegadas, com leitura de EDID própria. Não presumir que os modos e capacidades sejam idênticos aos da TV anterior.
