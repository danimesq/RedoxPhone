🌈 # Estudo comparativo: portar o trabalho Snapdragon do Galaxy S20 FE para o Exynos

**Projeto:** RedoxPhone / PostLinuxOS  
**Alvo:** Samsung Galaxy S20 FE Exynos 990 (SM-G780F, `r8s`)  
**Referência:** Samsung Galaxy S20 FE Snapdragon 865 (SM-G781x, `r8q`)  
**Data da análise:** 2026-12-16  
**Escopo:** identificar o que o port Exynos já resolveu e que pode orientar, acelerar ou ser reaproveitado no port Snapdragon ao migrá-lo para Exynos.

> **Conclusão executiva:** os dois aparelhos compartilham mais que o nome comercial: ambos usam o periférico Wi-Fi/Bluetooth Qualcomm QCA6390, e há indícios de sobreposição em componentes auxiliares como MAX77705 e touchscreen Zinitix ZT7650. Entretanto, os SoCs, controladores de display, GPUs, áudio, gerenciamento de energia, Device Trees e cadeias de boot são diferentes. A estratégia correta é portar conhecimento, protocolos e componentes comprovadamente comuns, não transplantar patches inteiros sem validação.

🌈 ## 1. Fontes primárias examinadas

### Port Exynos 990 — SM-G780F / r8s

- Repositório: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux
- README: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/README.md
- Estado do hardware: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/STATUS.md
- Instruções de build: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/BUILDING.md
- Patches do kernel: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/tree/main/kernel/patches
- Device Tree e configuração: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/tree/main/kernel
- Achados técnicos: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/tree/main/docs/findings

O port Exynos documenta Linux 6.12 sobre a árvore `exynos990-mainline/linux`, branch `exynos990-fu`, com uma série de 24 patches e configuração própria. A base de kernel registrada no guia de build é o commit `75138397b8f856193bf344a21a1e1e98179f0901`.

### Port Snapdragon 865 — SM-G781x / r8q

- Repositório: https://github.com/ben443/r8q-linux
- README: https://github.com/ben443/r8q-linux/blob/main/README.md
- Instalação: https://github.com/ben443/r8q-linux/blob/main/INSTALLATION.md
- Pré-requisitos: https://github.com/ben443/r8q-linux/blob/main/PREREQUISITES.md
- Device Trees: https://github.com/ben443/r8q-linux/tree/main/dts
- Patches: https://github.com/ben443/r8q-linux/tree/main/patches
- Rootfs: https://github.com/ben443/r8q-linux/tree/main/rootfs

O port Snapdragon usa Linux mainline, atualmente documentado como 7.1.2, e Mu-Silicium UEFI. O README descreve Kali Linux ARM64 e KDE Plasma Mobile/GNOME. Seu Device Tree é baseado em SM8250/Kona, não em Exynos.

### Referências complementares

- Exynos 990 no Galaxy S20 Ultra: https://github.com/Bentlybro/z3s-mainline-linux
- Árvore Exynos 990: https://github.com/exynos990-mainline/linux
- Bootloader/UEFI Snapdragon: https://github.com/Project-Silicium/Mu-Silicium
- Firmware Linux: https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git

🌈 ## 2. Matriz de compatibilidade: o que o Exynos pode ensinar ao Snapdragon

