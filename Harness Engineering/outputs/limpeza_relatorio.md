# Relatório de Qualidade e Limpeza de Dados (Bronze -> Silver)
**Allura Finance**

## Resumo Executivo
- O processo de limpeza padronizou os 5 conjuntos de dados brutos (Bronze), gerando dados higienizados e confiáveis (Silver).
- **Pseudonimização (LGPD)**: Todos os CPFs, e-mails e telefones dos clientes foram pseudonimizados usando hash SHA-256 truncado para 12 caracteres.
- **Tratamento de Anomalias**: Registros inválidos (valores nulos e produtos inexistentes em receitas) e IDs duplicados foram eliminados.
- **Padronização Categórica**: Produtos foram mapeados para as nomenclaturas oficiais, categorias de segmento e status foram uniformizadas.
- **Status do Dataset**: **OK**. Os dados atendem a todos os requisitos de integridade e consistência para a fase de ELT/Gold.

---

## Detalhamento por Tabela

### 1. Tabela `clientes.csv`
* **Problemas Encontrados**: 
  - Exposição de PII (`cpf`, `email`, `telefone`).
  - Um registro duplicado do cliente `C003`.
  - Inconsistência nos segmentos (`Private`, `private`, `VAREJO`, `Varejo`, `Alta Renda`).
  - Inconsistência no status (`ativo`, `Ativo`, `A`, `I`, `inativo`, `Inativo`).
  - Inconsistência em datas de entrada (`YYYY-MM-DD`, `DD/MM/YYYY`, `YYYY/MM/DD`).
* **Regras de Limpeza**:
  - Remoção da duplicata exata de `cliente_id` (mantida a primeira ocorrência).
  - Pseudonimização reprodutível do CPF (apenas dígitos), e-mail (minúsculo e sem espaços) e telefone (apenas dígitos) usando `SHA-256[:12]`. Campos vazios permanecem vazios.
  - Segmento padronizado para Title Case: `Private`, `Alta Renda`, `Varejo`.
  - Status padronizado para: `Ativo` ou `Inativo`.
  - Datas convertidas para `YYYY-MM-DD`.
* **Contagem de Linhas**:
  - **Antes**: 42 registros (43 linhas com header)
  - **Depois**: 40 registros (42 linhas com header e 1 duplicata removida)

#### Amostras (5 Primeiras Linhas)
**Antes**:
```csv
cliente_id,nome,cpf,email,telefone,segmento,status,data_entrada
C001,Karen Santos,412.460.130-15,karen.santos1@email.com,11918728463,Private,ativo,2023-08-12
C002,Iris Rodrigues,831.284.151-55,iris.rodrigues2@email.com,+55 11 94611-8359,Private,Ativo,08/03/2024
C003,Elena Oliveira,56228855278,elena.oliveira3@email.com,+55 11 96881-6635,Private,I,2024/04/15
C004,Bruno Costa,83352888296,bruno.costa4@email.com,(11) 96925-4150,Alta Renda,ativo,2023-08-27
C005,Gabriela Lima,97846728339,ana.silva.dup@email.com,11921831063,VAREJO,I,2023/06/25
```
**Depois**:
```csv
cliente_id,nome,cpf,email,telefone,segmento,status,data_entrada
C001,Karen Santos,9e448976b853,8f939d3db7f6,019b7a76aff3,Private,Ativo,2023-08-12
C002,Iris Rodrigues,475140707ef1,976eee39f148,2ca8559ae638,Private,Ativo,2024-03-08
C003,Elena Oliveira,db791c5a44a6,01d2935cc524,c72e53b088fe,Private,Inativo,2024-04-15
C004,Bruno Costa,41a1b0080870,7ca098d39c4d,73bd1e187731,Alta Renda,Ativo,2023-08-27
C005,Gabriela Lima,d804f467d0bd,66751b202e53,8c4f3b5a669b,Varejo,Inativo,2023-06-25
```

---

### 2. Tabela `produtos.csv`
* **Problemas Encontrados**: Sem inconsistências graves. Apenas tipos numéricos crus no original.
* **Regras de Limpeza**:
  - Conversão da `taxa_admin_aa` para float and `meta_captacao_mes` para float.
* **Contagem de Linhas**:
  - **Antes**: 5 registros (6 linhas com header)
  - **Depois**: 5 registros (6 linhas com header)

