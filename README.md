# Classificação de Churn com Algoritmo Genético

Projeto da disciplina de Inteligência Computacional da UFPA/Engenharia de Computação que compara KNN, Árvore de Decisão, Random Forest, Regressão Logística, XGBoost e LightGBM na previsão de cancelamento de clientes.

Os hiperparâmetros dos seis modelos são otimizados por um Algoritmo Genético (AG), usando como aptidão o F1 da classe de cancelamento obtido por validação cruzada estratificada.

## Objetivos

- Evoluir o Trabalho 1 mantendo a mesma base, divisão dos dados e pré-processamento.
- Incluir Random Forest e Regressão Logística na comparação com KNN e Árvore de Decisão.
- Incluir XGBoost e LightGBM e avaliar pesos para a classe de cancelamento.
- Comparar o AG com uma busca aleatória com o mesmo orçamento de avaliações.
- Medir o desempenho final em um conjunto de teste separado.

## Dados

- Fonte: IBM Telco Customer Churn.
- Arquivo utilizado: `data/telco_churn.csv`.
- Tamanho: 7.043 clientes e 19 atributos preditores.
- Alvo: `Churn`, em que `0` representa permanência e `1` representa cancelamento.
- Distribuição: 26,54% de clientes que cancelaram.
- Divisão: 80% treino (5.634) e 20% teste (1.409), estratificada com semente `42`.

As colunas identificadoras, geolocalização e atributos que vazam diretamente a resposta são removidas. `TotalCharges` é convertido para numérico e seus valores ausentes são tratados no pipeline.

## Metodologia

O pré-processamento é realizado dentro da validação cruzada:

- Imputação pela mediana para atributos numéricos.
- Imputação pela moda para atributos categóricos.
- Padronização dos atributos numéricos.
- Codificação one-hot dos atributos categóricos.
- Seleção ANOVA mantendo 70% das melhores colunas.
- Sobreamostragem ou subamostragem opcional.
- Peso de classe balanceado nos modelos compatíveis; no XGBoost, o ajuste equivalente é `scale_pos_weight`.

O AG utiliza:

- População com 10 indivíduos.
- 6 gerações.
- Torneio com 3 participantes.
- Cruzamento uniforme com probabilidade 0,8.
- Mutação por gene com probabilidade 0,25.
- Elitismo com 2 indivíduos.

Cada indivíduo representa um conjunto de hiperparâmetros. A aptidão é o F1 médio da classe `1` em validação cruzada com 5 dobras.

## Resultados no teste

Os resultados abaixo são da execução anterior do notebook com semente `42`, antes da inclusão de XGBoost e LightGBM. Eles não representam os modelos novos; execute o notebook para gerar a comparação atualizada. A classe positiva (`1`) representa clientes que cancelaram. FPR é a proporção de clientes que permaneceram classificados incorretamente como cancelamento; FNR é a proporção de cancelamentos não identificados.

| Modelo | Acurácia | Precisão | Recall | F1 | FPR | FNR | AUC |
|---|---:|---:|---:|---:|---:|---:|---:|
| Dummy | 0,7346 | 0,0000 | 0,0000 | 0,0000 | 0,0000 | 1,0000 | 0,5000 |
| KNN (AG) | 0,7211 | 0,4848 | **0,8075** | 0,6058 | 0,3101 | 0,1925 | 0,8333 |
| Árvore de Decisão (AG) | 0,7424 | 0,5102 | 0,7380 | 0,6033 | 0,2560 | 0,2620 | 0,8293 |
| **Random Forest (AG)** | **0,7615** | **0,5351** | 0,7754 | **0,6332** | **0,2435** | 0,2246 | 0,8393 |
| Regressão Logística (AG) | 0,7374 | 0,5034 | 0,7995 | 0,6178 | 0,2850 | **0,2005** | **0,8397** |

A Random Forest obteve o melhor F1, acurácia e precisão entre os quatro modelos dessa execução anterior, além do menor FPR. Sua configuração vencedora foi: 69 árvores, profundidade máxima 18, mínimo de 9 amostras por folha, `max_features="log2"` e sobreamostragem. O KNN teve o maior recall (identificou 80,75% dos cancelamentos), enquanto a Regressão Logística teve o maior AUC (0,8397, diferença pequena em relação aos 0,8393 da Random Forest).

