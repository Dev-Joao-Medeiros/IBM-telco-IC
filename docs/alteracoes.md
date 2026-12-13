# Plano de auditoria e alterações do notebook --- IBM Telco Customer Churn

## Objetivo

Auditar o notebook existente de classificação de cancelamento de
clientes (*customer churn*) usando a base **IBM Telco Customer Churn**,
com **7.043 registros**. O agente deve primeiro inspecionar o notebook e
identificar o que já está implementado; somente depois deve propor ou
realizar alterações.

A intenção é **manter os classificadores atuais** e investigar o impacto
de melhorias no pré-processamento, na engenharia de atributos, no
balanceamento e na otimização por **algoritmo genético (AG)**.

Classificadores identificados nos resultados atuais:

-   K-Nearest Neighbors (KNN);
-   Árvore de Decisão;
-   Árvore Aleatória (confirmar no código se corresponde a Random Forest
    ou outro ensemble de árvores);
-   Regressão Logística.

**Não substituir esses modelos por XGBoost, LightGBM ou outros
classificadores.** Eles aparecem no artigo de referência, mas não fazem
parte da comparação principal solicitada. A contribuição desejada é
testar métodos de processamento e otimização inspirados no artigo
mantendo os classificadores atuais.

------------------------------------------------------------------------

## 1. Instruções obrigatórias para o agente

1.  Localize e leia integralmente o notebook e os arquivos auxiliares
    relevantes antes de editar.
2.  Faça um inventário das células, funções, classes, bibliotecas,
    variáveis, etapas de pré-processamento, divisão dos dados, AG,
    treinamento e avaliação.
3.  Para cada item deste documento, classifique o estado como:
    -   **Já implementado corretamente**;
    -   **Implementado parcialmente**;
    -   **Ausente**;
    -   **Implementado com problema**;
    -   **Não aplicável**.
4.  Não duplique etapas que já estejam corretas. Reutilize e adapte o
    código existente sempre que possível.
5.  Não presuma que um método está implementado apenas porque existe uma
    importação ou comentário. Verifique se ele é efetivamente executado
    e integrado ao fluxo.
6.  Antes de alterar, registre o estado atual e os resultados de
    referência (baseline), se o notebook conseguir reproduzi-los.
7.  Faça alterações incrementais, preservando os resultados e as funções
    originais sempre que possível.
8.  Não invente resultados. Execute o notebook e registre métricas
    somente quando a execução for concluída com sucesso.
9.  Se faltar arquivo, dependência, coluna ou informação necessária,
    registre o impedimento e não o substitua silenciosamente por uma
    suposição.
10. Ao final, apresente um relatório com: o que já existia, o que foi
    corrigido, o que foi adicionado, o que permaneceu inalterado,
    resultados antes/depois e limitações.

------------------------------------------------------------------------

## 2. Contexto do baseline atual

A tabela de resultados fornecida apresenta:

  ------------------------------------------------------------------------------------
  Modelo        Acurácia   Precisão    Recall   F1-score       FPR       FNR       AUC
  ----------- ---------- ---------- --------- ---------- --------- --------- ---------
  Dummy           0,7346     0,0000    0,0000     0,0000    0,0000    1,0000    0,5000

  KNN             0,7211     0,4848    0,8075     0,6058    0,3101    0,1925    0,8333

  Árvore          0,7424     0,5102    0,7380     0,6033    0,2560    0,2620    0,8293

  Árvore          0,7615     0,5351    0,7754     0,6332    0,2435    0,2246    0,8393
  Aleatória                                                                  

  Regressão       0,7374     0,5034    0,7995     0,6178    0,2850    0,2005    0,8397
  Logística                                                                  
  ------------------------------------------------------------------------------------

Contagens informadas na tabela:

-   Dummy: VP=0, FP=0, VN=1.035, FN=374.
-   KNN: VP=302, FP=321, VN=714, FN=72.
-   Árvore: VP=276, FP=265, VN=770, FN=98.
-   Árvore Aleatória: VP=290, FP=252, VN=783, FN=84.
-   Regressão Logística: VP=299, FP=295, VN=740, FN=75.

A amostragem aparece como `sub` para KNN e Árvore, e `sobre` para Árvore
Aleatória e Regressão Logística. **O agente deve confirmar no notebook o
significado exato dessas opções e se os modelos foram avaliados sobre o
mesmo conjunto de teste.**

