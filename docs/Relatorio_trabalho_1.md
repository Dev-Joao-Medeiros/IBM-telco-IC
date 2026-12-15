# Comparação de KNN e Árvore de Decisão na previsão de Churn

**Universidade Federal do Pará — Engenharia de Computação**  
**Disciplina:** Inteligência Computacional  
**Dados públicos:** IBM Cognos Analytics — Telco Customer Churn.

## 1. Problema e dados

Objetivo: prever cancelamento de serviço para apoiar campanhas de retenção. 
A variável alvo é `Churn Value`: 0 significa permaneceu; 1 significa cancelou. 
A amostra possui **7.043 clientes**, **33 colunas originais** e **19 atributos preditores** após limpeza. 
Entre os atributos estão tempo de vínculo, cobranças, contratos, pagamentos e serviços. 
Os dados são amostrais e didáticos, não comprovação de desempenho operacional.

- Classe 0: 5174 clientes (73,46%).
- Classe 1: 1869 clientes (26,54%).
- Treino estratificado: 5634; teste reservado: 1409.

## 2. Análise exploratória — quatro gráficos

**Os quatro gráficos descrevem a base completa (7.043 clientes)**, conforme a apresentação. Essa exploração é apenas descritiva e NÃO define colunas, hiperparâmetros, escalas ou reamostragem. A busca supervisionada utiliza exclusivamente o conjunto de treino.

### Gráfico 1 — classes de Churn Value

![Pizza por classe](graficos/01_distribuicao_classes.png)

Na base completa, 5174 clientes (73,46%) são da classe 0 e 1869 clientes (26,54%) são da classe 1. Existe desbalanceamento; a acurácia pode favorecer um classificador trivial.

### Gráfico 2 — histogramas

![Histogramas](graficos/02_histogramas.png)

O histograma apresenta o tempo de vínculo por classe. Clientes que cancelaram se concentram nos meses iniciais, mas as distribuições se sobrepõem.

### Gráfico 3 — boxplots por classe

![Boxplots](graficos/03_boxplots_por_classe.png)

| Atributo | Mediana classe 0 | Mediana classe 1 |
|---|---:|---:|
| Tenure Months | 38,00 | 10,00 |

As diferenças de mediana indicam associação na amostra, mas as distribuições se sobrepõem. Um atributo isolado não identifica todos os cancelamentos.

### Gráfico 4 — matriz de correlação

![Matriz de correlação](graficos/04_matriz_correlacao.png)

Correlações lineares com Churn Value na base completa: Tenure Months: -0,35; Monthly Charges: 0,19; Total Charges: -0,20. Correlação não implica causalidade.

## 3. Pré-processamento e controle de vazamento

A divisão é 80% treino / 20% teste, estratificada, com semente 42. Somente o conjunto de treino alimenta a busca e a seleção nesta execução; o teste entra na avaliação final. Como versões anteriores consultaram a mesma partição de teste, comparações entre versões são exploratórias.

Foram retirados: `CustomerID`, `Count`, `Country`, `State`, `Lat Long`, `Churn Label`, `Churn Value`, `Churn Score`, `Churn Reason`, `CLTV`, `City`, `Zip Code`, `Latitude`, `Longitude`.

São removidas colunas como `Churn Label` (alvo duplicado), `Churn Score` e `Churn Reason` (informações relacionadas ao evento), além de identificadores, geografia granular e campos potencialmente pós-evento. A exclusão é preventiva; exige revisão de disponibilidade real no momento da previsão.

`Total Charges` contém **11 registros ausentes/inválidos**: a mediana é aprendida no treino da respectiva dobra. Categorias usam moda e one-hot. O KNN usa StandardScaler numérico; a árvore não requer escalonamento.

**Seleção supervisionada de atributos:** foram comparados passar todas as variáveis processadas e `SelectPercentile(f_classif, percentile=70)`. O seletor aprende as associações APENAS no treino de cada dobra. A seleção opera sobre os atributos codificados (inclusive colunas one-hot), não diretamente sobre os 19 campos brutos.

**Balanceamento supervisionado:** comparamos sem reamostragem, RandomOverSampler (duplica observações minoritárias) e RandomUnderSampler (reduz a classe majoritária). A reamostragem ocorre DENTRO de `imblearn.pipeline.Pipeline` em cada treino de CV, após pré-processamento e seleção, jamais antes da divisão nem no teste. Não foi utilizado SMOTE após one-hot, pois isso poderia gerar categorias fracionárias.

### Relevância exploratória dos atributos no treino

Os maiores escores F-ANOVA calculados no treino inteiro estão abaixo. É **análise descritiva**, não usada para definir hiperparâmetros a partir do teste. Os escores são univariados, não demonstram importância causal.

| Atributo após codificação | F-ANOVA no treino |
|---|---:|
| `categorico__Contract_Month-to-month` | 1114,2 |
| `categorico__Online Security_No` | 767,9 |
| `numerico__Tenure Months` | 763,9 |
| `categorico__Tech Support_No` | 731,8 |
| `categorico__Internet Service_Fiber optic` | 610,2 |
| `categorico__Payment Method_Electronic check` | 595,4 |
| `categorico__Contract_Two year` | 566,1 |
| `categorico__Online Backup_No` | 440,5 |
| `categorico__Dependents_Yes` | 388,3 |
| `categorico__Dependents_No` | 388,3 |

