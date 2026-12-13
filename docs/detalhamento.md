# Detalhamento da qualidade dos dados

## Arquivo analisado

- Caminho: `data/telco_churn.csv`
- Linhas: 7.043
- Colunas: 21
- Unidade: registro de um cliente
- Identificador: `customerID`
- Variável alvo: `Churn`

A análise foi feita com leitura de todas as linhas do CSV, verificando valores ausentes, espaços vazios, duplicidade, tipos, categorias, faixas numéricas e consistência do identificador.

## Resumo executivo

O arquivo possui boa integridade estrutural. Não há registros completamente duplicados nem IDs repetidos. O único problema de preenchimento ocorre em 11 valores vazios da coluna `TotalCharges`, todos associados a clientes com `tenure = 0`.

Os dados também apresentam desbalanceamento moderado da variável alvo: 73,46% dos clientes não cancelaram e 26,54% cancelaram.

## Integridade e duplicidade

### Linhas duplicadas

- Quantidade de linhas iguais em todas as colunas: **0**
- Percentual: **0%**
- Avaliação: **nenhuma duplicação completa**

### Identificador

- Clientes únicos em `customerID`: **7.043**
- IDs duplicados: **0**
- IDs fora do padrão `4 dígitos + hífen + 5 letras maiúsculas`: **0**
- Avaliação: **integridade adequada do identificador**

## Dados ausentes

### Valores nulos detectados pelo pandas

- A leitura padrão não encontrou valores `NaN` em nenhuma coluna.
- Isso acontece porque os 11 valores vazios de `TotalCharges` aparecem no CSV como textos compostos por espaços vazios.

### Espaços vazios

| Coluna | Quantidade | Percentual |
|---|---:|---:|
| `TotalCharges` | 11 | 0,16% |
| Demais colunas | 0 | 0% |

Os registros vazios representam apenas clientes que ainda estão no primeiro mês. Todos possuem `tenure = 0`.

| customerID | tenure | MonthlyCharges |
|---|---:|---:|
| 4472-LVYGI | 0 | 52,55 |
| 3115-CZMZD | 0 | 20,25 |
| 5709-LVOEQ | 0 | 80,85 |
| 4367-NUYAO | 0 | 25,75 |
| 1371-DWPAZ | 0 | 56,05 |
| 7644-OMVMY | 0 | 19,85 |
| 3213-VVOLG | 0 | 25,35 |
| 2520-SGTTA | 0 | 20,00 |
| 2923-ARZLG | 0 | 19,70 |
| 4075-WKNIU | 0 | 73,35 |
| 2775-SEFEE | 0 | 61,90 |

### Tratamento recomendado

- Converter `TotalCharges` para numérico antes da modelagem.
- Imputar os 11 valores ausentes pela mediana, como já é feito no pipeline do notebook.
- Confirmar com a área responsável se o valor correto deveria ser zero para clientes com `tenure = 0`.

No caso desta base, a imputação pela mediana é uma opção técnica, mas a substituição por `0,0` seria também coerente se `TotalCharges` representar a soma já faturada até a data.

## Tipos e faixas numéricas

| Coluna | Tipo inferido no CSV | Mínimo | Máximo | Média | Mediana |
|---|---|---:|---:|---:|---:|
| `tenure` | Inteiro | 0 | 72 meses | 32,37 | 29 |
| `MonthlyCharges` | Decimal | 18,25 | 118,75 | 64,76 | 70,35 |
| `TotalCharges` | Texto inicialmente; deve ser convertido para decimal | 18,80 | 8.684,80 | 2.283,30 | 1.397,48 |

### Validações

- Não há valores negativos em `tenure`, `MonthlyCharges` ou `TotalCharges`.
- Não há cobrança mensal igual a zero.
- Não há cobrança total igual a zero após a conversão.
- Todos os valores de `tenure` estão entre 0 e 72 meses.
- Todos os valores de `MonthlyCharges` são positivos.
- Os 11 valores vazios de `TotalCharges` estão associados a `tenure = 0`.