A classe positiva deve ser confirmada como `Churn = Yes` (ou codificação
equivalente a 1). Verificar também a orientação usada para calcular VP,
FP, VN e FN.

A acurácia do Dummy (aproximadamente 73,5%) é compatível com a proporção
da classe majoritária na base. Isso evidencia o desbalanceamento e
mostra por que acurácia isolada não deve orientar a avaliação.

Esses valores são um baseline informado pelo usuário, não resultados que
o agente deve assumir como reproduzidos. O notebook deve ser executado
para confirmá-los.

------------------------------------------------------------------------

## 3. Auditoria do conjunto de dados e prevenção de vazamento

### 3.1 Identificação e alvo

Verificar:

-   Se a base contém aproximadamente 7.043 linhas e a variável-alvo
    `Churn`.
-   Se `customerID` foi removida dos atributos preditores.
-   Se `Churn` é utilizada exclusivamente como variável-alvo.
-   Se não existem colunas derivadas diretamente do resultado ou que
    revelem o cancelamento.
-   Se colunas identificadoras ou geográficas sem justificativa
    preditiva foram removidas.
-   Se a quantidade de linhas e a distribuição das classes são
    registradas antes e depois do processamento.

Não remover atributos legítimos apenas por serem categóricos ou por
apresentarem associação com churn. Qualquer remoção deve ser
justificada.

### 3.2 `TotalCharges` e valores ausentes

O pipeline atual informado:

-   Converter `TotalCharges` para numérico.
-   Converter strings vazias/espaços em valores ausentes.
-   Imputar numéricos pela mediana.
-   Imputar categóricos pela moda.

Auditar se isso está efetivamente implementado.

O artigo de referência relata **11 valores ausentes em `TotalCharges`
(0,16%)** e utiliza imputação pela mediana. Verificar se a base usada no
notebook apresenta a mesma quantidade. Se for diferente, registrar a
diferença; não forçar a quantidade esperada.

Ajustar os imputadores somente com os dados de treinamento de cada
partição/fold. Nunca calcular mediana ou moda usando o conjunto de
teste.

### 3.3 Separação dos dados

Verificar se há divisão estratificada entre treinamento e teste,
preservando a proporção de `Churn`.

Uma divisão 80/20 pode ser mantida se já for a configuração do projeto e
se for reproduzível. Registrar `random_state`.

**Regra crítica:** separar treino e teste antes de ajustar imputação,
codificação, seleção de atributos, padronização ou balanceamento. O
conjunto de teste deve permanecer com a distribuição natural da base.

### 3.4 Vazamento em validação cruzada

Durante a validação cruzada, todas as operações que aprendem parâmetros
dos dados devem ser ajustadas exclusivamente na partição de treinamento
de cada fold:

-   imputação;
-   codificação, quando houver categorias aprendidas;
-   padronização;
-   seleção ANOVA;
-   SMOTE ou outra amostragem.

Preferir `Pipeline` do scikit-learn e `imblearn.pipeline.Pipeline`
quando houver samplers. O sampler deve ser executado apenas durante
`fit`, nunca no conjunto de validação ou teste.

Não aplicar SMOTE, oversampling ou undersampling antes da divisão
treino/teste. Não aplicar essas técnicas à validação ou ao teste.

------------------------------------------------------------------------

## 4. Pré-processamento e engenharia de atributos

### 4.1 Codificação categórica

O pipeline informado utiliza One-Hot Encoding e ignora categorias
desconhecidas. Confirmar se o encoder está configurado de forma
compatível com o fluxo de treino/teste, por exemplo
`handle_unknown="ignore"`.

Não codificar a variável-alvo junto com os atributos.

### 4.2 Padronização

O pipeline atual padroniza atributos numéricos para KNN e Regressão
Logística.

-   Manter a padronização para KNN e Regressão Logística.
-   Para árvores e ensembles de árvores, a padronização geralmente não é
    necessária; não a impor sem justificativa.
-   O `StandardScaler` deve ser ajustado somente nos dados de
    treinamento de cada fold.
-   Garantir que o mesmo transformador ajustado no treino seja aplicado
    à validação/teste.

### 4.3 Engenharia de atributos inspirada no artigo

Verificar se já existem as duas variáveis abaixo. Se não existirem,
avaliar sua inclusão.

#### Atributo A --- `AvgMonthlyCharge`

O artigo define:

