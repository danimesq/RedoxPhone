🌈 # Arquitetura de integração: Redox upstream e RedoxPhone

**Projeto:** RedoxPhone / PostLinuxOS  
**Alvo inicial:** Samsung Galaxy S20 FE SM-G780F (r8s), Exynos 990, AArch64  
**Data:** 2026-12-16  
**Status:** proposta arquitetural. Nenhuma das alterações descritas aqui deve ser considerada implementada.

🌈 ## 1. Objetivo e princípio anti-bloat

O RedoxPhone deve integrar componentes oficiais do Redox sem copiar seus repositórios para dentro do projeto e sem transformar kernel, bootloader ou base em coleções de exceções específicas do Galaxy S20 FE.

A divisão de responsabilidades é:

- **Redox kernel:** mecanismos arquiteturais, abstrações de hardware e drivers reutilizáveis.
- **Redox bootloader:** carregamento, validação de imagens e contratos de handoff genéricos.
- **Redox base:** drivers e serviços essenciais reutilizáveis no userspace.
- **RedoxPhone:** perfil do aparelho, integração, patches locais, bootstrap, build orchestration, empacotamento, testes de hardware, recovery e distribuição.

Uma mudança deve ir ao upstream quando melhora o componente para outras plataformas ou implementa uma abstração arquitetural correta. Dados e políticas exclusivos do SM-G780F permanecem no RedoxPhone.

🌈 ## 2. Alterações propostas no Redox kernel

O kernel precisa primeiro de uma base AArch64 funcional e independente do S20 FE.

### 2.1 O que pertence ao upstream

1. Completar o caminho AArch64 respeitando o build system e a organização reais do kernel.
2. Formalizar o contrato de entrada: nível de exceção, registradores, estado de MMU e caches, stack, FDT, CPU primária e estado de interrupções.
3. Implementar early-init, vetores de exceção, MMU, memória física e abstrações de CPU.
4. Implementar parser FDT reutilizável, com validação de magic, offsets, tamanhos e limites.
5. Separar controladores de interrupção por backend. O suporte GICv2 usado no QEMU não deve ser confundido com o GICv3 necessário ao Exynos 990.
6. Implementar Generic Timer como recurso arquitetural, separado de timers específicos de SoC.
7. Definir uma interface de console early boot que não presuma PL011 em todo equipamento AArch64.
8. Manter QEMU como plataforma de referência para testes arquiteturais e regressões.

### 2.2 Contribuições possíveis após validação

- backend GICv3 reutilizável;
- suporte a controladores UART Samsung/Exynos, se a implementação puder servir a outros dispositivos;
- melhorias genéricas de FDT, memória reservada, SMP e handoff;
- abstrações de barramento, DMA e interrupções necessárias a mais de uma plataforma.

### 2.3 O que não deve entrar no kernel comum

- condicionais espalhadas para detectar SM-G780F;
- endereços MMIO do r8s hardcoded em código genérico;
- mapa de RAM, carveouts, clocks, pinmux e sequências de energia exclusivos do aparelho;
- blobs, DTBs proprietários ou imagens de boot;
- comandos fastboot e scripts de empacotamento Samsung.

O kernel deve consumir FDT e interfaces de plataforma. A descrição concreta do r8s fica no RedoxPhone. Um backend genérico pode ser upstream; os valores de configuração do telefone não.

🌈 ## 3. Alterações propostas no Redox bootloader

O bootloader oficial já documenta alvos BIOS e UEFI, incluindo AArch64 UEFI. Isso não significa que o caminho proprietário Samsung seja UEFI. A cadeia S-Boot/lk3rd/uniLoader deve ser tratada como uma integração distinta.

### 3.1 Primeiro ciclo: não reescrever o bootloader Redox

A primeira tentativa deve manter S-Boot e lk3rd intactos e auditar uniLoader. O objetivo é descobrir se ele consegue carregar um payload Redox compatível ou se exige adaptação.

Não se deve criar uma dependência artificial do bootloader Redox se o carregamento inicial pode ser feito pela cadeia existente.

### 3.2 Melhorias que poderiam pertencer ao upstream

Somente se a auditoria revelar uma necessidade genérica:

- contrato AArch64 de handoff documentado e explícito;
- validação de FDT, alinhamento e limites de memória;
- separação entre formato do payload e lógica de transferência de controle;
- suporte a formatos de imagem adicionais sem assumir Linux Image como formato universal;
- testes de parsing e handoff independentes de fabricante.

### 3.3 O que fica fora do upstream

- protocolo S-Boot/lk3rd;
- offsets de partições, slots e comandos fastboot Samsung;
- detecção específica do SM-G780F;
- DTB Exynos 990 r8s;
- rotinas de Download Mode e recovery Samsung.

Se uniLoader precisar ser modificado, a alteração deve ser proposta no próprio projeto uniLoader ou mantida inicialmente como patch isolado do RedoxPhone. Não criar um fork permanente do bootloader Redox para contornar uma limitação particular do loader Samsung.

