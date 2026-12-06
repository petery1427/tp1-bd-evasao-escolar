# Fluxo de trabalho do grupo

## 1. Responsáveis por seção

| Seção de `tp1/modelagem.md` | Responsável | Revisor |
|---|---|---|
| 1. Requisitos e Modelo Conceitual | [nome] | [nome] |
| 2. MER — Módulo A (Pessoas) | [nome] | [nome] |
| 2. MER — Módulo B (Estrutura acadêmica) | [nome] | [nome] |
| 2. MER — Módulo C (Frequência e desempenho) | [nome] | [nome] |
| 2. MER — Módulo D (Risco e ação) | [nome] | [nome] |
| 3. DER | [nome] | [nome] |
| 4. Esquema Relacional | [nome] | [nome] |
| 5. Normalização | [nome] | [nome] |
| 6. Amostra de Dados | [nome] | [nome] |
| 7. Consultas | [nome] | [nome] |

**Regra de ouro:** cada pessoa edita apenas a sua seção. Se precisar mudar algo de outra pessoa, avise no grupo ou comente no pull request dela.

## 2. Configuração inicial (uma vez por pessoa)

Use o **mesmo e-mail da sua conta do GitHub**, senão os commits não aparecem como seus:

```bash
git config --global user.name "Seu Nome Completo"
git config --global user.email "email-da-sua-conta-github@exemplo.com"
git clone https://github.com/USUARIO/NOME-DO-REPOSITORIO.git
```

## 3. Passo a passo de cada tarefa

```bash
# 1. Atualize a main
git switch main
git pull

# 2. Crie sua branch (nome na seção 4)
git switch -c modulo-a-pessoas

# 3. Trabalhe, depois registre
git add .
git commit -m "docs(mer): adiciona entidades do módulo A"

# 4. Envie a branch
git push -u origin modulo-a-pessoas
```

5. No GitHub, abra um **Pull Request** da sua branch para a `main` e preencha o template.
6. Peça a revisão da pessoa indicada na tabela da seção 1.
7. Depois da aprovação, faça o **Merge** e apague a branch.

Antes de começar qualquer trabalho novo, rode `git switch main && git pull`. Isso evita a maior parte dos conflitos.

## 4. Nomes de branch

`tipo-assunto`, em minúsculas e sem acentos. Exemplos: `requisitos`, `modulo-a-pessoas`, `modulo-b-estrutura`, `modulo-c-frequencia`, `modulo-d-risco`, `der`, `esquema-relacional`, `normalizacao`, `dados-amostra`, `consultas`.

## 5. Mensagens de commit

Formato: `tipo(escopo): descrição curta no presente`.

| Tipo | Quando usar |
|---|---|
| `docs` | texto da documentação |
| `feat` | nova entidade, tabela ou consulta |
| `fix` | correção de erro no modelo ou no texto |
| `refactor` | reorganização sem mudar o conteúdo |
| `chore` | arquivos auxiliares, estrutura do repositório |

Exemplos:
- `docs(requisitos): adiciona regras de negócio RN01 a RN13`
- `feat(mer): adiciona entidade AULA como entidade fraca`
- `fix(der): corrige cardinalidade entre ALUNO e MATRICULA`

Evite mensagens como "ajustes", "update" ou "teste". A nota considera a participação de cada membro pelos commits, então **cada pessoa deve commitar o que ela mesma fez**.

## 6. Padrões do modelo

- Nomes de tabelas e colunas em português, `snake_case`, **no singular** (`aluno`, `data_matricula`).
- Chave primária: `id_<entidade>` (exceto subtipos, que usam o `id_pessoa` do supertipo).
- Toda mudança em entidade, chave ou cardinalidade que afete outro módulo é avisada no grupo **antes** do commit.
- O MER, o DER e o esquema relacional devem sempre mostrar as mesmas entidades e relacionamentos.

## 7. Se der conflito

1. `git switch main && git pull`
2. `git switch sua-branch && git merge main`
3. Abra o arquivo, procure por `<<<<<<<`, escolha o trecho correto e apague as marcas.
4. `git add .` e `git commit`.

Se não souber resolver, chame o grupo antes de apagar qualquer coisa.
