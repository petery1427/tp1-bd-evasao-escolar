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
| RN11 | Quando o desempenho de um aluno cair em relação ao período anterior conforme o critério `[DEFINIR: ex.: queda de X pontos na média de uma disciplina entre dois períodos]`, o sistema gera um alerta de risco com o fator "queda de desempenho". |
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

### 1.8 Rastreabilidade: regras de negócio no modelo

| Regra | Onde aparece no modelo | Módulo |
|---|---|---|
| RN01 | Hierarquia `PESSOA`; `UNIQUE` em `cpf` | A |
| RN02 | N:M `ALUNO`–`RESPONSAVEL`; participação total do aluno; atributo "responsável principal" | A |
| RN03 | Restrição de unicidade em `MATRICULA` (aluno + ano letivo, para matrícula ativa) | B |
| RN04 | `CHECK` em `MATRICULA.situacao` | B |
| RN05 | `CHECK` em `MATRICULA` (data de saída e motivo obrigatórios se evadida) | B |
| RN06 | `OFERTA` com `UNIQUE` (turma, disciplina) e FK para `PROFESSOR` | B |
| RN07 | Entidade fraca `AULA` (chave parcial `nr_aula`, PK composta com a oferta) | C |
| RN08 | PK composta em `FREQUENCIA` (aluno, aula) | C |
| RN09 | Alerta com fator "frequência baixa" em `ALERTA_RISCO`; consulta de apoio | C e D |
| RN10 | `CHECK` em `NOTA.valor`; PK composta (aluno, avaliação) | C |
| RN11 | Alerta com fator "queda de desempenho" em `ALERTA_RISCO` | C e D |
| RN12 | FKs e `CHECK` (nível, status) em `ALERTA_RISCO` | D |
| RN13 | FK de `INTERVENCAO` para `ALERTA_RISCO` e para quem registrou | D |

*(A coluna "Onde aparece no modelo" deve ser conferida pelos donos dos módulos na integração final.)*

### 1.9 Glossário

| Termo | Significado neste trabalho |
|---|---|
| **Evasão escolar** | Abandono do curso pelo estudante antes da conclusão, registrado como matrícula com situação "evadida". |
| **Risco de evasão** | Situação em que os dados do aluno indicam maior chance de abandono, como frequência baixa ou queda de desempenho. |
| **Fator de risco** | Tipo de sinal que pode originar um alerta (item do catálogo `FATOR_RISCO`). |
| **Alerta de risco** | Registro de que um fator de risco foi identificado para um aluno em uma data. |
| **Intervenção** | Ação da escola em resposta a um alerta (por exemplo, conversa com o aluno, contato com a família, reforço escolar). |
| **Matrícula** | Vínculo do aluno com uma turma em um ano letivo, com situação própria. |
| **Oferta** | Disciplina lecionada por um professor em uma turma. |
| **Ano letivo / período letivo** | Ano escolar e suas divisões de avaliação `[DEFINIR: bimestres ou trimestres]`. |
| **Engajamento** | Participação do aluno nas atividades, medida neste modelo pela entrega das atividades. |

### 1.10 Pontos em aberto *(apagar esta subseção antes da entrega)*

1. **Critério de queda de desempenho (RN11):** definir o número e a base de cálculo.
2. **Nível de ensino e tipo de período:** fundamental ou médio; bimestre ou trimestre.
3. **Hierarquia:** confirmar com o grupo que é sobreposta e total, e que `RESPONSAVEL` entra como subtipo de `PESSOA`.
4. **`FREQUENCIA` e `NOTA`:** apontar para `ALUNO` ou para `MATRICULA`? Apontar para `MATRICULA` garante que o aluno pertence à turma da aula ou da avaliação (RN08).
5. **Engajamento:** hoje é medido só pela entrega de atividades. Decidir se isso basta ou se vale criar uma entidade própria.
6. **Quem registra a intervenção (RN13):** como representar "professor ou gestor" no esquema (duas FKs opcionais, ou FK para `PESSOA` com validação).
7. **Atributos de cada entidade:** definidos pelos donos dos módulos no MER; esta seção apenas descreve o conjunto.


---

## 2. MER

**Responsável:** Gledson Do Nascimento Silva

# MER — Educação: Evasão Escolar

## 1. Apresentação do Modelo

O Modelo Entidade-Relacionamento (MER) de Educação: Evasão Escolar representa conceitualmente as informações do sistema, identificando suas entidades, atributos, especialização e relacionamentos.

O modelo é composto por 11 entidades, uma especialização ISA e 13 relacionamentos.

---

## 2. Estrutura das Entidades

O modelo contempla as seguintes entidades:

### 2.1. USUARIO
Representa a entidade principal da especialização.

**Atributos:**
- `id_usuario` — Chave primária
- `nome`
- `email`
- `senha`

### 2.2. ESTUDANTE

