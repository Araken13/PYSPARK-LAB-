# 🎓 Guia de Estudos & Gabarito Comentado: PySpark Data Analysis

Este documento serve como gabarito oficial e material de revisão conceitual para as questões do laboratório de processamento distribuído de Big Data utilizando Apache Spark (PySpark).

---

## 📝 Questões e Explicações Detalhadas

### 📌 Pergunta 1: How many csv file does our dataset have?
*   **Resposta Correta:** **2**
*   **Gabarito Comentado:** O conjunto de dados utilizado no laboratório é composto exatamente por **2 arquivos CSV**:
    1.  `listenings.csv` (1.09 GB) - Contém o histórico bruto de escutas de músicas dos usuários (User ID, Track, Artist, Album, Date).
    2.  `genre.csv` (3.38 MB) - Tabela de dimensão que mapeia cada artista (`artist`) ao seu respectivo gênero musical (`genre`).

---

### 📌 Pergunta 2: In distributed data processing we divide the data into smaller parts called...
*   **Resposta Correta:** **RDD** (Resilient Distributed Dataset)
*   **Gabarito Comentado:** No ecossistema do Apache Spark, a abstração fundamental para dados distribuídos é o **RDD**. Quando o Spark lê um arquivo grande (como o de 1GB), ele divide logicamente esses dados em coleções distribuídas de elementos que podem ser processadas em paralelo nos diferentes núcleos da CPU (ou nós de um cluster).
> [!NOTE]
> Embora os dados fiquem em partições lógicas na memória, o *objeto estrutural distribuído* criado e gerenciado pelo Spark é conceitualmente o RDD (que serve de fundação para os DataFrames).

---

### 📌 Pergunta 3: While loading a csv file why we put the option inferSchema to be true?
*   **Resposta Correta:** **this option will infer column types based on the dataset**
*   **Gabarito Comentado:** Por padrão, ao ler um arquivo CSV, o Spark lê todas as colunas como formato texto (`StringType`). Ao setar `inferSchema` como `true`, o Spark faz uma varredura inicial nos dados para **detectar e converter automaticamente os tipos de dados correspondentes** (ex: se uma coluna tem apenas números inteiros, ele a define como `IntegerType`, datas como `TimestampType`, etc.).

---

### 📌 Pergunta 4: While loading a csv file why we put the option header to be true?
*   **Resposta Correta:** **this option will set the column names as they were mentioned in the csv file**
*   **Gabarito Comentado:** Quando definimos a opção `header` como `true`, informamos ao Spark que a **primeira linha** do arquivo CSV contém os nomes das colunas. Se essa opção for omitida ou marcada como `false`, o Spark tratará o cabeçalho como dados normais e nomeará as colunas de forma genérica como `_c0`, `_c1`, `_c2`, etc.

---

### 📌 Pergunta 5: which method is used for showing the content of a pyspark dataframe?
*   **Resposta Correta:** **.show()**
*   **Gabarito Comentado:** Diferente do Pandas, que renderiza os DataFrames apenas escrevendo o nome da variável no Jupyter Notebook (ou usando `.head()`), no Spark precisamos invocar explicitamente a **Ação** `.show()` para renderizar e exibir a pré-visualização tabular do DataFrame na tela (por padrão, exibe as primeiras 20 linhas).

---

### 📌 Pergunta 6: how we can delete rows with null values in pyspark dataframe?
*   **Resposta Correta:** **df.na.drop()**
*   **Gabarito Comentado:** Em PySpark, as operações para tratamento de valores nulos (NaN/Null) ficam agrupadas sob o namespace `.na` do DataFrame. O comando `df.na.drop()` é utilizado para descartar qualquer linha que contenha pelo menos um campo com valor nulo.
> [!TIP]
> Também é possível passar argumentos para o `.drop()` para remover linhas apenas se *todas* as colunas forem nulas (`how='all'`) ou com base em um limite mínimo de colunas não-nulas (`thresh`).

---

### 📌 Pergunta 7: How to drop a column in pyspark dataframe?
*   **Resposta Correta:** **df.drop('column_name')**
*   **Gabarito Comentado:** A remoção de colunas em DataFrames estruturados do Spark é feita de forma extremamente simples com a chamada do método `.drop('nome_da_coluna')`. Como os DataFrames no Spark são **imutáveis**, essa operação não altera o DataFrame original; ela retorna um novo DataFrame sem a coluna informada.

---

### 📌 Pergunta 8: how to select col1 and col2 from pyspark dataframe, df?
*   **Resposta Correta:** **df.select('col1','col2')**
*   **Gabarito Comentado:** Em PySpark SQL, o método `.select()` é o equivalente à projeção do comando `SELECT` em bancos de dados relacionais. Ele recebe os nomes das colunas como strings e projeta apenas essas colunas no novo DataFrame gerado. 
*(Nota: a sintaxe de colchetes duplos `df[['col1', 'col2']]` é nativa do Pandas, não do PySpark SQL padrão).*

---

### 📌 Pergunta 9: which of the following methods is used as where clause in sql to select rows that satisfy a condition of a pyspark dataframe?
*   **Resposta Correta:** **df.filter(condition)**
*   **Gabarito Comentado:** O método `.filter()` é a principal transformação utilizada para filtrar linhas com base em condições lógicas ou booleanas (equivalente direto ao `WHERE` em SQL). 
*(Nota: Embora o Spark também disponibilize o método `.where()`, que é um alias idêntico ao `.filter()`, o método `.filter()` é o padrão estrutural primário ensinado nas diretrizes e tarefas deste módulo).*

---

### 📌 Pergunta 10: which option is the correct one for inner joining two pyspark dataframes df1 and df2 on column col?
*   **Resposta Correta:** **df1.join(df2, on=['col'], how='inner')**
*   **Gabarito Comentado:** A junção de conjuntos de dados distribuídos em Spark utiliza o método `.join()`. Passamos o segundo DataFrame como primeiro parâmetro, a chave correspondente no parâmetro `on` e o tipo de junção no parâmetro `how` (ex: `'inner'`, `'left'`, `'right'`, `'outer'`).
> [!IMPORTANT]
> O método `.merge()` pertence exclusivamente ao ecossistema do Pandas do Python e não existe na API de DataFrames distribuídos clássicos do Apache Spark (PySpark SQL).

---

## 💡 Dicas de Revisão Rápida para Entrevistas / Provas:

1.  **Lazy Evaluation**: Lembre-se que operações como `.select()`, `.filter()`, e `.join()` são **Transformações** (não processam os dados imediatamente). Já operações como `.count()` e `.show()` são **Ações** que engatam a computação e executam as queries.
2.  **Imutabilidade**: Nenhum método do Spark altera o DataFrame em que foi aplicado. Sempre atribua o retorno a uma nova variável (ex: `df_limpo = df.na.drop()`).
