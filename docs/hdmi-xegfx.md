[English version](../en/docs/hdmi-xegfx.md) | [Índice](../README.md)

# XeGfx Intel Drivers — HDMI do Dell 5510

**Checkpoint histórico: 23/12/2026, V16-AGDC + V15-Handoff + V14-DeliveryTrace.** Base XeGfx 0.1.6, commit upstream `4fdb44ff7dc65bc4749e7ed1acc0b71b35009c06`. O primeiro resultado é HDMI 1920×1080 @ 60 Hz como desktop estendido real, sem aceleração NVIDIA. O objetivo é evoluir isso para uso normal, incluindo inicialização, hotplug, áudio, resoluções e retomada.

## Primeiro teste da Iris Xe em 22/12

- A etapa nativa da XeGfx chegou a `debug.xegfx_stage=7`.
- System Profiler reportou Intel Xe Graphics, Device ID 0xffff, 24 GB de VRAM dinâmica anunciada, Metal 4; o valor é compartilhado/dinâmico, não VRAM física dedicada.
- Compute Metal simples com buffer: 16/16 valores corretos; valida execução, mas não toda a conformidade Metal 4.
- VideoToolbox anunciou H.264, HEVC, VP9 e AV1 por consulta de capacidade. Não equivale a provar decodificação real por hardware de todos os codecs.
- Geekbench 7 GPU Metal concluído; WhatsApp mídia, chamada de vídeo e navegação funcionaram no ensaio curto.
- OrcaSlicer inicialmente sem mesa ou objeto; desabilitar MSAA 4x restaurou a imagem. Bug de renderização OpenGL multisampled permanece.
- Asphalt causou congelamento e exigiu reinicialização. A proteção de boot recusou a aceleração no próximo boot; foi recuperada, e a investigação permanece pendente.
- Brilho por teclado funcional; USB-C reconheceu MTP e fone de áudio digital. USB-C vídeo ainda sem imagem.
- Inicialmente o HDMI não dava sinal, embora funcionasse no Fedora com a mesma TV/cabo.

## Cadeia de desenvolvimento

Cada versão experimental foi compilada separadamente, verificada e instalada com backup da coleção auxiliar e dos bundles anteriores. Os testes de código não foram confundidos com resultados reais.

| Versão | Resultado principal |
|---|---|
| V1 EDID / R4 | HPD responde ao cabo; VBT real identifica DDI B e DDC 2; GMBUS ownership corrigida, EDID 256 bytes lido |
| V2 Clock | DPLL1 isolado bloqueou corretamente, configuração/restauração aprovadas |
| V3 Signal | Campo branco por 8 s na TV; prova da transmissão física |
| V4 Mirror / R2 | Imagem espelhada experimental; corrigidas cores alteradas na primeira revisão |
| V5 Continuous / R2 Multi | Espelho contínuo experimental, seleção de 1080p60 em TV e monitor Samsung; hotplug de EDID separado |
| V6 Native | HDMI AVI/GCP infoframes em 1080p60; vídeo físico, sem áudio funcional |
| V7 Audio | ELD e presença de áudio Intel, capacidade PCM48 confirmada; sem criação de saída Core Audio |
| V8 Surface | Superfície B própria, mapeada e isolada, padrão de barras exibido; tela interna preservada |
| V9 Register | IOFramebuffer secundário publicado no IOKit; desktop físico ainda sem composição |
| V10 Bind | Acelerador associa HDMI ao seu head 3/pipe 1, sem fallback para o endereço da tela interna |
| V11 Power | Provider e framebuffer com PM funcional; WindowServer abre o novo framebuffer depois de sua reinicialização |
| V12 Resume | Samsung aparece nos Ajustes e System Profiler como tela estendida 1080p60; barras ainda sem desktop |
| V13 VBL | Sincronização vertical do framebuffer B corrigida; captura via macOS mostrava desktop completo, TV ainda com barras |
| V14 DeliveryTrace | Diagnóstico separado: recursos inicializavam, mas validate/submit/perform do head 3 zerados |
| V15 Handoff | Preserva a identidade lógica durante uma única transição controlada do WindowServer, máx. 90 s; todos os recursos inicializaram, mas ainda sem transações |
| **V16 AGDC** | **Corrige mapa do compositor para duas telas. Imagem estendida real, 253 quadros entregues, 0 falhas no ensaio.** |
| V17 BootAssist | Experimento de automatização pré-login, sem trocar as kexts; proteção abortou antes de ativar. Não é solução definitiva e não é requisito da V16. |

### Diagnóstico do bloqueio da V16

O hardware já estava enviando TMDS, a Samsung era enumerada como tela separada e `screencapture -D 2` capturava o desktop estendido. No entanto, o framebuffer HDMI continuava mostrando seu padrão inicial ou tela preta.

