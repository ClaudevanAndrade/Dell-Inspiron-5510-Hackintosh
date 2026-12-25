**Português** | [English](README.en.md)

# Dell Inspiron 5510 — Hackintosh Intel Tiger Lake / Iris Xe / MX450

Documentação técnica de um projeto de Hackintosh de uso real e desenvolvimento experimental, com OpenCore, macOS Tahoe, Intel Iris Xe (11ª geração) e NVIDIA GeForce MX450.

**Atualização do estado documentado: 24/12/2026.** Não é uma EFI genérica pronta para instalação. A documentação distingue resultados observados no equipamento, testes controlados de laboratório e funcionalidades ainda pendentes. macOS neste hardware não é uma configuração suportada oficialmente pela Apple.

## Hardware de referência

| Componente | Especificação |
|---|---|
| Notebook | Dell Inspiron 15 5510 |
| BIOS utilizada em auditorias | Dell 2.42.0 |
| CPU | Intel Core i7-11390H (Tiger Lake-H35, 4 núcleos / 8 threads) |
| RAM | 32 GB |
| GPU integrada | Intel Iris Xe, 8086:9A49 rev. 03 |
| GPU dedicada | NVIDIA GeForce MX450, TU117, 2 GB, 10DE:1F97 |
| Tela interna | eDP, 1920 × 1080 observados no estado atual |
| Wi-Fi | Intel CNVi, 8086:A0F0 |
| Bluetooth | Intel |
| Áudio | Realtek ALC236 (10EC:0236), Intel SST (8086:A0C8), dois DMICs |
| Leitor de digitais | Goodix 27C6:639C, Match-on-Chip |
| Armazenamento | Dois NVMe de 512 GB: ADATA (macOS) e Kioxia (Fedora) |
| Sistema principal | macOS Tahoe 26.7.3 (25G342), OpenCore 1.0.8, SMBIOS MacBookPro16,2 |
| Histórico | macOS Sequoia 15.8.2; dual boot independente com Fedora |

## Dois caminhos gráficos, com funções diferentes

- **Perfil de referência: WhateverXe 0.9.0 Custom Dell V5.4**, Graphics 0.4.6, plataforma NVIDIA híbrida NullMoth + NVOffload. HDMI físico com imagem e áudio validados na linhagem V5.3 e preservados na V5.4. Há instabilidades do driver Intel ainda em investigação.
- **Perfil experimental: XeGfx 0.2.2-beta.1 + Dell HDMI V46A**, isolado para testar Iris Xe sem aceleração NVIDIA. HDMI nativo estendido, áudio, boot a frio, hotplug e modos demonstrados. Zero-copy A validado por 60 min e com admissão automática V44H; B validado por 15 min na V45F, com cache na V45G. V46A confirmou zero-copy simultâneo A+B em ensaio físico curto (1.293 flips A, 868 frames B, zero falhas e retorno seguro). V46B preparada e carregada para ensaio combinado de uma hora; uso contínuo simultâneo ainda pendente. Não é release oficial.

Esses perfis não são intercambiáveis. A EFI de referência e a EFI de testes têm argumentos e políticas de GPU distintos; as kexts XeGfx residem na coleção auxiliar do macOS, não apenas na EFI.

## Matriz funcional

