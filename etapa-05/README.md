# Etapa 05 — Otimização e Integração de Dados com PySpark

## Objetivo

Realizar a integração de dados de vídeos e comentários do YouTube utilizando Spark SQL, explorando estratégias de particionamento, análise de planos de execução e otimização de consultas para compreender o processamento distribuído com Apache Spark.

## Arquivos utilizados

- `videos-preparados.snappy`: base de dados de vídeos preparada na etapa 3.
- `videos-comments-tratados.snappy`: base de dados de vídeos e comentários tratada na etapa 2.
- `otimizacao.ipynb`: notebook contendo as operações de integração e otimização.

## Atividades desenvolvidas

**1. Leitura e integração dos dados**
- Leitura dos arquivos Parquet.
- Seleção das colunas necessárias para a análise.
- Remoção de registros com valores nulos na coluna Video ID.
- Criação de tabelas temporárias no Spark.
- Integração dos dados utilizando Spark SQL e operações JOIN.

**2. Particionamento com Repartition**
- Redistribuição dos dados em oito partições utilizando Video ID como chave.
- Execução do JOIN utilizando os dados particionados.
- Verificação da quantidade de partições do resultado.

**3. Particionamento com Coalesce**
- Redução da quantidade de partições de oito para quatro.
- Execução do JOIN utilizando os DataFrames reorganizados.

**4. Análise e otimização de consultas**
- Inspeção dos planos de execução utilizando Explain.
- Seleção das colunas estritamente necessárias.
- Aplicação de filtros para remover registros sem identificação de vídeo.
- Comparação do tempo de execução das diferentes estratégias de processamento.

**5. Armazenamento**
- Exportação do resultado otimizado da integração no formato Parquet.

## Tecnologias e ferramentas

- Python
- PySpark
- Apache Spark
- Spark SQL
- Repartition
- Coalesce
- Explain
- JOIN
- Google Colab
- Google Drive
- Parquet

## Arquivo da atividade

`otimizacao.ipynb`

**Observação:** Os arquivos Parquet utilizados como entrada foram gerados nas etapas anteriores do projeto. O resultado otimizado não foi incluído no repositório e pode ser reproduzido executando o notebook.

