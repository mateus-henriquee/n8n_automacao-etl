# Pipeline ETL com n8n, Neon e Looker Studio

Projeto do curso **[N8N para Devs: otimizando o processo de ETL](https://cursos.alura.com.br/course/n8n-devs-otimizando-processo-etl)** (Alura).

O n8n extrai dados de várias fontes, transforma e carrega tudo em um data warehouse no **Neon (PostgreSQL)**. O **Looker Studio** lê o Neon e exibe os dashboards.

## Objetivo

Separar a carga analítica do banco transacional. O processamento pesado roda no n8n e os dados prontos ficam no Neon, sem pesar o sistema principal.

## Arquitetura

```
Fontes (Google Drive: CSV, JSON, XML · Google Sheets · Postgres)
        │
        ▼
   n8n (Docker)  →  Extração → Transformação → Carga
        │
        ▼
   Neon (PostgreSQL) — data warehouse
        │
        ▼
   Looker Studio — dashboards
```

## Tecnologias

| Ferramenta | Uso |
|---|---|
| n8n (Docker) | Orquestração e automação do ETL |
| Neon | Data warehouse (PostgreSQL serverless) |
| Looker Studio | Dashboards |
| Google Drive / Sheets | Fontes de dados |

## O workflow

Workflow: **Processo ETL - Clientes e Produtos**. Um `ManualTrigger` dispara 4 ramos em paralelo:

1. **Custos e notas fiscais:** seleciona custos, notas e itens no Postgres, faz os merges, calcula `custo_total`, filtra, resume e insere na tabela final.
2. **Marcas e categorias:** baixa o CSV do Drive, converte para JSON, junta com os produtos e insere.
3. **Produtos (JSON):** baixa o JSON do Drive, extrai, separa os itens (Split Out), organiza os campos e junta.
4. **Clientes e estados:** lê a planilha, trata os campos, carrega o XML de estados, converte para JSON e junta os dados correlacionados (e os itens com erro).

![Visão geral](docs/images/01-visao-geral-workflow.png)

![Nó de seleção no Neon](docs/images/02-no-selecao-neon.png)

![Execução](docs/images/03-execucao-workflow.png)

## Prints

### Docker
n8n rodando em container local (porta 5678).

![Docker](docs/images/04-docker.png)

### Neon
Tabelas carregadas no data warehouse (`clientes`, `custo`, `itens`, `notas`, `produtos`, `vendas`).

![Neon](docs/images/05-neon.png)

### Dashboard no Looker Studio
Faturamento por marca, estado, período e sabor, além dos indicadores de faturamento, custo total e quantidade vendida.

![Dashboard Looker Studio](docs/images/06-dashboard-looker-studio.png)

## Como rodar

### Pré-requisitos
- Docker e Docker Compose
- Conta no [Neon](https://neon.com)
- Conta Google (Drive/Sheets e Looker Studio)

### 1. Subir o n8n
```bash
cp .env.example .env
docker compose up -d
```
Acesse `http://localhost:5678`.

### 2. Importar o workflow
No n8n: **menu ⋯ > Import from file** e selecione o `.json` da pasta `workflows/`.

### 3. Configurar credenciais no n8n
- **Postgres (Neon):** host, database, usuário e senha da connection string. Ative SSL.
- **Google Drive** e **Google Sheets:** OAuth2.

### 4. Executar
Abra o workflow e clique em **Execute workflow**.

## Conectar o Looker Studio ao Neon

1. No Neon Console, clique em **Connect** e copie os dados de conexão.
2. No Looker Studio: **Criar > Fonte de dados > PostgreSQL**.
3. Preencha host, database, usuário e senha. Deixe a porta em branco.
4. Marque **Enable SSL** e deixe **Enable client authentication** desmarcado.
5. Envie o certificado `isrgrootx1.pem` ([Let's Encrypt](https://letsencrypt.org/certs/isrgrootx1.pem)) em **Server Certificate**.
6. Clique em **Authenticate** e depois em **Connect**.

Referência: [Neon + Looker Studio](https://neon.com/docs/connect/connect-looker-studio).


## Problemas conhecidos

### `duplicate key value violates unique constraint "produtos_pkey"`

O nó **Insert** tenta gravar IDs que já existem. Soluções:

- Trocar a operação para **Insert or Update** e escolher a chave primária em **Column to Match On**.
- Ou limpar a tabela antes de reexecutar: `TRUNCATE TABLE produtos;`
- Para rodar só um ramo: abra o nó final dele e clique em **Execute step**.

## Evoluções possíveis

- Carga **incremental** com filtro por data.
- Trocar o `ManualTrigger` por **Schedule** (agendamento) ou **Webhook** (tempo real).
- Tratamento de erros com notificação.

## Segurança

Não suba senhas, tokens ou arquivos `.env`. Use o `.env.example` como modelo e configure as credenciais direto no n8n.

## Autor

**Mateus Henrique** · [GitHub](https://github.com/mateus-henriquee)
