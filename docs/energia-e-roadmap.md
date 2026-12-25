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

Episódios de freeze e panics com WhateverXe (RCS, fences, recuperação do scheduler e WindowServer watchdog) motivaram os patches Fence Trace, Reset Poll, Completion Cache e RecoveryFallback. A V5.4 não resolveu todos os travamentos. A V16 XeGfx obteve vídeo HDMI; os testes mais longos da V44D/E estão descritos abaixo. Asphalt congelou no perfil inicial XeGfx; MSAA 4x do OrcaSlicer apresentou defeito de renderização, contornado ao desativar MSAA.

## Estratégia de desenvolvimento

- Mudar apenas um subsistema por vez. Validar compilação, testes offline, carregamento, teste funcional e estabilidade antes de promover para referência.
- Preservar versões do protocolo Intel/NVIDIA/AGDC, áudio, rede e demais dependências. Proteger o caminho normal ADATA quando experimentar no XeGfx.
- Não confundir um UUID de binário, uma versão interna de bundle ou uma tag de repositório com a versão completa do pacote.
- Usar evidência real: captura e imagem física, EDID/ELD, contadores por head, compute, áudio reproduzido e registro de hotplug.
- Guardar scripts, source patches, UUIDs de binários, hashes e resultados em repositório apropriado do componente; aqui manter documentação e links. Não redistribuir binários nem configurações de terceiros sem revisão de licença.

## Medições XeGfx — 24/12/2026

| Perfil e contexto | Potência média estimada do pacote | Temperatura observada |
|---|---:|---:|
| XeGfx 0.1.6 local, HDMI ativo, amostra curta | 15,57 W | 86–92 °C |
| WhateverXe 0.9.0, sem HDMI, amostra curta após estabilização | 3,80 W | 52–54 °C |
| XeGfx port beta.1, HDMI/áudio ativos, amostra curta | 3,75 W | 57 °C |
| V44C cópia (A) | 3,80 W | 62,4 °C |
| V44C flip direto A (B) | 2,52 W | 58,2 °C |
| V44C retorno à cópia (A) | 3,36 W | 58,1 °C |

As três primeiras coletas têm cargas de fundo e configurações diferentes; não isolam a causa da redução. A sequência A/B/A usou 25 amostras de dois segundos por fase e mostrou potência menor na fase flip (aprox. 30% comparada à média das duas fases cópia), com HDMI/áudio ativos e zero fallback. Temperatura tem inércia; não é uma medida controlada de autonomia, tomada ou economia universal. Nesse ensaio V44C, B continuava copiado. PSR, DC5/DC6/DC9 e restauração após unplug não foram validados; `debug.xefb_power=0` permanece no perfil de teste.

V44D 15 min e V44E 60 min foram validados sem fallback e com retorno seguro. V44F confirmou 60 min automatizados (28.404 flips); V44G validou seis renovações e expiração autônoma (3.519 flips). V44H comprovou o primeiro boot automático e mantém zero-copy A durante uso normal quando admitido; o consumo adicional do supervisor e a estabilidade prolongada ainda não foram quantificados. Protetor de tela e desbloqueio testados; suspensão completa segue desativada.

V45F mostrou B direto por 15 minutos, sem falhas, mas a potência do pacote no ensaio cópia/direto/cópia foi 3,12/3,96/3,36 W com carga de vídeo e ambiente não controlados. V45G reduziu mapas por frame em teste curto (89 mapas em 529 frames; 440 hits), sem provar economia de energia. V46A comprovou A+B simultâneos em ensaio curto; o teste de uma hora da V46B e avaliação de potência com carga equivalente ainda estão pendentes.

## Roadmap atualizado

| Prioridade | Tarefa | Critério |
|---|---|---|
| 1 | Zero-copy contínuo | V46A: A+B simultâneo confirmado; primeiro 60 min V46B, depois admissão contínua e automática protegida |
| 2 | Energia/scanout HDMI | Medir consumo com carga equivalente A/B/A, verificar cache B e validar PSR/DC e restauração sem interferir no painel |
| 3 | Compatibilidade HDMI | Mais sinks, EDID multi-extensão, cor/range, HDMI 2.0, resolução/Hz, áudio conforme capacidades e latência |
| 4 | Integração upstream | Seguir as etapas de [#11](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/11) e [#12](https://github.com/rodgod-rr/XeGfx-intel-drivers/pull/12); esperar próxima beta |
| 5 | USB-C DisplayPort | Partir de AUX/DPCD V1C, EDID via AUX, link training, vídeo e reconexão; retomada quando houver monitor de teste |
| 6 | Wi-Fi/Bluetooth | 0.8.0-alpha.2/0.9.15 em XeGfx TESTE, conexão e troca de áudio validadas; 802.1X/Continuity pendentes |
| 7 | Gráficos híbridos/estabilidade | Validar fluidez, mídia, MX450/NVOffload e ambas GPUs sem regressões; evitar duplicar trabalho upstream |
| 8 | Energia/suspensão | Auditoria comparativa, sleep/wake e retomada das saídas quando for seguro testar |
| 9 | Biometria e periféricos | Integração Goodix segura, webcam, SD, docks, Continuity |
| 10 | EFI genérica | Inventário, sanitização, OpenCore validado e licenças/reprodutibilidade |

Boot nativo, hotplug, imagem, áudio e troca de modo já demonstrados nos monitores testados, mas ainda não equivalem à compatibilidade universal.
