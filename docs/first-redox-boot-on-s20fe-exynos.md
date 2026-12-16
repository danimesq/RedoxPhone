🌈 # Primeiro bring-up do Redox no Galaxy S20 FE Exynos 990

**Projeto:** RedoxPhone / PostLinuxOS  
**Dispositivo-alvo:** Samsung Galaxy S20 FE SM-G780F (r8s), Exynos 990 / Exynos 9830, AArch64  
**Data:** 2026-12-16  
**Escopo:** estudo de viabilidade e plano de engenharia para alcançar o primeiro boot rudimentar do RedoxOS no hardware real, inspirado no trabalho Linux mainline já funcional para o mesmo aparelho.

> **Meta imediata:** não portar a interface gráfica, não portar todos os drivers e não substituir Android por uma distribuição pronta. A primeira vitória é fazer o controle chegar a um pequeno kernel Redox AArch64 no S20 FE, executar seu entry point e emitir uma mensagem de diagnóstico por uma saída serial comprovada. O primeiro marco deve ser reversível e testado por RAM-boot.

🌈 ## 1. Resumo executivo

O port Linux existente fornece uma quantidade excepcional de conhecimento de plataforma para começar o bring-up do Redox no SM-G780F:

- cadeia de boot já demonstrada no aparelho: stock S-Boot → lk3rd → slot Android boot → uniLoader → Linux;
- empacotamento de imagem Android/boot e uso do DTB stock exigido pelo S-Boot;
- Device Tree Exynos 990 específico do r8s;
- mapa de memória, RAM reservada ao firmware e correção de uma região S2MPU que causava travamento de CPU;
- topologia dos oito núcleos, GIC, timers, clocks e peculiaridades de power management;
- caminho de console USB serial e ferramentas de recuperação;
- experiência real de RAM-boot com `fastboot boot`.

A estratégia recomendada é **reutilizar inicialmente a cadeia de boot comprovada, mas substituir o payload Linux por um payload Redox mínimo**, mantendo a possibilidade de voltar a iniciar o Linux conhecido como funcional. Isso ainda exige provar que uniLoader consegue carregar e transferir controle para o formato de imagem Redox pretendido. Não se deve assumir compatibilidade automática só porque ambos os binários são AArch64.

O caminho de menor risco tem dois trilhos:

1. **Bring-up de arquitetura em QEMU AArch64**, seguindo e atualizando o trabalho existente do Redox.
2. **Bring-up específico do r8s**, aproveitando Linux como documentação executável de hardware e criando um carregador/payload experimental compatível com a cadeia de boot do telefone.

O primeiro resultado no aparelho pode ser apenas um kernel que inicializa, preserva o estado de execução necessário, localiza o FDT e escreve uma mensagem na UART. GIC, timer, MMU completa, memória dinâmica, multitarefa e userspace vêm depois, em incrementos pequenos.

🌈 ## 2. Fontes primárias e o que elas já demonstram

### 2.1 Linux mainline do Galaxy S20 FE Exynos

**Repositório:** https://github.com/bshbsh404/galaxy-s20fe-mainline-linux

Arquivos de leitura prioritária:

- README: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/README.md
- Estado real do hardware: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/STATUS.md
- Build: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/BUILDING.md
- Boot e recuperação: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/FLASHING.md
- Firmware e arquivos específicos: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/FIRMWARE.md
- Árvore de patches: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/tree/main/kernel/patches
- Achados técnicos: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/tree/main/docs/findings

O projeto documenta Linux 6.12 funcionando diretamente no SM-G780F. O sistema inicializa de forma independente do Android, usa UFS como armazenamento, dirige o painel por DRM/KMS, usa Panfrost na Mali-G77, opera Wi-Fi QCA6390 e touchscreen ZT7650 e inicializa os oito núcleos.

O status consultado também deixa claro que áudio interno, Bluetooth, modem/celular, câmeras e sensores ainda não estão funcionais. Isso não impede o primeiro boot Redox: esses periféricos estão fora do escopo do marco inicial.

### 2.2 Árvore Exynos 990 e bootloader

- Kernel Exynos 990: https://github.com/exynos990-mainline/linux
- lk3rd: https://github.com/exynos990-mainline/lk3rd
- uniLoader: https://github.com/ivoszbg/uniLoader