A V14 provou que a rotina de inicialização do recurso secundário era chamada, mas as transações de apresentação não chegavam ao head 3. A V15 garantiu inicialização lógica durante o reinício; isso não resolveu a composição. Então foi conferido o AGDC: a resposta anunciava `maxFramebuffers=1`, mapa de fallback de uma tela. O próprio código upstream documenta esse sintoma quando o compositor só recebe um framebuffer.

A V16 mantém a referência do painel interno como slot 0 e registra a instância HDMI validada, mesmo PCI Intel e IOAccelIndex 1, no slot 1. Fornece timing/plane capability coerente com o modo fixo CTA VIC16 (148,5 MHz; 1920×1080, total 2200×1125).

Resultados de 23/12:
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

O resultado físico foi confirmado pelo operador. A tela interna permaneceu principal, Metal 4 ativo e Samsung online em 1080p60, Mirror Off. A métrica submit_ok permaneceu zero mesmo com perform/complete e iop_ok incrementando; esse contador auxiliar não deve ser interpretado isoladamente como falha. Naquela etapa, o áudio e o uso prolongado ainda requeriam validação.

## Engenharia e segurança do laboratório

- Identificar a placa especificamente (9A49 rev.03; subsystem Dell 1028:0B24).
- DDC pin 2 confirmado na VBT real, permitindo leitura do EDID atual; não usar IDs de TV fixos para outras telas.
- Reservar DPLL1, DDI B/pipe B e buffer de exibição separado; preservar os registradores e a alocação do painel A. Não programar clocks/PHY à força em hardware desconhecido.
- Verificar saúde da transmissão e restauração de estado; em caso de falha de cleanup manter recursos protegidos até reiniciar.
- Não liberar memória mapeada enquanto IOGraphics puder referenciá-la. Usar uma publicação por boot nesta fase.
- Restringir a normalização a timing validado; rejeitar modos ou EDID inesperados em vez de adivinhar.

A sequência manual validada envolve XeGfx TESTE, EDID probe, clock probe, desativação temporária do flip direto, preparação e publicação do framebuffer, bind do acelerador, mapa AGDC duplo, handoff de sessão controlado e retomada física. Essa sequência é experimental e pode interromper o WindowServer; não é um instalador de produção e não deve ser executada sem um perfil de recuperação e trabalho salvo.

## Atualização de hardware — 23–24/12/2026

| Marco local | Evidência e limite |
|---|---|
| V18–V39 | Inicialização integrada ao driver, modos EDID/CTA, hotplug, áudio nativo e proteção do painel interno; falhas iniciais de primeiro plug persistiam. |
| V41–V43 | Espera por prontidão, recuperação condicionada de link e adoção segura do GOP linear com endereço zero válido. V43 confirmou boot a frio e hotplug com imagem/som em telas Samsung e Odyssey nos ensaios; áudio não presumido em monitor sem capacidade. |
| V43 port 0.2.2-beta.1 | Port para commit upstream `8e1199654c066591b98cd0ad8136d62ab754f164`, core e userspace oficiais beta.1, FB/Accel locais; boot a frio, conexão posterior, modos e áudio confirmados, carga térmica muito menor observada. |
| V44A | Admissão somente diagnóstica: `ready=1 gates=7f writes=0`, buffers A/B separados. |
| V44B | Ensaio manual de flip direto do painel A: 340 flips em 15 s, zero fallback; retorno ao GOP antes de liberar. B permanece com superfície copiada independente. |
| V44C | Normalização condicionada do clock de B ocioso; estado normal não alterado, estado observado reparado com uma escrita. Troca de modo (202 flips) e desconexão (95 flips) cancelaram o ensaio com retorno seguro; reconexão e áudio retomados. |
| V44D | 900 s: 20.617 flips, zero fallback, expiração e retorno seguros, imagem e som confirmados. |
| **V44E** | **3.600 s: 36.379 flips, zero fallback, `failed=0`, `return=1` por expiração antes de limpeza manual, imagem e som confirmados.** |
| V44F | Serviço local opcional, sem alterações nas kexts/EFI. Sessão automática de 3.600 s: 28.404 flips, zero fallback, expiração `return=1`, imagem/áudio preservados. |
| V44G | Lease renovável de 90 s; seis renovações físicas a cada 20 s, 3.519 flips, zero fallback. Ao cessar o heartbeat, expiração autônoma e retorno seguro antes da limpeza do script. |
| **V44H** | **Supervisor automático por boot, usando os mesmos binários V44G. Primeiro boot: 14 renovações, 491 flips, `armed=1 failed=0`, HDMI e áudio ativos. Depois: 72 renovações e 18.325 flips; parada manual com retorno seguro confirmada.** |
| V45A–V45C | Telemetria B, mapeamento de 1.056 páginas e primeiro flip B isolado; retorno à superfície original e unmap sem erros. |
| V45D–V45E | Stream B com 164 e 1.396 frames diretos, respectivamente; park/resume em V45E; retorno seguro. |
| V45F | B isolado por 900 s: 26.014 frames diretos, 26.021 mapas/desmapas, zero falhas; 52 parks, expiração segura e HDMI/áudio ativos. |
| V45G | Cache B em teste curto: 529 frames diretos, 440 hits, 89 mapas/desmapas, zero falhas e cache vazio após parada. Não prova redução de potência. |
| **V46A** | **A+B simultâneos por 25 s: 1.293 flips A, 868 frames B, 811 hits; 57 mapas/desmapas e zero falhas. Ambos avançaram no mesmo intervalo de 17 s (+925 A, +556 B), endereços distintos; retorno às duas superfícies originais, imagem/áudio confirmados.** |
| V46B | Compilada, assinada e carregada; comando explícito de admissão dupla por 3.600 s. Teste físico de uma hora pendente. |