O Dummy acerta 73,46% prevendo sempre a permanência, mas seu F1 é zero: não identifica nenhum cancelamento. Na Random Forest, 290 dos 374 cancelamentos do teste foram identificados; 84 passaram despercebidos e 252 clientes que permaneceram foram sinalizados como possíveis cancelamentos.

## Comparação de busca na validação cruzada

O AG e a busca aleatória usam o mesmo número de avaliações por modelo. A tabela mostra o melhor F1 médio da classe de cancelamento em validação cruzada de 5 dobras:

| Modelo | F1 CV (AG) | F1 CV (aleatória) | Diferença (AG - aleatória) | Avaliações |
|---|---:|---:|---:|---:|
| KNN | 0,6071 | 0,6089 | -0,0017 | 33 |
| Árvore de Decisão | 0,6220 | 0,6194 | +0,0026 | 44 |
| Random Forest | 0,6362 | 0,6366 | -0,0004 | 32 |
| Regressão Logística | 0,6257 | 0,6257 | 0,0000 | 18 |

As diferenças são pequenas (no máximo 0,0026 em valor absoluto), sem evidência de vantagem consistente do AG sobre a busca aleatória nesta execução. Os valores são arredondados a quatro casas; a diferença é calculada antes do arredondamento.

Os arquivos de resultados abaixo registram a execução anterior com quatro modelos; eles não incluem XGBoost nem LightGBM e não são atualizados automaticamente ao executar o notebook. Execute todas as células para gerar as novas comparações.

- `results/avaliacao_teste.csv`
- `results/ag_vs_aleatoria.csv`
- `results/resultados_ag.json`
- `results/resumo_apresentacao.md`

## Como executar

Requer Python 3 e as bibliotecas `pandas`, `numpy`, `matplotlib`, `scikit-learn`, `imbalanced-learn`, `xgboost` e `lightgbm`.

Instale as dependências:

```bash
python -m pip install pandas numpy matplotlib scikit-learn imbalanced-learn xgboost lightgbm jupyter
```

Execute o notebook a partir da raiz do projeto:

```bash
jupyter notebook classificacao_churn_ag_arvore_aleatoria.ipynb
```

Ao executar todas as células, o notebook:

- Treina os modelos.
- Otimiza os hiperparâmetros.
- Compara o uso de pesos de classe com as opções de amostragem incluídas na busca.
- Avalia os modelos no teste.
- Exibe as tabelas de avaliação e comparação no notebook.
- Gera ou atualiza as figuras em `results/figuras/`.

## Estrutura

```text
.
├── classificacao_churn_ag_arvore_aleatoria.ipynb
├── data/
│   └── telco_churn.csv
├── results/
│   ├── figuras/
│   ├── ag_vs_aleatoria.csv
│   ├── avaliacao_teste.csv
│   ├── resultados_ag.json
│   └── resumo_apresentacao.md
└── README.md
```

## Figuras geradas

- `exploracao.png`: distribuição das variáveis e da classe alvo.
- `convergencia_ag.png`: evolução da aptidão por modelo.
- `comparacao_trabalho1.png`: comparação com o Trabalho 1.
- `precisao_recall.png`: curvas precisão-recall.
- `roc_teste.png`: curvas ROC no conjunto de teste.
- `matrizes_confusao.png`: matrizes de confusão dos modelos.
- `recall_falso_alarme.png`: comparação entre recall e falso alarme.

## Autores

- Allisson Hiaggo da Silva Ferreira
- Éfran Santos Sousa

## Limitações

- O conjunto de teste foi utilizado nas versões anteriores do projeto, portanto a comparação é exploratória.
- O AG é estocástico; a semente `42` permite reproduzir os sorteios.
- A base é didática e não considera o custo financeiro real dos erros de classificação.
- A Random Forest ainda apresentou FPR de 24,35% no teste; a escolha do modelo depende do custo relativo de falsos alarmes e cancelamentos não detectados.
- No scikit-learn 1.8, a configuração da Regressão Logística emite avisos de depreciação para o parâmetro `penalty`; isso não impede a execução, mas a configuração deverá ser atualizada em versões futuras.