O guia do port registra a cadeia:

```text
Samsung S-Boot (stock)
  └── lk3rd (instalado no início da região boot)
       └── slot boot virtual / imagem Android boot
            └── uniLoader
                 ├── Linux Image
                 └── DTB Exynos990 r8s
```

O S-Boot permanece intacto no procedimento documentado. lk3rd expõe fastboot e permite RAM-boot de uma imagem de teste com `fastboot boot r8s.img`. O guia enfatiza testar por RAM antes de gravar permanentemente.

**Oportunidade para Redox:** manter S-Boot, lk3rd e a embalagem externa Android boot no primeiro experimento. A parte a substituir é o payload que uniLoader carrega e executa, ou o próprio estágio uniLoader caso ele tenha pressupostos específicos de Linux Image.

**Questão crítica ainda não respondida:** uniLoader carrega um kernel Image AArch64 com convenções Linux. Precisamos inspecionar seu código para determinar se ele pode carregar um payload Redox que respeite o mesmo envelope/endereço de entrada, ou se será necessário acrescentar um formato de payload/entry protocol próprio. O fato de o payload ser AArch64 não basta para garantir compatibilidade.

### 2.3 Redox AArch64

- Outline oficial: https://github.com/redox-os/kernel/blob/master/ARM-AARCH64-PORT-OUTLINE.md
- Kernel: https://github.com/redox-os/kernel
- Bootloader: https://github.com/redox-os/bootloader
- Projeto Redox: https://gitlab.redox-os.org/redox-os/redox

O outline AArch64 descreve como objetivo inicial uma shell multiusuário sem interface gráfica, começando por QEMU virt. Ele descreve entry stub A64, configuração inicial de MMU, FDT, GIC, Generic Timer e UART PL011.

**Importante:** no estado do documento consultado, o próprio outline ainda marca a imagem de kernel AArch64 stub como não concluída, assim como o fluxo de boot e a verificação de entrada. Portanto, o port AArch64 do Redox não deve ser tratado como uma base já pronta para o S20 FE. O trabalho de arquitetura precisa ser desenvolvido e validado antes ou em paralelo à integração no silício.

O bootloader Redox contém suporte de plataforma AArch64 UEFI em seu código, mas isso não prova que o kernel Redox AArch64 esteja completo nem que o bootloader seja compatível com o caminho de boot Samsung do r8s.

🌈 ## 3. Princípio de engenharia: Linux como laboratório, Redox como destino

Não queremos executar Redox como processo dentro do Linux, nem transformar o Linux em uma camada obrigatória de compatibilidade. O Linux será usado para descobrir e validar o hardware.

Para cada recurso relevante, extrair fatos independentes do sistema operacional:

- intervalo físico de RAM e regiões reservadas;
- endereços MMIO e tamanhos;
- IDs de interrupção e controlador;
- topologia de CPU e MPIDR;
- frequência/clock e sequências de reset;
- reguladores e dependências de energia;
- endereço e formato do FDT;
- estado dos caches e MMU na transferência de controle;
- firmware carregado por estágios anteriores;
- restrições de DMA/IOMMU;
- consola e meio de recuperação.

O código do driver Linux pode servir como referência de protocolo e sequência, mas não deve ser transplantado como driver Redox. A implementação final precisa respeitar a arquitetura de microkernel, IPC e modelo de drivers do Redox.

🌈 ## 4. Primeiro objetivo técnico: obter controle e imprimir uma mensagem

### Definição de sucesso do primeiro boot

O primeiro marco no hardware é considerado alcançado somente quando:

1. o telefone inicia pelo caminho de teste sem gravar um novo kernel permanentemente;
2. o carregador transfere controle ao entry point Redox AArch64;
3. o código Redox identifica e registra o motivo/plataforma esperada;
4. o kernel consegue escrever uma mensagem determinística em uma saída serial ou canal de debug documentado;
5. o sistema permanece estável em loop controlado ou para em um estado conhecido, sem reinicialização espontânea;
6. o Linux conhecido como funcional continua disponível como imagem de recuperação.

Mensagem ilustrativa:

```text
RedoxPhone / PostLinuxOS
AArch64 early boot
Platform: Samsung Exynos 990 / r8s
FDT: detected
UART: initialized
Redox early entry reached.
```