| Recurso | WhateverXe (referência) | XeGfx (experimental) |
|---|---|---|
| Inicialização UEFI / macOS | Funcional | Funcional via perfil de teste F12 |
| Tela interna / controle de brilho | Funcional | Funcional; teclado de brilho responde |
| Aceleração Intel | Funcional com ressalvas de estabilidade | Metal 4 anunciado; compute 16/16 correto; estágio 7 |
| MX450 / renderização híbrida | Validada com NullMoth e NVOffload | Desativada para os testes; integração pendente |
| HDMI imagem | Funcional; múltiplos monitores/TVs testados | **V43–V46A: desktop estendido, modos EDID, zero-copy A+B em ensaio curto** |
| HDMI áudio | Funcional na V5.3, com reconexões validadas | Áudio HDMI nativo audível, reconexão e rearme por modo validados |
| HDMI hotplug / boot | Validado no perfil de referência | Boot com cabo e primeira conexão pós-boot, hotplug entre telas testadas |
| USB-C vídeo DisplayPort | Funcionou em teste anterior com WhateverXe | V1C: AUX/DPCD validado; imagem ainda pendente |
| USB-C dados / áudio USB | Dados MTP e fone USB-C testados no perfil XeGfx | Funcionam; independentes do DP Alt Mode |
| Wi-Fi doméstico / 802.1X | Validado com ForbiddenItlwm | ForbiddenItlwm 0.8.0-alpha.2: conexão doméstica e AWDL inicial validadas; 802.1X nesta versão pendente |
| Bluetooth estéreo | Validado com fones Bluetooth | BTLEAdvFixup 0.9.15; troca Bluetooth/HDMI/interno confirmada |
| Microfone digital interno | Validado com TGLDmic + HAL | Configuração preservada |
| Áudio analógico | Layout 69 / AppleALC + SimpleHDA | Caminho separado do HDMI, preservar |
| Impressão digital | Aplicativo Goodix 1.0.0: cadastro e reconhecimento validados | Não é Touch ID nativo |
| Energia CPU / iGPU | Auditoria de repouso e RC6/RPS concluída; limites residuais | Port 0.2.2-beta.1 e zero-copy com menor consumo observado; PSR/DC e suspensão pendentes |
| Suspensão completa / retorno | Não declarada estável; suspensão desativada por opção em períodos de testes | Pendente |
| Webcam, leitor SD, Thunderbolt/docks, Continuity | Validação individual incompleta | Pendente de teste específico |

## Documentação

- [EFI, OpenCore, perfis de boot e backup](docs/efi-e-boot.md)
- [Gráficos híbridos: WhateverXe, NullMoth e NVOffload](docs/graficos-whateverxe-nvidia.md)
- [HDMI e XeGfx: desenvolvimento V1–V46A](docs/hdmi-xegfx.md)
- [Wi-Fi, Bluetooth, áudio, microfone e biometria](docs/perifericos.md)
- [Energia, estabilidade, metodologia e roadmap](docs/energia-e-roadmap.md)
- [Checkpoints e verificações](docs/checkpoints.md)

## Patches de código-fonte

- [XeGfx 0.1.6 — patch set Dell 5510 V16](patches/xegfx-0.1.6-dell5510-v16/): três patches, base fixa, checksums, atribuições e licenças. Aplicação e replay verificados; sem binários ou EFI. A cadeia WhateverXe será publicada separadamente após auditoria de origem e reprodutibilidade.

- [Proposta HDMI upstream #11](https://github.com/rodgod-rr/XeGfx-intel-drivers/issues/11) e [PR #12](https://github.com/rodgod-rr/XeGfx-intel-drivers/pull/12): helpers e testes portáveis revisados pelo mantenedor; PR pronta para revisão, ainda não integrada. As demais alterações locais seguem experimentais.

## Segurança e distribuição

Este repositório público contém documentação técnica, não a EFI personalizada de uma máquina. Não publica números de série, SMBIOS Serial/MLB/ROM/SystemUUID, identificadores de partição, credenciais, redes privadas, dados biométricos, logs integrais do sistema, chaves de assinatura, firmware/propriedade de terceiros ou binários Apple. Uma EFI genérica higienizada poderá ser disponibilizada depois de auditoria individual das configurações e licenças. A EFI de uso pessoal permanece fora deste repositório.

## Projetos upstream

- [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [WhateverXe](https://github.com/b00t0x/WhateverXe) e [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics)
- [XeGfx Intel Drivers](https://github.com/rodgod-rr/XeGfx-intel-drivers)
- [WTLIntelGfx](https://github.com/watchthelight-labs/WTLIntelGfx)
- [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [AppleALC](https://github.com/acidanthera/AppleALC)
- [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm), [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware), [BrcmPatchRAM / BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM)
- [SimpleHDA](https://github.com/laobamac/SimpleHDA), [TGLDmic](https://github.com/labrouss/TGLDmic), [SOF](https://github.com/thesofproject/sof)

Crédito aos autores dos projetos upstream e das contribuições comunitárias. Melhorias específicas do Dell devem ser mantidas em forks próprios e documentadas aqui, evitando confundir alterações locais com releases oficiais.