`AvgMonthlyCharge = TotalCharges / (tenure + 1)`

O `+1` evita divisão por zero para clientes com `tenure = 0`.

Atenção: - Usar `TotalCharges` já convertido para numérico e tratado. -
Verificar se a fórmula faz sentido para os registros e documentar a
decisão. - Não utilizar informação de churn na criação do atributo. -
Não remover automaticamente `TotalCharges`, `tenure` ou
`MonthlyCharges`; comparar o efeito da nova variável com os atributos
originais.

#### Atributo B --- `HasMultipleServices`

O artigo descreve uma contagem dos serviços ativos do cliente,
construída a partir das variáveis de serviços contratados.

Implementação a auditar: - Identificar as colunas de serviços que
realmente existem na versão da base. - Definir explicitamente quais
colunas entram na contagem. - Contar os serviços ativos por cliente. -
Tratar categorias como `No internet service` e `No phone service` de
forma coerente, sem contá-las como serviço ativo. - Registrar a lista de
colunas utilizada e a regra de contagem.

O artigo descreve `k = 9` categorias/serviços na construção dessa
variável. Conferir a correspondência com as colunas disponíveis; não
selecionar nove colunas arbitrariamente.

### 4.4 Duração do contrato como variável ordinal

O artigo codifica `Contract` como:

-   Month-to-month = 1;
-   One year = 12;
-   Two year = 24.

Essa transformação assume uma ordem e uma distância numérica entre as
categorias. Não deve substituir automaticamente o One-Hot Encoding do
pipeline atual.

Implementar como **variante experimental** e comparar:

1.  `Contract` com One-Hot Encoding;
2.  `Contract` com codificação ordinal 1/12/24.

Não aplicar simultaneamente as duas representações da mesma coluna sem
uma justificativa experimental. Documentar qual variante foi usada em
cada experimento.

------------------------------------------------------------------------

## 5. Seleção de atributos por ANOVA

O notebook atual seleciona os 70% de atributos com melhor pontuação
ANOVA.

Auditar: - Qual função de seleção é usada (`SelectPercentile`,
`f_classif` ou equivalente). - Se a seleção ocorre somente após a
divisão dos dados. - Se é ajustada dentro de cada fold da validação
cruzada. - Se o percentual de 70% é aplicado ao número correto de
atributos após a codificação.

Realizar comparação experimental:

-   **Variante A:** sem seleção de atributos;
-   **Variante B:** ANOVA com 70%;
-   **Variante C:** outros percentuais, se viável (por exemplo, 80% e
    90%).

Não assumir que ANOVA melhora o resultado. Ela avalia a relação
individual entre atributo e classe e pode não capturar interações entre
variáveis. Registrar os efeitos no F1-score e AUC-ROC.

Se a seleção for otimizada pelo AG, ela deve acontecer dentro do
processo de validação, sem consultar o conjunto de teste.

------------------------------------------------------------------------

## 6. Balanceamento de classes

A base IBM Telco é desbalanceada: aproximadamente 73,5% dos registros
são `No` e 26,5% são `Yes`.

O notebook atual oferece amostragem opcional, com indicações `sub` e
`sobre`. Confirmar a implementação real.

Comparar, mantendo o mesmo protocolo:

1.  Sem reamostragem;
2.  Random OverSampler;
3.  Random UnderSampler;
4.  SMOTE.

O **SMOTE** é a técnica explicitamente utilizada pelo artigo de
referência. As demais opções são comparações experimentais para o
projeto.

Cuidados: - Aplicar o sampler somente nos dados de treinamento. - Dentro
da validação cruzada, aplicar o sampler separadamente em cada fold de
treino. - Nunca balancear o conjunto de validação ou teste. - Registrar
a distribuição das classes antes e depois do sampler. - Verificar
compatibilidade do SMOTE com atributos categóricos. Se o SMOTE for
aplicado após One-Hot Encoding, avaliar se a interpolação gera
combinações artificiais sem sentido. Considerar `SMOTENC` quando
apropriado para dados categóricos, ou justificar a representação
adotada. - Não confundir balanceamento de treino com mudança da
distribuição real de teste.

Não escolher uma técnica apenas porque produz maior recall. Avaliar
também precisão, F1, AUC, FPR e FNR.

------------------------------------------------------------------------

## 7. Otimização por algoritmo genético (AG)

