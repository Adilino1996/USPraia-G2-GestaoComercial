# Projeto DBA – Gestão Comercial (USPraia-G2)

> **Estado:** Fase 1 – Preparação (estrutura inicial do repositório).
> As secções marcadas com `[A DEFINIR]` ou `[A PREENCHER]` serão completadas à medida que o projeto avança.

## 1. Identificação

- **Grupo:** USPraia-G2
- **Elementos:**
  1. David Emanuel Tavares Gomes dos Santos
  2. Marco Alexandre Mendes Soares
  3. Hélder Lopes Tavares
  4. Elizeu Semedo Gonçalves
- **Tema:** Gestão de uma Empresa Comercial de Venda de Produtos
- **SGBD:** `[A DEFINIR: Microsoft SQL Server / PostgreSQL / MySQL]`
- **Unidade Curricular:** Administração e Sistemas de Gestão de Bases de Dados (ASBD) – Ano letivo 2026/2027

## 2. Descrição

Infraestrutura de bases de dados para uma empresa comercial de venda de produtos, cobrindo a gestão de **produtos, fornecedores, compras, stock, clientes, vendas, faturas e pagamentos**.

O grupo assume o papel de equipa de administração de bases de dados (DBA): instala e configura uma instância própria do SGBD, cria a base de dados organizada por schemas, gere utilizadores e permissões, implementa auditoria, backup e recuperação, monitoriza o serviço e disponibiliza uma interface web de administração (Dashboard) ligada ao SGBD.

`[A PREENCHER: descrição final da solução após a implementação.]`

## 3. Objetivos

- Disponibilidade;
- Integridade dos dados;
- Segurança;
- Controlo de acessos;
- Backup e recuperação;
- Auditoria e monitorização;
- Gestão de ficheiros;
- Interface de administração.

## 4. Tecnologias utilizadas

- **SGBD:** `[A DEFINIR: Microsoft SQL Server / PostgreSQL / MySQL]`
- **Ferramenta de administração:** `[A DEFINIR: SSMS / pgAdmin / MySQL Workbench, conforme o SGBD]`
- **Linguagem de programação:** `[A DEFINIR – proposta: Python]`
- **Framework:** `[A DEFINIR – proposta: Flask ou Streamlit]`
- **Controlo de versões:** Git + `[A DEFINIR: GitHub / GitLab / Azure Repos]`
- **Sistema operativo:** `[A DEFINIR – provavelmente Windows]`

## 5. Estrutura do projeto

```
USPraia-G2-GestaoComercial/
├── README.md                  # Este ficheiro
├── .gitignore                 # Exclui credenciais, .env, binários de backup, etc.
├── sql/                       # Scripts SQL organizados por atividade
│   ├── 01_instalacao_configuracao/   # Atividade 1 – instância, parâmetros, criação da BD
│   ├── 02_base_dados/                # Atividade 2
│   │   ├── 01_schemas/               #   criação de schemas
│   │   ├── 02_tabelas/               #   tabelas, PK/FK, restrições
│   │   ├── 03_dados_teste/           #   dados fictícios
│   │   ├── 04_crud/                  #   consultas de inserção, consulta, atualização, eliminação
│   │   └── 05_views_procedimentos/   #   views e stored procedures
│   ├── 04_utilizadores_permissoes/   # Atividade 4 – perfis, roles, GRANT/REVOKE
│   ├── 05_seguranca_auditoria/       # Atividade 5 – autenticação e auditoria
│   ├── 06_otimizacao/                # Atividade 6 – índices e planos de execução
│   ├── 07_backup_recuperacao/        # Atividade 7 – backup e restauro
│   └── 09_monitorizacao/             # Atividade 9 – estado do serviço e recursos
├── modelo/
│   ├── entidade_relacionamento/      # Diagrama ER (imagem + ficheiro editável)
│   └── relacional/                   # Modelo relacional
├── evidencias/                # Capturas de ecrã e registos, uma pasta por atividade (01 a 09)
├── backups/                   # Cópias de segurança (ver secção 9)
├── logs/                      # Excertos de logs relevantes (erros, auditoria, monitorização)
├── interface/                 # Código-fonte da interface de administração (Atividade 8)
└── docs/
    ├── relatorio/             # Relatório técnico (versão final em PDF)
    └── manual/                # Manual de utilização
```