A mensagem acima é um exemplo do resultado esperado, não uma saída já obtida.

### Por que começar pela saída serial?

A tela AMOLED depende de uma cadeia longa: DPU Exynos, DSIM, D-PHY, painel EA8079, backlight e configuração de energia. A serial é uma superfície de diagnóstico muito menor.

O port Linux já documenta USB gadget ACM serial e ferramentas host para conversar com o sistema. Entretanto, **USB gadget serial do Linux não equivale à UART física de early boot**. Precisamos identificar a UART de debug disponível durante a inicialização, seu controlador, endereço MMIO, clock, pinmux e se o estágio anterior mantém o hardware configurado.

Não presumir PL011. O Exynos usa controladores Samsung/Exynos, e a UART concreta do r8s deve ser identificada no Device Tree e validada com a configuração do bootloader e com a documentação/observação no hardware.

Se a UART física não estiver acessível no primeiro experimento, considerar um marcador alternativo de debug que seja realmente observável e seguro. Não usar a tela como primeira dependência.

🌈 ## 5. O que copiar conceitualmente do port Linux

### 5.1 Cadeia de boot testada

**Reutilizar como referência:**

- S-Boot stock;
- lk3rd;
- fastboot de lk3rd;
- imagem Android boot que já é aceita;
- DTB stock exigido no envelope da imagem;
- fluxo RAM-boot;
- recuperação pelo Download Mode.

**Não assumir:**

- que uniLoader entende ELF;
- que um Redox kernel ELF pode ser passado diretamente como Linux Image;
- que os registradores/caches/MMU estarão no estado que o kernel Redox espera;
- que o endereço de entrada ou o formato do DTB são automaticamente compatíveis.

Primeira tarefa de código: auditar uniLoader e escrever um contrato explícito de handoff: endereço do payload, formato, registradores de entrada, estado de exceção, estado de MMU/caches, localização/alinhamento do FDT e regiões de memória ocupadas.

### 5.2 Device Tree

O Linux usa o Device Tree específico `exynos990-r8s.dtb`. Esse arquivo deve ser a referência inicial para a descrição da plataforma Redox.

Implementar primeiro um parser FDT pequeno, sem alocação dinâmica complexa, capaz de:

- validar magic, tamanho total e offsets;
- percorrer nós e propriedades;
- encontrar `/memory` e `/reserved-memory`;
- encontrar `chosen`, incluindo `stdout-path` quando presente;
- descobrir aliases e nós de UART;
- localizar controlador de interrupção e timers descritos;
- interpretar `reg`, `interrupts`, `status`, `compatible`, `clocks`, `resets` e `regulator-supply` conforme necessário.

Não hardcodear todos os endereços no kernel. Criar uma descrição de plataforma r8s que consuma FDT e tenha fallbacks explícitos apenas para bring-up controlado.

### 5.3 Mapa de memória: lição obrigatória

O port Linux descobriu que uma região de RAM pertencente ao firmware/S2MPU havia sido exposta incorretamente como memória utilizável. Isso provocava travamento de CPU sob carga; a correção foi documentada no patch 0024 e no achado `memory-map-s2mpu-stall.md`.

Para Redox, isso é crítico desde o primeiro mapa físico:

- nunca tratar toda a RAM detectada como livre;
- respeitar `reserved-memory`, carveouts e regiões ocupadas por firmware;
- reservar kernel, stack, FDT, payload, tabelas de páginas e buffers de boot;
- manter regiões desconhecidas reservadas até serem explicadas;
- registrar o mapa efetivo em serial antes de ativar alocador.

Fonte: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/findings/memory-map-s2mpu-stall.md

### 5.4 CPU e estado arquitetural

O Exynos 990 no r8s tem oito núcleos heterogêneos: 4× Cortex-A55, 2× Cortex-A76 e 2× Samsung Mongoose M5. O Linux documenta particularidades de wakeup, ACPM, timers e cpuidle.

Para o primeiro Redox boot, não tentar inicializar todos os núcleos. Começar com um único CPU lógico e manter os demais em estado seguro, conforme o estado de entrada e os mecanismos reais da plataforma. Só avançar para SMP depois que o boot single-core, exceções e interrupções estiverem estáveis.

