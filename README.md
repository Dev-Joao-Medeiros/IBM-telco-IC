# Classificação de Churn com Algoritmo Genético

Projeto da disciplina de Inteligência Computacional da UFPA/Engenharia de Computação que compara KNN, Árvore de Decisão e Random Forest na previsão de cancelamento de clientes.

Os hiperparâmetros dos três modelos são otimizados por um Algoritmo Genético (AG), usando como aptidão o F1 da classe de cancelamento obtido por validação cruzada estratificada.

## Objetivos

- Evoluir o Trabalho 1 mantendo a mesma base, divisão dos dados e pré-processamento.
- Avaliar uma terceira técnica de classificação: Random Forest.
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

O AG utiliza:

- População com 10 indivíduos.
- 6 gerações.
- Torneio com 3 participantes.
- Cruzamento uniforme com probabilidade 0,8.
- Mutação por gene com probabilidade 0,25.
- Elitismo com 2 indivíduos.

Cada indivíduo representa um conjunto de hiperparâmetros. A aptidão é o F1 médio da classe `1` em validação cruzada com 5 dobras.

## Resultados no teste

| Modelo | Acurácia | Precisão | Recall | F1 | FPR | FNR | AUC |
|---|---:|---:|---:|---:|---:|---:|---:|
| Dummy | 0,7346 | 0,0000 | 0,0000 | 0,0000 | 0,0000 | 1,0000 | 0,5000 |
| KNN (AG) | 0,7211 | 0,4848 | 0,8075 | 0,6058 | 0,3101 | 0,1925 | 0,8332 |
| Árvore de Decisão (AG) | 0,7424 | 0,5102 | 0,7380 | 0,6033 | 0,2560 | 0,2620 | 0,8293 |
| **Random Forest (AG)** | **0,7615** | **0,5351** | **0,7754** | **0,6332** | **0,2435** | **0,2246** | **0,8393** |

A Random Forest obteve o melhor resultado no teste. Sua configuração vencedora foi: 69 árvores, profundidade máxima 18, mínimo de 9 amostras por folha, `max_features="log2"` e sobreamostragem.

Na validação cruzada, a busca aleatória teve desempenho próximo ao AG, com diferenças de F1 inferiores a 0,003 em todos os modelos. Portanto, nesta execução, o ganho observado principalmente vem da inclusão da Random Forest, e não do método de busca.

Os resultados detalhados estão em:

- `results/avaliacao_teste.csv`
- `results/ag_vs_aleatoria.csv`
- `results/resultados_ag.json`
- `results/resumo_apresentacao.md`

## Como executar

Requer Python 3 e as bibliotecas `pandas`, `numpy`, `matplotlib`, `scikit-learn` e `imbalanced-learn`.

Instale as dependências:

```bash
python -m pip install pandas numpy matplotlib scikit-learn imbalanced-learn jupyter
```

Execute o notebook a partir da raiz do projeto:

```bash
jupyter notebook classificacao_churn_ag_arvore_aleatoria.ipynb
```

Ao executar todas as células, o notebook:

- Treina os modelos.
- Otimiza os hiperparâmetros.
- Avalia os modelos no teste.
- Atualiza os arquivos em `results/`.
- Gera as figuras em `results/figuras/`.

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
- A Random Forest ainda apresentou cerca de 24,35% de falso alarme no teste.
