# Northwind Analytics: modelagem de dados com dbt e BigQuery

![dbt](https://img.shields.io/badge/dbt_Core-1.10-FF694B?logo=dbt&logoColor=white)
![BigQuery](https://img.shields.io/badge/Google_BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-em_desenvolvimento-yellow)

Projeto de analytics engineering que transforma os dados do ERP da **Northwind**, uma distribuidora fictícia de alimentos e bebidas, em um modelo dimensional para análise de vendas. Todo o processo é versionado no Git e executado com dbt no Google BigQuery.

O objetivo é demonstrar, na prática, modelagem em camadas, testes de qualidade, documentação e versionamento de dados.

> **Estágio atual:** a ingestão está pronta, com 15 seeds carregados no BigQuery. As camadas de transformação estão configuradas e desenhadas, e os modelos SQL são a próxima etapa. Veja o [status detalhado](#status-e-roadmap).

## Sumário

- [Perguntas de negócio](#perguntas-de-negócio)
- [Arquitetura](#arquitetura)
- [Dados de origem](#dados-de-origem)
- [Modelo dimensional planejado](#modelo-dimensional-planejado)
- [Qualidade dos dados](#qualidade-dos-dados)
- [Decisões técnicas](#decisões-técnicas)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como executar](#como-executar)
- [Status e roadmap](#status-e-roadmap)

## Perguntas de negócio

O modelo final deve responder a perguntas como:

- Como a receita evolui por mês, categoria e país?
- Quais clientes e produtos concentram a maior parte das vendas?
- Quanto os descontos reduzem a receita bruta?
- Qual é o desempenho de cada vendedor?
- Quais transportadoras mais atrasam entregas?

## Arquitetura

```mermaid
flowchart LR
    CSV["CSVs do Northwind"] -->|dbt seed| SEEDS["seeds<br/>dados brutos"]
    FIN["Tabela financeira<br/>no BigQuery"] -.->|source| STG
    SEEDS -.->|ref| STG["staging<br/>limpeza e tipos"]
    STG -.-> INT["intermediate<br/>regras de negócio"]
    INT -.-> MART["marts<br/>fatos e dimensões"]
    MART -.-> BI["BI e análises"]
```

Linha contínua: implementado. Linha tracejada: planejado.

| Camada | Responsabilidade | Materialização | Dataset no BigQuery* |
|---|---|---|---|
| **Seeds** | Dados brutos, sem regra de negócio | Tabela | `dbt_dw_seeds` |
| **Staging** | Renomear, converter tipos e padronizar, com um modelo por origem | Tabela | `dbt_dw_staging` |
| **Intermediate** | Joins e cálculos reutilizáveis | Ephemeral | Não gera tabela |
| **Marts** | Fatos e dimensões prontos para consumo | Tabela | `dbt_dw_marts` |
| **Snapshots** | Histórico de mudanças (SCD tipo 2) | Snapshot | `dbt_dw_snapshots` |

\* Com `dataset: dbt_dw` no `profiles.yml`. O dbt concatena esse valor ao `+schema` de cada camada. Os datasets de staging, marts e snapshots só serão criados quando houver modelos neles.

## Dados de origem

### ERP Northwind (seeds)

São 830 pedidos entre **04/07/1996 e 06/05/1998**, feitos por clientes de 21 países.

| Seed | Linhas | Granularidade |
|---|---:|---|
| `orders` | 830 | Um pedido |
| `order_details` | 2.155 | Um produto por pedido |
| `customers` | 91 | Um cliente |
| `products` | 77 | Um produto |
| `categories` | 8 | Uma categoria de produto |
| `suppliers` | 29 | Um fornecedor |
| `employees` | 9 | Um funcionário |
| `shippers` | 6 | Uma transportadora |
| `territories` | 53 | Um território de vendas |
| `employee_territories` | 49 | Um funcionário por território |
| `region` | 4 | Uma região de vendas |
| `us_states` | 51 | Um estado dos EUA |
| `customer_demographics` | 0 | Vazia na origem |
| `customer_customer_demo` | 0 | Vazia na origem |

O seed `country_codes` (3 linhas) é uma tabela auxiliar de códigos de país, fora do ERP.

<details>
<summary><strong>Diagrama de relacionamentos da origem</strong></summary>

```mermaid
erDiagram
    customers ||--o{ orders : "faz"
    employees ||--o{ orders : "registra"
    shippers ||--o{ orders : "transporta"
    orders ||--|{ order_details : "contém"
    products ||--o{ order_details : "compõe"
    categories ||--o{ products : "classifica"
    suppliers ||--o{ products : "fornece"
    employees |o--o{ employees : "gerencia"
    employees ||--o{ employee_territories : "atende"
    territories ||--o{ employee_territories : "pertence a"
    region ||--o{ territories : "agrupa"
```

</details>

### Sistema financeiro (source)

A tabela `data_set_financial.dados_financeiros` está declarada como source em [`finance/source.yml`](dbt_example/models/staging/finance/source.yml), com descrição das colunas e teste `not_null` no `id`. Ela **não é distribuída neste repositório** e não é necessária para carregar os seeds.

## Modelo dimensional planejado

Um esquema estrela com a granularidade de **um produto por pedido**, a mais detalhada disponível na origem.

```mermaid
erDiagram
    dim_customers ||--o{ fct_order_items : ""
    dim_products ||--o{ fct_order_items : ""
    dim_employees ||--o{ fct_order_items : ""
    dim_shippers ||--o{ fct_order_items : ""
    dim_dates ||--o{ fct_order_items : ""

    fct_order_items {
        string order_item_key PK
        int order_id
        int product_id FK
        string customer_id FK
        int employee_id FK
        int shipper_id FK
        date order_date FK
        int quantity
        numeric unit_price
        numeric discount
        numeric gross_amount
        numeric net_amount
    }
```

| Modelo | Origem | Observação |
|---|---|---|
| `fct_order_items` | `orders`, `order_details` | Chave substituta a partir de `order_id` e `product_id` |
| `dim_customers` | `customers` | Inclui clientes sem pedidos |
| `dim_products` | `products`, `categories`, `suppliers` | Desnormalizada para simplificar consultas |
| `dim_employees` | `employees` | Inclui o gestor, via `reports_to` |
| `dim_shippers` | `shippers` | Base para a análise de entregas |
| `dim_dates` | Gerada no dbt | Calendário para análises temporais |

**Métricas principais**

- **Receita bruta:** `unit_price * quantity`
- **Receita líquida:** `unit_price * quantity * (1 - discount)`
- **Pedido atrasado:** `shipped_date > required_date`

O frete (`freight`) existe por pedido, não por item. Somá-lo na fato de itens duplicaria o valor, então ele exige rateio ou uma fato própria por pedido.

## Qualidade dos dados

Antes de modelar, analisei os CSVs de origem. Esses achados orientam os testes e as transformações:

| Verificação | Resultado | Como será tratado |
|---|---|---|
| Integridade referencial | Nenhum registro órfão nos 11 relacionamentos | Testes `relationships` |
| Chave de `order_details` | `order_id` + `product_id` sem duplicatas | Teste de unicidade da chave substituta |
| Pedidos sem data de envio | 21 de 830 | Manter nulo: pedido ainda não enviado |
| Pedidos enviados com atraso | 37 | Indicador de atraso na camada de regras |
| Clientes sem pedidos | 2 de 91 | Manter na dimensão |
| `territory_id` com zero à esquerda | 12 de 53, carregados como `INT64` e sem o zero | Definir `STRING` em `column_types` |
| Valores monetários como `FLOAT64` | `unit_price` e `freight` | Converter para `NUMERIC` no staging |
| `discontinued` como 0 ou 1 | 77 produtos | Converter para `BOOL` no staging |

**Valores de controle** para validar os marts contra a origem:

| Métrica | Valor esperado |
|---|---:|
| Pedidos | 830 |
| Itens de pedido | 2.155 |
| Receita bruta | 1.354.458,59 |
| Receita líquida | 1.265.793,04 |

## Decisões técnicas

- **Seeds como ingestão:** os dados são pequenos e estáticos, então versioná-los permite que qualquer pessoa reproduza o projeto. Com dados reais e volumosos, a carga seria feita por uma ferramenta de ingestão e declarada como source.
- **Configuração por pasta:** schema, materialização e tags ficam no `dbt_project.yml`, sem repetição em cada modelo.
- **Intermediate como ephemeral:** a lógica é reaproveitada como CTE sem criar tabelas extras no warehouse.
- **Tags por camada:** permitem executar partes do projeto, como `dbt build --select tag:staging`.
- **Credenciais fora do Git:** `profiles.yml`, `.env` e chaves `.json` estão no `.gitignore`.

## Estrutura do repositório

```text
dbt-project/
├── README.md
└── dbt_example/                  # Projeto dbt: execute os comandos daqui
    ├── dbt_project.yml           # Configuração das camadas
    ├── seeds/
    │   ├── country_codes.csv
    │   └── erp_northwind/        # 14 CSVs do ERP
    ├── models/
    │   └── staging/
    │       ├── finance/source.yml
    │       └── sap/source.yml    # Reservado, ainda vazio
    ├── snapshots/
    ├── macros/
    ├── analyses/
    └── tests/
```

## Como executar

**Pré-requisitos:** Python 3.12, Git, um projeto no Google Cloud com BigQuery ativo e uma service account com os papéis *BigQuery Data Editor* e *BigQuery Job User*.

Os comandos abaixo são para PowerShell. No Linux ou macOS, ative o ambiente com `source .venv/bin/activate`.

**1. Clone o repositório e instale o dbt**

```powershell
git clone https://github.com/brunucoelho/dbt-project.git
cd dbt-project
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install "dbt-core==1.10.23" "dbt-bigquery==1.12.5"
```

**2. Configure a conexão**

Crie o arquivo `dbt_example/profiles.yml`, que é ignorado pelo Git:

```yaml
dbt_example:
  target: dev
  outputs:
    dev:
      type: bigquery
      method: service-account
      project: seu-projeto-gcp
      dataset: dbt_dw
      threads: 4
      keyfile: /caminho/para/sua-chave.json
```

**3. Valide a conexão e carregue os dados**

```powershell
cd dbt_example
dbt debug
dbt seed
```

O resultado esperado do `dbt seed` é `PASS=15 WARN=0 ERROR=0`. O aviso *unused configuration paths* é normal enquanto não houver modelos nas camadas configuradas.

**4. Gere a documentação**

```powershell
dbt docs generate
dbt docs serve
```

> O comando `dbt test` executa hoje apenas o teste da source financeira e falha se essa tabela não existir no seu projeto GCP.

## Status e roadmap

- [x] Estrutura do projeto e configuração por camadas
- [x] Conexão com o BigQuery via service account
- [x] Carga dos 15 seeds
- [x] Declaração da source financeira
- [x] Análise de qualidade dos dados de origem
- [ ] Tipagem e documentação dos seeds
- [ ] Modelos de staging com testes `unique`, `not_null` e `relationships`
- [ ] Modelos intermediate com as regras de receita e atraso
- [ ] Marts: `fct_order_items` e dimensões
- [ ] Testes de reconciliação com os valores de controle
- [ ] Snapshot de produtos para histórico de preços
- [ ] CI com GitHub Actions executando `dbt build` em pull requests
- [ ] Publicação do dbt Docs no GitHub Pages
- [ ] Dashboard de vendas

### Versionamento

O desenvolvimento acontece na branch `develop` e chega à `main` por pull request. Os commits seguem o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/), como `feat(dbt): ...` e `docs(seeds): ...`.

## Autor

**Bruno Coelho** · [GitHub](https://github.com/brunucoelho)
