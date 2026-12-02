# Identificação de Padrões de Acidentes em Rodovias Federais Brasileiras Utilizando Aprendizado Não Supervisionado

Projeto final da disciplina de **Aprendizado Não Supervisionado**, focado na descoberta de padrões de circunstâncias, condições viárias e contextos associados a acidentes nas rodovias federais brasileiras com base nos dados abertos da Polícia Rodoviária Federal (PRF).

## 1. Problema de Pesquisa e Relevância

**Problema:** *Quais padrões de circunstâncias e condições viárias caracterizam os acidentes nas rodovias federais brasileiras?*

Em vez de reproduzir apenas estatísticas descritivas ou rankings tradicionais de ocorrências, o projeto busca identificar estruturas e combinações recorrentes de fatores temporais, geográficos, ambientais e viários que não vêm rotuladas a priori nos dados. Compreender esses cenários ajuda a mapear contextos de risco e a direcionar investigações preventivas.

### Limitações metodológicas e escopo

* **Associação não implica causalidade:** os agrupamentos revelam padrões e associações entre variáveis, não relações causais diretas.

* **Ausência de exposição ao risco:** o número absoluto de acidentes não mede isoladamente o risco de uma rodovia sem dados de volume de tráfego (VMD/veículos circulantes).

* **Recorte institucional e temporal:** os registros cobrem exclusivamente rodovias federais fiscalizadas pela PRF referentes ao ano de **2026**, não representando a totalidade dos acidentes viários do país nem uma série histórica multianual.

## 2. Dataset e Fonte de Dados

* **Fonte oficial:** Portal de Dados Abertos da Polícia Rodoviária Federal (PRF) — [gov.br/prf/pt-br/acesso-a-informacao/dados-abertos](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos).

* **Granularidade escolhida:** **CSV de Acidentes agrupados por ocorrência**, em que cada linha corresponde a um acidente (evitando duplicação de registros por pessoa envolvida).

* **Recorte temporal:** **2026** apenas, o que simplifica a harmonização de esquema e categorias por utilizar uma única extração anual sob o mesmo sistema de registro da PRF (BAT).

* **Dados externos / arquivos grandes:** caso o CSV completo exceda os limites confortáveis de versionamento no GitHub, o arquivo bruto e/ou artefatos derivados pesados não devem ser commitados diretamente; o notebook aponta para o portal oficial da PRF ou para o link externo de acesso aos dados utilizados.

### Dimensões das variáveis (conforme sample inicial)

* **Temporal:** `data_inversa`, `dia_semana`, `horario`, `fase_dia`.

* **Ambiental:** `condicao_metereologica`.

* **Viária:** `tipo_pista`, `tracado_via`, `sentido_via`, `uso_solo`.

* **Comportamental / ocorrência:** `causa_acidente`, `tipo_acidente`.

* **Geográfica e administrativa:** `uf`, `br`, `km`, `municipio`, `latitude`, `longitude`, `regional`, `delegacia`, `uop`.

* **Identificador e consequências (reservadas para análise posterior / validação):** `id`, `classificacao_acidente`, `mortos`, `feridos_leves`, `feridos_graves`, `ilesos`, `ignorados`, `feridos`, `veiculos`.

> **Decisão metodológica central:** variáveis ligadas diretamente à gravidade (`classificacao_acidente`, `mortos`, `feridos_leves`, `feridos_graves`, `ilesos`, `feridos`) **não** entram no ajuste dos clusters; elas são reservadas para comparar a severidade dos grupos após a formação dos agrupamentos.

## 3. Métodos Comparados e Estratégia Experimental

O projeto prioriza escolhas metodológicas defensáveis, tratamento adequado de variáveis categóricas (evitando codificação arbitrária em inteiros para algoritmos baseados em distância euclidiana) e viabilidade de execução dentro do prazo do trabalho.

### Experimentos planejados

1. **Experimento A — Circunstâncias dos acidentes:** variáveis temporais, ambientais, viárias e do tipo/causa do acidente para identificar cenários recorrentes.

2. **Experimento B — Contexto geográfico e viário:** investigação de padrões espaciais e de infraestrutura viária, avaliando com cautela o impacto de `latitude`/`longitude` e identificadores administrativos (`regional`, `delegacia`, `uop`) para não fazer o espaço geográfico dominar trivialmente os grupos.

3. **Análise complementar de gravidade:** comparação da proporção de acidentes fatais, com feridos e sem vítimas entre os clusters obtidos.

### Algoritmos, redução de dimensionalidade e avaliação

* **Famílias de clustering a comparar:** ao menos dois algoritmos de famílias distintas — por exemplo, **K-means** (particional) e **DBSCAN** (baseado em densidade, útil para identificar regiões densas e ruídos/outliers), avaliando também **agrupamento hierárquico** ou **GMM** conforme a representação dos dados.

* **Redução de dimensionalidade:** **PCA** (e, quando pertinente, **t-SNE** ou **UMAP**) para inspeção estrutural e visualização.

* **Métricas de avaliação e robustez:** **Silhouette Score**, **Davies-Bouldin Index** e **DBCV** (quando aplicável), além de testes de **sensibilidade a hiperparâmetros e sementes aleatórias**.

## 4. Resultados Principais

*Esta seção será preenchida com os números consolidados após a execução completa do pipeline nos dados de 2026.*

* **Qualidade dos dados e consistência (2026):** resumo de volume de registros, período coberto no arquivo de 2026, valores ausentes, tratamento de categorias e verificação de coerência entre `pessoas` e a soma de `mortos`, `feridos`, `ilesos` e `ignorados`.

* **Comparação entre algoritmos e sensibilidade:** tabela comparativa de Silhouette, Davies-Bouldin e DBCV (quando aplicável) entre configurações de hiperparâmetros e sementes aleatórias.

* **Interpretação dos clusters e outliers:** descrição dos perfis de circunstâncias/condições viárias encontrados, pontos de ruído/atípicos e distribuição de gravidade (`mortos` / `feridos` / `ilesos`) em cada grupo.

## 5. Como Executar o Notebook

### Estrutura esperada do repositório

* `README.md` — documentação do projeto (este arquivo).

* `notebook/` (ou raiz) — Jupyter Notebook executável com preparação dos dados, EDA, experimentos, avaliação e interpretação em células Markdown.

* `slides/` — apresentação final em PDF (e fonte, se aplicável).

### Passos para reprodução

1. **Clone o repositório:**

   ```
   git clone <URL_DO_REPOSITORIO_PUBLICO>
   cd <PASTA_DO_PROJETO>
   ```

2. **Crie e ative um ambiente virtual (Python 3.10+ recomendado):**

   ```
   python -m venv .venv
   source .venv/bin/activate  # Linux/macOS
   # .venv\Scripts\activate  # Windows
   ```

3. **Instale as dependências:**

   ```
   pip install -U pip jupyterlab numpy pandas scikit-learn matplotlib seaborn umap-learn hdbscan
   ```

   *(Ajuste os pacotes conforme o arquivo `requirements.txt` ou `environment.yml` do repositório.)*

4. **Obtenha os dados da PRF (2026):**
   Baixe o arquivo CSV de acidentes agrupados por ocorrência referente a **2026** no [Portal de Dados Abertos da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos) (ou pelo link de dados externos indicado no repositório) e coloque-o na pasta configurada no notebook.

5. **Execute o notebook do início ao fim:**

   ```
   jupyter lab
   ```

   Abra o notebook principal e execute todas as células em ordem (`Run All`) para reproduzir o pré-processamento, os experimentos, as métricas de avaliação e os gráficos.