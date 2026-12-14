# Etapa 02 — Tratamento e Integração de Dados com PySpark

## Objetivo

Realizar o tratamento e a integração de diferentes conjuntos de dados relacionados a vídeos e comentários do YouTube, aplicando técnicas de limpeza, transformação, padronização e validação de dados utilizando PySpark.

## Arquivos utilizados

- `videos-stats.csv`: dados estatísticos dos vídeos.
- `comments.csv`: informações sobre os comentários dos vídeos.
- `USvideos.csv`: dados de vídeos em alta nos Estados Unidos.

## Atividades desenvolvidas

**1. Leitura e exploração dos dados**
- Leitura dos arquivos CSV com inferência automática de esquemas.
- Visualização dos registros e identificação dos tipos de dados.
- Contagem de registros dos conjuntos de dados.

**2. Limpeza dos dados**
- Substituição de valores nulos por zero nas colunas Likes, Comments e Views.
- Remoção de registros sem identificação de vídeo (Video ID).
- Identificação e remoção de registros duplicados.

**3. Transformação dos dados**
- Conversão de colunas para os tipos inteiros e data.
- Renomeação da coluna Likes para Likes Comment no conjunto de comentários.
- Criação da coluna Interaction, somando Likes, Comments e Views.
- Extração do ano de publicação dos vídeos por meio da coluna Year.

**4. Integração dos dados**
- Junção dos dados de vídeos e comentários utilizando Video ID.
- Integração dos dados de vídeos em alta nos Estados Unidos utilizando Title.

**5. Validação e armazenamento**
- Verificação da quantidade de valores nulos nas colunas do conjunto de dados tratado.
- Remoção de colunas auxiliares.
- Armazenamento das bases tratadas no formato Parquet.

## Tecnologias e ferramentas

- Python
- PySpark
- Apache Spark
- Spark SQL
- Google Colab
- Google Drive
- CSV
- Parquet

## Arquivo da atividade

`tratamento.ipynb`

**Observação:** Os arquivos de saída no formato Parquet não foram incluídos no repositório. Eles podem ser gerados novamente executando as células do notebook.

**Observação(2):** O arquivo `USvideos.csv` foi disponibilizado em formato compactado (`USvideos.rar`) para reduzir o tamanho do arquivo no repositório. Para executar integralmente o notebook, é necessário extrair o arquivo e disponibilizar o `USvideos.csv` no caminho indicado no código.