### Estado e limites

Perfil experimental inicia com `-xegfxnoflip`, `debug.xefb_power=0` e guardas de boot preservados. O zero-copy é admitido somente após prontidão, mantendo B isolado; transições de modo/conexão e expiração encerram a sessão. V44H renova a autorização do kernel a cada 20 s, com expiração de 90 s se o supervisor parar; espera até cerca de cinco minutos pela prontidão no boot, sem rearme na mesma inicialização. HDMI nativo não depende desse serviço. V44H é histórico e foi desativado durante V45/V46. V46A admite simultaneamente A e B somente mediante autorização explícita e um prazo comum não renovável. Os dois caminhos verificam ownership, endereços GGTT distintos, geometria e saúde; falha, transição ou expiração revoga a sessão e retorna ao modo de cópia. A espera e o supervisor contínuo para A+B ainda não estão validados. HDMI e áudio foram confirmados em uso real, incluindo TVs Samsung, eDP + monitor Odyssey; matriz de formatos, taxas altas e capacidade de áudio multicanal não está completa. Suspensão real foi desativada intencionalmente; protetor de tela não é sleep/wake.

Teste A/B/A V44C (25 amostras de 2 s por etapa): cópia 3,80 W, flip 2,52 W, retorno à cópia 3,36 W de potência estimada do pacote. São medidas de uma sequência, não prova de economia de bateria nem benchmark isolado de toda a GPU. Ver [energia e roadmap](energia-e-roadmap.md).

### Contribuição upstream

[Issue #11](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/11) e [PR #12](https://github.com/rodgod-rr/XeGfx-intel-drivers/pull/12): helpers de EDID/modos, clocks, infoframes e ELD; seis testes portáveis, correções de múltiplas extensões CTA, política RGB/QS e diagnóstico de clock separado. O mantenedor confirmou os seis testes e as correções, e a PR está pronta para revisão, não integrada. Próximas partes: FB opt-in, Accel+AGDC, hotplug/áudio com HDA separado; aguardar nova beta para integração, preservar licenças e isolamento por placa.

## Pendências históricas da V16 (superadas em parte pelo progresso acima)

1. **Boot nativo:** detecção quando o cabo está conectado ao ligar, sem LaunchDaemon, senha/espera artificial ou reinício do WindowServer. O experimento V17 não sucedeu; preferir integração ao driver. A rotina temporária pode ser desabilitada usando `sudo launchctl disable system/local.xegfx.hdmi-boot` se tiver sido instalada.
2. **Hotplug:** detectar inserção/remoção, reconfigurar conexão/windowserver, limpar recursos e reativar em múltiplos ciclos.
3. **Resoluções e Hz:** construir a lista a partir do EDID/CTA, respeitar modo preferencial (Samsung de teste suporta 1360×768 nativo e aceita 1080p), selecionar timings/DPLL/DBUF adequados, permitir troca de modo e testar monitor e outra Samsung de 32 polegadas. V16 suporta apenas o modo experimental fixo 1080p60.
4. **Áudio HDMI nativo:** portar as evidências V5.3 WhateverXe para ELD, presença, codec Intel 8086:2812, AppleHDA/virtualização do caminho de áudio; preservar ALC236 e DMIC.
5. USB-C DisplayPort, cursor/apresentação em todas as telas, suspensão, estabilidade e compatibilidade com MX450/NVOffload.
6. Avaliar portar as alterações para upstream XeGfx 0.2.x após preservar o checkpoint atual. Não confundir tags ou releases recentes com a versão efetivamente instalada.

## Patches publicados

[Conjunto V16 reproduzível, base e licenças](../patches/xegfx-0.1.6-dell5510-v16/).