| Subsistema | Exynos r8s | Snapdragon r8q | Potencial de reaproveitamento |
|---|---|---|---|
| QCA6390 Wi-Fi | PCIe + ath11k, funcional | PCIe + ath11k, funcional | **Alto** para protocolo/driver e firmware; DT, rails, GPIOs e MHI precisam ser comparados |
| QCA6390 Bluetooth | UART/serdev; firmware ainda desincroniza | Roadmap pendente | **Alto, mas experimental**: investigação de protocolo QCA6390 e sequenciamento; validar pinagem, clocks e baud rate |
| Touchscreen Zinitix ZT7650 | Funcional, 10 contatos | Patch próprio para ZT7650; variante documentada | **Alto se o painel/controlador instalado for o mesmo**; validar protocolo, IRQ, reset, alimentação e coordenadas |
| MAX77705 | Charger funcional; fuel gauge parcial | Patch para aceitar revisão PASS2 | **Médio/alto** para driver MFD/charger e diagnóstico; revisão de silício e DT devem ser verificadas |
| UFS | UFS funcional | UFS funcional | **Médio**: sequência genérica de armazenamento e diagnóstico; controlador, PHY, clocks, reguladores e DT são SoC-specific |
| Display | DPU Exynos nativo DRM/KMS, EA8079, 60/120 Hz | simpledrm sobre framebuffer inicializado por UEFI; sem driver de painel completo | **Baixo para driver**; alto apenas para lições de userspace, DRM/KMS e integração de painel |
| GPU | Mali-G77, Panfrost/PanVK | Adreno 650, freedreno/Turnip | **Nenhum reaproveitamento de driver**; práticas de diagnóstico, benchmarking e integração Mesa podem ser compartilhadas |
| CPU/DVFS/idle | ACPM, A55/A76/Mongoose, peculiaridades Exynos | Qualcomm Kryo/PSCI/firmware Qualcomm | **Baixo**; metodologia de depuração é reaproveitável, implementação não |
| Áudio | ABOX/DSP Exynos sem driver mainline | LPASS/WCD938x/SoundWire | **Muito baixo**; arquiteturas e codecs distintos |
| Câmeras | Não iniciadas no status consultado | HI847 e suporte de câmera documentados em patch | **Baixo**; sensor, CSI, ISP, clocks e pipeline devem ser identificados por variante |
| Boot | S-Boot → lk3rd → uniLoader → kernel | Download mode → Mu-Silicium UEFI → EFI-stub kernel | **Baixo**; a arquitetura de boot não é intercambiável |
| Rootfs / userspace | Debian arm64 + systemd + Pegasus | Kali ARM64 + systemd + Plasma Mobile/GNOME | **Alto** para pacotes, serviços e experiência móvel, com adaptação de distribuição |

🌈 ## 3. O melhor candidato: QCA6390 compartilhado

Esta é a descoberta mais promissora para a migração.

Os dois READMEs identificam o QCA6390 como o dispositivo Wi-Fi. No Exynos, ele está ligado por PCIe e usa `ath11k`; o README Snapdragon também documenta QCA6390 por PCIe, `ath11k_pci` e MHI. Portanto, o trabalho Exynos pode servir como referência direta para o port Snapdragon e vice-versa no nível do driver e do protocolo.

### 3.1 Wi-Fi

No Exynos, o README registra:

- QCA6390 conectado por PCIe;
- driver `ath11k`;
- firmware em `linux-firmware/ath11k/QCA6390/hw2.0/`;
- nós Device Tree de power sequencing (`qca6390-pmu`), PCIe/PHY e endpoint;
- rails de alimentação e sinais WLAN_EN/BT_EN;
- dependências MHI/QRTR.

No Snapdragon, o README registra a mesma família de chip, `ath11k_pci`, MHI e QRTR, com nós em `dts/sm8250-samsung-common.dtsi` e `dts/sm8250-samsung-r8q.dts`.

**O que aproveitar:** a configuração do driver, nomes/estrutura do firmware, requisitos de MHI/QRTR, etapas de diagnóstico e o modelo de power sequencing.

**O que não copiar cegamente:** GPIOs, reguladores, tensões, clocks, reset, pinctrl, controlador PCIe, PHY, endereço do endpoint e propriedades de interrupção. Esses valores pertencem à placa e ao SoC.

Fontes:
- Exynos README: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux#what-works
- Snapdragon README: https://github.com/ben443/r8q-linux#what-works-today
- Snapdragon DTS: https://github.com/ben443/r8q-linux/tree/main/dts

### 3.2 Bluetooth: patches Exynos são uma pista concreta, não uma solução pronta

Os patches Exynos 0021 e 0022 alteram `btqca.c` e `hci_qca.c` para investigar o QCA6390 deste aparelho:

- respostas TLV com formato diferente do esperado pelo driver;
- evento vendor-specific versus Command Complete;
- tamanho e conteúdo da resposta de download;
- atraso após BT_EN;
- possibilidade de ajustar baud rate de inicialização e operação.

A própria mensagem do patch 0021 diz que, após receber 8.772 bytes em 974 eventos, o firmware ainda desincroniza em `unexpected event for opcode 0xfc00`. O patch 0022 refina a interpretação de respostas Command Complete e resultados TLV.

**Conclusão:** esses patches são extremamente valiosos como evidência de protocolo do QCA6390, mas não devem ser descritos como Bluetooth funcional no Exynos. O STATUS do Exynos ainda marca Bluetooth como não funcional. O port Snapdragon pode testar as mesmas hipóteses, mas deve capturar suas próprias respostas HCI e verificar a versão do controlador.

