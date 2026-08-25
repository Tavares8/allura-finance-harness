# Notas de Apoio e Rascunhos da Análise Exploratória (EDA)
**Allura Finance**

Este documento reúne notas adicionais, rascunhos quantitativos e especificações técnicas de visualização de dados para apoiar a diretoria na tomada de decisão.

---

## 1. Rascunhos Analíticos de Segmentação

Para entender a homogeneidade da inatividade cadastral (churn de 50%), cruzamos o status dos clientes com seus respectivos segmentos cadastrados em `dim_cliente.csv`.

| Segmento | Clientes Ativos | Clientes Inativos | Total Clientes | Taxa de Inatividade (%) |
| :--- | :---: | :---: | :---: | :---: |
| **Private** | 8 | 7 | 15 | **46,7%** |
| **Alta Renda** | 4 | 4 | 8 | **50,0%** |
| **Varejo** | 8 | 9 | 17 | **52,9%** |
| **Geral** | **20** | **20** | **40** | **50,0%** |

### Insight Adicional
O churn não é um problema isolado do público de varejo (que tradicionalmente possui maior volatilidade). A taxa de inatividade atinge severamente o segmento **Private** (46,7%), o que representa o maior risco financeiro para a Allura Finance devido ao ticket médio tipicamente elevado desse público.

---

## 2. Reconciliação Detalhada de Captação vs Metas

Abaixo detalhamos a meta de captação mensal acumulada esperada para 7 meses versus a captação real efetuada por produto:

* **Meta Geral de Captação Líquida Esperada (7 meses)**: R$ 9.100.000,00 (7 × R$ 1.300.000,00).
* **Captação Líquida Real (7 meses)**: **-R$ 573.388,46**.
* **Déficit Total**: **-R$ 9.673.388,46** em relação à meta acumulada.

### Captação Acumulada por Produto vs Metas (7 meses)
- **Fundo DI**: Captação Real R$ 604.183,88 | Meta Esperada R$ 8.400.000,00 | **Déficit: -R$ 7.795.816,12**
- **Fundo Multimercado**: Captação Real R$ 390.185,02 | Meta Esperada R$ 8.400.000,00 | **Déficit: -R$ 8.009.814,98**
- **Tesouro Selic**: Captação Real R$ 750.497,16 | Meta Esperada R$ 3.500.000,00 | **Déficit: -R$ 2.749.502,84**
- **Acoes Brasil**: Captação Real R$ 959.467,17 | Meta Esperada R$ 3.500.000,00 | **Déficit: -R$ 2.540.532,83**
- **Renda Fixa Credito**: Captação Real R$ 573.579,52 | Meta Esperada R$ 8.400.000,00 | **Déficit: -R$ 7.826.420,48**

---

## 3. Especificação Técnica dos Gráficos Recomendados

Para implementação dos gráficos propostos no relatório principal via bibliotecas Python (ex: `matplotlib`, `seaborn` ou `plotly`), sugerimos os seguintes parâmetros de design e paletas de cores premium.

### Paleta de Cores Recomendada (Harmônica Dark Mode)
- **Superavitário/Entradas (Captação)**: `#10B981` (Esmeralda / Verde Claro)
- **Deficitário/Saídas (Resgate)**: `#EF4444` (Coral / Vermelho)
- **Saldo Líquido Positivo**: `#3B82F6` (Azul Allura)
- **Fundo do Painel (BI / Plot)**: `#111827` (Grafite Escuro / Tailwind Slate 900)
- **Textos e Eixos**: `#F3F4F6` (Cinza Claro)

---

### Gráfico 1: Fluxo Mensal de Capital (Código Conceitual em Python)
```python
import matplotlib.pyplot as plt
import seaborn as sns

# Configuração do Estilo Dark
plt.style.use('dark_background')
fig, ax1 = plt.subplots(figsize=(10, 6))
fig.patch.set_facecolor('#111827')
ax1.set_facecolor('#1f2937')

# Dados de Exemplo (kpis_mensais)
meses = ['Jan', 'Fev', 'Mar', 'Abr', 'Mai', 'Jun', 'Jul']
captacao = [240.7, 585.5, 504.0, 610.2, 561.3, 386.3, 389.6]
resgate = [519.7, 382.4, 794.4, 578.0, 546.0, 674.5, 356.0]
liquido = [-279.0, 203.1, -290.4, 32.2, 15.2, -288.2, 33.6]

# Plotando as Linhas
sns.lineplot(x=meses, y=captacao, marker='o', label='Captação', color='#10B981', linewidth=2.5, ax=ax1)
sns.lineplot(x=meses, y=resgate, marker='s', label='Resgate', color='#EF4444', linewidth=2.5, ax=ax1)

# Configurando eixos e títulos
ax1.set_title('Evolução Mensal do Fluxo de Capital - Allura Finance (2025)', fontsize=14, pad=20, color='#F3F4F6')
ax1.set_ylabel('Volume Financeiro (R$ Milhares)', color='#F3F4F6')
ax1.tick_params(colors='#F3F4F6')
ax1.grid(True, alpha=0.1)

# Plotando as Barras de Líquido no mesmo eixo ou secundário
colors_bar = ['#EF4444' if x < 0 else '#10B981' for x in liquido]
ax2 = ax1.twinx()
ax2.bar(meses, liquido, color=colors_bar, alpha=0.3, width=0.4, label='Captação Líquida')
ax2.set_ylabel('Captação Líquida (R$ Milhares)', color='#F3F4F6')
ax2.tick_params(colors='#F3F4F6')

plt.tight_layout()
plt.show()
```

---

### Gráfico 2: Conceito Mermaid para Dispersão de Canais

Este diagrama simula visualmente a distribuição de eficiência de canais baseada nas coordenadas (Captação, Resgate):

```mermaid
quadrantChart
    title "Eficiência dos Canais (Captação x Resgate)"
    x-axis "Baixa Captação" --> "Alta Captação"
    y-axis "Baixo Resgate" --> "Alto Resgate"
    quadrant-1 "Volume Alto (Alerta)"
    quadrant-2 "Inundação de Saídas (Crítico)"
    quadrant-3 "Retenção Eficiente (Alvo)"
    quadrant-4 "Motor de Crescimento"
    "Parceiro (Saldo: +11k)": [0.4, 0.45]
    "Assessor (Saldo: -50k)": [0.85, 0.88]
    "App (Saldo: -534k)": [0.72, 0.95]
```

*Nota: O canal **App** situa-se no quadrante de "Inundação de Saídas" (alto resgate com captação média-alta), enquanto o canal **Parceiro** situa-se no quadrante ideal de "Retenção Eficiente" (resgate ligeiramente inferior à captação).*
