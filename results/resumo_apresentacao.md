# Resumo dos resultados — Trabalho 2 (Modalidade A)

Base: IBM Telco Customer Churn, 7.043 clientes. Treino 5.634, teste 1.409 (semente 42).
Alvo: cancelamento (`Churn`), 26,5% de positivos. Busca de hiperparâmetros só no treino, com 5 dobras.

> Estes números são da execução anterior, antes de XGBoost e LightGBM serem adicionados. Reexecute o notebook para obter a comparação atualizada dos seis modelos.

## Teste dos quatro modelos (execução anterior)

| Modelo | Acurácia | Precisão | Recall | F1 | FPR | FNR | AUC |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Dummy (classe majoritária) | 0,7346 | 0,0000 | 0,0000 | 0,0000 | 0,0000 | 1,0000 | 0,5000 |
| KNN (AG) | 0,7211 | 0,4848 | 0,8075 | 0,6058 | 0,3101 | 0,1925 | 0,8332 |
| Árvore de Decisão (AG) | 0,7424 | 0,5102 | 0,7380 | 0,6033 | 0,2560 | 0,2620 | 0,8293 |
| **Árvore Aleatória (AG)** | **0,7615** | **0,5351** | **0,7754** | **0,6332** | **0,2435** | **0,2246** | **0,8393** |

## Três frases para a fala

1. O Dummy mostra o piso: acerta 73,46% só chutando "não cancela", mas tem F1 = 0 e perde os 374 cancelamentos do teste.
2. A árvore aleatória é a melhor nos três pontos que importam juntos: F1 0,633, acurácia 76,2% e o menor índice de falso alarme (24,4%).
3. O AG empatou com uma busca aleatória do mesmo tamanho (diferença de até 0,003 em F1). O ganho desta etapa vem da terceira técnica, não do método de busca.

## O que dizer sobre o AG

- Genoma = hiperparâmetros. Aptidão = F1 médio da classe 1 na validação cruzada dentro do treino.
- População 10, 6 gerações, torneio de 3, cruzamento uniforme (0,8), mutação por gene (0,25), elitismo 2.
- Orçamento: 33 avaliações no KNN, 44 na árvore, 32 na árvore aleatória.
- Tempo de busca: 22 s, 20 s e 61 s. A busca aleatória gastou o mesmo, de 21 s a 73 s.
- Configuração vencedora da árvore aleatória: 69 árvores, profundidade 18, mínimo de 9 por folha, `log2`, sobreamostragem.

## Comparação com o Trabalho 1 (V3, GridSearchCV)

| Modelo | F1 no T1 | F1 no T2 | Recall no T2 | FPR no T2 |
| --- | --- | --- | --- | --- |
| KNN | 0,6151 | 0,6058 | 0,8075 | 0,3101 |
| Árvore de Decisão | 0,6152 | 0,6033 | 0,7380 | 0,2560 |

O KNN e a árvore única não melhoraram com o AG: ficaram 0,009 e 0,012 abaixo da grade da V3. A árvore aleatória, sim: F1 0,633, acima dos 0,615 do Trabalho 1.

## Limites (dizer em voz alta)

- O mesmo teste já foi usado nas versões anteriores, então a comparação é exploratória.
- O AG é estocástico; a semente e os parâmetros estão no notebook.
- A base é didática e não tem custo real dos erros.
- 24% de falso alarme na árvore aleatória ainda é caro se cada contato de retenção tiver custo.