🌈 ## 4. Alterações propostas no Redox base

A base contém componentes essenciais e drivers. Ela só deve ser envolvida depois que o kernel expuser interfaces estáveis.

### 4.1 O que pode ser upstream

- drivers de barramento e periféricos reutilizáveis;
- descoberta de dispositivos descritos por FDT;
- serviços de console, armazenamento, entrada e energia integrados às interfaces Redox;
- melhorias genéricas em inicialização, IPC e tratamento de falhas;
- seleção de drivers por configuração de plataforma, sem condicionar o código a um único modelo.

### 4.2 Candidatos específicos a investigar

- UFS e seu controlador/interconexão;
- touchscreen Zinitix ZT7650;
- Wi-Fi Qualcomm QCA6390;
- Bluetooth associado ao QCA6390;
- áudio ABOX e codec;
- sensores, câmeras, modem e gerenciamento de energia.

São candidatos, não implementações existentes. O funcionamento documentado no Linux demonstra que o hardware pode operar, mas não prova que exista driver Redox ou que código Linux possa ser transplantado. Cada driver exige análise de protocolo, firmware, DMA/IOMMU, interrupções, clocks, reguladores e integração IPC.

O primeiro boot não depende de UFS, display, áudio, Wi-Fi ou modem. Não criar drivers vazios para preencher a árvore.

### 4.3 O que não deve entrar na base

- daemons com nome ou política exclusiva do S20 FE quando uma abstração genérica for possível;
- branding e configuração do PostLinuxOS;
- blobs sem licença e proveniência verificadas;
- cópias de drivers Linux ou camadas improvisadas de compatibilidade;
- scripts para produzir imagens Android boot.

🌈 ## 5. O que deve viver no RedoxPhone

O RedoxPhone é a camada de integração e distribuição. Deve conter receitas reproduzíveis, não cópias dos componentes oficiais.

### 5.1 Estrutura proposta

Esta árvore é um desenho de destino. Criar diretórios e scripts somente quando houver conteúdo funcional.

```text
RedoxPhone/
├── README.md
├── manifest/
│   ├── redox-components.toml
│   ├── r8s-platform.toml
│   └── firmware-provenance.toml
├── platform/
│   └── samsung/
│       └── r8s/
│           ├── README.md
│           ├── device-tree/
│           ├── config/
│           ├── memory-map.md
│           ├── peripherals.md
│           └── patches/
├── boot/
│   ├── README.md
│   ├── handoff-contract.md
│   ├── packaging/
│   └── recovery.md
├── bootstrap/
│   ├── README.md
│   ├── fetch-sources.nu
│   ├── build-kernel.nu
│   ├── build-base.nu
│   ├── build-image.nu
│   └── verify-artifacts.nu
├── configs/
│   ├── qemu-aarch64/
│   └── samsung-r8s/
├── tests/
│   ├── qemu/
│   ├── image-validation/
│   └── hardware/
├── artifacts/
│   └── .gitkeep
└── docs/
    └── first-redox-boot-on-s20fe-exynos.md
```

### 5.2 Conteúdo versionado

- manifest com URL, componente, ref e commit exatos;
- perfil SM-G780F/Exynos 990;
- configurações QEMU e r8s;
- DTS, overlays ou referências ao DTB, com proveniência;
- patches específicos ou temporários, identificando versão-base e estado upstream;
- receitas de build que chamem os mecanismos oficiais;
- scripts de validação de imagem, entry point, alinhamento, tamanho, hash, FDT e mapa de memória;
- empacotador do envelope Samsung, somente após o formato ser comprovado;
- documentação de RAM-boot, logs, recovery e resultados reproduzíveis;
- inventário de firmware com origem, licença e hashes.

### 5.3 O que não versionar

- cópia integral do kernel, bootloader, base ou build system;
- diretórios de build, target, imagens, ELF e binários gerados;
- firmware sem autorização de redistribuição;
- credenciais, chaves privadas, dumps de partições e dados pessoais;
- patches sem identificação da versão-base;
- scripts que baixem silenciosamente branches móveis e gerem builds não reproduzíveis.

Usar clones de trabalho externos à árvore versionada, Git worktrees, submodules ou checkout via manifest. A estratégia pode variar, mas commits fixados e proveniência auditável são obrigatórios.

🌈 ## 6. Bootstrap e empacotamento

O bootstrap do RedoxPhone deve orquestrar os componentes oficiais, não substituí-los.

### 6.1 Fluxo conceitual

```text
RedoxPhone manifest
  ├── obter kernel no commit fixado
  ├── obter bootloader no commit fixado, se necessário
  ├── obter base e build system nos commits fixados
  ├── obter toolchain/dependências nas versões documentadas
  ├── aplicar patches locais declarados
  ├── compilar kernel AArch64
  ├── compilar componentes necessários da base
  ├── montar root filesystem/initramfs conforme o fluxo Redox
  ├── construir ou adaptar o payload
  ├── validar payload, FDT e limites de memória
  ├── empacotar no envelope aceito pela cadeia Samsung
  └── gerar checksums, manifest e instruções de RAM-boot
```