O AG já é mencionado como parte do projeto, mas sua implementação e
finalidade precisam ser inspecionadas.

### 7.1 Descobrir o papel atual do AG

Identificar se o AG é usado para: - seleção de atributos; - otimização
de hiperparâmetros; - seleção de técnica de balanceamento; - otimização
de threshold; - ou combinação dessas tarefas.

Registrar: - biblioteca utilizada ou implementação própria; -
representação de um indivíduo/cromossomo; - genes e respectivos
intervalos/valores possíveis; - tamanho da população; - número de
gerações; - método de seleção; - cruzamento; - mutação; - elitismo; -
critério de parada; - função de aptidão (*fitness*); - sementes
aleatórias; - custo computacional.

Não reescrever o AG antes de entender e documentar a versão existente.

### 7.2 Fitness e validação

Se o AG otimiza hiperparâmetros, a função de aptidão deve avaliar o
classificador por validação cruzada estratificada, usando somente os
dados de treinamento.

Sugestão de objetivo primário:

-   maximizar o **F1-score médio** nos folds.

Métricas secundárias para registrar: - precisão média; - recall médio; -
AUC-ROC média; - desvio-padrão das métricas entre folds.

O conjunto de teste não pode ser usado para calcular fitness, escolher
genes, selecionar atributos, escolher o threshold ou decidir qual
configuração do AG é melhor.

Se o AG otimizar simultaneamente hiperparâmetros e seleção de atributos,
controlar a complexidade do espaço de busca e documentar os genes.
Evitar espaço de busca excessivo para uma base de 7.043 registros.

### 7.3 Espaços de busca sugeridos

Os intervalos abaixo são sugestões iniciais, não valores obrigatórios.
Ajustar aos estimadores e às versões das bibliotecas presentes no
notebook.

**KNN** - `n_neighbors`; - `weights` (`uniform` ou `distance`); -
`metric` ou `p` (distância); - eventualmente `leaf_size`.

**Árvore de Decisão** - `criterion`; - `max_depth`; -
`min_samples_split`; - `min_samples_leaf`; - `max_features`, quando
aplicável.

**Árvore Aleatória** - Confirmar se é Random Forest. - Se for Random
Forest: `n_estimators`, `max_depth`, `min_samples_split`,
`min_samples_leaf`, `max_features`, `bootstrap` e parâmetros
compatíveis. - Não usar parâmetros de Random Forest se o modelo for
outro ensemble.

**Regressão Logística** - `C`; - `penalty`; - `solver` compatível com a
penalidade; - `class_weight` (`None` ou `balanced`), se fizer parte do
desenho experimental; - `max_iter` suficiente para convergência.

Não incluir parâmetros incompatíveis entre si. Registrar os melhores
hiperparâmetros encontrados por modelo.

### 7.4 Comparação da contribuição do AG

Sempre que viável, comparar:

-   modelo com parâmetros padrão ou configuração baseline;
-   modelo com AG.

Usar a mesma validação cruzada, as mesmas partições e a mesma função de
aptidão. Se o AG otimizar mais de uma dimensão, fazer ablação para
separar os efeitos.

Não afirmar que o AG melhorou o desempenho se a diferença não aparecer
nas métricas do conjunto de teste ou se a comparação não for
equivalente.

------------------------------------------------------------------------

## 8. Threshold de classificação

O artigo também investiga otimização do limiar de decisão. O notebook
deve verificar se todos os classificadores estão usando o threshold
padrão de 0,5.

Se houver probabilidades (`predict_proba` ou saída equivalente), avaliar
thresholds alternativos como experimento separado.

Regras: - Escolher o threshold usando apenas previsões out-of-fold no
conjunto de treinamento, ou uma partição de validação independente. -
Nunca escolher threshold olhando o resultado do conjunto de teste. -
Depois de definido, aplicar o threshold uma única vez no teste. -
Registrar threshold escolhido e métricas resultantes. - Comparar com
threshold 0,5.

O resumo do artigo menciona threshold 0,528 e valores de precisão/recall
próximos de 0,90/0,91. Esses números são resultados reportados pelos
autores, não metas garantidas nem valores que devam ser forçados no
notebook.

A otimização de threshold representa uma decisão operacional diferente
da otimização de hiperparâmetros. Apresentar os resultados separados.

------------------------------------------------------------------------

## 9. Avaliação e apresentação dos resultados

### 9.1 Métricas obrigatórias

