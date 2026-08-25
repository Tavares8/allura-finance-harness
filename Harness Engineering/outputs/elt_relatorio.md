# Relatório de Modelagem Dimensional e ELT (Silver -> Gold)
**Allura Finance**

## 1. Diagrama Textual da Estrela (Star Schema)
O modelo dimensional Gold foi estruturado no padrão Estrela, centralizando a atividade transacional de captação e resgate na tabela fato e as informações contextuais nas tabelas de dimensão.

```
       +-----------------------------------+
       |            dim_cliente            |
       +-----------------------------------+
       | PK  cliente_id                    |
       |     nome                          |
       |     cpf (pseudonimizado)          |
       |     email (pseudonimizado)        |
       |     telefone (pseudonimizado)     |
       |     segmento                      |
       |     status                        |
       |     data_entrada                  |
       +-----------------------------------+
                         | 1
                         |
                         | N
        +----------------------------------+          +----------------------------------+
        |        fato_movimentacoes        |          |           dim_produto            |
        +----------------------------------+          +----------------------------------+
        | PK  id_mov                       | N      1 | PK  produto                      |
        | FK  cliente_id ------------------+----------|     classe                       |
        | FK  produto ---------------------+          |     taxa_admin_aa                |
        | FK  canal -----------------------+--+       |     meta_captacao_mes            |
        |     data                         |  |       +----------------------------------+
        |     tipo (captacao/resgate)      |  |
        |     valor                        |  |       +----------------------------------+
        |     valor_captacao               |  |       |            dim_canal             |
        |     valor_resgate                |  |       +----------------------------------+
        +----------------------------------+  +-----1 | PK  canal                        |
                                                      +----------------------------------+
```

---

## 2. SQL DuckDB por Objeto Gold

### 2.1. dim_cliente
```sql
CREATE TABLE dim_cliente AS 
SELECT cliente_id, nome, cpf, email, telefone, segmento, status, data_entrada 
FROM read_csv_auto('data/silver/clientes.csv');
```

### 2.2. dim_produto
```sql
CREATE TABLE dim_produto AS 
SELECT produto, classe, taxa_admin_aa, meta_captacao_mes 
FROM read_csv_auto('data/silver/produtos.csv');
```

### 2.3. dim_canal
```sql
CREATE TABLE dim_canal AS 
SELECT DISTINCT canal 
FROM (
    SELECT canal FROM read_csv_auto('data/silver/movimentacoes.csv')
    UNION 
    SELECT canal FROM read_csv_auto('data/silver/receita.csv')
) WHERE canal IS NOT NULL;
```

### 2.4. fato_movimentacoes
```sql
CREATE TABLE fato_movimentacoes AS 
SELECT 
    id_mov, 
    data, 
    cliente_id, 
    produto, 
    canal, 
    tipo, 
    valor, 
    CASE WHEN tipo = 'captacao' THEN valor ELSE 0.0 END AS valor_captacao,
    CASE WHEN tipo = 'resgate' THEN valor ELSE 0.0 END AS valor_resgate
FROM read_csv_auto('data/silver/movimentacoes.csv');
```

### 2.5. base_analise
```sql
CREATE TABLE base_analise AS 
SELECT 
    f.id_mov, 
    f.data, 
    strftime(CAST(f.data AS DATE), '%Y-%m') AS ano_mes,
    f.cliente_id, 
    c.nome AS nome_cliente, 
    c.segmento AS segmento_cliente, 
    c.status AS status_cliente, 
    c.data_entrada AS data_entrada_cliente, 
    f.produto, 
    p.classe AS classe_produto, 
    p.taxa_admin_aa, 
    f.canal, 
    f.tipo, 
    f.valor, 
    f.valor_captacao, 
    f.valor_resgate
FROM fato_movimentacoes f
LEFT JOIN dim_cliente c ON f.cliente_id = c.cliente_id
LEFT JOIN dim_produto p ON f.produto = p.produto;
```

### 2.6. kpis_mensais
```sql
CREATE TABLE kpis_mensais AS 
WITH mov_agg AS (
    SELECT 
        ano_mes, 
        ROUND(SUM(valor_captacao), 2) AS captacao, 
        ROUND(SUM(valor_resgate), 2) AS resgate, 
        ROUND(SUM(valor_captacao) - SUM(valor_resgate), 2) AS captacao_liquida,
        COUNT(DISTINCT cliente_id) AS clientes_movimentados,
        COUNT(*) AS qtd_movimentos
    FROM base_analise
    GROUP BY ano_mes
), rec_agg AS (
    SELECT 
        periodo AS ano_mes, 
        ROUND(SUM(valor_receita), 2) AS receita_mensal
    FROM read_csv_auto('data/silver/receita.csv')
    GROUP BY periodo
)
SELECT 
    m.ano_mes, 
    m.captacao, 
    m.resgate, 
    m.captacao_liquida, 
    m.clientes_movimentados, 
    m.qtd_movimentos, 
    COALESCE(r.receita_mensal, 0.0) AS receita_mensal
FROM mov_agg m
LEFT JOIN rec_agg r ON m.ano_mes = r.ano_mes
ORDER BY m.ano_mes;
```