A ordem real entre kernel, base e build system deve seguir as dependências oficiais. O diagrama define responsabilidades, não comandos já testados.

### 6.2 Modos separados

- **qemu-aarch64:** compilar e executar o alvo virtual para validar o kernel genérico;
- **samsung-r8s:** aplicar perfil do aparelho e patches necessários;
- **verify:** validar artefatos existentes sem recompilar;
- **package:** empacotar somente após confirmar o contrato do loader;
- **ramboot:** orientar ou executar RAM-boot com verificações e confirmação explícita.

Começar com scripts simples, declarativos e bem logados. Não inventar um framework de build próprio antes de conhecer o build system Redox. O bootstrap deve chamar os mecanismos oficiais e registrar versões, hashes, logs e códigos de saída.

🌈 ## 7. Política de patches e upstream

Todo patch local deve registrar:

- componente afetado: kernel, bootloader, base ou build system;
- commit exato usado como base;
- problema e evidência que justificam a alteração;
- por que a solução não pode ficar em configuração externa;
- se é genérico ou exclusivo do r8s;
- testes executados e pendentes;
- estado: experimental, validado em QEMU, validado no hardware, enviado ou aceito upstream;
- link/commit upstream quando aplicável.

Quando um patch genérico for aceito upstream, remover sua cópia local e atualizar o manifest. Patches exclusivos do r8s permanecem no RedoxPhone.

**Critério anti-bloat:** upstream recebe mecanismos reutilizáveis; RedoxPhone recebe configuração, perfil, integração, bootstrap, empacotamento e particularidades Samsung.

🌈 ## 8. Fases e entregáveis por repositório

| Fase | Kernel | Bootloader | Base | RedoxPhone |
|---|---|---|---|---|
| QEMU | early-init AArch64, FDT, console e testes | nenhuma mudança se UEFI bastar | nenhuma mudança | manifest, bootstrap QEMU e logs |
| Auditoria Samsung | definir requisitos do handoff | mudar apenas se houver limitação genérica | nenhuma mudança | auditar uniLoader/lk3rd e registrar contrato |
| Primeiro payload | entry e memória mínimos | mecanismo genérico somente se necessário | nenhuma mudança | payload recipe e empacotamento |
| Primeiro boot físico | UART, FDT e mapa conservador | sem lógica Samsung upstream | sem drivers prematuros | perfil r8s, DTB, logs, RAM-boot e recovery |
| Kernel mínimo | MMU, exceções, GICv3, timer e SMP | melhorias genéricas comprovadas | drivers após interfaces estáveis | patches/configs r8s e testes |
| Userspace | ABI e serviços exigidos | fluxo final, se necessário | drivers e serviços reutilizáveis | seleção de pacotes, init/configuração e imagem |
| Distribuição | upstream estável | upstream estável | upstream estável | releases, checksums e instruções |

### Ordem recomendada

1. Completar o alvo QEMU AArch64 e o contrato de entrada do kernel.
2. Criar manifest e bootstrap mínimos no RedoxPhone, com commits fixados.
3. Auditar uniLoader e lk3rd antes de escolher o formato do payload.
4. Criar empacotador específico somente depois de conhecer o formato aceito.
5. Fazer primeiro RAM-boot físico sem exigir base ou userspace.
6. Decidir os drivers e serviços após o kernel inicializar e expor interfaces.
7. Preparar contribuições upstream pequenas e isoladas.

🌈 ## 9. Referências

- Kernel AArch64 e estado do port: https://github.com/redox-os/kernel/blob/master/ARM-AARCH64-PORT-OUTLINE.md
- Redox kernel: https://github.com/redox-os/kernel
- Redox bootloader: https://github.com/redox-os/bootloader
- Redox build system: https://github.com/redox-os/redox
- Redox Book, build system: https://doc.redox-os.org/book/build-system-reference.html
- Redox Book, hardware real: https://doc.redox-os.org/book/real-hardware.html
- Redox Book, suporte de hardware: https://doc.redox-os.org/book/hardware-support.html

**Nota:** a organização proposta é arquitetura desejada, não descrição da árvore atual. Antes de criar patches, conferir novamente as APIs e a estrutura atuais dos repositórios oficiais. O repositório Redox base é hospedado no GitLab; não presumir caminhos ou arquivos sem inspeção direta.

🌈 ## 10. Estado

Este documento é uma proposta de arquitetura e planejamento. Não afirma que os diretórios, scripts, patches, drivers ou payloads descritos já existam. Nenhuma alteração foi feita nos repositórios oficiais do Redox por meio deste documento.


🌈 ## Touchscreen reutilizável

A proposta específica para uma infraestrutura de touchscreen compartilhada entre telefones Android e placas Raspberry Pi está documentada em [Touchscreen no Redox: driver básico e arquitetura reutilizável](reusable-touchscreen-driver-architecture.md). Ela aproveita a arquitetura userspace/inputd existente e separa transporte, driver de controlador e eventos normalizados.
