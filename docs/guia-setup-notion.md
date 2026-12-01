# Guia Passo a Passo: Montagem no Notion, Testes na IA e Prints

Este guia orienta você a colocar o Planner de pé em cerca de **20–30 minutos**, conectar as habilidades no **Notion AI** e no **ChatGPT**, testar tudo com dados fictícios e capturar os prints para o seu portfólio.

---

## Parte 1 — Importando o Planner Fictício no Notion

1. **Crie uma nova página** no Notion chamada `Planner Estratégico com IA (Demo)` (não use o seu workspace pessoal original!).
2. Dentro dessa página, importe cada um dos 5 arquivos CSV da pasta `notion-templates/` usando o menu `•••` (canto superior direito) -> **Import** -> **CSV**:
   - `01-objetivos.csv` -> renomeie a base para **Objetivos**
   - `02-plano-de-acao.csv` -> renomeie para **Plano de Ação**
   - `03-rotina-semanal.csv` -> renomeie para **Rotina Semanal**
   - `04-obstaculos-e-contingencias.csv` -> renomeie para **Obstáculos e Planos B**
   - `05-acompanhamento-semanal.csv` -> renomeie para **Acompanhamento Semanal**

### Conectando as Relações (Relations) e Rollups
Para transformar as 5 tabelas em um **sistema relacional**, faça os vínculos abaixo:

1. Em **Plano de Ação**, **Rotina Semanal**, **Obstáculos e Planos B** e **Acompanhamento Semanal**, altere a coluna `Objetivo` / `Objetivo Vinculado` (ou crie uma nova propriedade) para o tipo **Relation** apontando para a base **Objetivos**.
2. Em **Objetivos**, adicione duas propriedades de **Rollup** úteis para acompanhamento automático:
   - `Progresso das Tarefas`: Relation = *Plano de Ação* -> Property = *Status* -> Calculate = *Percent per group (Complete)*.
   - `Horas Realizadas Totais`: Relation = *Acompanhamento Semanal* -> Property = *Horas Realizadas* -> Calculate = *Sum*.

### Sugestão de Visualizações (Views) no Painel Principal
Na página principal do Planner, crie visualizações filtradas (*Linked Views*):
- **Visão de Hoje / Semana:** `Plano de Ação` em formato **Board (Kanban)** agrupado por `Status`.
- **Agenda da Semana:** `Rotina Semanal` em formato **Table** ou **Board** agrupado por `Dia da Semana`.
- **Radar de Riscos:** `Obstáculos e Planos B` em formato **Table** destacando a coluna `Plano B (Regra Se-Então)`.

---

## Parte 2 — Configurando as Habilidades

### Opção A — No Notion AI (plano gratuito otimizado)
1. Crie uma subpágina chamada `📚 Manual de Habilidades da IA` dentro da página do Planner.
2. Cole os prompts da pasta `skills/` em blocos organizados (um *Toggle* por habilidade).
3. **Dica para economizar créditos no plano gratuito do Notion:** envie um único prompt completo contendo o contexto do objetivo + a instrução da habilidade desejada, evitando conversas ping-pong curtas.

### Opção B — No ChatGPT (Projetos / GPT Personalizado / Conector Notion)
1. Crie um **Projeto no ChatGPT** (ou GPT Personalizado) chamado `Assistente de Planejamento`.
2. Cole o conteúdo de `skills/00-instrucao-mestra-assistente.md` nas **Instruções do Projeto**.
3. Anexe os arquivos `skills/01-...` até `skills/06-...` como base de conhecimento do Projeto (ou cole a habilidade desejada quando for testar).
4. **Opcional (Evolução):** se sua conta possuir o conector/app do **Notion no ChatGPT**, autorize apenas a página `Planner Estratégico com IA (Demo)` para o ChatGPT ler o objetivo e sugerir os registros sem copiar e colar.

---

## Parte 3 — Roteiro Rápido de Testes (para validar antes de publicar)

Teste pelo menos **3 a 6 habilidades** usando o estudo de caso fictício (*Lucas Almeida — Transição para Front-end Júnior*):

1. **Teste Habilidade 1:** *"Quero mudar de área para tecnologia, mas não sei por onde começar. Tenho 10h por semana e quero resultados em 10 semanas."* -> Confira se a IA faz o diagnóstico ou gera a tabela de `Objetivos`.
2. **Teste Habilidade 2:** Cole o objetivo gerado e peça o plano de ação -> Confira se a soma de horas respeitou a folga de 15% (`<= 85h` no total).
3. **Teste Habilidade 3:** Informe a agenda fictícia (seg/ter/qui noite + qua leve + sex buffer + sáb manhã + dom revisão) -> Confira se tarefas pesadas foram para energia alta.
4. **Teste Habilidade 4:** Peça os obstáculos -> Confira se cada um tem `Sinal de Alerta` e `Plano B` no formato `SE ... ENTÃO ...`.
5. **Teste Habilidade 5:** Envie os dados da Semana 3 (10h planejadas, 6h realizadas por imprevisto) -> Confira se a IA ajustou a Semana 4 sem propor compensação irreal.
6. **Teste Habilidade 6:** Simule uma semana com apenas 4h livres -> Confira se ela cortou o escopo para 1 micro-entregável.

---

## Parte 4 — Checklist de Prints para o Portfólio

Salve as capturas de tela em `assets/screenshots/` (em PNG) e confira que **nenhum dado pessoal, e-mail, foto ou workspace privado aparece**:

- [ ] `01-planner-visao-geral.png` — Painel do Notion mostrando as bases conectadas e o estudo de caso fictício.
- [ ] `02-relacoes-e-propriedades.png` — Visão da tabela `Plano de Ação` ou `Obstáculos e Planos B` com propriedades preenchidas.
- [ ] `03-habilidade-em-acao.png` — Print da IA (Notion AI ou ChatGPT) respondendo a uma das habilidades com o formato estruturado.
- [ ] `04-revisao-semanal.png` — Print do acompanhamento semanal (Semana 3) com diagnóstico e Top 3 prioridades.

Depois de salvar os prints nessa pasta, basta referenciá-los no `README.md` com `![Descrição](assets/screenshots/nome-do-arquivo.png)` antes do `git push`.