Também é necessário comparar a interface física e a sequência de energia. O Wi-Fi do QCA6390 usa PCIe; o Bluetooth normalmente usa UART/serdev. A existência do mesmo chip não garante que os dois aparelhos usem a mesma UART, clock, baud rate ou GPIO.

Fontes:
- Patch 0021: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/kernel/patches/0021-btqca-QCA6390-in-this-handset-answers-TLV-segments-i.patch
- Patch 0022: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/kernel/patches/0022-Bluetooth-btqca-check-QCA6390-Command-Complete-downl.patch
- Estado Exynos: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/STATUS.md

🌈 ## 4. Touchscreen: Zinitix ZT7650 merece comparação de código

O Exynos STATUS registra Zinitix ZT7650 funcional, com 10 contatos. O port Snapdragon inclui um patch específico `0007-r8q-input-zinitix-zt7650.patch` e documenta suporte a uma variante ZT7650.

Isso sugere uma oportunidade de reaproveitamento de conhecimento do protocolo, não necessariamente do arquivo inteiro.

Comparar:

1. sequência de identificação e reset;
2. comandos de configuração e ativação de point mode;
3. endereços de registradores e FIFO de eventos;
4. formato de cada contato, empacotamento de coordenadas e número máximo de pontos;
5. polaridade e tipo de IRQ;
6. GPIO de reset, alimentação e reguladores;
7. rotação, resolução e transformação de coordenadas.

O README Snapdragon descreve diferenças de protocolo da ZT7650 em relação aos drivers Zinitix upstream: comandos vendor específicos, pontos em `0x0200`, eventos de 16 bytes por contato, coordenadas de 12 bits e point mode igual a zero. Isso é uma hipótese concreta para confrontar com a implementação Exynos.

**Próxima ação:** descobrir se o driver Exynos usa o mesmo protocolo ou se a versão do controlador/painel é diferente. Se for o mesmo silício e protocolo, podemos extrair uma implementação comum e manter Device Tree e alimentação específicos por placa.

Fonte:
- Patch Snapdragon: https://github.com/ben443/r8q-linux/blob/main/patches/0007-r8q-input-zinitix-zt7650.patch
- Estado Exynos: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/STATUS.md

🌈 ## 5. MAX77705: outra oportunidade real de convergência

O port Snapdragon possui o patch `0005-r8q-mfd-max77705-accept-pass2.patch`, que permite ao driver MFD aceitar a revisão PASS2 do MAX77705. O guia Exynos descreve suporte funcional ao carregador MAX77705 e ao fuel gauge, embora com telemetria intermitente.

A implementação Exynos pode ajudar a entender:

- organização MFD e subdispositivos;
- fuel gauge;
- charger;
- propriedades de bateria;
- dependências I²C e inicialização.

Mas é obrigatório identificar a revisão do componente em cada unidade. A mudança Snapdragon foi motivada por PASS2 e não deve ser aplicada genericamente a todas as placas. Também não se deve assumir que os dois aparelhos usam exatamente a mesma configuração de PMIC, MUIC, IRQ, rails ou endereço I²C.

Fonte:
- Patch Snapdragon: https://github.com/ben443/r8q-linux/blob/main/patches/0005-r8q-mfd-max77705-accept-pass2.patch
- Guia Exynos: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/STATUS.md

🌈 ## 6. O que o Exynos ensina mesmo quando o hardware é diferente

Algumas das melhores contribuições do port Exynos são métodos de engenharia que podem ser aplicados ao Snapdragon.

### 6.1 Device Tree e mapa de memória

O Exynos encontrou um travamento de CPU causado por uma região de RAM reservada ao firmware/S2MPU que havia sido exposta incorretamente como RAM utilizável. A correção moveu o início de um banco de memória e excluiu 9 MB.

A lição para o Snapdragon é auditar cada banco de RAM contra todas as regiões reservadas, carveouts, firmware e tabelas de proteção. Não copiar os endereços Exynos: repetir o método com o mapa SM8250/r8q.

Fonte: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/findings/memory-map-s2mpu-stall.md

### 6.2 Coerência DMA da GPU

O Exynos descobriu que o Mali-G77 precisava de `dma-coherent` no Device Tree para evitar atributos de memória incompatíveis entre CPU e GPU. A evidência foi obtida com testes repetidos em diferentes clusters de CPU.

O Snapdragon usa Adreno 650, portanto a propriedade e a solução não são transferíveis. O método de investigação, entretanto, é: validar coerência DMA, IOMMU, mapeamentos de buffer e atributos de memória, sem assumir que o firmware ou o driver está correto.

Fonte: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/findings/gpu-io-coherency.md