**Convenções:**

- Scripts SQL numerados pela ordem de execução, por exemplo `sql/02_base_dados/02_tabelas/01_criar_tabelas.sql`.
- Evidências com nome descritivo e data, por exemplo `evidencias/atividade_07_backup_recuperacao/2027-01-15_restauro_ok.png`.
- As pastas vazias contêm um `.gitkeep` apenas para existirem no Git; pode ser removido quando a pasta tiver conteúdo.

## 6. Instalação e configuração

`[A PREENCHER após a escolha do SGBD.]` Passos previstos:

1. Instalar o SGBD e a respetiva ferramenta de administração.
2. Criar/configurar a instância própria do projeto (ver `sql/01_instalacao_configuracao/`).
3. Executar os scripts de `sql/02_base_dados/` pela ordem numérica (schemas → tabelas → dados → views/procedimentos).
4. Executar `sql/04_utilizadores_permissoes/` e `sql/05_seguranca_auditoria/`.
5. Configurar os dados de ligação ao SGBD num ficheiro `.env` local (o `.env` **não** é enviado para o Git). [A DEFINIR]
6. Instalar as dependências da interface (`[A DEFINIR: ex. pip install -r interface/requirements.txt]`).

## 7. Execução

`[A PREENCHER]`

- **Base de dados:** iniciar o serviço do SGBD `[A DEFINIR: nome do serviço / instância]`.
- **Interface:** `[A DEFINIR: ex. python interface/app.py ou streamlit run ...]`.

## 8. Utilizadores e permissões

Perfis mínimos previstos (Atividade 4), com aplicação do princípio do menor privilégio:

| Perfil | Responsabilidade | Privilégios previstos |
|---|---|---|
| Administrador | Gestão e administração da base de dados | Controlo total sobre a BD do projeto |
| Gestor | Consulta e gestão dos dados operacionais autorizados | `[A PREENCHER]` |
| Funcionário | Operações autorizadas (ex.: registar vendas, clientes) | `[A PREENCHER]` |
| Consulta | Apenas leitura dos dados autorizados | `[A PREENCHER]` |

As palavras-passe reais **não** são guardadas no repositório.

## 9. Backup e recuperação

`[A PREENCHER: política, tipo e periodicidade dos backups, procedimento de restauro e teste de integridade.]`

- Scripts: `sql/07_backup_recuperacao/`
- Cópias de segurança: `backups/` (ver `backups/README.md`)
- Evidências: `evidencias/atividade_07_backup_recuperacao/`

## 10. Testes realizados

`[A PREENCHER]`

| Teste | Atividade | Resultado | Evidência |
|---|---|---|---|
| Acesso autorizado / não autorizado | 4 e 5 | – | – |
| Consulta antes/depois da otimização | 6 | – | – |
| Backup e restauro | 7 | – | – |
| Dashboard ligado ao SGBD | 8 | – | – |
| Interrupção e reposição do serviço | 9 | – | – |

## 11. Evidências

As evidências estão em `evidencias/`, organizadas por atividade:

| Atividade | Pasta |
|---|---|
| 1 – Instalação e configuração do SGBD | `evidencias/atividade_01_instalacao/` |
| 2 – Criação e implementação da BD | `evidencias/atividade_02_base_dados/` |
| 3 – Diretórios e ficheiros | `evidencias/atividade_03_diretorios/` |
| 4 – Utilizadores e controlo de acessos | `evidencias/atividade_04_utilizadores/` |
| 5 – Segurança e auditoria | `evidencias/atividade_05_seguranca_auditoria/` |
| 6 – Otimização do desempenho | `evidencias/atividade_06_otimizacao/` |
| 7 – Backup e recuperação | `evidencias/atividade_07_backup_recuperacao/` |
| 8 – Interface de administração | `evidencias/atividade_08_interface/` |
| 9 – Monitorização e disponibilidade | `evidencias/atividade_09_monitorizacao/` |

## 12. Autores

| Nome | Responsabilidades |
|---|---|
| David Emanuel Tavares Gomes dos Santos | `[A DEFINIR]` |
| Marco Alexandre Mendes Soares | `[A DEFINIR]` |
| Hélder Lopes Tavares | `[A DEFINIR]` |
| Elizeu Semedo Gonçalves | `[A DEFINIR]` |
