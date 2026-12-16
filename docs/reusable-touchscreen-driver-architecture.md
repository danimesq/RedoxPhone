🌈 # Touchscreen no Redox: driver básico e arquitetura reutilizável

**Projeto:** RedoxPhone / PostLinuxOS  
**Objetivo:** definir uma arquitetura de touchscreen que possa servir ao Galaxy S20 FE, a placas Raspberry Pi e a outros dispositivos ARM64 sem acoplar o Redox a um fabricante ou modelo.  
**Status:** proposta de engenharia. Não há driver touchscreen Redox implementado por este documento.

🌈 ## 1. Resposta curta: qual é o approach correto?

Sim: separar o driver do controlador físico de uma camada comum de eventos de entrada é a abordagem correta e combina com a arquitetura do Redox.

Mas não devemos construir um "driver universal de touchscreen" que tente falar com todo hardware. A arquitetura reutilizável deve ter três fronteiras:

1. **Transporte e barramento:** I²C, SPI, USB HID, HID-over-I²C ou outro barramento.
2. **Driver do controlador:** conhece os registradores, comandos, firmware, interrupções e formato de relatório de um chip ou família compatível.
3. **Camada comum de input:** converte relatórios do controlador em eventos normalizados de toque, que podem ser consumidos por inputd e Orbital.

A parte reutilizável é principalmente a terceira camada, mais bibliotecas pequenas para operações comuns. Cada controlador ainda precisa de seu próprio protocolo quando os formatos forem diferentes.

Essa separação está alinhada ao desenho publicado do Redox: drivers são processos de userspace, usam schemes/IPC e recebem recursos como interrupções através das interfaces do sistema. O projeto já possui inputd, que multiplexa entrada de drivers para Orbital. Portanto, a proposta deve estender esse desenho, não introduzir um subsistema monolítico de touchscreen no kernel.

🌈 ## 2. O que já existe no Redox e o que isso sugere

A organização atual do projeto coloca os componentes essenciais e os drivers em **Redox Base (`/base`)**. O README do repositório principal do Redox também identifica Base como o componente que reúne "essential system components and drivers". Portanto, a árvore `/base` é o ponto de partida para localizar e estudar a implementação vigente, incluindo a integração de input.

O antigo repositório `redox-os/drivers` no GitHub é um espelho histórico e foi arquivado em 28 de abril de 2026. Ele pode ajudar a entender código legado e a proveniência de implementações antigas, mas **não representa a organização atual do código-fonte** e não deve ser indicado como destino de contribuição.

A proposta continua sendo reutilizar o pipeline de input existente, mas a auditoria deve começar pela árvore atual de `/base`: localizar ali o produtor/multiplexador de input, conferir a API vigente e seguir as dependências e convenções atuais do build system. Não presumir que nomes, caminhos ou APIs do espelho antigo continuem válidos.

🌈 ## 3. Arquitetura proposta

```text
Touchscreen hardware
    |
    +-- I2C / SPI / USB HID / HID-over-I2C
    |
Bus controller driver
    |  I2C controller, SPI controller, USB host/HID transport
    v
Touch controller driver
    |  chip-specific commands, IRQ, report decoding
    v
Common touchscreen/input library
    |  normalized contacts, coordinates, pressure, frame boundaries
    v
inputd producer
    |  existing Redox input event path
    v
Orbital / applications
       pointer, gestures, multi-touch, UI interaction
```

O controlador de barramento e o touchscreen são componentes diferentes. Um driver Zinitix não deve precisar implementar o controlador I²C Exynos; deve consumir a interface I²C fornecida pelo sistema. Da mesma forma, um driver FT5406 em uma Raspberry Pi não deve precisar conhecer o controlador I²C Broadcom.

### 3.1 Camada de transporte

Fornece operações de barramento e acesso a interrupções:

- transações I²C com leitura/escrita e mensagens combinadas;
- transferências SPI quando o controlador utilizar SPI;
- transporte HID para dispositivos USB ou HID-over-I²C;
- GPIO de interrupção, reset e enable;
- alimentação/reguladores e clocks quando forem necessários e estiverem disponíveis.

Essas interfaces devem ser fornecidas por drivers de barramento e recursos de plataforma. Não duplicar MMIO, DMA ou lógica de controlador I²C dentro de cada driver de touchscreen.

### 3.2 Driver do controlador

