# Modelagem do Banco de Dados — Prevenção à Evasão Escolar

> TP1 · Banco de Dados · UFCA · Engenharia de Software

## Sumário

1. [Especificação dos Requisitos e Modelo Conceitual](#1-especificação-dos-requisitos-e-modelo-conceitual)
2. [MER](#2-mer)
3. [DER](#3-der)
4. [Esquema Relacional](#4-esquema-relacional)
5. [Normalização](#5-normalização)
6. [Amostra de Dados](#6-amostra-de-dados)
7. [Consultas em Linguagem Natural](#7-consultas-em-linguagem-natural)

---

## 1. Especificação dos Requisitos e Modelo Conceitual

### 1.1 Contexto e problema

Uma escola pública da região do Cariri tem observado um aumento no número de estudantes que abandonam o curso antes da conclusão. Os professores percebem sinais de alerta, como faltas frequentes, queda no desempenho e pouco engajamento nas atividades, mas essas informações ficam distribuídas em registros diferentes (por exemplo, diários de classe, planilhas de notas e anotações da coordenação). Sem uma visão unificada, a identificação precoce das situações de risco e a adoção de ações preventivas ficam comprometidas.

Este trabalho propõe o projeto de um banco de dados que **centralize frequência, desempenho e engajamento** dos estudantes, **registre alertas de risco de evasão** e **documente as intervenções** realizadas pela escola, permitindo que gestores, professores e estudantes acompanhem cada caso desde o primeiro sinal de risco até o resultado da ação.

**Objetivos específicos do banco de dados:**

1. Reunir em um único lugar os dados de matrícula, frequência, avaliações e atividades de cada aluno.
2. Registrar alertas de risco de evasão, indicando qual fator os motivou e quando.
3. Registrar as intervenções feitas para cada alerta e o seu resultado.
4. Registrar a ocorrência da evasão, com data e motivo, para permitir análises posteriores.
5. Permitir consultas que apoiem a decisão da gestão (por turma, por ano letivo, por tipo de intervenção).

### 1.2 Questão de pesquisa

> Como um sistema poderia auxiliar gestores, professores e estudantes a identificar precocemente situações de risco e contribuir para reduzir a evasão escolar?

### 1.3 Escopo

**Dentro do escopo:**

- Cadastro de pessoas e seus papéis (aluno, professor, gestor, responsável).
- Estrutura acadêmica: turmas, disciplinas e ofertas de disciplina.
- Matrículas e sua situação ao longo do ano letivo.
- Registro de aulas e da frequência por aula.
- Registro de avaliações, atividades e notas.
- Alertas de risco de evasão e catálogo de fatores de risco.
- Intervenções realizadas e seus resultados.
- Motivos de evasão.

**Fora do escopo (nesta versão):**

- Gestão financeira, merenda e transporte escolar.
- Grade de horários e alocação de salas.
- Envio de mensagens e notificações às famílias.
- Autenticação e perfis de acesso dos usuários (aspectos de implementação do sistema).
- Dados socioeconômicos detalhados das famílias.

### 1.4 Atores

| Ator | O que registra | O que consulta |
|---|---|---|
| **Gestor** (diretor, coordenador, orientador) | Intervenções; motivo de evasão; situação da matrícula | Alertas e indicadores de evasão por turma e por ano letivo; histórico de intervenções |
| **Professor** | Aulas, frequência, avaliações, atividades e notas das ofertas pelas quais é responsável; intervenções | Alertas dos seus alunos; frequência e desempenho das suas turmas |
| **Aluno** | (não registra dados no banco) | Sua própria frequência, notas e situação de matrícula |
| **Responsável** | (não registra dados no banco) | Frequência, notas e situação de matrícula do(s) aluno(s) pelo(s) qual(is) responde |
| **Sistema** (ator automático) | Alertas de risco, quando um critério definido nas regras de negócio é atingido | — |

### 1.5 Requisitos de informação

| ID | Requisito |
|---|---|
| RI01 | O sistema deve registrar os dados pessoais de alunos, professores, gestores e responsáveis, e permitir que uma mesma pessoa exerça mais de um papel. |
| RI02 | O sistema deve registrar o vínculo entre alunos e seus responsáveis, com o grau de parentesco e a indicação do responsável principal. |
| RI03 | O sistema deve registrar turmas, disciplinas e as ofertas de disciplina (qual professor leciona qual disciplina em qual turma). |
| RI04 | O sistema deve registrar a matrícula do aluno em uma turma, com data e situação (ativa, transferida, concluída ou evadida). |
| RI05 | O sistema deve registrar cada aula ministrada em uma oferta, com data e conteúdo. |
| RI06 | O sistema deve registrar a presença ou falta de cada aluno em cada aula, com justificativa quando houver. |
| RI07 | O sistema deve registrar avaliações e atividades (com tipo, período letivo e data) e a nota obtida por cada aluno, incluindo se a atividade foi entregue. |
| RI08 | O sistema deve manter um catálogo de fatores de risco de evasão (por exemplo, frequência baixa e queda de desempenho). |
| RI09 | O sistema deve registrar alertas de risco por aluno, com o fator que o originou, a data, o nível e o status. |
| RI10 | O sistema deve registrar as intervenções realizadas para cada alerta, com data, tipo, responsável pelo registro e resultado. |
| RI11 | O sistema deve registrar, quando ocorrer a evasão, a data de saída e o motivo, escolhido de um catálogo de motivos. |

### 1.6 Regras de negócio

| ID | Regra |
|---|---|
| RN01 | Toda pessoa cadastrada possui CPF único. Uma mesma pessoa pode ter mais de um papel (por exemplo, professor e gestor). |
| RN02 | Um aluno pode ter vários responsáveis e um responsável pode responder por vários alunos. Todo aluno possui ao menos um responsável, e no máximo um deles é o responsável principal. |
| RN03 | Um aluno possui no máximo uma matrícula ativa por ano letivo. |
| RN04 | A situação de uma matrícula é uma das seguintes: ativa, transferida, concluída ou evadida. |
| RN05 | Uma matrícula com situação "evadida" exige data de saída e motivo de evasão. Nas demais situações, o motivo de evasão deve ficar vazio. |
| RN06 | Uma oferta associa uma turma, uma disciplina e um professor responsável. Uma disciplina tem uma única oferta por turma. |
| RN07 | Toda aula pertence a uma única oferta e é identificada por um número sequencial dentro dela. Não existe aula sem oferta. |
| RN08 | A frequência é registrada por aluno e por aula, com no máximo um registro por par aluno/aula. Só é registrada frequência de aluno com matrícula na turma da oferta da aula. |
| RN09 | Quando a frequência de um aluno ficar abaixo de 75% das aulas em um período, o sistema gera um alerta de risco com o fator "frequência baixa". (A Lei de Diretrizes e Bases, Lei nº 9.394/1996, art. 24, VI, exige frequência mínima de 75% do total de horas letivas para aprovação.) |
| RN10 | Toda avaliação ou atividade pertence a uma oferta e a um período letivo. A nota de um aluno em uma avaliação deve estar entre 0 e o valor máximo da avaliação, com no máximo uma nota por par aluno/avaliação. |
| RN11 |Quando a média de um aluno em uma disciplina cair 2,0 pontos ou mais em relação ao período letivo anterior (ou ficar abaixo de 6,0), o sistema gera um alerta de risco com o fator 'queda de desempenho'|
| RN12 | Todo alerta de risco pertence a um aluno, possui um fator de risco, uma data, um nível (baixo, médio ou alto) e um status (aberto, em acompanhamento ou resolvido). |
| RN13 | Toda intervenção está ligada a um único alerta e é registrada por um professor ou gestor. Um alerta pode ter várias intervenções. |

### 1.7 Modelo conceitual (visão geral)

O modelo é organizado em quatro módulos. Os detalhes de atributos, chaves e cardinalidades de cada entidade estão na seção do MER.

#### 1.7.1 Entidades por módulo

| Módulo | Entidade | Descrição | Tipo |
|---|---|---|---|
| **A – Pessoas** | `PESSOA` | Dados comuns a qualquer pessoa do sistema | Supertipo |
| | `ALUNO` | Estudante da escola | Subtipo de `PESSOA` |
| | `PROFESSOR` | Docente responsável por ofertas de disciplina | Subtipo de `PESSOA` |
| | `GESTOR` | Diretor, coordenador ou orientador | Subtipo de `PESSOA` |
| | `RESPONSAVEL` | Responsável legal ou familiar do aluno | Subtipo de `PESSOA` |
| **B – Estrutura acadêmica** | `TURMA` | Grupo de alunos em um ano letivo | Forte |
| | `DISCIPLINA` | Componente curricular | Forte |
| | `OFERTA` | Disciplina lecionada por um professor em uma turma | Associativa |
| | `MATRICULA` | Vínculo de um aluno com uma turma, com situação | Associativa |
| **C – Frequência e desempenho** | `AULA` | Aula ministrada em uma oferta | **Fraca** (de `OFERTA`) |
| | `AVALIACAO` | Prova, trabalho ou atividade de uma oferta | Forte |
| **D – Risco e ação** | `FATOR_RISCO` | Catálogo de fatores que indicam risco de evasão | Forte |
| | `ALERTA_RISCO` | Sinal de risco identificado para um aluno | Forte |
| | `INTERVENCAO` | Ação realizada em resposta a um alerta | Forte |
| | `MOTIVO_EVASAO` | Catálogo de motivos de evasão | Forte |

#### 1.7.2 Relacionamentos principais

| Relacionamento | Entidades | Cardinalidade | Atributos do relacionamento |
|---|---|---|---|
| Responde por | `ALUNO` – `RESPONSAVEL` | **N:M** | parentesco, responsável principal |
| Matricula-se | `ALUNO` – `TURMA` (via `MATRICULA`) | **N:M** | data de matrícula, situação, data de saída |
| Leciona | `TURMA` – `DISCIPLINA` (via `OFERTA`) | **N:M** | professor responsável |
| Responsável pela oferta | `PROFESSOR` – `OFERTA` | 1:N | — |
| Frequenta | `ALUNO` – `AULA` | **N:M** | presente, justificativa |
| É avaliado em | `ALUNO` – `AVALIACAO` | **N:M** | nota, entregue |
| Possui aula | `OFERTA` – `AULA` | 1:N (identificador) | — |
| Possui avaliação | `OFERTA` – `AVALIACAO` | 1:N | — |
| Recebe alerta | `ALUNO` – `ALERTA_RISCO` | 1:N | — |
| Originado por | `FATOR_RISCO` – `ALERTA_RISCO` | 1:N | — |
| Gera intervenção | `ALERTA_RISCO` – `INTERVENCAO` | 1:N | — |
| Registra intervenção | `PROFESSOR` ou `GESTOR` – `INTERVENCAO` | 1:N | — |
| Justifica evasão | `MOTIVO_EVASAO` – `MATRICULA` | 1:N (opcional) | — |

#### 1.7.3 Hierarquia (generalização/especialização)

`PESSOA` é o supertipo, com os subtipos `ALUNO`, `PROFESSOR`, `GESTOR` e `RESPONSAVEL`.

- **Sobreposta:** uma pessoa pode ter mais de um papel (um professor pode ser também coordenador; um responsável pode ser professor da escola).
- **Total:** toda pessoa cadastrada exerce ao menos um dos papéis.
- **Por que uma hierarquia:** evita repetir nome, CPF, contato e data de nascimento em quatro tabelas, e mantém o CPF único em um só lugar (RN01). Cada subtipo ainda tem atributos e relacionamentos próprios (por exemplo, só o aluno se matricula).
- **Estratégia de mapeamento:** uma tabela por subtipo, com a chave primária compartilhada com `PESSOA` (PK e FK ao mesmo tempo). A justificativa e a comparação com as alternativas (tabela única; apenas tabelas dos subtipos) estão na seção do esquema relacional.

#### 1.7.4 Entidade fraca

`AULA` é entidade fraca de `OFERTA`: só existe dentro de uma oferta, e seu número (`nr_aula`, chave parcial) é sequencial apenas dentro dela. A identificação completa de uma aula é o par (oferta, `nr_aula`) (RN07).

#### 1.7.5 Atendimento aos requisitos mínimos da especificação

| Requisito do trabalho | Atendimento |
|---|---|
| ≥ 8 entidades | 15 entidades |
| ≥ 2 relacionamentos N:M | 5 (responde por, matricula-se, leciona, frequenta, é avaliado em) |
| Entidade fraca **ou** hierarquia, com mapeamento justificado | Ambas: `AULA` (entidade fraca) e `PESSOA` e seus subtipos (hierarquia) |

---
## 2. MER

**Responsável:** Gledson Do Nascimento Silva

Modelo Entidade-Relacionamento (textual e conceitual) **"Educação: Evasão Escolar"** (notação de Chen).

**Legenda**

- **Atributo em negrito** = identificador (ou chave parcial, quando indicado).
- `1`, `N`, `M` = cardinalidade máxima de cada lado do relacionamento.
- Participação **total** = todas as ocorrências da entidade participam do relacionamento (linha dupla no DER). Participação **parcial** = linha simples.

**Módulos**

- A — Pessoas
- B — Estrutura acadêmica
- C — Frequência e desempenho
- D — Risco e ação

---

### A — Pessoas

#### Entidades

- **PESSOA** (**CPF**, nome, contato, data_nascimento)
- **RESPONSAVEL** — especialização de `PESSOA` (sem atributos próprios)
- **ALUNO** (`codigo_aluno`) — especialização de `PESSOA`
- **PROFESSOR** (`formacao`) — especialização de `PESSOA`
- **GESTOR** (`cargo`) — especialização de `PESSOA`

#### Generalização / Especialização

- **ISA:** `PESSOA` se especializa em `RESPONSAVEL`, `ALUNO`, `PROFESSOR` e `GESTOR`.
  - Restrição: **total e sobreposta** (toda `PESSOA` exerce ao menos um dos papéis e pode exercer mais de um simultaneamente).

#### Relacionamentos

- **responde_por**
  - Entidades: `RESPONSAVEL` (M) — `ALUNO` (N)
  - Cardinalidade: `N:M`
  - Participação: `ALUNO` total; `RESPONSAVEL` parcial
  - Atributos: `parentesco`, `responsavel_principal`
  - Leitura: um `RESPONSAVEL` responde por vários `ALUNO`s; todo `ALUNO` possui ao menos um `RESPONSAVEL` (RN02).

---

### B — Estrutura acadêmica

#### Entidades

- **TURMA** (`nome`, `ano_letivo`)
- **DISCIPLINA** (`nome`, `carga_horaria`)
- **MOTIVO_EVASAO** (`descricao`)
- **OFERTA** (entidade associativa — sem atributos próprios)
- **MATRICULA** (entidade associativa — `data_matricula`, `situacao`, `data_saida`)
- Entidades de outros módulos usadas aqui: `ALUNO` (A), `PROFESSOR` (A)

#### Relacionamentos

- **faz** (compõe a entidade associativa `MATRICULA`)
  - Entidades: `ALUNO` (1) — `MATRICULA` (N)
  - Cardinalidade: `1:N`
  - Participação: `MATRICULA` total; `ALUNO` parcial
  - Leitura: um `ALUNO` realiza várias `MATRICULA`s ao longo do tempo; toda `MATRICULA` pertence a um único `ALUNO`.

- **refere_se_a** (compõe a entidade associativa `MATRICULA`)
  - Entidades: `TURMA` (1) — `MATRICULA` (N)
  - Cardinalidade: `1:N`
  - Participação: `MATRICULA` total; `TURMA` parcial
  - Leitura: uma `TURMA` possui várias `MATRICULA`s; toda `MATRICULA` refere-se a uma única `TURMA`.

- **justifica_evasao**
  - Entidades: `MOTIVO_EVASAO` (1) — `MATRICULA` (N)
  - Cardinalidade: `1:N`
  - Participação: parcial em ambos (obrigatória para `MATRICULA` apenas quando `situacao = 'evadida'`, conforme RN05)
  - Leitura: um `MOTIVO_EVASAO` pode justificar várias `MATRICULA`s evadidas; uma `MATRICULA` possui no máximo um `MOTIVO_EVASAO`.

- **tem_oferta** (compõe a entidade associativa `OFERTA`)
  - Entidades: `TURMA` (1) — `OFERTA` (N)
  - Cardinalidade: `1:N`
  - Participação: `OFERTA` total; `TURMA` parcial
  - Leitura: uma `TURMA` possui várias `OFERTA`s de disciplinas; toda `OFERTA` pertence a uma única `TURMA`.

- **e_ofertada** (compõe a entidade associativa `OFERTA`)
  - Entidades: `DISCIPLINA` (1) — `OFERTA` (N)
  - Cardinalidade: `1:N`
  - Participação: `OFERTA` total; `DISCIPLINA` parcial
  - Leitura: uma `DISCIPLINA` pode ser ofertada em várias turmas (`OFERTA`s); toda `OFERTA` corresponde a uma única `DISCIPLINA`.

- **leciona**
  - Entidades: `PROFESSOR` (1) — `OFERTA` (N)
  - Cardinalidade: `1:N`
  - Participação: `OFERTA` total; `PROFESSOR` parcial
  - Leitura: um `PROFESSOR` leciona várias `OFERTA`s; toda `OFERTA` tem um único `PROFESSOR` responsável (RN06).

---

### C — Frequência e desempenho

#### Entidades

- **AULA** (**nr_aula**, `data_aula`, `conteudo`) — **entidade fraca**; `nr_aula` é chave parcial; identificada por `OFERTA`
- **AVALIACAO** (`tipo`, `periodo_letivo`, `data_avaliacao`, `valor_maximo`)
- Entidades de outros módulos usadas aqui: `ALUNO` (A), `OFERTA` (B)

#### Relacionamentos

- **possui_aula** (relacionamento identificador)
  - Entidades: `OFERTA` (1) — `AULA` (N)
  - Cardinalidade: `1:N`
  - Participação: `AULA` total; `OFERTA` parcial
  - Leitura: uma `OFERTA` possui várias `AULA`s; toda `AULA` depende de uma `OFERTA` para ser identificada (RN07).

- **possui_avaliacao**
  - Entidades: `OFERTA` (1) — `AVALIACAO` (N)
  - Cardinalidade: `1:N`
  - Participação: `AVALIACAO` total; `OFERTA` parcial
  - Leitura: uma `OFERTA` possui várias `AVALIACAO`s; toda `AVALIACAO` pertence a uma `OFERTA` (RN10).

- **frequenta**
  - Entidades: `ALUNO` (N) — `AULA` (M)
  - Cardinalidade: `N:M`
  - Participação: parcial em ambos
  - Atributos: `presente`, `justificativa`
  - Leitura: um `ALUNO` frequenta várias `AULA`s; uma `AULA` é frequentada por vários `ALUNO`s (RN08).

- **e_avaliado_em**
  - Entidades: `ALUNO` (N) — `AVALIACAO` (M)
  - Cardinalidade: `N:M`
  - Participação: parcial em ambos
  - Atributos: `nota`, `entregue`
  - Leitura: um `ALUNO` é avaliado em várias `AVALIACAO`s; uma `AVALIACAO` avalia vários `ALUNO`s (RN10).

---

### D — Risco e ação

#### Entidades

- **FATOR_RISCO** (`nome`, `descricao`)
- **ALERTA_RISCO** (`data_alerta`, `nivel`, `status`)
- **INTERVENCAO** (`data_intervencao`, `tipo`, `resultado`)
- Entidades de outros módulos usadas aqui: `ALUNO` (A), `PROFESSOR` (A), `GESTOR` (A)

#### Relacionamentos

- **recebe**
  - Entidades: `ALUNO` (1) — `ALERTA_RISCO` (N)
  - Cardinalidade: `1:N`
  - Participação: `ALERTA_RISCO` total; `ALUNO` parcial
  - Leitura: um `ALUNO` recebe vários `ALERTA_RISCO`s; todo `ALERTA_RISCO` pertence a um único `ALUNO` (RN12).

- **originado_por**
  - Entidades: `FATOR_RISCO` (1) — `ALERTA_RISCO` (N)
  - Cardinalidade: `1:N`
  - Participação: `ALERTA_RISCO` total; `FATOR_RISCO` parcial
  - Leitura: todo `ALERTA_RISCO` é originado por um `FATOR_RISCO`; um `FATOR_RISCO` pode originar vários `ALERTA_RISCO`s (RN12).

- **gera**
  - Entidades: `ALERTA_RISCO` (1) — `INTERVENCAO` (N)
  - Cardinalidade: `1:N`
  - Participação: `INTERVENCAO` total; `ALERTA_RISCO` parcial
  - Leitura: um `ALERTA_RISCO` gera várias `INTERVENCAO`s; toda `INTERVENCAO` está vinculada a um único `ALERTA_RISCO` (RN13).

- **registra**
  - Entidades: `PROFESSOR` (1) ou `GESTOR` (1) — `INTERVENCAO` (N)
  - Cardinalidade: `1:N`
  - Participação: `INTERVENCAO` total (arco exclusivo); `PROFESSOR` e `GESTOR` parciais
  - Restrição: cada `INTERVENCAO` é registrada por **exatamente um** `PROFESSOR` **ou** **um** `GESTOR` (RN13).
  - Leitura: um `PROFESSOR` ou um `GESTOR` registra várias `INTERVENCAO`s.

## 3. DER

**Responsável:** Gledson Do Nascimento Silva

**Diagrama Entidade-Relacionamento (DER)**  
**Notação:** Chen

---

## Representação Gráfica

![DER de Evasão Escolar](tp1/tp1/img/DER_Evasao_Escolar.png.jpg.jpeg)

---

## 1. Entidades e Atributos

| Entidade | Atributos |
|---|---|
| **PESSOA** | `CPF` (identificador), `nome`, `contato`, `data_nascimento` |
| **RESPONSAVEL** | — (sem atributos próprios) |
| **ALUNO** | — (codigo_aluno (único)) |
| **PROFESSOR** | — (formacao) |
| **GESTOR** | — (cargo) |
| **MATRICULA** | `data_matricula`, `situacao`, `data_saida` |
| **TURMA** | `nome, ano_letivo` |
| **DISCIPLINA** |`´nome` |
| **OFERTA** | — (sem atributos próprios) |
| **MOTIVO_EVASAO** | — (numero_sequencial´´)descricao |
| **AULA** (entidade fraca) | `numero_sequencial` (chave parcial), `data`, `conteudo` |
| **AVALIACAO** | `tipo`, `periodo_letivo`, `data`, `valor_maximo` |
| **INTERVENCAO** | `data`, `tipo`, `responsavel_registro`, `resultado` |
| **ALERTA_RISCO** | `data`, `nivel`, `status` |
| **FATOR_RISCO** | — (sem atributos próprios) |

### Atributos de relacionamentos

| Relacionamento | Atributos |
|---|---|
| **responde_por** | `responsavel_principal`, `parentesco` |
| **frequenta** | `presente`, `justificativa` |
| **é_avaliado_em** | `nota`, `entregue` |

---

## 2. Especialização (ISA)

A especialização apresenta **PESSOA** como supertipo e **RESPONSAVEL**, **ALUNO**, **PROFESSOR** e **GESTOR** como subtipos. A restrição é **total e sobreposta**: toda pessoa é ao menos um dos subtipos e pode ser mais de um ao mesmo tempo.

| Classificação | Entidade | Cardinalidade |
|---|---|---|
| Supertipo | **PESSOA** | `(1,1)` |
| Subtipo | **RESPONSAVEL** | `(0,1)` |
| Subtipo | **ALUNO** | `(0,1)` |
| Subtipo | **PROFESSOR** | `(0,1)` |
| Subtipo | **GESTOR** | `(0,1)` |

---

### 3.3 Relacionamentos e Cardinalidades

> **Nota sobre entidades associativas:** `MATRICULA` e `OFERTA` representam, respectivamente, os relacionamentos `N:M` entre `ALUNO`–`TURMA` e `TURMA`–`DISCIPLINA`–`PROFESSOR` descritos na Seção 1.7.2, materializados como entidades associativas no DER para permitir que outras entidades se relacionem com eles (`MOTIVO_EVASAO` com `MATRICULA`; `AULA` e `AVALIACAO` com `OFERTA`).

| Relacionamento | Entidade A (participação) | Entidade B (participação) | Cardinalidade |
|---|---|---|---|
| **responde_por** | `RESPONSAVEL` `(0..*)` | `ALUNO` `(1..*)` | `N:M` |
| **faz** | `ALUNO` `(0..*)` | `MATRICULA` `(1..1)` | `1:N` |
| **refere_se_a** | `TURMA` `(0..*)` | `MATRICULA` `(1..1)` | `1:N` |
| **justifica_evasao** | `MOTIVO_EVASAO` `(0..*)` | `MATRICULA` `(0..1)` | `1:N` |
| **tem_oferta** | `TURMA` `(0..*)` | `OFERTA` `(1..1)` | `1:N` |
| **e_ofertada** | `DISCIPLINA` `(0..*)` | `OFERTA` `(1..1)` | `1:N` |
| **leciona** | `PROFESSOR` `(0..*)` | `OFERTA` `(1..1)` | `1:N` |
| **possui_aula** *(identificador)* | `OFERTA` `(0..*)` | `AULA` `(1..1)` | `1:N` |
| **possui_avaliacao** | `OFERTA` `(0..*)` | `AVALIACAO` `(1..1)` | `1:N` |
| **frequenta** | `ALUNO` `(0..*)` | `AULA` `(0..*)` | `N:M` |
| **e_avaliado_em** | `ALUNO` `(0..*)` | `AVALIACAO` `(0..*)` | `N:M` |
| **recebe** | `ALUNO` `(0..*)` | `ALERTA_RISCO` `(1..1)` | `1:N` |
| **originado_por** | `FATOR_RISCO` `(0..*)` | `ALERTA_RISCO` `(1..1)` | `1:N` |
| **gera** | `ALERTA_RISCO` `(0..*)` | `INTERVENCAO` `(1..1)` | `1:N` |
| **registra** *(arco exclusivo)* | `PROFESSOR` `(0..*)` | `INTERVENCAO` `(0..1)` | `1:N` |
| **registra** *(arco exclusivo)* | `GESTOR` `(0..*)` | `INTERVENCAO` `(0..1)` | `1:N` |
---

## 4. Observação

Este documento apresenta a estrutura do Diagrama Entidade-Relacionamento (DER), contemplando as entidades, seus atributos, a especialização ISA e os relacionamentos com suas respectivas cardinalidades.

---

## 4. Esquema Relacional

**Responsável:** [Pedro igor medeiros]

O MER/DER (15 entidades) resulta em **18 tabelas**: 15 de entidades e 3 de relacionamentos N:M.

### 4.1 Convenções

- Nomes em português, `snake_case`, no singular, sem abreviações. Chave primária de entidade forte: `id_<entidade>`, inteira e gerada automaticamente.
- Nas tabelas abaixo, **negrito** marca a chave primária (ou parte dela), `FK → x` indica chave estrangeira e `UQ` indica valor único.
- Domínios fechados (situação, nível, status...) ficam em minúsculas e sem acento, e os valores permitidos são restringidos por `CHECK`.

### 4.2 Tabelas

#### Módulo A — Pessoas

| Tabela | Colunas | Observações |
|---|---|---|
| `pessoa` | **id_pessoa**, cpf (UQ), nome, contato, data_nascimento | RN01: CPF único, com 11 dígitos |
| `aluno` | **id_aluno** (FK → pessoa), codigo_aluno (UQ) | PK compartilhada com `pessoa` |
| `professor` | **id_professor** (FK → pessoa), formacao | PK compartilhada com `pessoa` |
| `gestor` | **id_gestor** (FK → pessoa), cargo | Cargo: diretor, coordenador ou orientador |
| `responsavel` | **id_responsavel** (FK → pessoa) | Sem atributos próprios |
| `aluno_responsavel` | **id_aluno** (FK → aluno), **id_responsavel** (FK → responsavel), parentesco, responsavel_principal | N:M. RN02: no máximo um responsável principal por aluno |

#### Módulo B — Estrutura acadêmica

| Tabela | Colunas | Observações |
|---|---|---|
| `turma` | **id_turma**, nome, ano_letivo | `UQ (nome, ano_letivo)` |
| `disciplina` | **id_disciplina**, nome (UQ), carga_horaria | |
| `motivo_evasao` | **id_motivo_evasao**, descricao (UQ) | Catálogo |
| `oferta` | **id_oferta**, id_turma (FK → turma), id_disciplina (FK → disciplina), id_professor (FK → professor) | Associativa. RN06: `UQ (id_turma, id_disciplina)` |
| `matricula` | **id_matricula**, id_aluno (FK → aluno), id_turma (FK → turma), data_matricula, situacao, data_saida, id_motivo_evasao (FK → motivo_evasao, opcional) | Associativa. RN04: situação ativa, transferida, concluida ou evadida. RN05: `CHECK` exige data de saída e motivo quando evadida, e motivo vazio nas demais |

#### Módulo C — Frequência e desempenho

| Tabela | Colunas | Observações |
|---|---|---|
| `aula` | **id_oferta** (FK → oferta), **nr_aula**, data_aula, conteudo | Entidade fraca de `oferta`, com PK composta. Removida junto com a oferta (`ON DELETE CASCADE`) |
| `frequencia` | **id_aluno** (FK → aluno), **id_oferta** e **nr_aula** (FK composta → aula), presente, justificativa | N:M. Justificativa só existe quando `presente` é falso |
| `avaliacao` | **id_avaliacao**, id_oferta (FK → oferta), tipo, periodo_letivo, data_avaliacao, valor_maximo | Tipo: prova, trabalho ou atividade. Período de 1 a 4 (bimestres) |
| `nota` | **id_aluno** (FK → aluno), **id_avaliacao** (FK → avaliacao), nota, entregue | N:M. Sem entrega, a nota é nula. A nota deve ficar entre 0 e `valor_maximo` (RN10) |

#### Módulo D — Risco e ação

| Tabela | Colunas | Observações |
|---|---|---|
| `fator_risco` | **id_fator_risco**, nome (UQ), descricao | Catálogo. Ex.: `frequencia_baixa`, `queda_desempenho` |
| `alerta_risco` | **id_alerta_risco**, id_aluno (FK → aluno), id_fator_risco (FK → fator_risco), data_alerta, nivel, status | RN12. Nível: baixo, medio ou alto. Status: aberto, em_acompanhamento ou resolvido |
| `intervencao` | **id_intervencao**, id_alerta_risco (FK → alerta_risco), id_professor (FK → professor), id_gestor (FK → gestor), data_intervencao, tipo, resultado | RN13: `CHECK` exige exatamente um entre `id_professor` e `id_gestor`. Tipo (proposta): conversa_com_aluno, contato_com_responsavel, reforco_escolar ou encaminhamento. Resultado (proposta): em_andamento, efetivo, parcialmente_efetivo ou sem_efeito |

### 4.3 Estratégia de mapeamento da hierarquia

`PESSOA` é supertipo de `ALUNO`, `PROFESSOR`, `GESTOR` e `RESPONSAVEL` (especialização total e sobreposta). Foi adotada **uma tabela para o supertipo e uma para cada subtipo**, com a PK do subtipo compartilhada com `pessoa` (PK e FK ao mesmo tempo).

- **Tabela única:** teria muitas colunas nulas (`codigo_aluno`, `formacao`, `cargo`) e não representaria bem quem exerce dois papéis.
- **Apenas subtipos:** repetiria CPF, nome e contato em quatro tabelas, com risco de divergência, e o CPF único (RN01) não seria garantido entre elas.
- **Supertipo + subtipos (adotada):** cada pessoa tem uma única linha com CPF único, e cada papel acrescenta uma linha na tabela do subtipo.

**Custos aceitos:** obter o nome do aluno exige uma junção com `pessoa`, e a regra "toda pessoa exerce ao menos um papel" não é imposta por PK/FK, e sim pela aplicação.

### 4.4 Entidade fraca, N:M e entidades associativas

- **Entidade fraca `AULA`:** a PK é composta por `(id_oferta, nr_aula)`, ou seja, a chave da oferta mais a chave parcial `nr_aula` (RN07). O par é único, mas a numeração sequencial fica a cargo da aplicação.
- **Relacionamentos N:M:** viram tabelas com PK composta pelas chaves das entidades: `aluno_responsavel` `(id_aluno, id_responsavel)`, `frequencia` `(id_aluno, id_oferta, nr_aula)` e `nota` `(id_aluno, id_avaliacao)`.
- **`MATRICULA` e `OFERTA`:** têm PK substituta, porque `aula` e `avaliacao` referenciam a oferta por uma única coluna. A chave natural da oferta é protegida por `UNIQUE`. Em `matricula` não há `UNIQUE (id_aluno, id_turma)`, para permitir que um aluno evadido volte à mesma turma.

### 4.5 Regras de negócio que não cabem em restrições simples

Tudo que cabe em PK, FK, `UNIQUE` e `CHECK` está nas tabelas acima. Três regras envolvem mais de uma tabela e precisam ser validadas na implementação:

| Regra | Por que PK, FK, `UNIQUE` e `CHECK` não bastam |
|---|---|
| RN03: uma matrícula ativa por aluno em cada ano letivo | O ano letivo está em `turma`, e uma restrição em `matricula` não enxerga outra tabela |
| RN08: frequência só de aluno matriculado na turma da oferta | Exige consultar `matricula` e `oferta` |
| RN10: nota não pode passar do valor máximo | O limite está em `avaliacao` |

As regras RN09 e RN11 (geração dos alertas por frequência baixa e queda de desempenho) são calculadas por consulta ou pela aplicação. A regra "todo aluno tem ao menos um responsável" (RN02) também é validada pela aplicação.


---

## 5. Normalização

**Responsável:** João Gabriel de Alencar Fonseca

Para validar o modelo até a 3FN, partimos de uma tabela única que simula os registros antes dispersos em diários e planilhas da escola (`BOLETIM`).

### 5.1 Tabela problemática (não normalizada)

```text
BOLETIM(
  id_aluno, cpf_aluno, nome_aluno, dt_nasc_aluno,
  responsaveis,
  id_turma, nome_turma, ano_letivo,
  dt_matricula, situacao, dt_saida, id_motivo_evasao, desc_motivo_evasao,
  id_disciplina, nome_disciplina, id_professor, cpf_professor, nome_professor,
  avaliacao, tipo_avaliacao, periodo_letivo, dt_avaliacao, valor_max, nota, entregue
)
```

Problemas encontrados:
- `responsaveis` não é atômico: agrupa múltiplos responsáveis e parentescos em um único campo (ex.: "Maria (Mãe, principal); José (Pai)").
- Redundância e dependências parciais: dados do aluno, da turma, da matrícula e da oferta se repetem a cada avaliação lançada.
- Dependências transitivas: nome_professor e cpf_professor dependem de id_professor, e desc_motivo_evasao depende de id_motivo_evasao.

### 5.2 Dependências funcionais

Com base nas regras de negócio da seção 1.6:

- id_aluno -> cpf_aluno, nome_aluno, dt_nasc_aluno (RN01)
- (id_aluno, id_responsavel) -> parentesco, responsavel_principal (RN02)
- id_turma -> nome_turma, ano_letivo (RI03)
- (id_aluno, id_turma) -> dt_matricula, situacao, dt_saida, id_motivo_evasao (RN03, RN04, RN05)
- id_motivo_evasao -> desc_motivo_evasao (RI11, RN05)
- id_disciplina -> nome_disciplina (RI03)
- (id_turma, id_disciplina) -> id_professor (RN06: uma oferta por disciplina/turma)
- id_professor -> cpf_professor, nome_professor (RN01)
- (id_turma, id_disciplina, avaliacao) -> tipo_avaliacao, periodo_letivo, dt_avaliacao, valor_max (RN10)
- (id_aluno, id_turma, id_disciplina, avaliacao) -> nota, entregue (RN10)

### 5.3 1FN

Eliminam-se atributos multivalorados e compostos. O campo `responsaveis` é separado para uma relação própria com atributos atômicos, e define-se a chave primária composta da tabela principal:

- BOLETIM_1FN(id_aluno, cpf_aluno, nome_aluno, dt_nasc_aluno, id_turma, nome_turma, ano_letivo, dt_matricula, situacao, dt_saida, id_motivo_evasao, desc_motivo_evasao, id_disciplina, nome_disciplina, id_professor, cpf_professor, nome_professor, avaliacao, tipo_avaliacao, periodo_letivo, dt_avaliacao, valor_max, nota, entregue) — PK: (id_aluno, id_turma, id_disciplina, avaliacao)
- RESPONSAVEL(id_responsavel, cpf_responsavel, nome_responsavel) — PK: (id_responsavel)
- ALUNO_RESPONSAVEL(id_aluno, id_responsavel, parentesco, responsavel_principal) — PK: (id_aluno, id_responsavel)

### 5.4 2FN

Na BOLETIM_1FN, removem-se as dependências parciais em relação à chave (id_aluno, id_turma, id_disciplina, avaliacao):

- Depende só de id_aluno: ALUNO(id_aluno, cpf_aluno, nome_aluno, dt_nasc_aluno)
- Depende só de id_turma: TURMA(id_turma, nome_turma, ano_letivo)
- Depende só de id_disciplina: DISCIPLINA(id_disciplina, nome_disciplina)
- Depende de (id_aluno, id_turma): MATRICULA(id_aluno, id_turma, dt_matricula, situacao, dt_saida, id_motivo_evasao, desc_motivo_evasao)
- Depende de (id_turma, id_disciplina): OFERTA(id_turma, id_disciplina, id_professor, cpf_professor, nome_professor)
- Depende de (id_turma, id_disciplina, avaliacao): AVALIACAO(id_turma, id_disciplina, avaliacao, tipo_avaliacao, periodo_letivo, dt_avaliacao, valor_max)
- Depende da chave completa: NOTA(id_aluno, id_turma, id_disciplina, avaliacao, nota, entregue)

ALUNO_RESPONSAVEL já está na 2FN, pois parentesco e responsavel_principal dependem da chave inteira (id_aluno, id_responsavel).

### 5.5 3FN

Eliminam-se as dependências transitivas entre atributos não-chave:

- Em MATRICULA, id_motivo_evasao -> desc_motivo_evasao origina MOTIVO_EVASAO:
  - MOTIVO_EVASAO(id_motivo_evasao, desc_motivo_evasao)
  - MATRICULA(id_aluno, id_turma, dt_matricula, situacao, dt_saida, id_motivo_evasao)
- Em OFERTA, id_professor -> cpf_professor, nome_professor origina PROFESSOR:
  - PROFESSOR(id_professor, cpf_professor, nome_professor)
  - OFERTA(id_turma, id_disciplina, id_professor)
- Dados pessoais comuns (RN01): cpf, nome e dt_nasc são centralizados em PESSOA, ficando em ALUNO, PROFESSOR, GESTOR e RESPONSAVEL apenas a PK compartilhada com PESSOA e os atributos próprios de cada papel.

### 5.6 Resultado final

As relações resultantes correspondem às tabelas do esquema relacional da seção 4 (com uso de chaves substitutas como id_matricula, id_oferta e id_avaliacao, quando adotadas no mapeamento):

- Módulo A: PESSOA, ALUNO, PROFESSOR, GESTOR, RESPONSAVEL, ALUNO_RESPONSAVEL
- Módulo B: TURMA, DISCIPLINA, OFERTA, MATRICULA, MOTIVO_EVASAO
- Módulo C: AVALIACAO, NOTA, além de AULA (identificada por (id_oferta, nr_aula), RN07) e FREQUENCIA (RN08), ambas também na 3FN
- Módulo D: FATOR_RISCO, ALERTA_RISCO e INTERVENCAO, já na 3FN por separarem o catálogo de fatores (RN12) e referenciarem apenas as chaves do alerta e do responsável pelo registro (RN13)

Atributos derivados (como percentual de frequência e média por período) não são armazenados, evitando redundância.

---

## 6. Amostra de Dados

**Responsáveis:** Danilo Nunes Santos & Maria Jaqueline Germano Pinheiro

Nesta etapa, tendo em vista a grande quantidade de tuplas, decidimos fazer poucas tabelas em que se conectam, assim ficando mais simples de entender e explicar, sem fazer algo exorbitante.

### PESSOA (5 tuplas)
| id_pessoa (PK) | cpf (UQ) | nome | contato | data_nascimento |
|---|---|---|---|---|
| 1 | 11111111111 | Ana Silva | 88990000001 | 2008-03-12 |
| 2 | 22222222222 | Bruno Costa | 88990000002 | 2007-07-20 |
| 3 | 33333333333 | Carla Souza | 88990000003 | 2008-11-05 |
| 4 | 44444444444 | Marcos Oliveira | 88990000004 | 1985-04-10 |
| 5 | 55555555555 | Júlia Ferreira | 88990000005 | 1990-06-18 |

### ALUNO (3 tuplas)
| id_aluno (PK/FK) | codigo_aluno (UQ) |
|---|---|
| 1 | ALU001 |
| 2 | ALU002 |
| 3 | ALU003 |

### PROFESSOR (2 tuplas)
| id_professor (PK/FK) | formacao |
|---|---|
| 4 | Matemática |
| 5 | Letras |

### TURMA (5 tuplas)
| id_turma (PK) | nome | ano_letivo |
|---|---|---|
| 1 | 1º Ano A | 2026 |
| 2 | 1º Ano B | 2026 |
| 3 | 2º Ano A | 2026 |
| 4 | 2º Ano B | 2026 |
| 5 | 3º Ano A | 2026 |

### DISCIPLINA (5 tuplas)
| id_disciplina (PK) | nome (UQ) | carga_horaria |
|---|---|---|
| 1 | Matemática | 80 |
| 2 | Português | 80 |
| 3 | História | 60 |
| 4 | Geografia | 60 |
| 5 | Ciências | 60 |

### OFERTA (5 tuplas)

| id_oferta (PK) | id_turma (FK) | id_disciplina (FK) | id_professor (FK) |
|---|---|---|---|
| 1 | 1 | 1 | 4 |
| 2 | 1 | 2 | 5 |
| 3 | 2 | 3 | 4 |
| 4 | 2 | 4 | 5 |
| 5 | 3 | 5 | 4 |

###  MOTIVO_EVASAO (5 tuplas)
| id_motivo_evasao (PK) | descricao |
|---|---|
| 1 | Dificuldade financeira |
| 2 | Mudança de cidade |
| 3 | Desinteresse escolar |
| 4 | Necessidade de trabalhar |
| 5 | Problemas familiares |

###  MATRICULA (3 tuplas)
| id_matricula (PK) | id_aluno (FK) | id_turma (FK) | data_matricula | situacao | data_saida | id_motivo_evasao (FK) |
|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 2026-01-10 | ativa | NULL | NULL |
| 2 | 2 | 1 | 2026-01-10 | ativa | NULL | NULL |
| 3 | 3 | 2 | 2026-01-11 | evadida | 2026-05-15 | 1 |

### FATOR_RISCO (5 tuplas)
| id_fator_risco (PK) | nome (UQ) | descricao |
|---|---|---|
| 1 | frequencia_baixa | Muitas faltas nas aulas |
| 2 | queda_desempenho | Redução das notas |
| 3 | desinteresse | Baixo envolvimento escolar |
| 4 | dificuldade_financeira | Problemas financeiros familiares |
| 5 | abandono_atividades | Falta de participação nas atividades |

### ALERTA_RISCO (3 tuplas)
| id_alerta_risco (PK) | id_aluno (FK) | id_fator_risco (FK) | data_alerta | nivel | status |
|---|---|---|---|---|---|
| 1 | 3 | 1 | 2026-03-01 | alto | aberto |
| 2 | 2 | 2 | 2026-03-05 | medio | em_acompanhamento |
| 3 | 1 | 3 | 2026-03-08 | baixo | resolvido |


## 7. Consultas em Linguagem Natural

---

**Responsáveis:** Danilo Nunes Santos & Maria Jaqueline Germano Pinheiro 
Foram elaboradas seis consultas com o objetivo de demonstrar como o banco de dados pode ser utilizado para obter informações importantes sobre os alunos, acompanhar seu desempenho e identificar possíveis situações de risco de evasão escolar.

  ### 1. Consulta de alertas de risco

**Pergunta:** Quais alunos possuem alertas de risco registrados e quais são os fatores que originaram esses alertas?

**Resultado esperado:** apresentar os alunos que possuem alertas, os fatores de risco associados, o nível de risco e o status de cada alerta.

  ### 2. Consulta de disciplinas por turma

**Pergunta:** Quais disciplinas são ofertadas em cada turma?

**Resultado esperado:** apresentar as turmas, o ano letivo e as respectivas disciplinas ofertadas.

  ### 3. Consulta de matrículas

**Pergunta:** Quais alunos estão matriculados em cada turma e qual é a situação de suas matrículas?

**Resultado esperado:** apresentar os alunos vinculados às turmas, o ano letivo e a situação de cada matrícula.

  ### 4. Consulta de frequência dos alunos

**Pergunta:** Quais alunos possuem registros de faltas nas aulas e quais são as justificativas informadas?

**Resultado esperado:** apresentar os registros de frequência dos alunos, identificando presença ou ausência e as respectivas justificativas.

  ### 5. Consulta de resultados das avaliações

**Pergunta:** Quais foram as notas obtidas pelos alunos nas avaliações e quais atividades foram entregues?

**Resultado esperado:** apresentar os alunos, as avaliações realizadas, as notas registradas e a informação sobre a entrega das atividades.

  ### 6. Consulta de intervenções realizadas

**Pergunta:** Quais intervenções foram realizadas para os alunos que possuem alertas de risco e quais foram os resultados dessas ações?

**Resultado esperado:** apresentar as intervenções registradas, suas datas, tipos e resultados, permitindo acompanhar as ações realizadas para prevenir a evasão escolar.

---