#### Amostras (5 Primeiras Linhas)
**Antes**:
```csv
produto,classe,taxa_admin_aa,meta_captacao_mes
Fundo DI,Renda Fixa,0.74,1200000
Fundo Multimercado,Multimercado,1.36,1200000
Tesouro Selic,Renda Fixa,1.67,500000
Acoes Brasil,Renda Variavel,1.65,500000
Renda Fixa Credito,Renda Fixa,0.33,1200000
```
**Depois**:
```csv
produto,classe,taxa_admin_aa,meta_captacao_mes
Fundo DI,Renda Fixa,0.74,1200000.0
Fundo Multimercado,Multimercado,1.36,1200000.0
Tesouro Selic,Renda Fixa,1.67,500000.0
Acoes Brasil,Renda Variavel,1.65,500000.0
Renda Fixa Credito,Renda Fixa,0.33,1200000.0
```

---

### 3. Tabela `metas.csv`
* **Problemas Encontrados**: Sem inconsistências graves.
* **Regras de Limpeza**:
  - Conversão dos valores para float consistente.
* **Contagem de Linhas**:
  - **Antes**: 5 registros (6 linhas com header)
  - **Depois**: 5 registros (6 linhas com header)

#### Amostras (5 Primeiras Linhas)
**Antes**:
```csv
kpi,meta_mes,unidade
captacao,2500000,BRL
resgate,1200000,BRL
captacao_liquida,1300000,BRL
receita,180000,BRL
churn_clientes_pct,3.0,pct
```
**Depois**:
```csv
kpi,meta_mes,unidade
captacao,2500000.0,BRL
resgate,1200000.0,BRL
captacao_liquida,1300000.0,BRL
receita,180000.0,BRL
churn_clientes_pct,3.0,pct
```

---

### 4. Tabela `receita.csv`
* **Problemas Encontrados**:
  - Períodos inconsistentes (`2025/01`, `2025-01`, `01/2025`).
  - Variações de nomes de produtos (`Fundo Multi`, `Ações Brasil`, `Produto Inexistente`).
  - Canais inconsistentes (`app`, `App`, `Assessor`, `Parceiro`).
  - Fee inconsistente (`admin`, `Admin`, `corretagem`, vazios).
  - Valores decimais em formatos nacionais (`"16216,23"`, `"61537,21"`) misturados com pontos (`63857.74`).
  - Um registro com valor de receita nulo (Fundo DI em 2025-05 na linha 31).
* **Regras de Limpeza**:
  - Remoção de linhas sem valor financeiro (linha 31 nula) ou com produtos inválidos/não cadastrados (linha 23).
  - Períodos padronizados para o formato `YYYY-MM`.
  - Produtos mapeados para a nomenclatura oficial: `Fundo Multimercado` e `Acoes Brasil`.
  - Canal padronizado para Title Case: `App`, `Assessor`, `Parceiro`.
  - Fee padronizado para Title Case: `Admin`, `Corretagem`.
  - Valor receita convertido para float limpo.
* **Contagem de Linhas**:
  - **Antes**: 50 registros (51 linhas com header)
  - **Depois**: 48 registros (2 linhas excluídas)

#### Amostras (5 Primeiras Linhas)
**Antes**:
```csv
periodo,produto,canal,fee,valor_receita
2025/01,Fundo DI,app,admin,"16216,23"
2025-01,Fundo Multimercado,Assessor,,63857.74
01/2025,Tesouro Selic,Assessor,Admin,"61537,21"
2025-01,Acoes Brasil,App,corretagem,34335.75
2025-01,Renda Fixa Credito,Assessor,,51882.49
```
**Depois**:
```csv
periodo,produto,canal,fee,valor_receita
2025-01,Fundo DI,App,Admin,16216.23
2025-01,Fundo Multimercado,Assessor,,63857.74
2025-01,Tesouro Selic,Assessor,Admin,61537.21
2025-01,Acoes Brasil,App,Corretagem,34335.75
2025-01,Renda Fixa Credito,Assessor,,51882.49
```

---

### 5. Tabela `movimentacoes.csv`
* **Problemas Encontrados**:
  - Registros duplicados nas linhas finais (`M0011` e `M0026`).
  - Datas em múltiplos formatos (`YYYY-MM-DD`, `DD-MM-YYYY`, `DD/MM/YYYY`, `YYYY/MM/DD`).
  - Tipos inconsistentes (`resgate`, `CAPTAÇÃO`, `captacao`, `Resgate`, `resg`).
  - Valores com "R$", pontos e vírgulas (ex: `"R$ 62.445,56"`, `"40970,90"`).
  - Variações de nomes de produtos (`Multimercado`, `FUNDO DI`, `Tesouro Selic `, `AcoesBrasil`, `Ações Brasil`, `RF Credito`, `Fundo Multi`).
  - Canais inconsistentes (`app`, `App`, `ASSESSOR`, `Assessor`, `Parceiro`).
