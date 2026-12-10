# Assistente de Planejamento com IA (Notion + Habilidades)

Projeto final com estudo de caso fictício (**Certificação Cloud Architect em 90 dias**), unindo um Planner relacional no Notion a habilidades reutilizáveis de responsabilidade única.

## 1. Problema e Diferencial
Planejamentos costumam falhar quando viram listas estáticas desconectadas da rotina real e sem resposta rápida a atrasos ou imprevistos. O diferencial deste assistente é dividir cada etapa do método em habilidades curtas e reutilizáveis, apoiadas por cinco bases relacionadas no Notion com alertas automáticos de prazo e planos de contingência (`Plano B`).

## 2. Ferramentas Escolhidas e Por Quê
- **Notion:** Centraliza o Planner em bases relacionadas (`Objetivos`, `Diário`, `Tarefas`, `Hábitos` e `Evidências`), com `Rollup`, `Fórmula` de alerta, `Botão` de automação e visões filtradas (`Tarefas da Semana` e `Alertas do Dia`).
- **Assistente de IA (com integração ao Notion):** Permite acionar as habilidades para esclarecer escopo, decompor planos, adaptar a rotina, mapear obstáculos e revisar o progresso com base no contexto registrado.

## 3. Estrutura do Planner (`Planner IA - Estudo de Caso`)
- **Objetivos:** `Nome`, `Prazo Final`, `Status`, `Progresso` (percentual), relacionado a `Tarefas` e `Evidências`.
- **Diário:** `Data`, `Resumo do dia`, `Energia/Foco`, relacionado a `Tarefas` e `Hábitos`.
- **Tarefas:** `Tarefa`, `Etapa`, `Prioridade`, `Status`, `Prazo`, `Obstáculos`, `Plano B`, relações com `Objetivos` e `Diário`, `Rollup` (`Data do Diário`) e `Fórmula` (`Alerta` para `"vence hoje"` / `"atrasado"` / `"no prazo"`).
- **Hábitos:** `Hábito`, `Frequência`, `Ativo`, relação com `Diário` e `Botão de Registro`.
- **Evidências:** `Título`, `Tipo`, `URL`, `Data`, relação com `Objetivos`.

![Visão geral das bases no Notion](images/01-planner-bases.png)
![Hábitos e evidências no Notion](images/02-habitos-evidencias.png)

## 4. Habilidades Reutilizáveis
- **`esclarecer-objetivo`** (`habilidades/01-esclarecer-objetivo.md`): faz perguntas objetivas para alinhar resultado, prazo, disponibilidade semanal e nível atual antes de planejar.
- **`decompor-plano-acao`** (`habilidades/02-decompor-plano-acao.md`): organiza o objetivo em etapas macro sequenciais, entregáveis verificáveis e primeiras tarefas.
- **`adaptar-rotina`** (`habilidades/03-adaptar-rotina.md`): distribui as tarefas conforme a disponibilidade real da semana e o nível de energia/foco.
- **`mapear-obstaculos`** (`habilidades/04-mapear-obstaculos.md`): antecipa bloqueios e define `Plano B` prático para cada tarefa ou hábito.
- **`revisar-progresso`** (`habilidades/05-revisar-progresso.md`): avalia avanços, alertas, atrasos e registros do diário para propor ajustes no próximo ciclo.

## 5. Demonstração Prática (Estudo de Caso Fictício)
- **Objetivo:** *Certificação Cloud Architect (90 dias)* (prazo final: `10/03/2027`, progresso: `25%`).
- **Tarefas e alertas testados:**
  - *Configurar VPC e sub-redes no laboratório cloud* (`08/12/2026`) -> `atrasado`
  - *Resolver 25 questões de IAM e controle de acesso* (`10/12/2026`) -> `vence hoje`
  - *Elaborar mapa mental de alta disponibilidade e failover* (`17/12/2026`) -> `no prazo`
- **Automação de hábito:** Clique no `Botão de Registro` em *Estudar 45 min de arquitetura em nuvem* atualizando o campo `Energia/Foco` no registro `10/12/2026` do `Diário`.