A implementação deve ler MPIDR e identificar o CPU primário sem presumir que o core ID seja simplesmente um índice linear. A topologia e a afinidade devem vir de informação validada.

### 5.5 GIC e timers

O Exynos 990 usa GICv3, conforme a plataforma Linux. O outline Redox AArch64 menciona GICv2 no alvo QEMU virt, o que é um ponto a revisar: o driver/abstração de interrupções do Redox para o telefone precisará suportar a versão e o modo realmente expostos pelo Exynos, provavelmente GICv3.

Não portar cegamente o código GICv2 do protótipo QEMU. Definir uma interface de controlador de interrupções e implementar backend GICv3 para r8s.

O Exynos também possui MCT (Multi-Core Timer) e Generic Timer arquitetural. O Linux r8s tem achados específicos sobre MCT, Generic Timer, wakeup e estados C2. O primeiro boot não precisa de timer periódico: o timer pode entrar depois da UART. Quando for implementado, distinguir o Generic Timer arquitetural do MCT SoC-specific e verificar frequências e interrupções no FDT.

🌈 ## 6. Arquitetura sugerida para o primeiro protótipo

Separar código genérico AArch64 de código específico r8s:

```text
Redox kernel
├── arch/
│   └── aarch64/
│       ├── entry.S              # vetor/entry e estado inicial
│       ├── boot.rs              # validação do handoff
│       ├── mmu.rs               # tradução e atributos
│       ├── exception.rs         # vetores de exceção
│       └── cpu.rs               # MPIDR e CPU primário
├── platform/
│   ├── qemu-virt/                # desenvolvimento arquitetural
│   └── samsung-r8s/
│       ├── platform.rs
│       ├── fdt.rs
│       ├── memory.rs
│       ├── uart.rs
│       ├── gicv3.rs
│       └── timer.rs
└── boot/
    ├── payload-format.md
    └── handoff-contract.md
```

Esta é uma proposta de organização, não uma afirmação sobre a estrutura atual do repositório upstream Redox. A integração deve respeitar o build system e convenções existentes do Redox, evitando criar uma árvore paralela desnecessária.

### Contrato inicial do entry point

O stub AArch64 deve:

1. entrar em assembly sem depender de stack Rust ainda não configurada;
2. mascarar/normalizar interrupções durante a fase inicial;
3. identificar o nível de exceção e estado de execução;
4. preservar o endereço FDT recebido pelo bootloader;
5. estabelecer stack temporária segura;
6. validar alinhamentos e limites do payload/FDT;
7. estabelecer mapeamento mínimo necessário ou confirmar formalmente o estado herdado;
8. transferir para uma função Rust `unsafe extern "C"` com contrato documentado.

A escolha entre desligar e reconstruir a MMU ou aceitar um estado herdado deve ser baseada no handoff real do uniLoader e em testes. Não desligar caches/MMU às cegas: isso pode invalidar o ambiente de execução, causar corrupção ou perder mapeamentos necessários. O contrato deve dizer exatamente o que o loader entrega.

🌈 ## 7. Sequência incremental de implementação

### Marco 0 — reprodutibilidade e recuperação

- Registrar modelo exato SM-G780F e revisão de firmware/bootloader.
- Fazer backup verificado de boot, recovery e dtbo do próprio aparelho.
- Reproduzir o RAM-boot Linux existente.
- Guardar imagem Linux conhecida como funcional e hashes.
- Documentar porta serial/USB e procedimento de recuperação.
- Não escrever em S-Boot, modem, EFS, PIT, keystore ou partições não necessárias.

**Saída:** baseline Linux reprodutível e procedimento de retorno testado.

### Marco 1 — Redox AArch64 stub em QEMU

- Atualizar o estado real do outline AArch64 do Redox.
- Criar imagem mínima linkável.
- Entry assembly e chamada a Rust.
- Saída PL011 no QEMU virt.
- GDB/QEMU single-step.
- FDT parser mínimo.
- Não tentar userspace ainda.

**Saída:** QEMU imprime a mensagem de early boot do Redox e permanece estável.

### Marco 2 — auditoria do caminho Samsung