## 4. Modelagem — busca e validação estratificada

**Critério principal:** F1-score para a classe 1. GridSearchCV usa cinco dobras estratificadas (shuffle=True, seed=42) no treino. Cada combinação é avaliada sem contato com os dados de teste.

- **KNN:** 49 valores inteiros de k (1 a 49) × 2 seleções × 3 balanceamentos = **294 configurações**.
- **Árvore de decisão:** 2 critérios × 5 profundidades × 3 mínimos de folha × 3 mínimos de divisão × 2 seleções × 3 balanceamentos = **540 configurações**.

| Resultado da otimização | KNN | Árvore |
|---|---:|---:|
| F1 médio na CV | 0,6310 | 0,6313 |
| Desvio padrão CV | 0,0173 | 0,0158 |
| Seleção escolhida | Seleção F ANOVA (70%) | Seleção F ANOVA (70%) |
| Balanceamento escolhido | Subamostragem aleatória | Sobreamostragem aleatória |
| Variáveis após codificação | 46 | 46 |
| Variáveis utilizadas no final | 32 | 32 |

**Hiperparâmetros escolhidos pelo treino:**

- KNN: k = **12**.
- Árvore: `dt__criterion` = **gini**, `dt__max_depth` = **5**, `dt__min_samples_leaf` = **10**, `dt__min_samples_split` = **2**.

![F1 vs. k](graficos/05_cv_f1_por_k.png)

**Interpretação importante:** o gráfico mostra, para cada valor de k, o MELHOR F1 médio entre seis combinações de seleção/balanceamento. Portanto, a curva não descreve um único pipeline fixo; o melhor k do experimento é aquele da configuração global selecionada por CV.

**Modelo de referência:** DummyClassifier, sempre prevê classe 0 (majoritária).

## 5. Avaliação no teste reservado

Métricas calculadas no conjunto de teste, sem reutilizá-lo para ajustar as configurações. Precisão, revocação e F1 referem-se à **classe 1**.

| Modelo | Acurácia | Precisão | Revocação | F1 | FPR |
|---|---:|---:|---:|---:|---:|
| Baseline (majoritaria) | 73,46% | 0,00% | 0,00% | 0,0000 | 0,00% |
| KNN (k=12) | 73,81% | 50,43% | 78,61% | 0,6144 | 27,92% |
| Árvore de decisão | 72,75% | 49,20% | 82,09% | 0,6152 | 30,63% |

Acurácia é proporção total de acertos. Precisão responde quantos alertas de churn realmente cancelaram. Revocação é a fração dos cancelamentos encontrados. F1 equilibra precisão e revocação; FPR é a fração de não canceladores classificados incorretamente como churn.

![Comparação das métricas](graficos/07_comparacao_metricas.png)

### Matrizes de confusão — normalizadas por classe real

![Matrizes de confusão](graficos/06_matrizes_confusao.png)

| Modelo | VN | FP | FN | VP |
|---|---:|---:|---:|---:|
| KNN | 746 | 289 | 80 | 294 |
| Árvore | 718 | 317 | 67 | 307 |

### Curva ROC — árvore

![ROC](graficos/08_curva_roc_arvore.png)

AUC-ROC = **0,8387**. A curva resume sensibilidade x taxa de falsos positivos a vários limiares; o enunciado dispensa a curva ROC do KNN.

## 6. Discussão crítica e ética

O F1 no teste foi **0,6144 no KNN** e **0,6152 na árvore**. A diferença árvore − KNN foi **0,0008** (bootstrap pareado 95%: **[-0,0271; 0,0266]**) e inclui zero, de modo que não é possível afirmar superioridade consistente nesta amostra.

O KNN deixou escapar **80 cancelamentos** de **374**; a árvore, **67**. O impacto real depende do custo de perder um cancelamento e do custo de abordar indevidamente clientes que permanecem.

Tempos desta execução (dependem do computador e quantidade de combinações):

| Etapa | KNN | Árvore |
|---|---:|---:|
| Busca por CV | 131,60 s | 245,41 s |
| Ajuste final | 0,082 s | 0,121 s |
| Predição no teste | 0,119 s | 0,019 s |

Limitações: a mesma partição de teste foi examinada em versões anteriores; portanto, a evolução entre versões é exploratória e requer validação externa independente. Base didática, risco de mudança temporal nos padrões de clientes, viés entre grupos, custos reais não medidos e apenas uma partição de teste. A estimativa de CV foi utilizada para seleção e não deve ser interpretada como validação externa independente. Balanceamento e seleção podem aumentar a revocação sem aumentar o F1; a conclusão depende das métricas medidas.

## Reprodutibilidade e referências

- `main.py`: experimento; `modelagem.py`: GridSearchCV e pipelines; `avaliacao.py`: métricas e IC; `graficos.py`: figuras; `relatorio.py`: relatório.
- Arquivos numéricos: `resultados/metricas_teste.csv`, `resultados/estrategias_cv.csv`, `resultados/f1_cv_knn_1_a_49.csv`, `resultados/resultado_completo.json`, `resultados/relevancia_atributos_treino.csv`.
- Fonte pública: IBM, Telco Customer Churn, Cognos Analytics Samples. https://www.ibm.com/docs/en/cognos-analytics/12.1.x?topic=samples-telco-customer-churn
- Implementação: documentação oficial do scikit-learn e imbalanced-learn.
