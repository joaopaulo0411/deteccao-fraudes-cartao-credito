# Detecção de Fraudes em Cartões de Crédito

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio da DIO, com o objetivo de aplicar técnicas de Machine Learning na identificação de transações fraudulentas em cartões de crédito.

A base de dados apresenta 284.807 transações, das quais apenas 492 são fraudulentas. Devido ao elevado desbalanceamento, a avaliação dos modelos priorizou as métricas de precisão, recall e F1-score, em vez de considerar apenas a acurácia.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Google Colab

## Base de dados

O dataset contém informações sobre transações reais de cartões de crédito. As variáveis V1 a V28 foram transformadas por PCA para preservar a privacidade dos dados.

- Time: momento da transação.
- Amount: valor da transação.
- Class: classificação da transação, sendo 0 para normal e 1 para fraude.

A base é carregada diretamente pelo notebook, sem necessidade de download manual.

[Dataset utilizado](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

## Preparação dos dados

Durante a preparação dos dados, foram realizadas as seguintes etapas:

- Análise exploratória e verificação de valores ausentes.
- Transformação logarítmica dos valores das transações.
- Divisão estratificada em 80% para treinamento e 20% para teste.
- Padronização das variáveis com StandardScaler.
- Tratamento do desbalanceamento por meio da ponderação das classes.

## Modelos utilizados

Foram treinados três algoritmos de classificação:

- Regressão Logística.
- Random Forest.
- XGBoost.

## Resultados

A tabela apresenta os resultados iniciais dos modelos no conjunto de teste, considerando a classe fraudulenta.

| Modelo | Acurácia | Precisão | Recall | F1-score |
|---|---:|---:|---:|---:|
| Regressão Logística | 97,52% | 6,03% | 91,84% | 11,31% |
| Random Forest | 99,95% | 96,05% | 74,49% | 83,91% |
| XGBoost | 99,95% | 87,10% | 82,65% | 84,82% |

A Regressão Logística apresentou o maior recall, enquanto o Random Forest obteve a maior precisão. O XGBoost apresentou o melhor equilíbrio entre essas métricas, além de alcançar um Average Precision de 87,91%.

Também foram utilizadas matrizes de confusão, curvas ROC e curvas Precision-Recall para complementar a avaliação.

## Ajuste do limiar de decisão

Foram comparados os limiares de 0,5 e 0,3 na Regressão Logística, utilizando um conjunto de validação.

| Limiar | Precisão | Recall | F1-score |
|---|---:|---:|---:|
| 0,5 | 5,80% | 87,34% | 10,87% |
| 0,3 | 2,83% | 89,87% | 5,49% |

Apesar do aumento no recall, a redução do limiar gerou uma quantidade significativamente maior de falsos positivos. Por esse motivo, foi mantido o limiar de 0,5.

## Otimização de hiperparâmetros

A otimização da Regressão Logística foi realizada com GridSearchCV e validação cruzada estratificada, utilizando o recall como critério de seleção.

Melhores parâmetros encontrados:

- C: 0.01
- Solver: lbfgs
- Recall médio na validação cruzada: 91,11%

No conjunto de validação, o modelo otimizado manteve o recall de 87,34% e apresentou uma melhoria na precisão e no F1-score.

## Explicabilidade com SHAP

O SHAP foi utilizado para compreender as decisões do XGBoost por meio de análises globais e individuais.

As variáveis V14, V4 e V12 apresentaram maior influência nas previsões. Na análise individual de uma transação fraudulenta, a V14 foi a principal responsável pelo aumento da pontuação de fraude.

Foram utilizados os gráficos Bar, Beeswarm e Waterfall para visualizar essas contribuições.

## Decisões e adaptações do projeto

A partir da proposta apresentada pela Expert, foram adotadas algumas decisões durante o desenvolvimento:

- Utilização de um conjunto de validação separado para ajustar o limiar.
- Manutenção do limiar de 0,5 com base nos resultados experimentais.
- Comparação do desempenho antes e depois da otimização.
- Utilização do XGBoost na análise de explicabilidade.

## Como executar

1. Acesse o arquivo `deteccao_fraudes.ipynb` neste repositório.
2. Abra o notebook no Google Colab.
3. Execute todas as células na ordem apresentada.

O dataset será carregado automaticamente pelo notebook.

## Conclusão

O projeto demonstrou a importância de utilizar métricas adequadas em problemas de classificação com dados desbalanceados. Embora todos os modelos tenham apresentado elevada acurácia, suas capacidades de identificar fraudes foram diferentes.

O XGBoost apresentou o melhor equilíbrio entre precisão e recall na comparação inicial. A utilização do SHAP também permitiu compreender a influência das variáveis nas decisões do modelo, contribuindo para uma análise mais transparente dos resultados.
