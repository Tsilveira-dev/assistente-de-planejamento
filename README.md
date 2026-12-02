# Assistente de Planejamento

**Autor:** Tiago Silveira Lima
**Data:** 30/11/2026
**Ferramentas:** Notion e ChatGPT

> **Privacidade:** os testes do assistente usam um objetivo fictício. Os prints do Planner mostram a estrutura dos bancos de dados e um planejamento de projetos de portfólio, sem informações confidenciais nem acesso ao Planner original.

---

## 1. Apresentação

### Finalidade do assistente

O assistente ajuda a **transformar um objetivo em um plano executável** e a acompanhar o andamento dele ao longo das semanas. Ele cobre quatro necessidades: plano de ação, rotina, obstáculos e acompanhamento.

### Problema que resolve

Muitos objetivos não saem do papel por falta de clareza e de organização. As dificuldades mais comuns são:

- o objetivo é vago, sem prazo nem critério de conclusão;
- as tarefas são grandes demais e difíceis de começar;
- o plano não considera o tempo real disponível na rotina;
- os imprevistos não são previstos e derrubam o cronograma;
- o progresso não é revisado, então os atrasos só são percebidos tarde.

O assistente resolve isso guiando a pessoa em etapas: definir o objetivo, quebrar em tarefas pequenas, encaixar na rotina, antecipar obstáculos e revisar o progresso.

---

## 2. Ferramentas e recursos

| Ferramenta | Funcionalidade utilizada |
|---|---|
| **ChatGPT** | Projeto "Assistente de Planejamento", com instruções fixas que definem as 5 skills. Responde aos pedidos de planejamento em português, em formato claro e com tabelas. |
| **Notion** | Planner com 4 bancos de dados relacionados (plano de ação, rotina, obstáculos e acompanhamento), propriedades de status, prazo e prioridade, e relações entre tarefas. |
| **Markdown (.md)** | Formato desta documentação. |

**Como as ferramentas se complementam:** o ChatGPT gera o plano, a distribuição na rotina, a lista de obstáculos e a revisão semanal. O Notion guarda e organiza esse resultado, e cada banco do Planner corresponde a uma habilidade do assistente.

---

## 3. Estrutura do Planner

O Planner é uma página no Notion com **4 bancos de dados**.

### 3.1 Plano de ação

Reúne todas as tarefas do objetivo.

| Propriedade | Tipo | Função |
|---|---|---|
| Tarefa | Título | Nome da tarefa |
| Projeto | Seleção | Qual projeto a tarefa pertence |
| Fase | Seleção | Criação, Desenvolvimento, Testes, Publicação ou Documentação |
| Status | Status | A fazer, Em andamento ou Concluída |
| Prazo | Data | Data limite da tarefa |
| Prioridade | Seleção | Alta, Média ou Baixa |
| Depende de / Libera | Relação | Ligam tarefas entre si (uma tarefa só começa depois de outra) |

### 3.2 Rotina

Define os blocos de tempo que ligam o dia a dia às tarefas.

| Propriedade | Tipo | Função |
|---|---|---|
| Bloco | Título | Nome do bloco (por exemplo, "Bloco de código") |
| Dia da semana | Seleção múltipla | Dias em que o bloco acontece |
| Horário | Texto | Duração ou horário do bloco |
| Foco | Seleção | Código, Revisão e registro, Estudo ou Revisão semanal |
| Projeto | Seleção | Projeto atendido no bloco |
| Prioridade | Seleção | Importância do bloco |

### 3.3 Obstáculos

Registra o que pode dar errado e como reagir.

| Propriedade | Tipo | Função |
|---|---|---|
| Obstáculo | Título | Descrição do risco |
| Projeto | Seleção | Projeto afetado (ou "Geral") |
| Probabilidade | Seleção | Alta, Média ou Baixa |
| Sinal de alerta | Texto | Como perceber que o risco está acontecendo |
| Alternativa | Texto | O que fazer para contornar |
| Status | Status | Previsto, Acontecendo ou Resolvido |

### 3.4 Acompanhamento

Funciona como um diário de bordo semanal, preenchido na revisão de domingo.

| Propriedade | Tipo | Função |
|---|---|---|
| Semana | Título | Identificação da semana |
| Período | Data (intervalo) | Início e fim da semana |
| Tarefas planejadas | Número | Quantas tarefas eram esperadas |
| Tarefas concluídas | Número | Quantas foram feitas |
| O que avançou | Texto | Progresso da semana |
| O que atrasou | Texto | Atrasos e motivos |
| Próximos passos | Texto | O que fazer na semana seguinte |
| Ajuste no plano | Texto | Mudanças de rota |