**Atributos:**
- `matricula`
- `data_nascimento`

### 2.3. PROFESSOR

**Atributos:**
- `especialidade`

### 2.4. GESTOR

**Atributos:**
- `cargo`

### 2.5. PARTICIPACAO

**Atributos:**
- `id_participacao` — Chave primária
- `descricao_atividade`
- `data`
- `situacao_participacao`

### 2.6. ALERTA_RISCO

**Atributos:**
- `id_alerta` — Chave primária
- `status`
- `motivo`
- `data`
- `nivel_risco`

### 2.7. ACAO_PREVENTIVA

**Atributos:**
- `id_acao` — Chave primária
- `resultado`
- `data`
- `descricao`

### 2.8. TURMA

**Atributos:**
- `id_turma` — Chave primária
- `nome`
- `ano_letivo`

### 2.9. DISCIPLINA

**Atributos:**
- `id_disciplina` — Chave primária
- `carga_horaria`
- `nome`

### 2.10. AVALIACAO

**Atributos:**
- `id_avaliacao` — Chave primária
- `tipo`
- `titulo`
- `data`

### 2.11. FREQUENCIA

**Atributos:**
- `id_frequencia` — Chave primária
- `situacao`
- `data`

---

## 3. Especialização das Entidades

O modelo apresenta uma especialização ISA.

A entidade **USUARIO** é definida como supertipo, enquanto **ESTUDANTE**, **PROFESSOR** e **GESTOR** são definidos como subtipos.

A estrutura apresenta as seguintes cardinalidades:

- USUARIO: `(1,1)`
- ESTUDANTE: `(0,1)`
- PROFESSOR: `(0,1)`
- GESTOR: `(0,1)`

---

## 4. Estrutura dos Relacionamentos

As entidades estabelecem os seguintes relacionamentos:

### 4.1. Relacionamentos envolvendo USUARIO
- **responsavel:** USUARIO `(0..*)` — ACAO_PREVENTIVA `(1..1)`. Cardinalidade `1:N`.

### 4.2. Relacionamentos envolvendo ESTUDANTE
- **possui:** ESTUDANTE `(0..*)` — PARTICIPACAO `(1..1)`. Cardinalidade `1:N`.
- **recebe:** ESTUDANTE `(0..*)` — ALERTA_RISCO `(1..1)`. Cardinalidade `1:N`.
- **participa:** ESTUDANTE `(0..*)` — TURMA `(0..*)`. Cardinalidade `N:M`.
- **cursa:** ESTUDANTE `(0..*)` — DISCIPLINA `(0..*)`. Cardinalidade `N:M`.
- **realiza:** ESTUDANTE `(0..*)` — AVALIACAO `(0..*)`. Cardinalidade `N:M`.
- **possui:** ESTUDANTE `(0..*)` — FREQUENCIA `(1..1)`. Cardinalidade `1:N`.

### 4.3. Relacionamentos envolvendo PROFESSOR
- **elabora:** PROFESSOR `(0..*)` — AVALIACAO `(1..1)`. Cardinalidade `1:N`.
- **registra:** PROFESSOR `(0..*)` — FREQUENCIA `(1..1)`. Cardinalidade `1:N`.

### 4.4. Relacionamentos envolvendo DISCIPLINA
- **possui:** DISCIPLINA `(0..*)` — AVALIACAO `(1..1)`. Cardinalidade `1:N`.
- **contextualiza:** DISCIPLINA `(0..*)` — FREQUENCIA `(1..1)`. Cardinalidade `1:N`.

### 4.5. Relacionamentos envolvendo TURMA
- **contextualiza:** TURMA `(0..*)` — FREQUENCIA `(1..1)`. Cardinalidade `1:N`.

### 4.6. Relacionamento envolvendo ALERTA_RISCO
- **origina:** ALERTA_RISCO `(0..*)` — ACAO_PREVENTIVA `(1..1)`. Cardinalidade `1:N`.

---

## 5. Composição do Modelo

O modelo conceitual é constituído pelos seguintes elementos:

| Elemento | Quantidade |
|---|---:|
| Entidades | 11 |
| Especialização ISA | 1 |
| Subtipos | 3 |
| Relacionamentos | 13 |

---

**Documento:** Modelo Entidade-Relacionamento (MER) — Educação: Evasão Escolar.
---

## 3. DER

**Responsável:** Gledson Do Nascimento Silva

**Diagrama Entidade-Relacionamento (DER)**  
**Notação:** Chen

---

## Representação Gráfica

![Diagrama Entidade-Relacionamento — Educação: Evasão Escolar](imagens/DER_Evasao_Escolar.webp)

---

## 1. Entidades e Atributos