### 2.7. mix_produto
```sql
CREATE TABLE mix_produto AS 
SELECT 
    produto, 
    ROUND(SUM(valor_captacao), 2) AS captacao, 
    ROUND(SUM(valor_resgate), 2) AS resgate, 
    ROUND(SUM(valor_captacao) - SUM(valor_resgate), 2) AS captacao_liquida,
    ROUND((SUM(valor_captacao) / (SELECT SUM(valor_captacao) FROM base_analise)) * 100, 2) AS share_captacao
FROM base_analise
GROUP BY produto
ORDER BY produto;
```

### 2.8. mix_canal
```sql
CREATE TABLE mix_canal AS 
SELECT 
    canal, 
    ROUND(SUM(valor_captacao), 2) AS captacao, 
    ROUND(SUM(valor_resgate), 2) AS resgate, 
    ROUND(SUM(valor_captacao) - SUM(valor_resgate), 2) AS captacao_liquida,
    ROUND((SUM(valor_captacao) / (SELECT SUM(valor_captacao) FROM base_analise)) * 100, 2) AS share_captacao
FROM base_analise
GROUP BY canal
ORDER BY canal;
```

---

## 3. Exemplos das Tabelas Analíticas (5 Primeiras Linhas)

### 3.1. Amostra de `base_analise.csv`
```csv
id_mov,data,ano_mes,cliente_id,nome_cliente,segmento_cliente,status_cliente,data_entrada_cliente,produto,classe_produto,taxa_admin_aa,canal,tipo,valor,valor_captacao,valor_resgate
M0001,2025-02-16,2025-02,C021,Elena Costa,Varejo,Ativo,2024-06-02,Fundo Multimercado,Multimercado,1.36,App,resgate,21552.35,0.0,21552.35
M0002,2025-03-13,2025-03,C035,Nicolas Santos,Private,Ativo,2024-03-11,Tesouro Selic,Renda Fixa,1.67,App,captacao,20929.45,20929.45,0.0
M0003,2025-02-27,2025-02,C013,Iris Rodrigues,Private,Ativo,2023-01-22,Fundo DI,Renda Fixa,0.74,Assessor,captacao,62717.41,62717.41,0.0
M0004,2025-03-03,2025-03,C030,Elena Silva,Varejo,Ativo,2023-09-18,Fundo DI,Renda Fixa,0.74,Assessor,resgate,38411.32,0.0,38411.32
M0005,2025-02-12,2025-02,C038,Elena Souza,Varejo,Inativo,2023-08-08,Tesouro Selic,Renda Fixa,1.67,App,captacao,62445.56,62445.56,0.0
```

### 3.2. Amostra de `kpis_mensais.csv`
```csv
ano_mes,captacao,resgate,captacao_liquida,clientes_movimentados,qtd_movimentos,receita_mensal
2025-01,240709.83,519723.03,-279013.2,19,21,331451.06
2025-02,585529.05,382420.23,203108.82,19,26,272993.45
2025-03,504054.92,794471.73,-290416.81,23,32,289627.66
2025-04,610291.15,578010.58,32280.57,16,29,345647.88
2025-05,561334.88,546083.5,15251.38,20,29,259599.3
```

---

## 4. Testes de Integridade Executados

| Teste de Integridade | Objetivo | Resultado Esperado | Resultado Obtido | Status |
| :--- | :--- | :--- | :--- | :---: |
| Fato Não Vazio | Garantir que `fato_movimentacoes` foi populada com os dados. | Contém exatamente 180 linhas. | 180 linhas. | **PASS** |
| Integridade Referencial (Clientes) | Garantir que todas as chaves `cliente_id` da fato existem em `dim_cliente`. | 0 órfãos. | 0 órfãos. | **PASS** |
| Integridade Referencial (Produtos) | Garantir que todos os nomes de `produto` da fato existem em `dim_produto`. | 0 órfãos. | 0 órfãos. | **PASS** |
| Reconciliação Financeira (Fato vs KPI) | Garantir que a soma de captação de todas as movimentações bate com a soma em `kpis_mensais`. | R$ 3.277.912,75 | R$ 3.277.912,75 | **PASS** |
| Reconciliação Financeira (Fato vs Mix) | Garantir que a soma de captação de todos os produtos em `mix_produto` bate com a fato. | R$ 3.277.912,75 | R$ 3.277.912,75 | **PASS** |
| Segurança PII (Gold) | Garantir que nenhum arquivo da camada Gold contém CPF, e-mail ou telefone em claro. | 0 vazamentos de PII. | 0 vazamentos (valores criptografados por SHA-256). | **PASS** |

---

## 5. Snapshot de Churn e Status do Negócio
A partir dos dados cadastrais limpos em `dim_cliente.csv`, compilamos o status geral de relacionamento de clientes da Allura Finance:
- **Clientes Ativos**: 20 clientes (50,0%)
- **Clientes Inativos (Churn Histórico)**: 20 clientes (50,0%)
- **Base de Clientes Total**: 40 clientes cadastrados
- **Taxa de Churn Acumulada**: **50.0%**. Este percentual representa a proporção histórica de clientes que inativaram suas contas desde o início de suas operações e serve como baseline crítico para metas futuras de retenção.

---

## 6. Status Geral da Modelagem Gold
**Status**: **OK**
O modelo dimensional foi gerado com sucesso, com reconciliação matemática exata de centavos e integridade referencial mantida em todos os relacionamentos de chave.