### 3.5 Relações, visualizações, templates e botões

- **Relações:** a relação "Depende de / Libera" no Plano de ação liga cada tarefa às que ela depende e às que ela libera.
- **Visualizações:** cada banco usa a visualização padrão em tabela.
- **Templates e botões:** não foram usados nesta versão. Seriam evoluções possíveis, como um template de "revisão semanal" e um botão para criar uma nova semana no Acompanhamento.

### 3.6 Evidências

**Visão geral do Planner**

![Visão geral do Planner no Notion](imagens/planner-visao-geral.png)

**Banco Plano de ação**

![Banco Plano de ação no Notion](imagens/planner-plano-de-acao.png)

**Banco Rotina**

![Banco Rotina no Notion](imagens/planner-rotina.png)

**Banco Obstáculos**

![Banco Obstáculos no Notion](imagens/planner-obstaculos.png)

**Banco Acompanhamento**

![Banco Acompanhamento no Notion](imagens/planner-acompanhamento.png)

---

## 4. Skills criadas

As 5 skills estão nas instruções do Projeto no ChatGPT e cobrem o ciclo completo do planejamento.

| # | Skill | Descrição | Função |
|---|---|---|---|
| 1 | **Registrar objetivo** | Reescreve o objetivo em formato claro: o quê, até quando e critério de conclusão. Pede confirmação. | Evitar objetivos vagos e alinhar o entendimento antes de planejar. |
| 2 | **Plano de ação** | Transforma o objetivo em tarefas de até 2h, com prazo, projeto e dependências, em tabela. | Tornar o objetivo executável. |
| 3 | **Adaptar à rotina** | Distribui as tarefas em blocos de horário, conforme a disponibilidade semanal, priorizando os prazos mais próximos. | Garantir que o plano caiba no tempo real da pessoa. |
| 4 | **Obstáculos** | Lista riscos prováveis, o sinal de alerta de cada um e uma alternativa concreta. | Antecipar problemas e reagir cedo. |
| 5 | **Revisar progresso** | Calcula o percentual de avanço da semana, aponta atrasos e propõe próximos passos e ajustes. | Manter o plano vivo e corrigir a rota. |

### Texto das instruções

```
Você é meu assistente de planejamento. Responda sempre em português, de forma clara e direta. Você tem 5 habilidades:

SKILL 1 - Registrar objetivo
Quando eu descrever um objetivo, reescreva em formato claro (o quê, até quando e critério de conclusão) e peça minha confirmação.

SKILL 2 - Plano de ação
Transforme o objetivo em tarefas pequenas (até 2h cada), com prazo, projeto e dependências, em formato de tabela.

SKILL 3 - Adaptar à rotina
Com a minha disponibilidade semanal, distribua as tarefas em blocos de horário, priorizando o que tem prazo mais próximo.

SKILL 4 - Obstáculos
Liste obstáculos prováveis para o plano, o sinal de alerta de cada um e uma alternativa concreta.

SKILL 5 - Revisar progresso
Com o que concluí na semana, calcule o percentual de avanço, aponte atrasos e proponha os próximos passos e ajustes.
```

### Ligação entre as skills e o Planner

| Skill | Banco do Planner |
|---|---|
| 1. Registrar objetivo | Objetivo no topo da página do Planner |
| 2. Plano de ação | Plano de ação |
| 3. Adaptar à rotina | Rotina |
| 4. Obstáculos | Obstáculos |
| 5. Revisar progresso | Acompanhamento |

---

## 5. Demonstração prática

### 5.1 Resultado dos testes

Cada skill foi testada na mesma conversa do Projeto, com um objetivo fictício.

| Skill | Resultado esperado | Resultado obtido |
|---|---|---|
| 1. Registrar objetivo | Objetivo claro com prazo e critérios, e pedido de confirmação | ✅ Atendido |
| 2. Plano de ação | Tabela com tarefas de até 2h, prazo e dependências | ✅ Atendido |
| 3. Adaptar à rotina | Tarefas distribuídas em blocos, respeitando as 2h diárias | ✅ Atendido |
| 4. Obstáculos | Riscos com sinal de alerta e alternativa | ✅ Atendido |
| 5. Revisar progresso | Avanço calculado, atraso apontado e próximos passos | ✅ Atendido |

**Resultado geral:** as 5 skills funcionaram conforme esperado.