É específico do chip ou de uma família comprovadamente compatível. Responsabilidades:

- detectar identidade e revisão do chip;
- executar sequência de inicialização documentada;
- configurar modo de relatório e quantidade de contatos;
- aguardar interrupção ou usar polling somente quando necessário;
- ler e validar o relatório;
- decodificar IDs de contato, coordenadas e estados;
- detectar checksum inválido, pacote truncado e falha de comunicação;
- liberar todos os contatos ativos quando o dispositivo for reiniciado ou desconectado.

O driver não deve decidir a orientação global do display nem implementar gestos de interface.

### 3.3 Biblioteca comum de touchscreen

Uma biblioteca pequena e independente do hardware deve normalizar os dados:

- contato identificado por um ID estável durante sua vida;
- coordenadas absolutas X/Y;
- estado: down, move ou up;
- pressão, se o dispositivo fornecer esse dado;
- tamanho/área, se existir e for confiável;
- timestamp ou sequência de frame, se disponível;
- limites e capacidades declaradas do dispositivo;
- fim de frame para agrupar contatos pertencentes à mesma amostra.

Não inventar pressão ou área quando o controlador não fornece esses valores. Não reutilizar IDs de contatos ativos. Tratar perda de pacote e reset para evitar dedos "presos" na tela.

### 3.4 Integração com inputd e Orbital

O driver publica os eventos normalizados através da infraestrutura de input já existente. inputd continua responsável pela multiplexação e entrega aos consumidores.

Antes de adicionar novos tipos de evento, verificar se `orbclient::Event` e o protocolo atual de input representam adequadamente:

- toque absoluto;
- press/release;
- múltiplos contatos simultâneos;
- identificação de cada contato;
- fim de frame;
- cancelamento/reset.

Se a API atual só representar mouse/pointer de forma suficiente para um toque básico, o primeiro MVP pode adaptar um contato para pointer events. Para multitouch real, deve-se propor uma extensão compatível e versionada do protocolo de eventos, em vez de esconder vários dedos como cliques de mouse.

Orbital ou uma camada de input de userspace pode transformar eventos de contato em pointer, gestos e interação de interface. O driver do chip não deve conhecer widgets, janelas ou aplicações.

🌈 ## 4. Um protocolo comum de eventos

O protocolo comum deve ser independente do transporte e do fabricante. Conceitualmente, um frame pode conter:

```text
TouchFrame {
    device_id
    sequence
    timestamp
    contacts[]
}

TouchContact {
    contact_id
    phase: Down | Move | Up | Cancel
    x
    y
    pressure?
    major_axis?
}
```

Isso é um modelo conceitual, não uma ABI implementada. A representação final deve seguir os tipos, alinhamento, serialização e convenções já usados pelo Redox.

A camada de input deve também descrever as propriedades do dispositivo:

- largura e altura lógicas do espaço de coordenadas;
- resolução máxima nativa;
- número máximo de contatos;
- orientação inicial;
- inversão dos eixos;
- troca X/Y;
- matriz de transformação ou calibração;
- associação com o display correspondente.

### 4.1 Coordenadas e rotação

O driver deve publicar coordenadas nativas do controlador. A transformação para coordenadas da tela deve ficar em uma camada de política/configuração de display/input.

Isso evita que o driver Zinitix tenha de conhecer a rotação do painel Samsung e permite que o mesmo controlador seja usado em outro equipamento com orientação diferente.

A transformação deve cobrir:

- escala da resolução nativa para a resolução lógica;
- rotação de 0°, 90°, 180° ou 270°;
- inversão horizontal/vertical;
- offsets e calibração quando necessários;
- associação entre touchscreen e display, especialmente em sistemas com mais de uma tela.

🌈 ## 5. O que significa "driver básico"

O MVP deve ser deliberadamente pequeno.

### MVP 0: prova de pipeline

- criar um produtor de eventos de teste;
- injetar coordenadas artificiais no caminho inputd;
- confirmar que Orbital recebe e interpreta os eventos;
- testar press, move, release e cancel;
- testar limites, eventos duplicados e fila cheia.

Esse teste não exige hardware e isola o protocolo comum.

### MVP 1: single-touch absoluto

- suportar um controlador conhecido;
- detectar e inicializar o chip;
- ler interrupções e relatórios;
- decodificar um contato;
- publicar X/Y e down/move/up;
- validar orientação e escala;
- recuperar-se de reset e falha de I²C.

