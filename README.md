# Planejador Estratégico com IA — Notion + Habilidades Reutilizáveis

> **Assistente de planejamento universal** que combina um Planner relacional no **Notion** com um conjunto de **6 habilidades reutilizáveis de IA** (compatíveis com **Notion AI** e **ChatGPT**) para tirar qualquer objetivo do papel — de estudo, carreira ou negócio — e mantê-lo sustentável semana após semana.

---

## Sumário

1. [O Problema e o Diferencial do Assistente](#1-o-problema-e-o-diferencial-do-assistente)
2. [Recursos do Notion e do ChatGPT Utilizados](#2-recursos-do-notion-e-do-chatgpt-utilizados)
3. [Arquitetura e Estrutura do Planner no Notion](#3-arquitetura-e-estrutura-do-planner-no-notion)
4. [Instruções Aplicadas e Habilidades Criadas](#4-instruções-aplicadas-e-habilidades-criadas)
5. [Demonstração Prática (Estudo de Caso Fictício)](#5-demonstração-prática-estudo-de-caso-fictício)
6. [Evidências Visuais (Prints)](#6-evidências-visuais-prints)
7. [Como Usar Este Repositório](#7-como-usar-este-repositório)

---

## 1. O Problema e o Diferencial do Assistente

### Qual problema resolve?
A maioria dos planos pessoais falha por três motivos previsíveis:
- **Objetivos vagos:** metas sem critério de verificação ou incompatíveis com o tempo real disponível.
- **Desconexão com a rotina:** listas infinitas de tarefas que não consideram horários reais, cansaço ou dias de baixa energia.
- **Efeito "tudo ou nada":** ao primeiro imprevisto da semana, o plano quebra e a pessoa abandona o projeto por culpa ou sobrecarga.

### Qual é o diferencial deste assistente?
Em vez de depender de prompts improvisados a cada conversa, o assistente separa **estrutura (Notion)** e **método (Habilidades de IA)**:
1. **Orçamento realista de tempo:** toda geração de plano reserva **15% de margem de segurança** sobre as horas disponíveis.
2. **Alocação por energia, não só por horário:** tarefas pesadas vão para blocos de energia alta; revisão e documentação vão para blocos leves.
3. **Contingência prévia ("SE → ENTÃO"):** os obstáculos são mapeados antes da semana começar com ações mínimas viáveis de até 25 minutos.
4. **Habilidade extra de sobrevivência (*Modo Semana Apertada*):** quando imprevistos cortam o tempo disponível pela metade, a IA reduz o escopo para o 20% essencial sem gerar efeito dominó.
5. **Saída padronizada para o Planner:** todas as respostas já saem no formato exato das colunas das bases de dados do Notion.

---

## 2. Recursos do Notion e do ChatGPT Utilizados

A solução foi desenhada de forma **híbrida**, aproveitando o ponto forte de cada ferramenta:

| Ferramenta | Recursos Utilizados | Por que foi escolhido |
| :--- | :--- | :--- |
| **Notion** | Bases de dados relacionais (`Relation`), `Rollup`, visualizações em `Table` e `Board (Kanban)`, importação via CSV e blocos `Toggle` para instruções | Funciona como fonte única de verdade (*single source of truth*), permite ligar objetivos a tarefas, blocos de rotina, riscos e histórico semanal sem planilhas soltas. |
| **Notion AI** | Prompts estruturados em pedido único dentro da página do Planner | Permite acionar habilidades direto no contexto do documento e economiza mensagens dentro do limite do plano gratuito. |
| **ChatGPT** | Projetos / GPT Personalizado com `Instruções do Sistema` + arquivos de habilidades anexados (e opção de conector do Notion) | Ideal para sessões mais longas de raciocínio, revisão semanal conversacional e reutilização das mesmas 6 habilidades para qualquer novo objetivo. |

---

## 3. Arquitetura e Estrutura do Planner no Notion

O Planner é composto por **5 bases de dados conectadas** centradas na base **Objetivos**:

```mermaid
flowchart LR
    OBJ["1. Objetivos (Hub Central)"]
    PA["2. Plano de Ação"]
    ROT["3. Rotina Semanal"]
    OBS["4. Obstáculos e Planos B"]
    ACOMP["5. Acompanhamento Semanal"]

    OBJ -->|Relation 1:N| PA
    OBJ -->|Relation 1:N| ROT
    OBJ -->|Relation 1:N| OBS
    OBJ -->|Relation 1:N| ACOMP
```

### Detalhamento das Bases e Propriedades

#### 1. `Objetivos` ([01-objetivos.csv](notion-templates/01-objetivos.csv))
Centraliza a visão macro de cada meta ativa.
- **Propriedades principais:** `Objetivo` (Title), `Área` (Select: Estudo, Carreira, Negócio, Pessoal), `Persona Fictícia` (Text - apenas na demo), `Prazo (Semanas)` (Number), `Data Início` / `Data Fim Alvo` (Date), `Horas Semanais Disponíveis` (Number), `Critério de Sucesso` (Text), `Motivação Principal` (Text), `Status` (Status), `Progresso (%)` (Rollup/Number).
- **Rollups recomendados:** `% de Tarefas Concluídas` (a partir de *Plano de Ação*) e `Total de Horas Realizadas` (a partir de *Acompanhamento Semanal*).

#### 2. `Plano de Ação` ([02-plano-de-acao.csv](notion-templates/02-plano-de-acao.csv))
Desdobra o objetivo em marcos e entregáveis concretos.
- **Propriedades principais:** `Tarefa / Ação` (Title), `Objetivo` (Relation → *Objetivos*), `Fase` (Select), `Semana Alvo` (Text/Select), `Prioridade` (Select), `Tempo Estimado (h)` (Number), `Status` (Status: A Fazer, Em Andamento, Concluída), `Entregável Esperado` (Text), `Ordem` (Number).

#### 3. `Rotina Semanal` ([03-rotina-semanal.csv](notion-templates/03-rotina-semanal.csv))
Traduz horas abstratas em compromissos reais de agenda.
- **Propriedades principais:** `Bloco de Rotina` (Title), `Dia da Semana` (Select), `Horário` (Text), `Duração (h)` (Number), `Tipo de Energia` (Select: Alta, Média, Baixa), `Foco da Sessão` (Text), `Objetivo Vinculado` (Relation → *Objetivos*), `Ativo` (Checkbox/Select).

#### 4. `Obstáculos e Planos B` ([04-obstaculos-e-contingencias.csv](notion-templates/04-obstaculos-e-contingencias.csv))
Blindagem preventiva contra quedas de ritmo.
- **Propriedades principais:** `Obstáculo Previsto` (Title), `Categoria` (Select: Energia, Técnico, Agenda, Emocional), `Probabilidade` (Select), `Impacto` (Select), `Sinal de Alerta` (Text), `Plano B (Regra Se-Então)` (Text), `Objetivo Vinculado` (Relation → *Objetivos*), `Status` (Select).

#### 5. `Acompanhamento Semanal` ([05-acompanhamento-semanal.csv](notion-templates/05-acompanhamento-semanal.csv))
Registro histórico dos check-ins semanais e ajustes de rota.
- **Propriedades principais:** `Semana` (Title), `Período` (Text), `Objetivo Vinculado` (Relation → *Objetivos*), `Horas Planejadas` (Number), `Horas Realizadas` (Number), `Tarefas Concluídas` (Number), `Obstáculo Ocorrido` (Text), `O Que Funcionou Bem` (Text), `Ajuste para Próxima Semana` (Text), `Humor / Energia` (Select).

---

## 4. Instruções Aplicadas e Habilidades Criadas

A [Instrução Mestra](skills/00-instrucao-mestra-assistente.md) define as regras globais do assistente (objetividade, proibição de agendas irreais, ausência de clichês motivacionais, formato pronto para o Notion e roteamento automático entre habilidades).

Abaixo estão as **6 habilidades reutilizáveis** (5 da Trilha + 1 habilidade de evolução):

| # | Habilidade | O que ela faz | Arquivo |
| :---: | :--- | :--- | :--- |
| **1** | **Esclarecer e Registrar Objetivo** | Faz até 4 perguntas diagnósticas (resultado, prazo, tempo real e nível atual), valida viabilidade e formata o registro para a base `Objetivos`. | [01-esclarecer-e-registrar-objetivo.md](skills/01-esclarecer-e-registrar-objetivo.md) |
| **2** | **Transformar em Plano de Ação** | Quebra o objetivo em 3–4 fases e 6–12 tarefas com entregáveis verificáveis, respeitando o teto de 85% da carga horária total. | [02-plano-de-acao.md](skills/02-plano-de-acao.md) |
| **3** | **Adaptar o Plano à Rotina** | Mapeia janelas livres e níveis de energia (Alta/Média/Baixa), cria blocos sustentáveis e reserva um **bloco buffer** + revisão dominical. | [03-adaptar-a-rotina.md](skills/03-adaptar-a-rotina.md) |
| **4** | **Antecipar Obstáculos e Alternativas** | Gera 4–5 riscos prováveis com `Sinal de Alerta` e regra prática `SE [gatilho], ENTÃO [ação mínima de 25 min]`. | [04-antecipar-obstaculos.md](skills/04-antecipar-obstaculos.md) |
| **5** | **Revisar Progresso** | Conduz o check-in semanal sem culpa, calcula aderência (`Realizado / Planejado`), evita compensação tóxica e define o Top 3 da semana seguinte. | [05-revisar-progresso.md](skills/05-revisar-progresso.md) |
| **6** | **Modo Semana Apertada *(Evolução)*** | Reduz o escopo da semana para o 20% essencial quando um imprevisto corta o tempo disponível pela metade, mantendo a constância. | [06-modo-semana-apertada.md](skills/06-modo-semana-apertada.md) |

---

## 5. Demonstração Prática (Estudo de Caso Fictício)

Para validar o assistente sem expor dados pessoais, foi criado um estudo de caso **100% fictício**:

- **Persona fictícia:** Lucas Almeida (atualmente em suporte administrativo)
- **Objetivo escolhido:** *Transição de carreira para Desenvolvedor(a) Front-end Júnior com portfólio publicado e 15 candidaturas qualificadas em 10 semanas*
- **Disponibilidade real:** `10 horas/semana` (noites de segunda a sexta + manhã de sábado + 30 min no domingo)

### Passo A — Habilidade 1 em ação (Esclarecimento)

**Entrada do usuário:**
> *"Quero migrar do suporte administrativo para Front-end Júnior. Sei o básico de HTML e CSS, tenho cerca de 10 horas reais por semana e quero chegar ao ponto de enviar candidaturas em 10 semanas."*

**Resposta estruturada gerada pela IA (pronta para `Objetivos`):**

| Objetivo | Área | Prazo (Semanas) | Horas Semanais Disponíveis | Critério de Sucesso | Status |
| :--- | :--- | :---: | :---: | :--- | :--- |
| Transição para Desenvolvedor(a) Front-end Júnior com portfólio publicado e 15 candidaturas qualificadas | Carreira | 10 | 10 | 1) Portfólio no ar com 3 projetos no GitHub; 2) LinkedIn e currículo revisados; 3) 15 candidaturas qualificadas enviadas | Em Andamento |

---

### Passo B — Habilidade 2 em ação (Plano de Ação com margem de 15%)

- **Capacidade total do ciclo:** `10 semanas × 10h = 100h`
- **Teto recomendado (85%):** `85h` (total planejado nas 8 tarefas macro: **84h**, preservando **16h de folga**)

| Ordem | Fase | Tarefa / Ação | Semana Alvo | Tempo (h) | Entregável Esperado |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 1 | 1 - Fundamentos | Auditar base atual de HTML, CSS e Git e configurar ambiente | Semana 1 | 4h | Repositório inicial e checklist de lacunas |
| 2 | 1 - Fundamentos | Construir Projeto 1: Landing Page responsiva com acessibilidade | Semana 2 | 8h | Site publicado no GitHub Pages com README |
| 3 | 2 - Prática Guiada | Consolidar JavaScript moderno (DOM, Fetch API e Async/Await) | Semana 3 | 10h | 5 micro-desafios resolvidos e versionados |
| 4 | 2 - Prática Guiada | Construir Projeto 2: Painel de controle consumindo API pública | Semana 4-5 | 16h | Aplicação funcional com tratamento de erro |
| 5 | 3 - Portfólio Principal | Aprender fundamentos de React (componentes, estado e props) | Semana 6 | 10h | Mini-aplicação modularizada |
| 6 | 3 - Portfólio Principal | Construir Projeto 3: Aplicação React com testes básicos e deploy | Semana 7-8 | 18h | Projeto principal em produção documentado |
| 7 | 4 - Empregabilidade | Reescrever currículo técnico, LinkedIn e perfil do GitHub | Semana 9 | 8h | Currículo em PDF e LinkedIn otimizado |
| 8 | 4 - Empregabilidade | Selecionar vagas aderentes e enviar 15 candidaturas qualificadas | Semana 10 | 10h | Base de 15 candidaturas personalizadas |

**Próxima Ação Imediata:** Abrir o repositório de estudos hoje por 40 minutos e listar os 3 conceitos de HTML semântico e Git que precisam de revisão na Semana 1.

---

### Passo C — Habilidade 3 & 4 em ação (Rotina + Obstáculos)

A rotina foi distribuída respeitando a energia após o expediente:
- **Seg / Ter / Qui (19h30–21h00 | Energia Alta):** codificação ativa e avanço nos projetos (`4,5h`).
- **Quarta (20h00–21h00 | Energia Média):** revisão de código e escrita de README (`1,0h`).
- **Sexta (19h00–20h30 | Buffer):** recuperação de bloco perdido ou descanso (`1,5h`).
- **Sábado (09h00–11h30 | Energia Alta):** sprint de fechamento do entregável semanal (`2,5h`).
- **Domingo (18h00–18h30 | Energia Baixa):** revisão semanal com a IA (`0,5h`).

E os 4 principais obstáculos receberam regras `SE → ENTÃO`, como:
> *"SE eu perceber fadiga mental às 19h30, ENTÃO faço apenas um bloco mínimo de 25 min revisando código ou escrevendo documentação sem culpa."*

---

### Passo D — Habilidades 5 e 6 em ação (Revisão da Semana 3 + Semana Apertada)

**Cenário testado na Semana 3:** Um imprevisto pessoal consumiu terça e quinta-feira. O usuário realizou apenas **6h das 10h planejadas** (60% de aderência).

**Resposta gerada pela IA (Habilidade 5 + Habilidade 6):**
- **Diagnóstico:** Aderência de **60%** devido à perda de dois blocos úteis. Como o bloco mínimo de 25 min foi acionado, o ritmo não foi quebrado — não há necessidade de dobrar a carga na Semana 4.
- **O que funcionou:** O Plano B de 25 minutos manteve o contato com JavaScript sem gerar abandono.
- **Ajuste para a Semana 4 (Top 3 prioridades):**
  1. Concluir o último micro-desafio de `Fetch API` no bloco de segunda-feira.
  2. Iniciar apenas a estrutura visual e consumo básico de API do Projeto 2 (adiar filtros extras para a Semana 5).
  3. Preservar o buffer de sexta-feira sem adicionar tarefas extras.

---

## 6. Evidências Visuais (Prints)

Acesse o template interativo diretamente no Notion: **[Planner Estratégico com IA (Demo)](https://hail-yoke-ad0.notion.site/Planner-Estrat-gico-Com-IA-Demo-4290f5b6bc0c80c7816efdcff4a3e24b)**


>
![Visão Geral do Planner](assets/screenshots/01Planner.png)

![Relações e Propriedades](assets/screenshots/02Relacoes.png)

![Habilidade de IA em Ação](assets/screenshots/03Habilidade.png)

![Revisão Semanal](assets/screenshots/04Revisao.png)

---

## 7. Como Usar Este Repositório

```text
assistente-planejamento-ia/
├── README.md                              # Documentação principal do projeto
├── docs/
│   └── guia-setup-notion.md               # Tutorial completo de importação, testes e prints
├── notion-templates/                      # CSVs prontos com estudo de caso fictício
│   ├── 01-objetivos.csv
│   ├── 02-plano-de-acao.csv
│   ├── 03-rotina-semanal.csv
│   ├── 04-obstaculos-e-contingencias.csv
│   └── 05-acompanhamento-semanal.csv
├── skills/                                # Instruções reutilizáveis das habilidades
│   ├── 00-instrucao-mestra-assistente.md
│   ├── 01-esclarecer-e-registrar-objetivo.md
│   ├── 02-plano-de-acao.md
│   ├── 03-adaptar-a-rotina.md
│   ├── 04-antecipar-obstaculos.md
│   ├── 05-revisar-progresso.md
│   └── 06-modo-semana-apertada.md
└── assets/
    └── screenshots/                       # Pasta destinada às capturas de tela do Planner e IA
```

1. Importe os 5 CSVs da pasta `notion-templates/` em uma nova página do seu Notion.
2. Configure as `Relations` e `Rollups` conforme [o guia de setup](docs/guia-setup-notion.md).
3. Copie os prompts da pasta `skills/` para o seu **Notion AI** ou **Projeto / GPT Personalizado no ChatGPT**.
4. Teste todas as habilidades, capture os prints (sem dados sensíveis) e publique no seu repositório público do GitHub.
