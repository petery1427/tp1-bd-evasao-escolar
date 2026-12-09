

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




