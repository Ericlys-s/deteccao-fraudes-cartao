# Detecção de Fraudes em Cartões de Crédito

## Objetivo
Identificar transações potencialmente fraudulentas usando aprendizado de máquina. Como as fraudes são raras, a acurácia isolada pode ser enganosa. Por isso, o projeto prioriza precisão, recall e F1 da classe fraude (classe 1).

## Dados
A base é carregada diretamente da URL fornecida no desafio:
https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

O arquivo CSV não é armazenado neste repositório.

## Preparação dos dados
- Exploração da distribuição das classes;
- Transformação do valor da transação com `np.log1p`;
- Separação entre treino e teste com `stratify`;
- Padronização com `StandardScaler` dentro de pipelines.

## Modelos comparados
- Regressão Logística;
- Random Forest;
- XGBoost.

A comparação considera precisão, recall e F1 da classe fraude. O notebook também apresenta matriz de confusão, curva ROC e curva Precisão-Recall.

## Ajustes e explicabilidade
São comparados os limiares 0,5 e 0,3. Também é realizada uma busca simples de hiperparâmetros com `GridSearchCV`, usando recall como critério, além da importância das variáveis e uma explicação SHAP.

As variáveis `V1` a `V28` foram transformadas por PCA na base original e, portanto, não representam diretamente características de negócio identificáveis.

## Resultados
- Regressão Logística: Precisão 0,0603 | Recall 0,9184 | F1 0,1131.
- XGBoost: Precisão 0,7615 | Recall 0,8469 | F1 0,8019.
- Random Forest: Precisão 0,7864 | Recall 0,8265 | F1 0,8060.
- Limiar 0,3: Precisão 0,5811 | Recall 0,8776 | F1 0,6992.

O Random Forest foi selecionado por apresentar o maior F1-score (0,8060) e a maior Precisão (0,7864). O limiar de 0,5 apresentou melhor equilíbrio entre Precisão e Recall, enquanto o limiar de 0,3 priorizou a identificação de fraudes, aumentando o Recall.

## Como executar
1. Abra `deteccao_fraudes.ipynb` no Google Colab.
2. Execute as células em ordem.
3. Salve o notebook com as saídas geradas.
4. Envie o notebook e este README para um repositório público no GitHub.

## Escopo
Foi adotada uma implementação enxuta, com três modelos, avaliação da classe minoritária, ajuste de limiar, busca simples de hiperparâmetros e explicabilidade com SHAP. O objetivo é cumprir o fluxo solicitado no desafio sem acrescentar funcionalidades desnecessárias.