## Distribuição das categorias

### Gênero

| Valor | Quantidade |
|---|---:|
| Male | 3.555 |
| Female | 3.488 |

### Cidadão sênior

| Valor | Quantidade |
|---|---:|
| 0 | 5.901 |
| 1 | 1.142 |

### Variáveis binárias

| Coluna | Não | Sim |
|---|---:|---:|
| Partner | 3.641 | 3.402 |
| Dependents | 4.933 | 2.110 |
| PhoneService | 682 | 6.361 |
| PaperlessBilling | 2.872 | 4.171 |

Observação: em algumas colunas relacionadas a serviços, `No phone service` ou `No internet service` são categorias válidas e não dados ausentes.

### Linhas múltiplas

| Valor | Quantidade |
|---|---:|
| No | 3.390 |
| Yes | 2.971 |
| No phone service | 682 |

### Serviço de internet

| Valor | Quantidade |
|---|---:|
| Fiber optic | 3.096 |
| DSL | 2.421 |
| No | 1.526 |

### Serviços adicionais

| Coluna | No | Yes | No internet service |
|---|---:|---:|---:|
| OnlineSecurity | 3.498 | 2.019 | 1.526 |
| OnlineBackup | 3.088 | 2.429 | 1.526 |
| DeviceProtection | 3.095 | 2.422 | 1.526 |
| TechSupport | 3.473 | 2.044 | 1.526 |
| StreamingTV | 2.810 | 2.707 | 1.526 |
| StreamingMovies | 2.785 | 2.732 | 1.526 |

### Contrato

| Valor | Quantidade |
|---|---:|
| Month-to-month | 3.875 |
| Two year | 1.695 |
| One year | 1.473 |

### Forma de pagamento

| Valor | Quantidade |
|---|---:|
| Electronic check | 2.365 |
| Mailed check | 1.612 |
| Bank transfer (automatic) | 1.544 |
| Credit card (automatic) | 1.522 |

## Distribuição da variável alvo

| Churn | Quantidade | Percentual |
|---|---:|---:|
| No | 5.174 | 73,46% |
| Yes | 1.869 | 26,54% |

O conjunto possui desbalanceamento moderado. A classe positiva representa aproximadamente um quarto da base.

## Consistência geral

### Pontos positivos

- Tamanho adequado para a análise: 7.043 registros.
- Não há linhas completamente duplicadas.
- Não há IDs duplicados.
- Não há valores numéricos negativos ou fora de faixa.
- Não há categorias inesperadas nas colunas verificadas.
- O identificador possui formato consistente.

### Pontos de atenção

- `TotalCharges` foi carregado originalmente como texto e precisa de conversão explícita.
- 11 espaços vazios existem em `TotalCharges`.
- Todos os espaços vazios correspondem a clientes de `tenure = 0`.
- A variável `Churn` está desbalanceada.
- As categorias `No phone service` e `No internet service` devem ser preservadas ou combinadas conforme a estratégia de pré-processamento.

## Recomendações para modelagem

1. Converter `TotalCharges` com `pd.to_numeric(..., errors="coerce")`.
2. Imputar os 11 valores vazios pela mediana ou substituir por zero após validação da regra de negócio.
3. Remover `customerID` antes do treinamento, pois é um identificador e não um atributo preditivo.
4. Usar validação cruzada estratificada para preservar a proporção das classes.
5. Avaliar métricas além da acurácia, principalmente Recall, F1, FPR e AUC.
6. Manter o pipeline de pré-processamento dentro da validação cruzada para evitar vazamento de dados.

## Conclusão

A base apresenta boa qualidade estrutural: o identificador é único, não existem registros duplicados e não foram encontrados valores negativos ou categorias inválidas.

O único problema relevante é a presença de 11 valores vazios em `TotalCharges`, que são facilmente explicáveis por `tenure = 0` e representam apenas 0,16% da base. O desbalanceamento moderado da variável alvo deve ser considerado na avaliação dos modelos.