### 6.3 CPU idle, wakeup e interrupções

O Exynos documentou problemas complexos com registradores compartilhados de wakeup, serialização de read-modify-write, Generic Timer/MCT, MPIDR hash e estados C2 assimétricos.

O Snapdragon possui outra implementação de PMU/PSCI e clusters. Ainda assim, o roteiro de investigação é valioso: testar cada CPU, verificar afinidade de interrupções, estados de idle individualmente e em concorrência, timer broadcast e recuperação após power collapse.

Fonte: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/findings/cpu-idle-and-wake.md

### 6.4 Diagnóstico por etapas

O Exynos usa módulos de diagnóstico, breadcrumbs por CPU, traces, testes de stress e ferramentas específicas para PMU, memória e GPU. Essa disciplina deve ser preservada no port Snapdragon: todo problema de hardware deve ter logs reproduzíveis, hipótese explícita, teste de confirmação e registro do estado antes/depois.

Fonte: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/tree/main/modules

🌈 ## 7. O que NÃO deve ser portado do Exynos para o Snapdragon

Estes componentes são arquiteturalmente específicos e devem permanecer implementações separadas:

- **Mali-G77/Panfrost/PanVK:** o Snapdragon usa Adreno 650/Freedreno/Turnip. Nenhum driver de GPU deve ser transplantado.
- **Exynos DPU/DSIM/EA8079:** o Snapdragon atual mantém framebuffer de firmware com simpledrm; o controlador de display é diferente.
- **ACPM, DVFS e CPU wake Exynos:** não equivalem ao gerenciamento Qualcomm.
- **ABOX/DSP:** o áudio Snapdragon usa LPASS/WCD938x/SoundWire; não é o mesmo caminho.
- **Boot S-Boot/lk3rd/uniLoader:** o r8q usa Mu-Silicium UEFI. Não misturar imagens, offsets ou DTBs.
- **Device Tree completo:** nenhum DTS r8s deve ser usado como DTS r8q, nem o inverso.
- **Câmeras:** sensor, ISP, CSI, reguladores, clocks e firmware devem ser inventariados individualmente.

🌈 ## 8. Plano recomendado para a migração Snapdragon → Exynos

A meta é obter no SM-G780F um ambiente móvel baseado no trabalho do port Snapdragon, aproveitando o que já funciona no Exynos. Isso não significa que a base do kernel Snapdragon será convertida integralmente em Exynos: o kernel Exynos deve continuar baseado na árvore Exynos 990, enquanto os componentes portáveis são selecionados e integrados.

### Etapa 1 — congelar e inventariar as bases

- Registrar commit SHA e branch de cada repositório.
- Registrar versões de kernel e Mesa.
- Extrair lista completa de patches, arquivos DTS, firmware exigido e serviços.
- Mapear cada funcionalidade para o subsistema Linux correspondente.
- Identificar a licença de cada componente antes de copiar código.

### Etapa 2 — comparar os componentes compartilhados

Prioridade sugerida:

1. QCA6390 Wi-Fi: DT, power sequencing, firmware, ath11k, PCIe, MHI/QRTR.
2. QCA6390 Bluetooth: UART/serdev, BT_EN, clocks, baud rate, firmware TLV e eventos HCI.
3. Zinitix ZT7650: protocolo de toque e driver.
4. MAX77705: MFD, charger, fuel gauge e revisão de silício.
5. UFS: configuração de boot e armazenamento, mantendo o controlador Exynos.
6. Rootfs e ambiente móvel: systemd, NetworkManager, Plasma Mobile, GNOME, serviços e integração de tela/touch.

### Etapa 3 — integrar no alvo correto

- Manter a árvore Exynos 990 como base do kernel do SM-G780F.
- Manter o DTS r8s e os patches específicos do Exynos.
- Portar apenas mudanças de driver/protocolo que tenham evidência de aplicabilidade.
- Adaptar serviços e configurações de userspace sem carregar pressupostos do Snapdragon.
- Usar o display DRM/KMS nativo do Exynos e a GPU Mali-G77.
- Não substituir o bootloader funcional do Exynos pelo Mu-Silicium do r8q sem um projeto separado de bring-up.

### Etapa 4 — validar por subsistema

Cada item deve registrar:

- hardware/revisão identificados;
- patch ou commit de origem;
- alterações necessárias;
- evidência de build;
- evidência de boot;
- logs de funcionamento;
- testes de estabilidade;
- regressões e limitações conhecidas.

### Etapa 5 — preservar a ponte futura para Redox

