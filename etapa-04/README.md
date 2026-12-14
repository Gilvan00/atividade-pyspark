# Etapa 04 — Agregações e Análise Estatística com PySpark

## Objetivo

Realizar análises estatísticas e temporais sobre os dados de vídeos do YouTube, utilizando funções de agregação, agrupamentos e funções de janela para identificar padrões de visualizações, interações e curtidas.

## Arquivos utilizados

- `agregacao.ipynb`: notebook contendo as análises e operações de agregação.

## Atividades desenvolvidas

**1. Agregações por categoria**
- Contagem de registros por Keyword.
- Cálculo da média de interações por categoria.
- Identificação do valor máximo de interações, utilizando o indicador Rank Interactions.

**2. Análise estatística**
- Cálculo da média e variância das visualizações (Views).
- Identificação dos valores mínimos e máximos de visualizações.
- Formatação dos resultados para facilitar a interpretação.

**3. Análise de datas e títulos**
- Identificação da primeira e última data de publicação por categoria.
- Contagem de títulos e identificação de títulos distintos.
- Verificação da diferença entre a quantidade total e única de títulos.

**4. Análise temporal**
- Contagem de registros por ano.
- Agrupamento e contagem de registros por ano e mês.
- Ordenação cronológica dos resultados.

**5. Funções de janela (Window Functions)**
- Cálculo da média anual de Likes por Keyword.
- Aplicação de média acumulativa ao longo dos anos utilizando funções de janela do PySpark.

## Tecnologias e ferramentas

- Python
- PySpark
- Apache Spark
- Funções de agregação
- GroupBy
- Window Functions
- Google Colab
- Google Drive
- Parquet

## Arquivo da atividade

`agregacao.ipynb`

**Observação:** A base de dados Parquet utilizada como entrada não foi incluída nesta etapa do repositório, pois foi gerada na etapa anterior.
