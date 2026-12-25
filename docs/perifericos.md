[English version](../en/docs/peripherals.md) | [Índice](../README.md)

# Rede, áudio, biometria e periféricos

## Wi-Fi Intel

O dispositivo Intel CNVi, 8086:A0F0, utiliza o ecossistema itlwm/AirportItlwm. Após dificuldades com autenticação 802.1X em certos builds anteriores, foi utilizado **ForbiddenItlwm**, fork que permitiu conectar e reconectar em redes domésticas e corporativas.

- Em novembro de 2026, a versão 0.7.0-alpha.4 validou WPA2-Enterprise PEAP/MSCHAPv2 (EAP-Success, RADIUS Access-Accept, DHCP e conectividade após reconexão).
- Referência histórica: **ForbiddenItlwm 0.7.0-beta.3** (bundle 0.7.0), AWDL build verificado e rede corporativa funcional. Em 24/12, apenas o perfil XeGfx TESTE foi atualizado para [ForbiddenItlwm 0.8.0-alpha.2](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.8.0-alpha.2), junto de BTLEAdvFixup 0.9.15; a EFI de recuperação WhateverXe permanece com os binários anteriores. Boot, conexão doméstica, 10/10 respostas de ping local, AWDL build verificado e zero falhas de firmware nos contadores iniciais confirmados. 802.1X e Continuity completos nessa versão ainda pendentes; não inferir ganho de latência ou velocidade por essa curta amostra. Não publicar credenciais, SSIDs, domínios, certificados ou IPs.
- itlwm/AirportItlwm anteriores são referências para comparação; não habilitar drivers concorrentes simultaneamente. Conferir qual kext a EFI real utiliza antes de atualizar.
- O argumento regional histórico `itlwm_cc=BR` foi preservado na comparação de perfis; precisão do funcionamento/compatibilidade de versões deve ser reavaliada em cada atualização.

Referências: [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm), [itlwm](https://github.com/OpenIntelWireless/itlwm).

## Bluetooth Intel

| Componente | Última referência registrada |
|---|---|
| IntelBluetoothFirmware.kext | 2.5.1 |
| BlueToolFixup.kext | 2.7.2 |
| BTLEAdvFixup.kext | 0.9.12 (referência), 0.9.15 (XeGfx TESTE) |

Bluetooth e estéreo validados com fones Samsung e Sony. Após a atualização no perfil XeGfx, a comutação Bluetooth → HDMI → áudio interno foi confirmada sem problema. IDs de bundle mudaram de `org.forbiddenitlwm.*` para `com.retropineaple.*`; dependências declaradas e configuração OpenCore verificadas antes da troca, sem outras alterações na EFI. Uso simultâneo de áudio Bluetooth de saída e microfone digital interno validado. Microfone dos próprios fones, AirDrop, Handoff/Continuity e retorno da suspensão devem receber testes específicos. O binário Bluetooth 2.5.1 foi identificado; sua origem exata ainda requer confronto com o manifesto da EFI.

Referências: [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware), [BlueToolFixup / BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM), [ForbiddenItlwm / BTLEAdvFixup](https://github.com/retropineaple/ForbiddenItlwm).

## Áudio: três caminhos independentes

| Caminho | Hardware | Software / estado |
|---|---|---|
| Analógico | Realtek 10EC:0236 ALC236 | AppleALC 1.9.8 e SimpleHDA 1.0.1 no inventário, layout 69 |
| Microfones internos | Intel SST 8086:A0C8, 2 DMICs | TGLDmic 0.5.0 + HAL 0.5.0, firmware SOF |
| Digital HDMI | Intel HDA display codec 8086:2812 | WhateverXe V5.3 e XeGfx V43–V46A: imagem e áudio nativos validados |

Os microfones estão ligados ao DSP Intel SST e não ao caminho analógico Realtek. AppleALC sozinho não resolveu a captura DMIC. TGLDmic disponibilizou a entrada estéreo a 48 kHz, ganho registrado +8 dB, validada em QuickTime, Safari e chamadas de voz. Inicialização do DSP sob demanda e desligamento após captura foram investigados e validados no contexto do projeto de energia.

O IntelSSTDMIC foi considerado como alternativa, mas não selecionou automaticamente um perfil funcional comprovado no Dell nestes ensaios. A decisão de referência é manter TGLDmic com HAL até existir captura comparativa validada. Não confundir alterações upstream recentes com software instalado.

No XeGfx V43–V46A, saída de áudio nativa audível confirmada em telas compatíveis, com rearme após troca de modo ou hotplug. Os formatos de áudio de maior capacidade e demais sinks ainda precisam de testes. A saída interna é um caminho separado.

Referências: [AppleALC](https://github.com/acidanthera/AppleALC), [SimpleHDA](https://github.com/laobamac/SimpleHDA), [TGLDmic](https://github.com/labrouss/TGLDmic), [Sound Open Firmware](https://github.com/thesofproject/sof).

## Impressão digital Goodix

- Sensor Goodix USB **27C6:639C**, firmware 01010266 registrado, arquitetura **Match-on-Chip**.
- O aplicativo próprio **Goodix 1.0.0** implementa comunicação com o sensor, cadastramento e reconhecimento de impressões digitais, validados no equipamento.
- A comparação ocorre no leitor; isso não transforma o dispositivo em Touch ID. Não oferecer a mesma garantia criptográfica do Secure Enclave da Apple.
- Desbloqueio nativo do macOS, LocalAuthentication, FileVault preboot, Apple Pay e autorização sistêmica não estão validados. Integração futura deve respeitar as interfaces legítimas de segurança e exigir revisão especializada. Não armazenar a senha do usuário em scripts, copiar credenciais ou divulgar templates digitais.
- Documentação pública não inclui amostras de digitais, dumps de memória do leitor, credenciais ou logs biométricos.

Referências de investigação: [libfprint](https://gitlab.freedesktop.org/libfprint/libfprint), [LocalAuthentication](https://developer.apple.com/documentation/localauthentication), [Dell XPS13Plus IrisXe Tahoe (referência comunitária)](https://github.com/JulioNectar/Hackintosh-XPS13Plus-IrisXe-Tahoe). Modelos de sensor diferentes não são intercambiáveis automaticamente.

## USB, teclado, tela e outros

- USBMap personalizado no inventário da EFI; validação de cada porta/dispositivo fica como checklist.
- USB-C: MTP com telefone e áudio USB com fone AKG Samsung confirmados no XeGfx em 22/12. Essa confirmação é do transporte USB, não do DisplayPort.
- USB-C/DP: funcionou em experiência anterior com WhateverXe; no XeGfx V1C foi validada leitura DPCD por AUX nativo (TC1, DP rev. 1.4, HBR 2,7 Gb/s/lane, até quatro lanes), com limpeza e restauração de energia. Vídeo ainda não funciona. Investigação separada da linha HDMI beta.1.
- Teclado interno e controle de brilho testados; BrightnessKeys e SSDT-PNLF são componentes relevantes.
- Touchpad usa a cadeia VoodooI2C/VoodooPS2 conforme inventário histórico; validar gestos, estados de energia e mapa atual.
- Webcam, leitor de cartões, Thunderbolt, docks e Continuity: testes específicos ainda deverão ser consolidados.
- Suspensão/retorno deve ser validada separadamente, depois da estabilização gráfica.