- Ler código do lk3rd e uniLoader.
- Identificar como a imagem é localizada, carregada e executada.
- Identificar endereço de entrada e restrições de formato.
- Identificar como o DTB é passado ao kernel e se é o DTB stock, DTB Linux ou ambos.
- Identificar estado de EL, MMU, caches, GIC, timer, CPU secundária e registros de entrada.
- Verificar limites de memória e buffers usados pelo loader.
- Produzir `handoff-contract.md` com evidência de código.

**Saída:** especificação concreta do handoff para o payload Redox.

### Marco 3 — payload Redox compatível com o boot chain

Escolher após a auditoria uma das opções:

**A. Payload com envelope compatível com o loader atual.** Se uniLoader só exigir o formato Linux Image e fizer handoff suficientemente genérico, produzir um payload AArch64 que respeite o envelope e as restrições documentadas, sem fingir ser um kernel Linux em runtime.

**B. Adaptar uniLoader.** Acrescentar um modo Redox explícito, com formato e protocolo de entrada próprios. Preferível a depender de comportamento acidental ou hacks silenciosos.

**C. Estágio de carregamento independente.** Se a cadeia atual for rígida demais, criar um estágio de teste que seja carregado pelo mecanismo suportado e transfira controle ao Redox. Isso é uma etapa mais invasiva e deve ser justificada por evidência.

**Saída:** imagem de teste Redox empacotada no envelope aceito pelo fluxo lk3rd/fastboot, sem escrita permanente.

### Marco 4 — primeiro boot físico: UART e FDT

- RAM-boot da imagem experimental.
- Capturar saída serial desde o primeiro byte.
- Imprimir marcador de entrada antes de inicializar Rust.
- Validar FDT e imprimir tamanho, versão e endereço.
- Identificar nó de UART e comparar com o console usado pelo Linux/bootloader.
- Inicializar UART de debug com clock/pinmux corretos, se necessário.
- Imprimir mapa de memória conservador.
- Parar em loop seguro se alguma validação falhar.

**Saída:** mensagem RedoxPhone/PostLinuxOS no S20 FE e evidência reproduzível do entry point.

### Marco 5 — base mínima de kernel

Somente depois do marco 4:

- vetores de exceção e tratamento de synchronous abort;
- MMU própria com tabelas de páginas e atributos corretos;
- alocador físico limitado a RAM comprovadamente livre;
- GICv3;
- Generic Timer;
- SMP, começando com inicialização controlada de secundárias;
- console de diagnóstico estável.

**Saída:** kernel mínimo estável, com exceções, memória e interrupções controladas.

### Marco 6 — primeiro userspace Redox

- implementar os requisitos de arquitetura que o kernel Redox precisa para iniciar;
- mapear e validar armazenamento UFS somente quando houver driver nativo;
- trazer os componentes mínimos do userspace;
- definir init e console;
- executar shell não gráfico.

**Saída:** console/shell Redox no aparelho. A tela, Wi-Fi, áudio e modem permanecem marcos posteriores.

🌈 ## 8. Riscos técnicos e decisões em aberto

| Questão | Risco | Como resolver |
|---|---|---|
| uniLoader aceita payload Redox? | Alto | Auditar loader e provar em QEMU/teste RAM antes de tocar em flash |
| Estado de EL/MMU/cache no handoff | Alto | Instrumentar/documentar registradores e contratos do loader |
| UART acessível no early boot | Alto | Identificar nó DTS, controlador, clocks, pinmux e validar no hardware |
| FDT stock versus DTB Exynos Linux | Alto | Descobrir exatamente qual DTB é passado e se contém os nós necessários |
| RAM reservada/firmware/S2MPU | Alto | Reproduzir mapa e manter regiões desconhecidas reservadas |
| GICv3 versus abstração GICv2 inicial | Alto | Projetar backend GICv3 específico |
| SMP e topologia heterogênea | Médio/alto | Single-core primeiro; MPIDR/topologia validados |
| UFS sem Linux | Alto, mas não bloqueia early boot | Adiar até UART, MMU, memória e interrupções estarem estáveis |
| Display sem Linux | Alto, mas não bloqueia early boot | Adiar; serial primeiro |
| Firmware proprietário | Variável | Inventariar proveniência, licença e necessidade; não incluir blobs no repo sem autorização |

### Bootloader e segurança