Manter ou implementar:

-   Acurácia;
-   Precisão;
-   Recall;
-   F1-score;
-   FPR (taxa de falsos positivos);
-   FNR (taxa de falsos negativos);
-   AUC-ROC;
-   VP (verdadeiros positivos);
-   FP (falsos positivos);
-   VN (verdadeiros negativos);
-   FN (falsos negativos).

Confirmar a classe positiva como churn (`Yes`/1).

Fórmulas de referência:

-   `Precisão = VP / (VP + FP)`
-   `Recall = VP / (VP + FN)`
-   `F1 = 2 * (Precisão * Recall) / (Precisão + Recall)`
-   `FPR = FP / (FP + VN)`
-   `FNR = FN / (FN + VP)`

Tratar divisões por zero de forma segura e documentada.

### 9.2 Comparabilidade

Para comparar os modelos: - usar o mesmo conjunto de teste; - usar a
mesma definição de classe positiva; - usar as mesmas métricas; - usar a
mesma estratégia de divisão; - usar a mesma política de threshold,
exceto quando o experimento estiver explicitamente avaliando
threshold; - registrar a técnica de balanceamento e a variante de
atributos usada em cada linha.

Não comparar diretamente métricas de validação cruzada com métricas de
teste como se fossem a mesma avaliação.

### 9.3 Tabelas recomendadas

Produzir uma tabela de resultados com, no mínimo:

  ------------------------------------------------------------------------------------------------------------------------------------------
  Experimento   Modelo   Pré-processamento   Seleção   Balanceamento   Otimização     Threshold   Acurácia   Precisão   Recall     F1    AUC
  ------------- -------- ------------------- --------- --------------- ------------ ----------- ---------- ---------- -------- ------ ------

  ------------------------------------------------------------------------------------------------------------------------------------------

Produzir também uma tabela de comparação baseline versus pipeline
aprimorado:

  Modelo   Métrica     Baseline   Aprimorado   Diferença
  -------- --------- ---------- ------------ -----------

Quando possível, mostrar matrizes de confusão e curvas ROC. Não ocultar
métricas desfavoráveis.

------------------------------------------------------------------------

## 10. Plano experimental recomendado

Executar os experimentos de forma incremental, para que seja possível
atribuir ganhos ou perdas às mudanças.

### E0 --- Baseline reproduzido

Reproduzir o notebook atual sem mudanças. Salvar métricas,
configurações, distribuição das classes e divisão dos dados.

### E1 --- Pré-processamento e engenharia de atributos

Adicionar, se ausentes, `AvgMonthlyCharge` e `HasMultipleServices`.
Testar codificação ordinal de contrato como variante. Manter os mesmos
classificadores e configurações do baseline.

### E2 --- Seleção de atributos

Comparar sem ANOVA, com ANOVA 70% e, se viável, outros percentuais. Não
alterar outras variáveis do experimento ao mesmo tempo.

### E3 --- Balanceamento

Comparar sem amostragem, Random OverSampler, Random UnderSampler e
SMOTE. Manter o restante do pipeline constante.

### E4 --- AG

Comparar parâmetros baseline com hiperparâmetros encontrados pelo AG.
Utilizar validação cruzada estratificada no treino.

### E5 --- Threshold

Comparar threshold 0,5 com threshold selecionado por validação no
treino. Manter os demais elementos fixos.

### E6 --- Pipeline combinado

Combinar as escolhas justificadas pelos experimentos anteriores e
avaliar uma única vez no conjunto de teste reservado.

Se o custo computacional for alto, priorizar E0, E1, E3 e E4. Não pular
a reprodução do baseline.

------------------------------------------------------------------------

## 11. Artigo científico de referência

**El Attar, A.; El-Hajj, M. (2026).** *Explainable AI-driven customer
churn prediction: a multi-model ensemble approach with SHAP-based
feature analysis.* Frontiers in Artificial Intelligence, 9, 1748799.
DOI: `10.3389/frai.2026.1748799`.

O artigo utiliza a base IBM Telco Customer Churn com 7.043 registros e
21 atributos. Os autores descrevem:

-   imputação pela mediana para os 11 valores ausentes de
    `TotalCharges`;
-   padronização de atributos numéricos;
-   engenharia de atributos (`AvgMonthlyCharge` e contagem de serviços);
-   codificação ordinal do contrato (1, 12 e 24) como escolha de
    engenharia de atributos;
