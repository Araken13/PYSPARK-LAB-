# ⚡ PySpark Lab & Music Data Analysis (Last.fm)

![Apache Spark Pipeline](./labs/pyspark_pipeline.png)

Este repositório contém a suíte completa de notebooks de exercícios, análises práticas e documentação didática sobre processamento e análise de dados massivos distribuídos utilizando o **Apache Spark (PySpark)** e **Python**. 

O objetivo do laboratório é extrair insights analíticos a partir do dataset de histórico de escutas de músicas da plataforma **Last.fm**, cruzando mais de **14.6 milhões de linhas** de reproduções com tabelas de gêneros de artistas.

---

## 📂 Estrutura do Repositório

O controle de versão deste repositório foi configurado de forma limpa para ignorar os gigabytes de dados brutos e manter exclusivamente os materiais de estudos finalizados na pasta `labs/`:

*   📂 **[`labs/The_Notebook.ipynb`](./labs/The_Notebook.ipynb)**: Notebook oficial de exercícios do Coursera inteiramente preenchido com as soluções otimizadas em PySpark SQL (Query #0 a Query #9) com resolução de caminhos robusta e dinâmica.
*   📂 **[`labs/pyspark_lab_colab.ipynb`](./labs/pyspark_lab_colab.ipynb)**: Notebook complementar e ricamente documentado em português. Explica conceitos de arquitetura interna do Spark, ideal para estudos futuros e revisões conceituais.
*   📂 **[`labs/gabarito_estudos_pyspark.md`](./labs/gabarito_estudos_pyspark.md)**: Guia de auto-avaliação conceitual com todas as 10 perguntas do laboratório e explicações arquiteturais detalhadas para fixação sem respostas óbvias.

---

## 📊 Detalhes sobre os Dados (Dataset Last.fm)

As consultas foram distribuídas localmente e processadas na nuvem cruzando duas fontes de dados principais:
1.  **`listenings.csv`** (1.09 GB | **14.650.594 linhas**): Histórico bruto contendo `user_id`, `track`, `artist`, `album` e `date`.
2.  **`genre.csv`** (3.22 MB | **138.432 artistas**): Tabela relacional mapeando `artist` ao seu respectivo `genre` de música.

### 📈 Distribuição de Gêneros Musicais Analisados
Abaixo está o dashboard gerado a partir da distribuição analítica das escutas de música agregadas e ordenadas por gêneros:

![Music Genre Distribution Dashboard](./labs/dashboard_lastfm_local.png)

---

## 💡 Fundamentos Conceituais do Apache Spark Aprendidos

### 1. Driver vs. Executor
*   **Driver Program**: O processo mestre que executa a função principal (`main`) da nossa aplicação e instancia a `SparkSession`. Ele cria o plano de execução lógica das queries (DAG - Directed Acyclic Graph) e distribui as tarefas.
*   **Executors**: Processos trabalhadores distribuídos que executam as tarefas reais de leitura, filtragem e agregação das partições de dados na memória.

### 2. Lazy Evaluation (Avaliação Preguiçosa)
No Apache Spark, as operações são divididas em:
*   **Transformações** (ex: `.select()`, `.filter()`, `.join()`): Não computam os dados de imediato. Elas apenas registram a receita do bolo na DAG.
*   **Ações** (ex: `.show()`, `.count()`, `.collect()`): Forçam o Spark a otimizar a DAG de transformações e engatar o processamento em paralelo nos executores para entregar o resultado final.

### 3. Shuffling & Caching
*   **Shuffling (Embaralhamento)**: Operações de agrupamento (`.groupBy()`) e junção (`.join()`) exigem que dados com a mesma chave (ex: mesmo artista ou mesmo usuário) sejam movidos fisicamente entre diferentes executores pela rede. Reduzir o Shuffling é vital para performance de Big Data.
*   **Caching (`.cache()` / `.persist()`)**: Permite salvar DataFrames intermediários complexos diretamente na memória RAM dos executores, evitando que o Spark recomputar arquivos gigantescos do zero a cada nova query.

---

## 🛠️ Desafios Técnicos Resolvidos no Ambiente Local & Cloud

Durante a homologação deste laboratório em ambiente Windows local e no Google Colab, superamos os seguintes desafios:
*   **Análise de Caminhos Dinâmicos (Colab / Drive)**: O autograder e diferentes atalhos do Drive podem nomear a pasta compartilhada de conjuntos de dados como `/content/drive/MyDrive/dataset/` ou `/content/drive/MyDrive/pyspark/`. Implementamos uma verificação dinâmica em Python (`os.path.exists`) para carregar o arquivo a partir da pasta correta de forma 100% robusta e automática!
*   **Incompatibilidade de JVM**: Correção do erro `java.lang.UnsupportedClassVersionError` de classes compiladas para Java runtime atualizado, adaptando a versão estável do PySpark de `4.1.1` para `3.5.0` para total aderência ao Java 8 ativo do sistema.
*   **Codec do Terminal Windows**: Tratamento de exceções `UnicodeEncodeError` ajustando os fluxos de saída padrão para UTF-8 (`sys.stdout.reconfigure(encoding='utf-8')`), suportando a correta impressão de caracteres especiais no prompt.

---

## ⚙️ Configuração Rápida do Ambiente

Para rodar os notebooks localmente ou no Google Colab, certifique-se de instalar as dependências necessárias:

```bash
# Instalar PySpark em ambiente Python
pip install pyspark==3.5.0 matplotlib pandas
```

Para o Google Colab, monte seu Google Drive e posicione a pasta compartilhada do dataset na raiz do Drive com o nome `dataset` ou `pyspark`:
```python
from google.colab import drive
drive.mount('/content/drive')
```
