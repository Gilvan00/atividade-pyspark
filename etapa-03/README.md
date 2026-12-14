# Etapa 03 — Preparação de Dados e Regressão Linear com PySpark

## Objetivo

Preparar os dados de vídeos do YouTube para aplicação de técnicas de Machine Learning, realizando engenharia de atributos, codificação de variáveis categóricas, normalização, redução de dimensionalidade e treinamento de um modelo de regressão linear.

## Arquivos utilizados

- `videos-tratados-parquet.parquet`: conjunto de dados tratado na etapa anterior.
- `preparacao.ipynb`: notebook contendo as operações de preparação dos dados e modelagem.

## Atividades desenvolvidas

**1. Engenharia de atributos (Feature Engineering)**
- Extração do mês de publicação dos vídeos.
- Codificação da variável categórica Keyword utilizando StringIndexer.
- Construção de um vetor de características com VectorAssembler.

**2. Preparação dos dados**
- Remoção de registros com valores nulos.
- Normalização dos atributos utilizando MinMaxScaler.
- Redução de dimensionalidade de cinco características para uma utilizando PCA.

**3. Modelagem de Machine Learning**
- Divisão dos dados em conjuntos de treinamento (80%) e teste (20%).
- Treinamento de um modelo de Regressão Linear para estimar a quantidade de comentários dos vídeos.
- Geração de previsões utilizando os dados de teste.

**4. Avaliação do modelo**
- Avaliação do desempenho utilizando RMSE (Root Mean Squared Error).
- Avaliação do coeficiente de determinação (R²).

**5. Armazenamento**
- Exportação dos dados preparados no formato Parquet.

## Tecnologias e ferramentas

- Python
- PySpark
- Apache Spark
- Spark MLlib
- StringIndexer
- VectorAssembler
- MinMaxScaler
- PCA
- Linear Regression
- RegressionEvaluator
- Google Colab
- Google Drive
- Parquet

## Arquivo da atividade

`preparacao.ipynb`

**Observação:** Os arquivos de saída no formato Parquet não foram incluídos no repositório. Eles podem ser gerados novamente executando as células do notebook.