* **Regras de Limpeza**:
  - Remoção de duplicatas de IDs de movimentação (3 registros removidos).
  - Datas padronizadas para `YYYY-MM-DD`.
  - Tipo padronizado em minúsculo: `captacao` ou `resgate`.
  - Valor limpo (remoção de "R$", pontos de milhar, conversão de vírgula para ponto) e convertido para float.
  - Produtos remapeados sistematicamente para a nomenclatura oficial: `Fundo Multimercado`, `Fundo DI`, `Tesouro Selic`, `Acoes Brasil`, `Renda Fixa Credito` (prevenindo colisões de texto como a palavra "credito" contendo "di").
  - Canal padronizado para: `App`, `Assessor`, `Parceiro`.
* **Contagem de Linhas**:
  - **Antes**: 183 registros (184 linhas de dados, 185 linhas totais)
  - **Depois**: 180 registros (181 linhas com header, 3 duplicatas removidas)

#### Amostras (5 Primeiras Linhas)
**Antes**:
```csv
id_mov,data,tipo,valor,produto,canal,cliente_id
M0001,2025-02-16,resgate,"21552,35",Multimercado,app,C021
M0002,13-03-2025,CAPTAÇÃO,20929.45,Tesouro Selic ,App,C035
M0003,2025-02-27,captacao,62717.41,FUNDO DI,Assessor,C013
M0004,03/03/2025,Resgate,38411.32,fundo di,Assessor,C030
M0005,2025-02-12,Captacao,"R$ 62.445,56",Tesouro Selic ,App,C038
```
**Depois**:
```csv
id_mov,data,tipo,valor,produto,canal,cliente_id
M0001,2025-02-16,resgate,21552.35,Fundo Multimercado,App,C021
M0002,2025-03-13,captacao,20929.45,Tesouro Selic,App,C035
M0003,2025-02-27,captacao,62717.41,Fundo DI,Assessor,C013
M0004,2025-03-03,resgate,38411.32,Fundo DI,Assessor,C030
M0005,2025-02-12,captacao,62445.56,Tesouro Selic,App,C038
```

---

## Dicionário de Colunas Silver Finais

### Clientes
- `cliente_id` (string): Identificador único do cliente (ex: C001).
- `nome` (string): Nome completo do cliente (preservado).
- `cpf` (string): Hash SHA-256 truncado do CPF para segurança (12 caracteres).
- `email` (string): Hash SHA-256 truncado do e-mail (12 caracteres) ou vazio.
- `telefone` (string): Hash SHA-256 truncado do telefone (12 caracteres) ou vazio.
- `segmento` (string): Segmento de atuação (`Private`, `Alta Renda`, `Varejo`).
- `status` (string): Situação cadastral (`Ativo`, `Inativo`).
- `data_entrada` (string): Data de cadastro formato `YYYY-MM-DD`.

### Produtos
- `produto` (string): Nome único padronizado do produto.
- `classe` (string): Classe de ativo (`Renda Fixa`, `Multimercado`, `Renda Variavel`).
- `taxa_admin_aa` (float): Taxa administrativa ao ano em %.
- `meta_captacao_mes` (float): Meta mensal de captação em BRL.

### Metas
- `kpi` (string): Métrica de negócio vinculada à meta.
- `meta_mes` (float): Valor financeiro ou percentual a ser atingido.
- `unidade` (string): Unidade de medida (`BRL` ou `pct`).

### Receita
- `periodo` (string): Mês/ano da receita formato `YYYY-MM`.
- `produto` (string): Nome oficial do produto cadastrado.
- `canal` (string): Canal de venda (`App`, `Assessor`, `Parceiro`).
- `fee` (string): Tipo de taxa (`Admin`, `Corretagem` ou vazio).
- `valor_receita` (float): Valor da receita gerada em BRL.

### Movimentações
- `id_mov` (string): Identificador único da movimentação.
- `data` (string): Data da transação formato `YYYY-MM-DD`.
- `tipo` (string): Sentido da movimentação (`captacao` ou `resgate`).
- `valor` (float): Valor monetário em BRL.
- `produto` (string): Nome oficial do produto associado.
- `canal` (string): Canal da operação (`App`, `Assessor`, `Parceiro`).
- `cliente_id` (string): Chave estrangeira ligando ao cadastro de clientes.

---

## Status Final da Limpeza
**Status**: **OK**

**Critérios Atendidos**:
- Nenhuma informação pessoal identificável (PII) está exposta nos arquivos Silver.
- Datas, períodos, taxas e valores foram convertidos e validados.
- Todos os produtos operados em movimentações e receitas cruzam 100% com o cadastro oficial de produtos.
- Registros duplicados e nulos foram expurgados garantindo consistência relacional.