- Não substituir S-Boot.
- Não gravar uma imagem experimental permanentemente no primeiro ciclo.
- Preferir `fastboot boot` com lk3rd para RAM-boot.
- Manter imagem Linux funcional e backups verificados.
- Não tocar em modem, EFS/sec_efs, PIT, keystore, param, vbmeta ou partições não necessárias.
- Reconhecer que desbloqueio e uso de bootloader não oficial podem apagar dados, acionar Knox e causar brick.
- Toda alteração futura em uniLoader deve ter caminho de fallback.

🌈 ## 9. Critérios objetivos de conclusão

| Marco | Critério de aceite |
|---|---|
| QEMU early boot | Stub AArch64 Redox imprime mensagem por PL011 e pode ser depurado via GDB |
| Loader auditado | Contrato de handoff documentado com referências a código |
| Payload empacotado | Loader aceita e transfere controle à imagem de teste sem modificar permanentemente o boot |
| Primeiro boot no aparelho | Mensagem Redox capturada em console de debug real |
| FDT | Cabeçalho e nós essenciais validados sem acesso fora dos limites |
| Memória | Mapa conservador, sem alocar regiões reservadas/firmware |
| Exceções | Falhas síncronas capturadas e reportadas, sem reset silencioso |
| GIC/timer | Interrupção e tick de teste funcionam de forma reproduzível |
| Shell | Userspace mínimo Redox inicia no aparelho |

Nenhum marco deve ser marcado como concluído apenas porque compilou. É necessário log, teste e evidência do ambiente correspondente.

🌈 ## 10. Repositórios e documentação de referência

### Hardware / Linux

- Mainline Linux r8s: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux
- Exynos 990 mainline: https://github.com/exynos990-mainline/linux
- lk3rd: https://github.com/exynos990-mainline/lk3rd
- uniLoader: https://github.com/ivoszbg/uniLoader
- Linux arm64 boot protocol: https://docs.kernel.org/arch/arm64/booting.html
- Devicetree Specification: https://devicetree.org/

### Redox

- AArch64 port outline: https://github.com/redox-os/kernel/blob/master/ARM-AARCH64-PORT-OUTLINE.md
- Redox kernel: https://github.com/redox-os/kernel
- Redox bootloader: https://github.com/redox-os/bootloader
- Redox project: https://gitlab.redox-os.org/redox-os/redox

### Hardware architecture

- Arm Architecture Reference Manual: https://developer.arm.com/documentation/ddi0487/latest
- Arm Generic Interrupt Controller: https://developer.arm.com/documentation/ihi0069/latest
- Flattened Device Tree: https://devicetree.org/specifications/

🌈 ## 11. Conclusão

O trabalho Linux do Exynos 990 reduz significativamente o desconhecido: já existe uma cadeia de boot funcional, um Device Tree real, um mapa de memória estudado, drivers que demonstram como o SoC se comporta e ferramentas de recuperação. Isso torna o S20 FE um alvo plausível para um bring-up Redox incremental.

A primeira meta não deve ser "Redox funcionando no celular" em sentido amplo. Deve ser muito mais estreita e verificável:

**S-Boot → lk3rd → imagem de teste → loader auditado → entry AArch64 Redox → FDT validado → mensagem na UART.**

Depois disso, MMU, memória, GICv3, Generic Timer, SMP, UFS e userspace podem avançar um por vez.

O Linux é o mapa de engenharia do hardware. O Redox precisa conquistar o controle da máquina por conta própria.

---

**Estado deste documento:** estudo e plano de implementação. Nenhum payload Redox foi ainda confirmado bootando no SM-G780F. As etapas descritas são propostas; os resultados do Linux citados são os documentados pelo projeto Exynos consultado.


🌈 ## 12. Arquitetura upstream e empacotamento RedoxPhone

A divisão de responsabilidades entre os repositórios oficiais do Redox e o RedoxPhone, incluindo mudanças propostas no kernel, bootloader e base, estrutura de diretórios, bootstrap, empacotamento, política de patches e fases por repositório, foi detalhada em um documento complementar:

- [Arquitetura: Redox upstream vs. RedoxPhone](redox-upstream-vs-redoxphone-architecture.md)

Esse documento é uma proposta de arquitetura, não uma descrição de implementações já existentes.