-   SMOTE aplicado somente ao conjunto de treinamento;
-   validação cruzada estratificada de cinco folds;
-   otimização de hiperparâmetros com Optuna;
-   avaliação de sete modelos e um ensemble;
-   análise SHAP;
-   avaliação de threshold.

Na Tabela 7, os autores reportam: - Random Forest: acurácia/F1 de 0,81 e
AUC-ROC 0,887; - XGBoost: acurácia/F1 de 0,84 e AUC-ROC 0,932; -
LightGBM: acurácia/F1 de 0,84 e AUC-ROC 0,930; - Gradient Boosting:
acurácia/F1 de 0,84 e AUC-ROC 0,926; - AdaBoost: acurácia/F1 de 0,79 e
AUC-ROC 0,872; - Regressão Logística: acurácia/F1 de 0,78 e AUC-ROC
0,864; - MLP: acurácia 0,76, F1 0,76 e AUC-ROC 0,848; - Soft Voting:
acurácia/F1 de 0,84 e AUC-ROC 0,918.

**Importante:** os resultados acima pertencem aos modelos e ao protocolo
do artigo. Não são metas que os modelos atuais precisam atingir. O
projeto do amigo mantém KNN, Árvore de Decisão, Árvore Aleatória e
Regressão Logística, portanto a comparação com o artigo é metodológica,
não uma reprodução direta da Tabela 7.

O artigo apresenta ainda uma discussão sobre calibração e threshold. Ao
reproduzir ou citar esses resultados, conferir as tabelas e o texto em
conjunto; não tratar valores de avaliações diferentes como diretamente
equivalentes.

------------------------------------------------------------------------

## 12. Critérios de aceite das alterações

Considerar o trabalho concluído somente quando:

-   [ ] O notebook original foi auditado antes de ser modificado.
-   [ ] Cada item foi classificado como existente, parcial, ausente,
    problemático ou não aplicável.
-   [ ] Os quatro classificadores originais foram preservados.
-   [ ] A divisão treino/teste é estratificada e reproduzível.
-   [ ] Não há imputação, seleção, padronização ou balanceamento
    ajustado com dados de teste.
-   [ ] O balanceamento ocorre somente dentro dos folds de treinamento e
    no treino final.
-   [ ] As novas variáveis, se adicionadas, têm fórmulas e colunas de
    origem documentadas.
-   [ ] A variante de codificação do contrato está identificada.
-   [ ] A ANOVA foi comparada com uma configuração sem seleção, se
    viável.
-   [ ] SMOTE foi comparado com outras opções de balanceamento, se
    viável.
-   [ ] A implementação e o papel do AG estão documentados.
-   [ ] A otimização do AG usa validação cruzada no conjunto de
    treinamento, sem acesso ao teste.
-   [ ] O threshold, se otimizado, foi escolhido sem consultar o teste.
-   [ ] As métricas e a matriz de confusão usam a mesma definição de
    classe positiva.
-   [ ] O baseline e os experimentos aprimorados foram registrados.
-   [ ] O notebook executa do início ao fim, ou os impedimentos estão
    claramente documentados.
-   [ ] Nenhum resultado foi inventado ou apresentado sem execução.

------------------------------------------------------------------------

## 13. Relatório final que o agente deve entregar

Ao concluir, apresentar:

1.  **Diagnóstico do notebook original:** estrutura, modelos,
    pré-processamento, amostragem, AG e avaliação.
2.  **Matriz de auditoria:** item, situação encontrada, célula/função
    correspondente, ação tomada.
3.  **Alterações realizadas:** descrição objetiva de cada adição ou
    correção.
4.  **Experimentos executados:** configurações e protocolo de validação.
5.  **Resultados:** baseline versus cada variante e pipeline combinado.
6.  **Impacto do AG:** comparação antes/depois da otimização, com custo
    computacional se disponível.
7.  **Verificações de vazamento:** confirmação de que teste e folds de
    validação não foram usados para ajustar transformações ou samplers.
8.  **Limitações e pendências:** o que não foi possível implementar ou
    validar e por quê.

### Diretriz final

O propósito não é forçar os resultados a se aproximarem dos números do
artigo. O propósito é realizar experimentos controlados, reproduzíveis e
metodologicamente corretos para descobrir quais mudanças realmente
melhoram --- ou não --- a previsão de churn nos classificadores já
existentes.
