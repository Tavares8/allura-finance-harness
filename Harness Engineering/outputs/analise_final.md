# Análise Exploratória de Dados (EDA) - Relatório Final
**Allura Finance**

## 1. Respostas às Perguntas de Negócio

### Pergunta 1: Como estão captação, resgate e captação líquida por mês?
* **Fonte**: Tabela Gold [`kpis_mensais.csv`](file:///c:/Users/tatit/Projetos/AI%20DATA%20STRATEGY_natural%20language/Harness%20Engineering/data/gold/kpis_mensais.csv).
* **Fato Observado**: A captação líquida acumulada no período de 7 meses (jan/2025 a jul/2025) é **negativa em -R$ 573.388,46** (Captação Total: R$ 3.277.912,75 | Resgate Total: R$ 3.851.301,21). Em nenhum dos meses a meta de captação líquida mensal de **+R$ 1.300.000,00** foi atingida. Tivemos apenas 4 meses com saldos positivos modestos (fevereiro, abril, maio e julho), insuficientes para compensar os resgates massivos ocorridos em janeiro, março e junho.

| Período (Ano-Mês) | Captação (BRL) | Resgate (BRL) | Captação Líquida (BRL) | Meta Líquida (BRL) | Desvio vs Meta | Qtd. Movimentações |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **2025-01** | 240.709,83 | 519.723,03 | -279.013,20 | 1.300.000,00 | -1.579.013,20 | 21 |
| **2025-02** | 585.529,05 | 382.420,23 | 203.108,82 | 1.300.000,00 | -1.096.891,18 | 26 |
| **2025-03** | 504.054,92 | 794.471,73 | -290.416,81 | 1.300.000,00 | -1.590.416,81 | 32 |
| **2025-04** | 610.291,15 | 578.010,58 | 32.280,57 | 1.300.000,00 | -1.267.719,43 | 29 |
| **2025-05** | 561.334,88 | 546.083,50 | 15.251,38 | 1.300.000,00 | -1.284.748,62 | 29 |
| **2025-06** | 386.316,82 | 674.588,98 | -288.272,16 | 1.300.000,00 | -1.588.272,16 | 25 |
| **2025-07** | 389.676,10 | 356.005,16 | 33.670,94 | 1.300.000,00 | -1.266.329,06 | 18 |
| **Acumulado** | **3.277.912,75** | **3.851.301,21** | **-573.388,46** | **9.100.000,00** | **-9.673.388,46** | **180** |

---

### Pergunta 2: Quais produtos puxam o resultado?
* **Fonte**: Tabela Gold [`mix_produto.csv`](file:///c:/Users/tatit/Projetos/AI%20DATA%20STRATEGY_natural%20language/Harness%20Engineering/data/gold/mix_produto.csv) e metas individuais de captação mensal por produto em Silver [`produtos.csv`](file:///c:/Users/tatit/Projetos/AI%20DATA%20STRATEGY_natural%20language/Harness%20Engineering/data/silver/produtos.csv).
* **Fato Observado**: 
  - **Destaque Positivo**: **Acoes Brasil** é o único produto do portfólio com saldo de captação líquida positivo: **+R$ 181.368,90** (Captação: R$ 959.467,17 | Resgate: R$ 778.098,27), detendo o maior share de captação (29,27%).
  - **Detrator Crítico**: **Fundo Multimercado** é o principal responsável pelo resultado negativo da corretora. Ele registrou captação líquida negativa de **-R$ 394.864,17**, com o volume de resgates (R$ 785.049,19) superando em mais de duas vezes as captações (R$ 390.185,02).
  - **Outros Detratores**: Todos os demais produtos de Renda Fixa registraram saldos negativos: Tesouro Selic (-R$ 153.213,47), Renda Fixa Credito (-R$ 113.876,56) e Fundo DI (-R$ 92.805,16).
  - **Alerta versus Meta**: A captação acumulada de 7 meses em todos os produtos individuais está muito abaixo de suas metas de captação mensais individuais de referência. Por exemplo, o Fundo DI possui meta mensal de captação de R$ 1.200.000,00, mas acumulou apenas R$ 604.183,88 no período total de 7 meses.

| Produto | Captação (BRL) | Resgate (BRL) | Captação Líquida (BRL) | Share Captação (%) | Meta Captação Mensal (BRL) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Acoes Brasil** | 959.467,17 | 778.098,27 | 181.368,90 | 29,27% | 500.000,00 |
| **Tesouro Selic** | 750.497,16 | 903.710,63 | -153.213,47 | 22,90% | 500.000,00 |
| **Fundo DI** | 604.183,88 | 696.989,04 | -92.805,16 | 18,43% | 1.200.000,00 |
| **Renda Fixa Credito** | 573.579,52 | 687.456,08 | -113.876,56 | 17,50% | 1.200.000,00 |
| **Fundo Multimercado** | 390.185,02 | 785.049,19 | -394.864,17 | 11,90% | 1.200.000,00 |

---

### Pergunta 3: Quais canais se destacam?
* **Fonte**: Tabela Gold [`mix_canal.csv`](file:///c:/Users/tatit/Projetos/AI%20DATA%20STRATEGY_natural%20language/Harness%20Engineering/data/gold/mix_canal.csv).
* **Fato Observado**:
  - **Maior Volume**: O canal **Assessor** lidera o volume absoluto de captação com **R$ 1.376.523,08** (41,99% share), mas terminou o período no campo negativo com captação líquida de **-R$ 50.340,36** devido ao elevado patamar de resgates (R$ 1,42M).
  - **Maior Fuga de Capital**: O canal **App** é o detrator crítico de canais. Registrou captação líquida negativa de **-R$ 534.459,23** (Captação: R$ 1.184.723,20 | Resgate: R$ 1.719.182,43), indicando que os resgates pelo aplicativo são extremamente agressivos.
  - **Eficiência**: O canal **Parceiro** é o único canal superavitário do período, com captação líquida de **+R$ 11.409,13** (Captação: R$ 716.666,47 | Resgate: R$ 705.257,34), detendo 21,86% do share de captação.

| Canal | Captação (BRL) | Resgate (BRL) | Captação Líquida (BRL) | Share Captação (%) |
| :--- | :---: | :---: | :---: | :---: |
| **Assessor** | 1.376.523,08 | 1.426.863,44 | -50.340,36 | 41,99% |
| **App** | 1.184.723,20 | 1.719.182,43 | -534.459,23 | 36,14% |
| **Parceiro** | 716.666,47 | 705.257,34 | 11.409,13 | 21,86% |

---

### Pergunta 4: Como estão receita e churn/status? Há alerta versus meta?
* **Fonte**: Tabelas Gold [`kpis_mensais.csv`](file:///c:/Users/tatit/Projetos/AI%20DATA%20STRATEGY_natural%20language/Harness%20Engineering/data/gold/kpis_mensais.csv) e [`dim_cliente.csv`](file:///c:/Users/tatit/Projetos/AI%20DATA%20STRATEGY_natural%20language/Harness%20Engineering/data/gold/dim_cliente.csv), e metas de KPIs da Silver [`metas.csv`](file:///c:/Users/tatit/Projetos/AI%20DATA%20STRATEGY_natural%20language/Harness%20Engineering/data/silver/metas.csv).
* **Fato Observado**:
  - **Receita Mensal**: A meta de receita é de **R$ 180.000,00** por mês. Este objetivo foi **100% atingido e superado** em todos os meses. O acumulado total de receitas foi de **R$ 2.099.367,09** (média de R$ 299.909,58/mês), com pico de R$ 346.073,90 em junho e menor valor de R$ 253.973,84 em julho.
  - **Churn (Inatividade)**: A meta estabelece uma taxa de churn de clientes de **3,0%** (mensal de referência). Na base Gold de clientes, temos **20 clientes "Inativos" de um total de 40 cadastrados**, configurando uma taxa de churn acumulada de **50,0%**.
  - **Diagnóstico e Alerta**: A receita da corretora está em situação saudável e acima das metas, o que indica forte monetização da base transacional ativa (alta geração de corretagem e taxas de administração). Contudo, a taxa de inatividade de 50,0% na base de clientes acende um **alerta crítico de retenção**, indicando que metade da base cadastrada parou de se relacionar ativamente.

---

## 2. Fato Observado vs Interpretação do Analista

* **Fato Observado**: A captação líquida geral está negativa em -R$ 573k, puxada pelo Fundo Multimercado (-R$ 394k) e pelo canal App (-R$ 534k), enquanto a receita superou a meta de R$ 180k em todos os meses (total acumulado R$ 2,1M) e o churn acumulado cadastral atingiu 50%.
* **Interpretação do Analista**: 
  - O canal App possui altíssimo resgate provavelmente por dar autonomia total ao cliente, facilitando resgates emocionais e sem assessoria em momentos de estresse do mercado.
  - A resiliência de Acoes Brasil sugere que a corretora possui um nicho de investidores de ações qualificados ou que houve uma tese setorial específica que manteve esse capital alocado.
  - O fato de a receita estar acima da meta mesmo com captação líquida negativa indica que o modelo de negócios da Allura Finance é altamente dependente de taxas de corretagem (giro de carteira) ou tarifas de administração de fundos de longo prazo (ativos sob custódia que ainda permanecem, apesar dos resgates). No entanto, a longo prazo, a saída sistemática de capital líquido diminuirá a base de ativos sob custódia (AuM), corroendo a receita futura.

---

## 3. Insights Acionáveis

1. **Campanha de Retenção de Multimercados via Assessores**: Como o Fundo Multimercado é o principal detrator (-R$ 394k), e os Assessores são o maior canal de relacionamento (42% share), deve-se criar uma campanha urgente de conscientização. Os assessores devem contatar clientes com posições em Multimercados para propor a migração assistida para Acoes Brasil (único produto superavitário) ou Renda Fixa de menor volatilidade, retendo os recursos dentro da casa.
2. **Introdução de Fricção Positiva no Fluxo de Resgate do App**: O canal App é a maior fonte de evasão líquida (-R$ 534k). Sugere-se otimizar a jornada do aplicativo, inserindo telas informativas e de alternativas de investimento com liquidez diária antes da confirmação do resgate, além de oferecer contato via chat com um especialista de plantão.
3. **Expansão de Parcerias Estratégicas B2B2C**: O canal Parceiro é o único com captação líquida positiva (+R$ 11k). Deve-se priorizar o fortalecimento das APIs de integração de parceiros e incentivar a distribuição de Acoes Brasil por esse canal, aproveitando a eficiência de retenção demonstrada.

---

## 4. Riscos e Limites dos Dados

1. **Falta de Linha do Tempo de Churn**: O banco de dados de clientes possui apenas o status cadastral atual (`Ativo`/`Inativo`), sem a data em que ocorreu a inativação de cada conta. Sem essa marcação temporal, é impossível calcular o churn mensal histórico ou correlacionar diretamente o momento da evasão de clientes com os picos de resgate de investimentos.
2. **Ausência de Motivação de Resgate e Renda de Clientes**: Não temos informações sobre o motivo dos resgates ou o perfil financeiro/patrimônio dos clientes. Isso limita a modelagem preditiva, impedindo-nos de saber se os resgates concentram-se em poucos clientes de alta renda (Private) ou em muitos clientes do Varejo.

---

## 5. Sugestões de Visualizações (Gráficos)

### Gráfico 1: Fluxo Mensal de Capital (Captação vs Resgate vs Líquido)
- **Título**: Evolução Mensal do Fluxo de Capital - Allura Finance (2025)
- **Eixo X**: Meses (`2025-01` a `2025-07`)
- **Eixo Y**: Volume Financeiro (BRL)
- **O que mostra**: Duas linhas empilhadas representando o volume de Captação e Resgate por mês, com barras verticais no fundo representando a Captação Líquida (verde para saldo positivo, vermelho para saldo negativo), evidenciando visualmente a tendência crônica de saídas.

### Gráfico 2: Desempenho de Captação Líquida por Produto
- **Título**: Captação Líquida Acumulada por Linha de Produto
- **Eixo X**: Captação Líquida Acumulada (BRL)
- **Eixo Y**: Produtos (Acoes Brasil, Tesouro Selic, Fundo DI, Renda Fixa Credito, Fundo Multimercado)
- **O que mostra**: Barras horizontais partindo do marco zero central. Acoes Brasil se destacará à direita (campo positivo), enquanto os demais produtos se estenderão à esquerda (campo negativo), destacando o Fundo Multimercado como o detrator crítico.

### Gráfico 3: Matriz de Dispersão de Eficiência de Canais
- **Título**: Correlação entre Captação, Resgate e Share por Canal
- **Eixo X**: Captação Acumulada (BRL)
- **Eixo Y**: Resgate Acumulado (BRL)
- **Tamanho da Bolha**: Share de Captação (%)
- **O que mostra**: Uma linha diagonal tracejada de referência (Y=X). Canais situados acima da linha (como o App) demonstram ineficiência de captação líquida (saída > entrada), enquanto canais situados abaixo ou próximos representam estabilidade e eficiência (Parceiro).

---

## 6. Status Final da Análise
**Status**: **OK**
*Justificativa*: Todas as perguntas obrigatórias foram respondidas com base empírica e rigor numérico a partir da camada Gold. Os limites metodológicos foram destacados de forma a subsidiar com transparência a tomada de decisão da diretoria.