### MVP 2: multitouch

- IDs independentes;
- múltiplos contatos no mesmo frame;
- cancelamento correto;
- pressão/área opcionais;
- testes de dedos simultâneos e troca de IDs.

### MVP 3: integração completa

- configuração por FDT/descrição de plataforma;
- gestão de energia e suspend/resume;
- associação com display;
- gestos em userspace;
- suporte a mais controladores e transportes.

Não é necessário esperar por multitouch para ter o primeiro toque funcional. Mas o formato interno deve evitar uma arquitetura que torne multitouch impossível depois.

🌈 ## 6. Como isso atende Raspberry Pi e Android phones

| Plataforma | Transporte típico a investigar | O que deve mudar |
|---|---|---|
| Raspberry Pi com touchscreen DSI | frequentemente I²C separado para o controlador touch | driver do controlador, endereço, IRQ, GPIO e descrição da placa |
| Raspberry Pi com touchscreen USB | USB HID | reutilizar transporte HID e decoder compatível |
| Raspberry Pi com painel SPI | SPI ou I²C, conforme o controlador | driver de barramento/controlador |
| Android phone | frequentemente I²C interno, IRQ GPIO e alimentação específica | driver do chip e descrição da plataforma/DT |
| Touchscreen HID-over-I²C | I²C + protocolo HID | transporte HID-over-I²C reutilizável e parser HID |

Exemplo concreto de Raspberry Pi: o firmware oficial documenta o overlay `edt-ft5406` para o touchscreen da tela oficial de 7 polegadas, ligado ao barramento I²C associado ao conector DSI. Outros painéis Waveshare podem usar FT5406 ou Goodix, dependendo do modelo. Isso demonstra por que "Raspberry Pi touchscreen" não é um único protocolo.

O benefício da arquitetura é que, depois de existir um driver de barramento e um driver de controlador, a integração com inputd/Orbital permanece a mesma.

🌈 ## 7. Aplicação ao Galaxy S20 FE

O primeiro alvo do RedoxPhone pode ser o touchscreen Zinitix ZT7650 já identificado nos estudos do aparelho, mas o driver deve ser implementado como driver de controlador reutilizável, não como código exclusivo do SM-G780F.

Responsabilidades específicas do perfil r8s:

- declarar barramento I²C correto;
- declarar endereço do dispositivo;
- associar IRQ e GPIOs;
- descrever reset, alimentação e sequência de power-on;
- fornecer resolução e orientação nativas;
- identificar revisão/variante do controlador;
- documentar firmware necessário e sua proveniência.

Responsabilidades do driver ZT7650:

- protocolo de comunicação e comandos do ZT7650;
- identificação do chip;
- sequência de inicialização;
- formato e validação dos relatórios;
- decodificação dos contatos.

**Cuidado com variantes:** evidências encontradas em aparelhos Snapdragon r8q mencionam variantes de touchscreen STM FTS5CU56A e Zinitix ZT7650, inclusive diferenças de protocolo. Isso não prova que o SM-G780F Exynos tenha a mesma configuração. O hardware r8s precisa ser identificado diretamente por DT, logs e leitura segura de identificação antes de selecionar o driver.

Não executar atualização de firmware, calibração forçada ou comandos de fábrica durante o bring-up inicial. Primeiro obter comunicação somente de leitura e confirmar identidade e formato dos relatórios. Firmware proprietário deve ter origem, licença e hash documentados.

🌈 ## 8. Onde cada parte deve viver

### Redox kernel

Somente suporte arquitetural e interfaces genéricas necessárias para drivers userspace:

- MMIO e memória física com permissões adequadas;
- interrupções;
- acesso seguro a GPIO/barramentos através dos drivers correspondentes;
- DMA/IOMMU quando aplicável;
- FDT e descoberta de recursos.

Não colocar decodificador ZT7650 no kernel.

### Redox Base (`/base`)

É a árvore atual a ser investigada para implementar e integrar componentes essenciais e drivers. Os candidatos para touchscreen são:

- biblioteca comum de eventos touchscreen, se a organização atual justificar uma abstração compartilhada;
- drivers de controladores;
- transporte HID e drivers de barramento;
- integração com o pipeline de input existente.

O driver deve permanecer em userspace sempre que as interfaces e permissões atuais permitirem. Reutilizar crates, APIs e convenções já presentes em `/base`, em vez de criar outro framework ou presumir a existência de um repositório separado de drivers.