| Entidade | Atributos |
|---|---|
| **USUARIO** | `id_usuario` (chave primária), `nome`, `email`, `senha` |
| **ESTUDANTE** | `matricula`, `data_nascimento` |
| **PROFESSOR** | `especialidade` |
| **GESTOR** | `cargo` |
| **PARTICIPACAO** | `id_participacao` (chave primária), `descricao_atividade`, `data`, `situacao_participacao` |
| **ALERTA_RISCO** | `id_alerta` (chave primária), `status`, `motivo`, `data`, `nivel_risco` |
| **ACAO_PREVENTIVA** | `id_acao` (chave primária), `resultado`, `data`, `descricao` |
| **TURMA** | `id_turma` (chave primária), `nome`, `ano_letivo` |
| **DISCIPLINA** | `id_disciplina` (chave primária), `carga_horaria`, `nome` |
| **AVALIACAO** | `id_avaliacao` (chave primária), `tipo`, `titulo`, `data` |
| **FREQUENCIA** | `id_frequencia` (chave primária), `situacao`, `data` |

---

## 2. Especialização (ISA)

A especialização apresenta **USUARIO** como supertipo e **ESTUDANTE**, **PROFESSOR** e **GESTOR** como subtipos.

| Classificação | Entidade | Cardinalidade |
|---|---|---|
| Supertipo | **USUARIO** | `(1,1)` |
| Subtipo | **ESTUDANTE** | `(0,1)` |
| Subtipo | **PROFESSOR** | `(0,1)` |
| Subtipo | **GESTOR** | `(0,1)` |

---

## 3. Relacionamentos e Cardinalidades

| Relacionamento | Entidade de origem | Entidade de destino | Cardinalidade |
|---|---|---|---|
| **responsavel** | USUARIO `(0..*)` | ACAO_PREVENTIVA `(1..1)` | `1:N` |
| **possui** | ESTUDANTE `(0..*)` | PARTICIPACAO `(1..1)` | `1:N` |
| **recebe** | ESTUDANTE `(0..*)` | ALERTA_RISCO `(1..1)` | `1:N` |
| **participa** | ESTUDANTE `(0..*)` | TURMA `(0..*)` | `N:M` |
| **cursa** | ESTUDANTE `(0..*)` | DISCIPLINA `(0..*)` | `N:M` |
| **realiza** | ESTUDANTE `(0..*)` | AVALIACAO `(0..*)` | `N:M` |
| **possui** | ESTUDANTE `(0..*)` | FREQUENCIA `(1..1)` | `1:N` |
| **elabora** | PROFESSOR `(0..*)` | AVALIACAO `(1..1)` | `1:N` |
| **registra** | PROFESSOR `(0..*)` | FREQUENCIA `(1..1)` | `1:N` |
| **possui** | DISCIPLINA `(0..*)` | AVALIACAO `(1..1)` | `1:N` |
| **contextualiza** | DISCIPLINA `(0..*)` | FREQUENCIA `(1..1)` | `1:N` |
| **contextualiza** | TURMA `(0..*)` | FREQUENCIA `(1..1)` | `1:N` |
| **origina** | ALERTA_RISCO `(0..*)` | ACAO_PREVENTIVA `(1..1)` | `1:N` |

---

## 4. Observação

Este documento apresenta a estrutura do Diagrama Entidade-Relacionamento (DER), contemplando as entidades, seus atributos, a especialização ISA e os relacionamentos com suas respectivas cardinalidades.

## 4. Esquema Relacional

**Responsável:** [nome]

### 4.1 Tabelas

#### `nome_da_tabela`

| Coluna | Tipo | PK | FK | Restrições | Observações |
|---|---|---|---|---|---|
| id_exemplo | integer | sim | | NOT NULL | |
| ... | ... | | | | |

### 4.2 Estratégia de mapeamento da hierarquia

[Justificar: uma tabela por subtipo com PK compartilhada, comparando com as alternativas]

### 4.3 Mapeamento da entidade fraca

[Explicar a PK composta de AULA (oferta + nr_aula)]

### 4.4 Mapeamento dos relacionamentos N:M

[Tabelas associativas e suas PKs compostas]

---

## 5. Normalização

**Responsável:** [João Gabriel de Alencar Fonseca]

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

**Responsável:** [nome]

<!-- 5 a 10 tuplas relevantes por tabela principal, com IDs coerentes entre as tabelas (nenhuma FK pode apontar para registro inexistente). -->

#### `nome_da_tabela`

| id_exemplo | ... |
|---|---|
| 1 | ... |

---

## 7. Consultas em Linguagem Natural

**Responsável:** [nome]

<!-- Rascunho inicial; o responsável confirma que o modelo consegue respondê-las. -->

1. Quais alunos têm frequência abaixo de 75% no período atual?
2. Quais alunos tiveram queda de nota entre dois períodos e não receberam nenhuma intervenção?
3. Qual a taxa de evasão por turma e por ano letivo?
4. Quais tipos de intervenção mais resultaram em permanência do aluno?
5. Quais professores têm mais alertas abertos nas suas turmas?