### 5.2 Exemplo de execução: skill 5 (Revisar progresso)

**Contexto (fictício):** objetivo de publicar um projeto de portfólio em JavaScript até 31/12/2026, com 2h de estudo por dia.

**Prompt enviado:**

```
Esta semana concluí 2 das 4 tarefas planejadas e uma atrasou por causa de uma prova. Calcule meu avanço e sugira os próximos passos.
```

**Resultado obtido (resumo):**

- **Avanço calculado:** 50% de execução semanal (2 de 4 tarefas). O assistente esclareceu que esse número mede a semana, e não o projeto inteiro.
- **Atraso identificado:** 1 tarefa atrasada por causa da prova, tratada como imprevisto legítimo, sem recomendar sacrificar o descanso.
- **Próximos passos sugeridos:** concluir primeiro a tarefa atrasada, verificar dependências, executar a tarefa pendente e retomar o cronograma normal na semana seguinte.
- **Ajuste de rotina:** manter as 2 horas diárias, usar o sábado como margem de recuperação e preservar as datas das entregas principais.
- **Continuidade:** o assistente pediu quais tarefas ficaram pendentes e em que etapa o projeto está, para atualizar o cronograma.

**Como o resultado vai para o Notion:** o resultado preenche a linha da semana no banco **Acompanhamento** (tarefas concluídas, o que avançou, o que atrasou, próximos passos e ajuste no plano).

### 5.3 Exemplo de execução: skill 2 (Plano de ação)

**Prompt enviado:**

```
Transforme esse objetivo em um plano de ação com tarefas pequenas, prazo e dependências, em tabela.
```

**Resultado obtido (trecho):** o assistente dividiu o trabalho em fases (planejamento, ambiente, desenvolvimento, testes e publicação), cada uma com tabela de tarefas. Exemplo:

| # | Tarefa | Prazo | Duração | Dependência |
|---|---|---|---|---|
| 1 | Pesquisar ideias de projetos | 01/12 | 1h | Nenhuma |
| 2 | Escolher o projeto | 01/12 | 30min | Tarefa 1 |
| 3 | Definir problema e público-alvo | 02/12 | 1h | Tarefa 2 |

Ele também incluiu marcos de acompanhamento e um resumo com total de tarefas e esforço estimado.

### 5.4 Ajuste e melhoria

Ao testar, o assistente pediu o nível de experiência antes de montar o plano. Esse comportamento é positivo, porque o plano depende desse dado. A resposta escolhida no teste influencia a complexidade das tarefas geradas, e por isso é importante confirmar essa informação antes de planejar. Se uma resposta não atende ao esperado, basta ajustar o texto da skill nas instruções e testar de novo.

### 5.5 Evidências

Prints dos testes de cada skill no ChatGPT, feitos com um objetivo fictício.

**Skill 1: Registrar objetivo**

![Skill 1: objetivo registrado e pedido de confirmação](imagens/skill1-objetivo.png)

**Skill 2: Plano de ação**

![Skill 2: plano de ação, parte 1](imagens/skill2-plano-1.png)

![Skill 2: plano de ação, parte 2](imagens/skill2-plano-2.png)

![Skill 2: marcos e indicadores de sucesso](imagens/skill2-plano-3.png)

**Skill 3: Adaptar à rotina**

![Skill 3: cronograma semanal, parte 1](imagens/skill3-rotina-1.png)

![Skill 3: cronograma semanal, parte 2](imagens/skill3-rotina-2.png)

![Skill 3: visão geral da rotina e marcos](imagens/skill3-rotina-3.png)

**Skill 4: Obstáculos**

![Skill 4: matriz de obstáculos e prioridade dos riscos](imagens/skill4-obstaculos-1.png)

![Skill 4: plano de contingência, regras e checklist](imagens/skill4-obstaculos-2.png)

**Skill 5: Revisar progresso**

![Skill 5: cálculo do avanço e análise do atraso](imagens/skill5-progresso-1.png)

![Skill 5: próximos passos e ajuste de rotina](imagens/skill5-progresso-2.png)

---

## 6. Conclusão

O assistente cobre o ciclo completo do planejamento, do objetivo até a revisão semanal, e se conecta ao Planner no Notion, onde cada banco de dados guarda o resultado de uma skill. As 5 skills foram testadas com dados fictícios e responderam como esperado.

**Evoluções possíveis:**

- criar templates de revisão semanal no Notion;
- adicionar botões para gerar novas semanas no Acompanhamento;
- criar visualizações por projeto e por prazo.
