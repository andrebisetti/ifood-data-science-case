# iFood Case Técnico — Personalização de Cupons

> **A oferta certa, para o cliente certo, no momento certo.**

Case técnico de Data Science para o processo seletivo iFood — modelagem de propensão à conversão de ofertas com PySpark e XGBoost.

---

## Sumário

- [O Problema](#o-problema)
- [Dados](#dados)
- [Estrutura do Repositório](#estrutura-do-repositório)
- [Pipeline](#pipeline)
- [Resultados](#resultados)
- [Como Executar](#como-executar)
- [Stack](#stack)
- [Principais Decisões Metodológicas](#principais-decisões-metodológicas)
- [Limitações Conhecidas](#limitações-conhecidas)

---

## O Problema

Cupons enviados em larga escala sem personalização geram **fadiga de comunicação** e **diluição do ROI de marketing**. O objetivo deste case é construir um modelo de propensão que aprenda, a partir do histórico de cada cliente, qual oferta tem maior probabilidade de conversão — permitindo priorizar envios e aumentar a eficiência das campanhas.

---

## Dados

| Arquivo | Descrição | Volume |
|---|---|---|
| `profile.json` | Cadastro dos clientes | 17.000 clientes |
| `offers.json` | Catálogo de ofertas (BOGO, desconto, informacional) | 10 ofertas |
| `transactions.json` | Eventos de ofertas e transações | 306.534 eventos |

> Os arquivos de dados não estão versionados neste repositório. Consulte [`data/raw/README.md`](data/raw/README.md) para instruções de obtenção.

---

## Estrutura do Repositório

```
ifood-case/
├── data/
│   ├── raw/                    # Dados originais (não versionados — ver README interno)
│   └── processed/              # analytical_dataset.parquet (gerado pelo Notebook 1)
├── notebooks/
│   ├── 1_data_processing.ipynb # PySpark — limpeza, EDA e feature engineering
│   └── 2_modeling.ipynb        # XGBoost — treino, avaliação e interpretação
├── presentation/
│   └── iFood_Case_Apresentacao.pptx
├── README.md
└── requirements.txt
```

> `src/` não utilizado — lógica centralizada nos notebooks para facilitar execução interativa no Databricks.

---

## Pipeline

```
┌─────────────────────────────────────────────────────────────────────┐
│  NOTEBOOK 1 — DATA PROCESSING (PySpark / Databricks)                │
│                                                                      │
│  1. Carregamento ──► 2. EDA + Qualidade ──► 3. Tratamentos          │
│                                                                      │
│  Tratamentos aplicados:                                              │
│  · age = 118 → NULL  (código de missing: 2.175 clientes, 12,8%)     │
│  · 2.962 duplicatas em "offer completed" removidas                   │
│  · has_email removida (constante: 100% das ofertas)                  │
│                                                                      │
│  4. Feature Engineering (point-in-time)                              │
│  · RFM · Engajamento · Comportamento por tipo · Interações           │
│  · Calculadas com dados anteriores ao received_day de cada oferta    │
│  · Elimina temporal leakage — modelo opera como em produção          │
│                                                                      │
│  Output: analytical_dataset.parquet                                  │
│  76.277 registros · 42 features                                      │
└─────────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│  NOTEBOOK 2 — MODELING (Pandas + XGBoost)                           │
│                                                                      │
│  1. Filtros                                                          │
│  · Remove ofertas informacionais (converted = 0 por design)          │
│  · Remove features constantes e correlacionadas (|r| > 0.85)        │
│  · 61.042 registros · 29 features finais                             │
│                                                                      │
│  2. Split por cliente (GroupShuffleSplit)                            │
│  · Train 60% | Val 20% | Test 20%                                    │
│  · Zero overlap entre conjuntos — sem client leakage                 │
│                                                                      │
│  3. XGBoost com early stopping                                       │
│                                                                      │
│  4. Avaliação: AUC · Lift · Confusion Matrix · SHAP                  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Resultados

### Performance do Modelo

| Métrica | Valor |
|---|---|
| **AUC-ROC (test)** | **0.859** |
| Gap train–test | +0.032 (sem overfit relevante) |
| Brier Score | 0.153 *(0 = perfeito; 0.25 = aleatório)* |

### Eficiência por Priorização (Lift)

| Corte por score | Conversões capturadas | Lift vs. aleatório |
|---|---|---|
| Top 30% | 52% das conversões | **1,73×** |
| Top 53% | 80% das conversões | — |
| Top 65% | 90% das conversões | — |

### Cenário de Impacto

> **−35% nos envios** mantendo **90% das conversões** capturadas.
>
> Hoje, alcançar 90% das conversões exige enviar para 100% da base. Com o modelo, o mesmo resultado é obtido enviando para os top 65% por score — redução direta de custo de marketing sem perda relevante de receita.

### Principais Insights (SHAP)

| Insight | Direção |
|---|---|
| Ticket médio alto (`avg_transaction_value`) | ↑ Aumenta conversão |
| Clientes mais antigos (`days_since_registration`) | ↑ Aumenta conversão |
| Cadência: tempo desde última oferta recebida | ↑ Maior intervalo → maior conversão |
| Razão limite de crédito / ticket mínimo da oferta | ↓ Barreira efetiva |
| Valor do desconto (`discount_value`) | ↔ Impacto quase neutro |
| Gênero | ↔ Impacto praticamente nulo (mean SHAP < 0.01) |

---

## Como Executar

### Pré-requisitos

- Databricks (Community Edition ou superior) com Serverless compute
- Python 3.10+

### Configuração

```bash
pip install -r requirements.txt
```

### Dados

Siga as instruções em [`data/raw/README.md`](data/raw/README.md) para obter os arquivos e colocá-los no caminho correto:

```
/Volumes/workspace/default/ifood_case/
```

O dataset processado será salvo automaticamente em:

```
/Volumes/workspace/default/ifood_case/processed/analytical_dataset.parquet
```

### Execução

```
1. Abra notebooks/1_data_processing.ipynb no Databricks
2. Conecte ao Serverless compute
3. Execute Run All  (~20 minutos)

4. Abra notebooks/2_modeling.ipynb
5. Execute Run All  (~5 minutos)
```

> **Nota:** Os notebooks foram desenvolvidos e testados no Databricks com PySpark 4.1 e XGBoost 3.2. O Notebook 2 usa Pandas + XGBoost (sklearn API) — adequado para o volume final de 61k registros.

---

## Stack

| Camada | Tecnologia | Versão |
|---|---|---|
| Processamento | PySpark | 4.1.0 |
| Plataforma | Databricks Serverless | — |
| Modelagem | XGBoost | 3.2.0 |
| ML utilitários | scikit-learn | ≥1.3 |
| Análise | pandas, numpy | — |
| Visualização | matplotlib, seaborn | — |
| Interpretabilidade | SHAP (via XGBoost nativo) | — |

---

## Principais Decisões Metodológicas

### 1. Features point-in-time
Todas as features comportamentais (RFM, engajamento, histórico por tipo de oferta) são calculadas usando **apenas eventos anteriores ao `received_day`** de cada oferta. Isso elimina temporal leakage e garante que o modelo opere exatamente como operaria em produção.

### 2. Remoção de ofertas informacionais do treino
Ofertas informacionais não possuem evento `offer completed` no dataset — `converted = 0` por definição, não por comportamento. Incluí-las no treino inflaria artificialmente o AUC ao introduzir uma classe trivialmente separável. Essas ofertas requerem abordagem própria (próxima fase).

### 3. Split por cliente (GroupShuffleSplit)
O split garante que **todos os registros de um mesmo cliente ficam no mesmo conjunto**. Isso evita client leakage: sem esse cuidado, o modelo poderia aprender padrões idiossincráticos de clientes que também aparecem no test, inflando as métricas de generalização.

### 4. Pruning de features correlacionadas
Features com correlação absoluta acima de 0.85 foram removidas antes do treino (9 features eliminadas, de 38 para 29). Para cada par correlacionado, descartou-se a feature de menor correlação absoluta com o target. XGBoost é robusto à multicolinearidade, mas o pruning melhora interpretabilidade e estabilidade de feature importance.

### 5. Paradoxo do desconto
O valor do desconto (`discount_value`) tem impacto quase neutro na conversão. O que age como barreira efetiva é a **razão entre o limite de crédito do cliente e o ticket mínimo da oferta** — não o `min_value` absoluto. Faz sentido: R$ 20 de mínimo é alto para quem tem limite de R$ 1.000, baixo para quem tem R$ 10.000. Implicação de negócio: calibrar `min_value` segmentando por capacidade de pagamento é mais eficaz que aumentar o valor do desconto.

---

## Limitações Conhecidas

- **Ofertas informacionais não modeladas:** sem evento de conclusão no dataset; exigem abordagem dedicada (uplift em janela de influência).
- **Modelo de propensão, não causal:** prediz `P(convert | recebeu oferta)`, não o ganho incremental da oferta. Próxima evolução (v2) com uplift mapeada.
- **Sem tuning de hiperparâmetros:** baseline + early stopping. Otimização via Optuna no backlog — ganho marginal esperado de 1–2 pp de AUC.
- **Projeção de impacto não validada em campo:** o −35% vem do conjunto de teste com clientes nunca vistos. Validação final exige A/B test em produção, com braço de controle definido por janela de tempo.

---

*Desenvolvido por André — Maio 2026*