Documentar separadamente os fatos de hardware que não dependem do Linux:

- endereços e intervalos de MMIO;
- IRQs e controladores;
- sequências de power-on/reset;
- clocks e reguladores;
- DMA/IOMMU e coerência;
- formatos de eventos e protocolos;
- firmware necessário e origem;
- limitações de boot e memória.

Esses registros poderão orientar drivers nativos Redox posteriormente, sem tornar o PostLinuxOS dependente de drivers Linux.

🌈 ## 9. Riscos, limites e questões ainda abertas

1. **Mesmo nome de periférico não garante revisão idêntica.** QCA6390, MAX77705 e ZT7650 devem ser identificados por resposta de hardware, revisão e configuração de placa.
2. **O estado dos projetos muda.** Os estados descritos aqui são os registrados nos documentos consultados em 2026-12-16; devem ser reconfirmados antes de cada integração.
3. **Bluetooth Exynos ainda não está concluído.** Os patches 0021/0022 são investigação parcial e não evidência de funcionalidade completa.
4. **A versão do kernel diverge.** Exynos documenta base 6.12; Snapdragon documenta 7.1.2. Um patch pode precisar de adaptação por API, contexto e mudanças upstream.
5. **Firmware proprietário não está incluído.** Ambos os projetos dependem, em diferentes partes, de firmware extraído do próprio aparelho ou distribuído separadamente.
6. **Licenças e proveniência devem ser preservadas.** A série Exynos declara GPL-2.0-only para o trabalho principal; cada patch, driver e componente deve manter seus avisos e licenças originais.

🌈 ## 10. Resultado esperado

O resultado desta pesquisa não é uma promessa de que o port Snapdragon possa ser convertido diretamente em Exynos. É um mapa de convergência:

- **Reaproveitamento mais promissor:** QCA6390 Wi-Fi/Bluetooth, ZT7650 e MAX77705, sujeitos à verificação de revisão e integração elétrica.
- **Reaproveitamento de userspace:** systemd, rede, Plasma Mobile/GNOME, serviços e ferramentas de diagnóstico.
- **Reaproveitamento metodológico:** investigação de Device Tree, memória reservada, DMA, CPU idle, power sequencing e testes de estabilidade.
- **Não reaproveitar diretamente:** GPU, DPU, áudio, gerenciamento de CPU, Device Tree completo e cadeia de boot.

A estratégia recomendada é construir um **port Exynos nativo com seleção criteriosa de componentes e conhecimento do r8q**, não uma conversão cega do kernel Snapdragon. Essa abordagem reduz retrabalho agora e preserva documentação útil para a futura implementação de drivers no Redox.

🌈 ## Apêndice A — arquivos prioritários para uma próxima auditoria aprofundada

**Exynos r8s**
- `kernel/patches/0021-*` e `0022-*`: protocolo QCA6390 Bluetooth.
- `kernel/patches/0005-*`: display, USB-C, touch e drivers de plataforma.
- `kernel/patches/0006-*` e `0007-*`: coerência DMA/Panfrost.
- `kernel/patches/0013-*` a `0019-*`: wakeup, timers, MPIDR e cpuidle.
- `kernel/patches/0024-*`: mapa de memória.
- `kernel/config/r8s.config`: configuração do kernel.
- `docs/STATUS.md`, `docs/BUILDING.md` e `docs/findings/*`.

**Snapdragon r8q**
- `dts/sm8250-samsung-common.dtsi` e `dts/sm8250-samsung-r8q.dts`.
- `patches/0005-r8q-mfd-max77705-accept-pass2.patch`.
- `patches/0007-r8q-input-zinitix-zt7650.patch`.
- `patches/0008-r8q-media-hi847-dt-support.patch`.
- `rootfs/`: serviços, configuração de desktop, rede e integração.
- `INSTALLATION.md` e `PREREQUISITES.md`.

🌈 ## Apêndice B — referências upstream

- Linux: https://github.com/torvalds/linux
- Exynos 990 mainline: https://github.com/exynos990-mainline/linux
- Mesa: https://gitlab.freedesktop.org/mesa/mesa
- linux-firmware: https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git
- postmarketOS: https://github.com/postmarketOS
- Mu-Silicium: https://github.com/Project-Silicium/Mu-Silicium

---

**Nota de proveniência:** este documento compara a documentação, os patches e os arquivos públicos dos repositórios indicados. Não afirma que os patches foram compilados ou testados em ambos os aparelhos. Toda transferência proposta permanece classificada como hipótese até ser validada no hardware SM-G780F.
