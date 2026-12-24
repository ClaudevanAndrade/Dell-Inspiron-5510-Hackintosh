[English version](../en/docs/efi-and-boot.md) | [Índice](../README.md)

# EFI e perfis de boot

## Organização atual

| Perfil | Local | Uso |
|---|---|---|
| OpenCore / WhateverXe | ESP do NVMe ADATA (macOS) | Referência funcional, MX450 e HDMI com áudio |
| Fedora | ESP do NVMe Kioxia | Sistema independente e referência de hardware Linux |
| XeGfx TESTE | Pasta OpenCore separada na ESP Kioxia, entrada UEFI própria | Laboratório de Iris Xe sem aceleração NVIDIA, selecionado por F12 |

A configuração de testes foi preparada em 22/12/2026 no Fedora, preservando a inicialização normal. O disco macOS mantém sua EFI original; a ESP Fedora mantém seus carregadores. Foi criado backup integral das duas ESPs e capturado o BootOrder. Não se deve restaurar cegamente uma ordem ou UUID de partição de outra máquina.

O perfil XeGfx utiliza um config baseado no perfil normal, com WhateverXe e outros drivers Intel concorrentes desabilitados, sem bloqueio do IONDRVSupport. O dispositivo gráfico recebe o identificador experimental 0xffff para o XeGfx. O picker OpenCore é mantido visível, com LauncherOption desabilitado no perfil de teste.

Argumentos iniciais específicos do teste (22/12): `-xegfxteste xegfxboot=1 xegfxdual=0 -nvoff nvfb=0 nvaccel=0 -v`. Os argumentos anteriores de aceleração WhateverXe/NVIDIA foram removidos apenas da cópia experimental. Isso não constitui uma configuração completa nem instrução para copiar parâmetros de segurança de outra máquina.

Em 23/12 foi adicionado unicamente ao perfil experimental `-xegfxnoflip`, preservando os demais requisitos, para iniciar pelo caminho cópia. V44E valida admissão controlada de flip após os guards limparem. V44F validou expiração/retorno automático e foi desativado antes da atualização. V44H é um supervisor local opcional com os binários V44G, uma tentativa por boot, admissão após os dois guards e heartbeat de 20 s com lease de 90 s. Primeiro boot automático confirmado. Não altera a EFI nem é necessário para HDMI nativo; não rearma após transição ou falha na mesma inicialização.

O XeGfx instalado reside em `/Library/Extensions`, componentes gráficos em `/Library/GPUBundles` e parte do carregamento depende de `/Library/KernelCollections/AuxiliaryKernelExtensions.kc`. A EFI sozinha não contém todo o estado funcional do macOS. A instalação da coleção auxiliar foi ensaiada e validada antes da troca, preservando os demais identificadores de bundles (inclusive `com.apple.nke.rvi`). Backups das kexts substituídas e da coleção são obrigatórios.

## OpenCore e identificação

- OpenCore 1.0.8, SMBIOS MacBookPro16,2 no perfil Tahoe.
- Lilu e VirtualSMC/SMCProcessor/SMCBatteryManager como base; histórico registrou Lilu 1.7.2 e VirtualSMC 1.3.8.
- AppleALC + SimpleHDA para áudio analógico; TGLDmic + HAL para DMIC.
- USBMap personalizado, BrightnessKeys, stack VoodooPS2 e VoodooI2C no inventário histórico.
- A versão e composição exata de cada arquivo da EFI atual ainda deverão ser extraídas e conferidas por uma nova auditoria. Não inferir que uma entrada inventariada anteriormente continua habilitada hoje.

### ACPI (inventário histórico, novembro de 2026)

| Tabela | Função |
|---|---|
| SSDT-AWAC | RTC clássico |
| SSDT-EC-USBX | EC e propriedades de energia USB |
| SSDT-PMC | PMC/NVRAM |
| SSDT-PNLF | Backlight da tela interna |
| SSDT-XOSI | Compatibilidade ACPI do touchpad I2C |
| SSDT-dGPU-OFF | Desativação histórica da MX450; não confundir com o perfil híbrido atual |

As tabelas ACPI da BIOS Dell 2.42.0 foram recuperadas no Fedora para a investigação energética. O objetivo é preservar o firmware original e aplicar alterações pequenas e verificáveis, sem substituir a DSDT arbitrariamente. Nenhum AML contendo informações específicas da máquina é distribuído nesta documentação.

## Estratégia de backup e atualização

1. Identificar por modelo/tamanho de disco a ESP pretendida com `diskutil list internal physical` no macOS ou `lsblk`/ `findmnt` no Fedora; não assumir nomes de dispositivos.
2. Montar em somente leitura para inventariar. Fazer backup íntegro da ESP e da coleção auxiliar (se aplicável), em armazenamento separado.
3. Validar cada pacote com SHA-256, testar ZIP, validar `Info.plist` e comparar UUID do executável Mach-O. Preparar em pasta de etapa separada.
4. Para OpenCore, validar o `config.plist` com o `ocvalidate` da mesma versão do bootloader. Conferir dependências e a ordem das kexts. Não transferir um config de terceiros com identificadores preenchidos.
5. Para XeGfx, ensaiar a nova AuxKC, comparar os bundles com a coleção anterior e conservar o caminho de rollback. Atualizar apenas os componentes autorizados no instante de teste.
6. Reiniciar primeiro no perfil de controle ADATA para manter o ambiente recuperável, depois no perfil experimental.
7. Registrar estado após o boot, usar a versão anterior se houver falha; não apagar checkpoints até validar a nova versão em hardware.
8. Manter a ESP enxuta; backups e source kits ficam fora da ESP. Preservar toda a árvore ativa EFI e os carregadores Fedora.

Boot do ADATA já foi validado sem pendrive. Na investigação de dezembro houve melhoria de tempo de boot de cerca de 3min12 para 56 s; XeGfx em 22/12 teve estimativa manual aproximada de 42 s incluindo picker. São amostras de perfis e condições distintos, não benchmark controlado.

## Publicação segura

A EFI real ainda não foi anexada a este repositório. A publicação de um modelo higienizado requer:
- remover SystemSerialNumber, MLB, SystemUUID, ROM e outros identificadores de plataforma;
- remover chaves/certificados privados, credenciais, IDs de volumes e entradas de boot específicas;
- revisar DeviceProperties, NVRAM, ACPI, scripts, caminhos, logs e mapas que possam conter informações individuais;
- redistribuir binários apenas quando licenças e origem estiverem verificadas;
- fornecer a instrução para o usuário gerar **seus próprios** identificadores e testar sem substituir a EFI atualmente funcional.

UEFI Secure Boot, OpenCore Vault, Apple Secure Boot, SIP e AMFI são mecanismos distintos. Os perfis gráficos experimentais utilizam configurações de assinatura e compatibilidade específicas; não há alegação de segurança equivalente à de um Mac suportado. Evitar orientar terceiros a desabilitar proteções como procedimento genérico.
