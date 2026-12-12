<div align="center">

<img src="docs/assets/banner.jpg" alt="EcoGrid: energia solar que se explica sozinha. Maquete digital 3D com casa, painéis solares, bateria e rede de 127 V" width="100%">

<br>

<a href="#demonstracao"><b>Demonstração</b></a> ·
<a href="#como-executar"><b>Como executar</b></a> ·
<a href="#arquitetura"><b>Arquitetura</b></a> ·
<a href="#simulacao"><b>Simulação</b></a> ·
<a href="docs/EcoGrid_Apresentacao_Tecnica.pdf"><b>Apresentação (PDF)</b></a>

<br><br>

![Three.js](https://img.shields.io/badge/Three.js-r170-111?logo=threedotjs&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-3D%20real-990000?logo=webgl&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?logo=javascript&logoColor=black)
![Arquivo único](https://img.shields.io/badge/HTML-arquivo%20%C3%BAnico-E34F26?logo=html5&logoColor=white)
![Offline](https://img.shields.io/badge/funciona-offline-3ddc97)
![Status](https://img.shields.io/badge/status-prova%20de%20conceito-f2b84b)

</div>

---

**EcoGrid** é uma proposta de gestão de energia que une geração fotovoltaica, armazenamento em baterias e monitoramento digital. Este repositório traz a **maquete digital 3D** apresentada na Expo São Judas. Ela mostra uma casa com painéis solares, banco de baterias e rede de 127 V, simulados em tempo real, e o **aparelho EcoGrid** desmontável em 3D. Tudo roda num único arquivo HTML, sem instalação e sem internet.

> [!NOTE]
> Os valores da maquete são **sintéticos**, gerados por regras de simulação. Eles não vêm de medições em campo, e não há nenhuma conexão elétrica física nesta demonstração.

<a id="demonstracao"></a>

## 🎬 Demonstração

<div align="center">
<img src="docs/assets/demo-maquete.webp" alt="Animação da maquete: casa em rotação, transição do dia para a noite e apagão com a bateria assumindo as cargas essenciais" width="100%">
<br>
<sub><b>Maquete interativa</b>: o dia vira noite, a rede cai e a bateria assume só as cargas essenciais. As partículas mostram cada fluxo de energia.</sub>
<br><br>
<img src="docs/assets/demo-aparelho.webp" alt="Animação do aparelho EcoGrid: giro, abertura da tampa e destaque dos componentes internos" width="70%">
<br>
<sub><b>Aparelho EcoGrid</b>: a tampa abre com animação, o interior pode ser ampliado e cada componente pode ser destacado.</sub>
</div>

## ✨ Destaques

<table>
<tr>
<td width="33%" valign="top">

**🏠 Casa em 3D real**<br>Three.js com iluminação de dia e de noite ligada à irradiação, sombras e reflexos nos painéis.

</td>
<td width="33%" valign="top">

**🔋 Energia visível**<br>Partículas mostram cada fluxo: a velocidade acompanha a potência, e na bateria o sentido indica carga ou descarga.

</td>
<td width="33%" valign="top">

**⚡ Falhas da rede**<br>Apagão, queda de tensão para 92 V e priorização de 0,75 kW de cargas essenciais.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**📟 Aparelho conectado à cena**<br>A tela e os LEDs do modelo 3D mostram os valores da simulação ao vivo.

</td>
<td width="33%" valign="top">

**📈 Telemetria**<br>Quatro gráficos interativos, previsão de 30 minutos e exportação em CSV, JSON e GLB.

</td>
<td width="33%" valign="top">

**📦 Arquivo único**<br>Cerca de 1,2 MB, roda offline, tem modo 2D para navegadores sem WebGL e funciona no celular.

</td>
</tr>
</table>

<a id="como-executar"></a>

## 🚀 Como executar

**Para usar a maquete:** baixe [`EcoGrid_Expo_3D.html`](EcoGrid_Expo_3D.html) e abra o arquivo com dois cliques no Chrome, Edge ou Firefox.

> [!TIP]
> No estande, use o botão de tela cheia do palco 3D e o botão **10×** do cabeçalho, que acelera o tempo simulado e faz a bateria descarregar mais rápido durante um apagão.

<details>
<summary><b>Publicar online com o GitHub Pages</b></summary>

1. No repositório, abra **Settings → Pages**.
2. Em *Build and deployment*, escolha **Deploy from a branch**, depois a branch `main` e a pasta `/ (root)`.
3. Depois de alguns minutos, a maquete fica disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/EcoGrid_Expo_3D.html`.

</details>

<details>
<summary><b>Gerar o HTML a partir do código-fonte</b></summary>

Pré-requisitos: Node.js 18 ou superior e Python 3.

```bash
cd codigo-fonte
npm install          # instala three e esbuild, com versões fixas
npm run build        # gera codigo-fonte/dist/EcoGrid_Expo_3D.html
```

O build junta os módulos, o Three.js, o CSS, a malha do aparelho e as imagens de fallback num único HTML.

</details>

### Como usar a maquete

| Comando | O que acontece |
|---|---|
| **Irradiação solar** | Muda a geração e também a luz da cena, que escurece até a noite com estrelas. |
| **Carga da residência** | Ajusta a demanda entre 0,20 e 5,50 kW. |
| **Simular apagão** | A rede cai. Com a reserva ligada, o modo passa a *Ilhado · só essenciais*. |
| **Queda de tensão** | A tensão cai para 92 V durante 6 segundos, e o evento é registrado. |
| **Cenários** | Atalhos para dia ensolarado, noite e pico de consumo. |
| **Clique no EcoGrid** | Abre o aparelho em 3D. Lá dá para alternar entre fechado, aberto e interior ampliado, ou clicar nas peças. |
| **Telemetria & IA** | Mostra gráficos com dica ao passar o mouse, a previsão, uma tabela e as exportações em CSV e JSON. |

<a id="arquitetura"></a>

## 🏗️ Arquitetura

O EcoGrid separa **energia** de **dados**. Os equipamentos de potência são comerciais e certificados, e a proteção elétrica fica neles. O EcoGrid só lê, registra e recomenda: se ele parar, o inversor continua funcionando sozinho.

```mermaid
flowchart LR
    subgraph E["⚡ Fluxo de energia · equipamentos comerciais"]
        PV["Painéis solares<br/>geração em CC"] --> INV["Inversor híbrido<br/>CC ↔ CA + proteções"]
        INV --> LOAD["Cargas da casa<br/>consumo em CA"]
        GRID["Rede 127 V"] <--> INV
        BAT["Bateria LiFePO4<br/>com BMS"] <--> INV
    end
    subgraph D["📡 Fluxo de dados · camada EcoGrid"]
        SEN["Sensores<br/>corrente · tensão · temp."] --> ESP["ESP32 + Wi-Fi<br/>potência · SOC · autonomia"]
        ESP -.-> MQ["MQTT / TLS<br/>porta 8883"] -.-> CLOUD["Nuvem<br/>séries temporais"] -.-> AI["IA + painel<br/>previsão e alertas"]
    end
    E -. "sensores medem painel, bateria, rede e carga" .-> SEN
```

<sub>Linhas tracejadas indicam etapas propostas. A comunicação IoT, a nuvem e a IA ainda não foram implementadas no hardware.</sub>

### Organização do código

```mermaid
flowchart TB
    MAIN["main.js<br/>estado · interface · abas · renderizador WebGL compartilhado"]
    MAIN --> SIM["sim.js<br/>motor de simulação puro"]
    MAIN --> HOUSE["house3d.js<br/>casa · luz · partículas · rótulos"]
    MAIN --> DEV["device3d.js<br/>aparelho · tela ao vivo · GLB"]
    MAIN --> CH["charts.js<br/>gráficos Canvas 2D"]
    MAIN -. sem WebGL .-> FB["fallback2d.js<br/>maquete 2D"]
    SIM -- "fluxos e estado (1 min simulado/s)" --> HOUSE
    SIM -- "fluxos e estado" --> DEV
    SIM -- histórico --> CH
```

<a id="simulacao"></a>

## ⚙️ Como a simulação decide

A cada minuto simulado, o motor ([`sim.js`](codigo-fonte/src/sim.js)) faz o balanço de potência nesta ordem:

1. **Geração:** `solar = 3,2 kWp × irradiação × 0,94`.
2. **Reserva:** se a rede caiu e a reserva está ativa, a casa só pode consumir até **0,75 kW**. O resto da carga é desligado por prioridade.
3. **Solar primeiro:** a geração solar atende a carga antes de qualquer outra fonte.
4. **Déficit:** com rede, a concessionária cobre o que falta. Sem rede, a bateria cobre, limitada a 3,5 kW e a no mínimo 10% de carga.
5. **Excedente:** sobra de energia solar carrega a bateria, até 1,6 kW e até 95% de carga.
6. **Integração:** o estado de carga é atualizado com eficiências de 91% na carga e 92% na descarga, e a energia acumulada segue **E = Σ (Pᵢ × Δtᵢ)**.

O resultado define o estado exibido em toda a interface:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Normal
    Normal: Energia normal
    Sag: Tensão anormal (92 V)
    Island: Modo ilhado
    Essential: Ilhado · só essenciais
    Alert: Alerta de suprimento
    Normal --> Sag: queda de tensão
    Sag --> Normal: 6 s ou restaurar
    Normal --> Island: apagão, sem cargas cortadas
    Normal --> Essential: apagão com reserva
    Island --> Alert: bateria e solar não bastam
    Essential --> Alert: bateria esgotada
    Island --> Normal: rede restaurada
    Essential --> Normal: rede restaurada
    Alert --> Normal: rede restaurada
```

<details>
<summary><b>Parâmetros do modelo</b></summary>

| Variável | Configuração |
|---|---|
| Rede | 127 V nominais · queda para 92 V e interrupção |
| Geração solar | 3,20 kWp × 94% = até 3,008 kW |
| Bateria LiFePO4 | 5,12 kWh · carga inicial de 65% · limites de 10% a 95% |
| Conversão | Descarga até 3,5 kW · carga até 1,6 kW · eficiências de 92% e 91% |
| Carga da casa | Ajustável de 0,20 a 5,50 kW · começa em 1,60 kW |
| Reserva essencial | Em apagão, atende até 0,75 kW |
| Tempo | 1 s real = 1 min simulado (10× opcional) |
| Alerta | Aviso quando a bateria está abaixo de 18% e descarregando |

</details>

### Cenários de referência

| Cenário | Solar | Demanda | Rede | Leitura |
|---|---:|---:|---:|---|
| ☀️ Dia ensolarado | 2,95 kW | 1,70 kW | 0,00 kW | Sobram 1,25 kW para recarregar a bateria, dentro dos limites do banco. |
| 🌙 Noite | 0,00 kW | 1,10 kW | 1,10 kW | A concessionária supre toda a demanda. |
| 🔥 Pico de consumo | 1,20 kW | 5,20 kW | 4,00 kW | A geração solar reduz a importação instantânea da rede. |
| ⚠️ Apagão com reserva | 0,00 kW | 1,60 kW | n/d | Mantém 0,75 kW de cargas essenciais e desliga 0,85 kW. |

<sub>São potências instantâneas, não energia acumulada nem economia medida.</sub>

## 📟 O aparelho EcoGrid

Modelo conceitual de **120 × 90 × 40 mm**, montado a partir de uma malha de **509 peças**. Tem display de 2,4″, ESP32 com Wi-Fi, três LEDs de estado (status, solar e rede) e bornes para sensores externos.

<img src="docs/slides/08-aparelho.png" alt="Aparelho fechado, aberto e por dentro" width="100%">

- **Três vistas:** fechado, aberto (a tampa vira e mostra a placa do display) e interior ampliado.
- **Nove componentes**, que podem ser escolhidos pela lista ou clicando direto no modelo: caixa, display e LEDs, ESP32, placa principal, sensores, interface de dados, alimentação, bornes e cabos.
- **Tela ao vivo:** o display mostra geração, consumo e bateria da simulação, e os LEDs piscam em caso de falha.
- **Exportação em GLB** da versão visível, em metros, pronta para Blender ou para visualizadores glTF.

> [!IMPORTANT]
> A disposição interna é uma proposta para visualização, não um circuito validado. Os bornes representam sinais de sensores de baixa tensão e **não** servem para ligação direta à rede elétrica.

## 📈 Telemetria e previsão

<img src="docs/slides/09-telemetria.png" alt="Aba de telemetria com indicadores, gráficos e previsão" width="100%">

A previsão é uma heurística local, isolada numa função para ser trocada depois pelo modelo próprio da equipe:

```text
previsão(t+h) = média_ponderada(últimas 14 leituras) + tendência_limitada × h
tendência_limitada ∈ [−0,04 ; +0,04] kW/min
```

> [!CAUTION]
> Esta IA é **demonstrativa**: roda localmente, sem servidor, sem treinamento e sem ligação com o modelo particular do grupo.

## 🧩 Engenharia

Esta versão junta e reestrutura dois protótipos anteriores, a maquete 2.5D e o visualizador do aparelho, num só projeto.

**Desempenho**
- Um único renderizador WebGL é compartilhado pelas duas cenas, e só a aba visível é desenhada.
- As 509 peças do aparelho são agrupadas por componente e cor para reduzir as chamadas de desenho.
- As sombras da casa só são recalculadas quando a luz muda.
- O aparelho só é montado quando a aba dele é aberta pela primeira vez.

**Robustez e acessibilidade**
- Se o WebGL não estiver disponível ou o contexto for perdido, entra o modo 2D (casa) e as imagens estáticas (aparelho).
- As abas funcionam com as setas do teclado, os interruptores usam `role="switch"` e há uma tabela com os dados dos gráficos.
- O movimento é reduzido quando o sistema pede (`prefers-reduced-motion`), e o layout se adapta a desktop, tablet e celular.
- As cores das séries foram validadas para contraste e daltonismo.

<details>
<summary><b>Correções em relação aos protótipos</b></summary>

| Problema | Correção |
|---|---|
| Mexer nos controles deslizantes gravava amostras falsas e adiantava o relógio. | O comando recalcula na hora, sem gravar amostra nem avançar o tempo. |
| Com a reserva ligada, qualquer apagão aparecia como "Alerta de suprimento". | Criado o estado *Ilhado · só essenciais*, e as cargas desligadas por prioridade ganharam um indicador próprio. |
| A autonomia ignorava a geração solar. | Passou a ser a autonomia em ilhamento: quanto tempo a bateria duraria se a rede caísse agora. |
| Duas quedas de tensão seguidas faziam a primeira encerrar a segunda antes da hora. | Um único temporizador controla a queda. |
| Limpar o histórico não redesenhava os gráficos. | Os gráficos são redesenhados na hora. |
| O eixo dos gráficos arredondava valores (4,5 aparecia como "5"). | As escalas usam marcas inteiras. |
| O destaque de componentes ignorava a tampa e os LEDs. | Cada componente destaca também as peças associadas. |
| A tela do aparelho tinha textos fixos de exemplo. | A tela mostra os valores da simulação ao vivo. |
| O CSV não tinha horário e perdia a acentuação no Excel. | Agora inclui o horário em cada linha e usa UTF-8 com BOM. |

</details>

## 📁 Estrutura

```text
.
├── EcoGrid_Expo_3D.html          # aplicação pronta: arquivo único e offline
├── codigo-fonte/
│   ├── src/
│   │   ├── main.js               # estado, interface, abas, renderizador
│   │   ├── sim.js                # motor de simulação (puro, sem DOM)
│   │   ├── house3d.js            # casa 3D, iluminação, partículas, rótulos
│   │   ├── device3d.js           # aparelho 3D, tela ao vivo, exportação GLB
│   │   ├── charts.js             # gráficos Canvas 2D com tooltip
│   │   ├── fallback2d.js         # maquete 2D sem WebGL
│   │   └── util.js               # paleta validada, formatação, animações
│   ├── dados/                    # malha do aparelho e imagens de fallback
│   ├── template.html · style.css
│   ├── assemble.py · build.mjs   # empacotamento em HTML único
│   └── package.json
└── docs/
    ├── assets/                   # banner, prévia social e animações
    ├── slides/                   # 13 slides da apresentação técnica
    └── EcoGrid_Apresentacao_Tecnica.pdf
```

## 🗺️ Roadmap

- [x] Arquitetura que separa energia e dados
- [x] Maquete digital 3D com simulação de geração, bateria e rede
- [x] Cenários de apagão, queda de tensão e priorização de cargas
- [x] Modelo 3D do aparelho, com tela ao vivo e exportação GLB
- [x] Telemetria com previsão demonstrativa e exportação de dados
- [ ] Montar o circuito de sensores em baixa tensão e conferir com instrumentos de referência
- [ ] Firmware do ESP32 com envio via MQTT sobre TLS
- [ ] Imprimir o gabinete e testar a montagem
- [ ] Histórico em banco de séries temporais e painel web
- [ ] Treinar o modelo de previsão e avaliar com MAE e RMSE
- [ ] Levantar lista de materiais, custos e manutenção

## 🖼️ Apresentação técnica

Os 13 slides estão em [`docs/EcoGrid_Apresentacao_Tecnica.pdf`](docs/EcoGrid_Apresentacao_Tecnica.pdf).

<details>
<summary><b>Ver todos os slides</b></summary>
<br>

<table>
<tr><td width="50%"><img src="docs/slides/01-cover.png" alt="Capa"></td><td width="50%"><img src="docs/slides/02-visao.png" alt="Visão geral"></td></tr>
<tr><td width="50%"><img src="docs/slides/03-arquitetura.png" alt="Arquitetura"></td><td width="50%"><img src="docs/slides/04-maquete.png" alt="Maquete digital"></td></tr>
<tr><td width="50%"><img src="docs/slides/05-motor.png" alt="Motor de simulação"></td><td width="50%"><img src="docs/slides/06-cenarios.png" alt="Cenários"></td></tr>
<tr><td width="50%"><img src="docs/slides/07-apagao.png" alt="Falha da rede"></td><td width="50%"><img src="docs/slides/08-aparelho.png" alt="Aparelho"></td></tr>
<tr><td width="50%"><img src="docs/slides/09-telemetria.png" alt="Telemetria"></td><td width="50%"><img src="docs/slides/10-frontend.png" alt="Engenharia do front-end"></td></tr>
<tr><td width="50%"><img src="docs/slides/11-executar.png" alt="Como executar"></td><td width="50%"><img src="docs/slides/12-roadmap.png" alt="Limitações e próximos passos"></td></tr>
<tr><td width="50%"><img src="docs/slides/13-equipe.png" alt="Equipe"></td><td width="50%"></td></tr>
</table>

</details>

## 👥 Equipe

Projeto de extensão do curso de Engenharias da **Universidade São Judas Tadeu** (2026), com o **Senac Osasco** como cenário de aplicação extensionista de referência.

<table>
<tr><td>Gustavo Zanchetta Nhoncance</td><td>Nicolle Louize Sant Ana Fonseca</td></tr>
<tr><td>Leonardo Pereira Pinheiro</td><td>João Paulo de Mattos Queiroz</td></tr>
<tr><td>Gabriel Pires Gomes Osório</td><td>Gabriel Lima Costa</td></tr>
<tr><td>Arthur Santana dos Santos</td><td>Pedro Arthur Cordeiro Righetti</td></tr>
<tr><td>Izabella da Silva Novaes dos Santos</td><td>André Luiz Lopes de Oliveira</td></tr>
</table>

**Orientação:** Profa. Daniela Caio Andre Gomes

O projeto se alinha aos Objetivos de Desenvolvimento Sustentável **4** (educação de qualidade), **7** (energia limpa e acessível) e **9** (indústria, inovação e infraestrutura).

## 📚 Referências

- AGÊNCIA NACIONAL DE ENERGIA ELÉTRICA (ANEEL). *Indicadores coletivos de continuidade (DEC e FEC)*. Disponível em: <https://dadosabertos.aneel.gov.br/dataset/indicadores-coletivos-de-continuidade-dec-e-fec>.
- ORGANIZAÇÃO DAS NAÇÕES UNIDAS (ONU). *Objetivos de Desenvolvimento Sustentável: Agenda 2030*. Disponível em: <https://brasil.un.org/pt-br/sdgs>.
- ECOGRID. *EcoGrid: Estação de energia solar acessível*. Apresentação do projeto de extensão. Universidade São Judas Tadeu, 2026.
- ECOGRID. *EcoGrid: sistema híbrido de monitoramento e gestão inteligente de energia*. Relatório técnico. Universidade São Judas Tadeu, 2026.

---

> [!WARNING]
> Este é um projeto acadêmico e uma prova de conceito digital. Ganhos de economia e de autonomia continuam como hipóteses até haver equipamentos instalados e medições independentes. Qualquer ligação a uma instalação elétrica real exige projeto técnico específico, proteções adequadas e acompanhamento de um profissional habilitado. O EcoGrid é independente e não tem vínculo com os fabricantes citados como referência de mercado.
