# Projeto de Processamento e Análise de Dados com PySpark

## Sobre o projeto

Este projeto foi desenvolvido como parte de uma atividade prática de PySpark, com o objetivo de aplicar técnicas de processamento, tratamento, transformação, análise e otimização de dados utilizando o Apache Spark.

Ao longo de cinco etapas, foram trabalhadas diferentes funcionalidades do PySpark, desde a leitura de arquivos CSV e armazenamento em Parquet até a preparação de dados para Machine Learning, análises estatísticas e otimização de operações com Spark SQL.

## Objetivos

- Desenvolver habilidades práticas com PySpark e Apache Spark.
- Realizar leitura, tratamento e transformação de conjuntos de dados.
- Trabalhar com diferentes formatos de armazenamento.
- Aplicar técnicas de preparação de dados para Machine Learning.
- Executar análises estatísticas e temporais.
- Integrar diferentes fontes de dados utilizando Spark SQL.
- Avaliar estratégias de particionamento e otimização de processamento.

## Estrutura do projeto

O projeto está organizado em cinco etapas:

### Etapa 01 — Leitura e escrita de arquivos

Exploração dos dados e aplicação de operações de leitura e escrita utilizando PySpark.

Principais atividades:
- Leitura de arquivos CSV.
- Visualização dos primeiros registros e dos esquemas.
- Inferência automática de tipos de dados.
- Conversão e armazenamento dos dados no formato Parquet.
- Criação e consulta de tabelas no Spark Catalog.
- Execução de consultas utilizando Spark SQL.

### Etapa 02 — Tratamento e integração de dados

Aplicação de técnicas de limpeza e transformação para melhorar a qualidade dos dados e integrar diferentes conjuntos de informações.

Principais atividades:
- Tratamento de valores nulos.
- Identificação e remoção de registros duplicados.
- Conversão de tipos de dados.
- Criação de novas colunas e indicadores.
- Integração de diferentes bases utilizando operações JOIN.
- Verificação da qualidade dos dados.
- Armazenamento dos dados tratados em Parquet.

### Etapa 03 — Preparação de dados e modelagem

Preparação dos dados para aplicação de técnicas de Machine Learning, utilizando recursos do Spark MLlib.

Principais atividades:
- Engenharia de atributos (Feature Engineering).
- Extração do mês de publicação dos vídeos.
- Codificação de variáveis categóricas com StringIndexer.
- Construção de vetores de características com VectorAssembler.
- Normalização dos dados com MinMaxScaler.
- Redução de dimensionalidade com PCA.
- Divisão dos dados em conjuntos de treino e teste.
- Aplicação de Regressão Linear para estimar a quantidade de comentários.
- Avaliação do modelo utilizando RMSE e R².

### Etapa 04 — Agregações e análise estatística

Exploração dos dados por meio de funções de agregação e operações de análise temporal.

Principais atividades:
- Agrupamento de dados por categoria (Keyword).
- Cálculo de médias, máximos, mínimos e variâncias.
- Análise de interações dos vídeos.
- Identificação de títulos duplicados.
- Análise da quantidade de registros por ano e mês.
- Identificação das primeiras e últimas datas de publicação.
- Aplicação de Window Functions para calcular médias acumulativas.

### Etapa 05 — Otimização e integração

Aplicação de estratégias para otimizar o processamento e a integração de dados utilizando Apache Spark.

Principais atividades:
- Integração de vídeos e comentários utilizando Spark SQL.
- Criação de Temporary Views.
- Aplicação de repartition para redistribuição dos dados.
- Utilização de coalesce para redução do número de partições.
- Análise dos planos de execução com Explain.
- Seleção antecipada de colunas e filtragem de registros.
- Comparação do tempo de execução entre diferentes estratégias.
- Armazenamento do resultado otimizado em Parquet.

## Tecnologias e ferramentas

- **Python**
- **PySpark**
- **Apache Spark**
- **Spark SQL**
- **Spark MLlib**
- **Google Colab**
- **Google Drive**
- **CSV**
- **Apache Parquet**

## Competências desenvolvidas

- Leitura e processamento de grandes conjuntos de dados.
- Limpeza e transformação de dados.
- Integração de diferentes fontes de informação.
- Engenharia de atributos.
- Preparação de dados para Machine Learning.
- Aplicação e avaliação de modelos de Regressão Linear.
- Análise estatística e temporal.
- Utilização de funções de agregação e Window Functions.
- Consultas SQL distribuídas.
- Particionamento e otimização de processamento.

## Como executar o projeto

1. Acesse a pasta da etapa desejada.
2. Abra o notebook correspondente no Google Colab ou em um ambiente com PySpark configurado.
3. Disponibilize os arquivos de entrada necessários.
4. Ajuste os caminhos dos arquivos conforme o ambiente de execução.
5. Execute as células do notebook na ordem apresentada.

**Observação:** Algumas etapas utilizam arquivos Parquet gerados nas etapas anteriores. Para reproduzir o fluxo completo, é necessário executar as etapas na sequência ou disponibilizar os arquivos de saída correspondentes.

Os arquivos de saída gerados durante o processamento não estão necessariamente incluídos no repositório.

## Considerações finais

Este projeto proporcionou a aplicação prática de diferentes recursos do PySpark e do Apache Spark em um fluxo de trabalho que envolve leitura, tratamento, transformação, análise e otimização de dados.

A atividade contribuiu para consolidar conhecimentos em processamento distribuído e ampliar a experiência prática com ferramentas utilizadas no ecossistema de Engenharia e Análise de Dados.