### Espelho histórico

O antigo `redox-os/drivers` no GitHub serve somente como referência histórica para rastrear código legado. Não é a localização atual dos drivers nem o destino recomendado para novas contribuições.

### RedoxPhone

Mantém:

- perfil Samsung r8s;
- descrição FDT/DTS e recursos da placa;
- patches experimentais ainda não aceitos upstream;
- configuração de resolução/orientação;
- manifest de drivers e versões;
- receitas de bootstrap e empacotamento;
- testes físicos e logs de validação.

Não manter uma cópia vendorizada do driver oficial depois que ele for upstream.

🌈 ## 9. Testes e critérios de aceitação

### Testes sem hardware

- frames válidos e inválidos;
- coordenadas nos quatro cantos;
- limites X/Y e overflow;
- down → move → up;
- cancelamento durante reset;
- dois ou mais contatos simultâneos;
- IDs repetidos, ausentes e reordenados;
- filas cheias e consumidor lento;
- perda de interrupção e timeout.

### Testes em hardware

- detectar o controlador sem atualizar firmware;
- confirmar IRQ e transações de barramento;
- desenhar trilhas de toque nos quatro cantos e no centro;
- testar portrait/landscape;
- testar bordas e rejeição de coordenadas fora da área;
- suspender/retomar somente quando o gerenciamento de energia estiver pronto;
- verificar ausência de contatos presos após reset.

### Critério de sucesso

O MVP está funcional quando um controlador suportado gera eventos coerentes e repetíveis, inputd os entrega, Orbital consegue usar o toque como entrada e os testes de reset/erro não deixam contatos ativos presos.

Um cursor que se move com um dedo é uma primeira prova, não uma implementação multitouch completa.

🌈 ## 10. O que os desenvolvedores do Redox provavelmente fariam?

Não podemos afirmar qual seria a decisão dos mantenedores sem uma discussão com eles. Mas o desenho proposto segue os princípios documentados do projeto:

1. driver em userspace, não lógica de controlador no kernel;
2. comunicação através de schemes e IPC;
3. uso da infraestrutura de input existente;
4. implementação Rust e dependências pequenas;
5. começar com hardware/documentação verificáveis;
6. contribuir abstrações reutilizáveis e manter configuração de placa fora do upstream genérico.

Eu apresentaria isso como uma proposta incremental ao projeto Redox, não como uma nova arquitetura para substituir inputd. Primeiro demonstraria o pipeline com eventos sintéticos, depois um único controlador real, e só então proporia uma API multitouch mais rica se a interface atual não comportar o necessário.

🌈 ## 11. Referências

- Redox build system e árvore de componentes: https://github.com/redox-os/redox
- Redox Base (`/base`): localização atual indicada pela organização do projeto; consultar a árvore vigente no checkout oficial antes de selecionar arquivos e APIs.
- Antigo espelho de drivers (somente histórico; arquivado em 28/04/2026): https://github.com/redox-os/drivers
- Redox Book, Scheme Operation: https://github.com/redox-os/book/blob/master/src/scheme-operation.md
- Redox Book, Our Goals e arquitetura de drivers userspace: https://github.com/redox-os/book/blob/master/src/our-goals.md
- Linux Device Tree touchscreen bindings, referência de diversidade de controladores: https://linux.googlesource.com/linux/kernel/git/torvalds/linux/+/refs/heads/master/Documentation/devicetree/bindings/input/touchscreen/
- Raspberry Pi firmware overlays, incluindo EDT FT5406: https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README
- Exemplo de pesquisa comunitária sobre variantes r8q STM/Zinitix: https://github.com/Rick000000007/r8q-linux

🌈 ## 12. Estado e próximos passos

Este documento é uma proposta de arquitetura. Não cria driver, não altera inputd e não declara suporte funcional ao ZT7650, FT5406 ou Goodix.

Ordem recomendada:

1. auditar a árvore atual de `/base` e localizar nela o pipeline de input e suas APIs;
2. implementar e testar um produtor sintético;
3. definir a menor extensão de evento necessária para single-touch;
4. identificar o controlador e o barramento do SM-G780F Exynos;
5. escrever o driver do primeiro controlador;
6. testar no RedoxPhone e preparar contribuição upstream;
7. adicionar multitouch e outros controladores sem duplicar a camada comum.
