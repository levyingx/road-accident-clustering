# Identificação de Padrões de Acidentes em Rodovias Federais Brasileiras Utilizando Aprendizado Não Supervisionado

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/levyingx/road-accident-clustering/blob/main/road_accident_analysis.ipynb)

Projeto final da disciplina **IMD3003 – Aprendizado de Máquina Não Supervisionado**, focado na descoberta de padrões de circunstâncias, condições viárias e contextos associados a acidentes nas rodovias federais brasileiras, com base nos dados abertos da Polícia Rodoviária Federal (PRF).

## 1. Problema de Pesquisa e Relevância

**Problema:** *Quais padrões de circunstâncias e condições viárias caracterizam os acidentes nas rodovias federais brasileiras?*

Em vez de reproduzir apenas estatísticas descritivas ou rankings tradicionais de ocorrências, o projeto busca identificar combinações recorrentes de fatores temporais, ambientais e viários que não vêm rotuladas nos dados. Compreender esses cenários ajuda a mapear contextos de acidente e a direcionar investigações preventivas.

### Limitações metodológicas e escopo

* **Associação não implica causalidade:** os agrupamentos revelam padrões e associações entre variáveis, não relações causais.

* **Ausência de exposição ao risco:** o número de acidentes não mede, sozinho, o risco de uma rodovia, pois o dataset não traz volume de tráfego.

* **Recorte institucional e temporal:** os registros cobrem apenas rodovias federais fiscalizadas pela PRF no ano de **2026**, não representando todos os acidentes viários do país nem uma série histórica.

* **Separação fraca entre grupos:** as métricas internas indicam bastante sobreposição entre os clusters, então os resultados devem ser lidos como tendências gerais, e não como categorias bem delimitadas.

## 2. Dataset e Fonte de Dados

* **Fonte oficial:** Portal de Dados Abertos da PRF — [gov.br/prf/pt-br/acesso-a-informacao/dados-abertos](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos).

* **Granularidade:** CSV de **acidentes agrupados por ocorrência** (`datatran2026.csv`), em que cada linha corresponde a um acidente. O arquivo tem 61.212 registros e 30 colunas.

* **Recorte temporal:** apenas **2026**, extraído de uma única vez e registrado pelo mesmo sistema da PRF, o que mantém esquema e categorias consistentes.

* **Arquivo não versionado:** por ser grande, o CSV não é commitado no repositório. Ele deve ser baixado no portal da PRF (veja a seção 5).

### Variáveis

* **Usadas no ajuste dos clusters (`features`):** `dia_semana`, `fase_dia`, `condicao_metereologica`, `tipo_pista`, `tracado_via`, `sentido_via`, `uso_solo`, `tipo_acidente`, `causa_acidente` e `veiculos`.

* **Removidas do ajuste:** `id`, `latitude`, `longitude`, `br`, `km`, `municipio`, `uf`, `regional`, `delegacia` e `uop`. `data_inversa` e `horario` também ficam de fora por terem alta cardinalidade; a informação temporal é representada por `dia_semana` e `fase_dia`.

* **Reservadas para interpretação (`severity_cols`):** `classificacao_acidente`, `pessoas`, `mortos`, `feridos`, `feridos_leves`, `feridos_graves`, `ilesos` e `ignorados`.

> **Decisão metodológica central:** as variáveis de gravidade **não** entram no ajuste dos clusters. Elas são usadas apenas depois, para descrever os grupos já formados.

### Tratamento dos dados

* Linhas com valores ausentes são removidas (`classificacao_acidente`, `delegacia` e `uop` tinham poucos casos, de 1 a 34 registros).

* As variáveis categóricas passam por *one-hot encoding* e depois por padronização (`StandardScaler`), gerando uma matriz com cerca de 679 dimensões.

## 3. Métodos e Estratégia Experimental

Foram comparados dois algoritmos de famílias diferentes:

* **K-Means** (particional, baseado em centroides): testado com k de 2 a 10. O k final foi escolhido pelo maior silhouette, já que a curva de inércia não apresentou cotovelo.

* **DBSCAN** (baseado em densidade, permite identificar ruído): ajustado em uma **amostra reprodutível de até 5.000 acidentes**, por causa do custo do algoritmo em alta dimensionalidade. Os valores de `eps` foram definidos pelos quantis (50%, 75% e 90%) da distância ao 8º vizinho mais próximo, combinados com `min_samples` ∈ {3, 5, 8}. O modelo final usa o `eps` central e `min_samples=5`.

### Avaliação e visualização

* **Métricas:** Silhouette Score e Davies-Bouldin Index. No DBSCAN, as métricas são calculadas apenas nos pontos não classificados como ruído.

* **Comparação justa:** as métricas do K-Means também são recalculadas nos mesmos pontos não ruidosos do DBSCAN, já que os números diretos não são comparáveis.

* **PCA (2 componentes):** usado somente para visualização; os algoritmos são ajustados na representação completa.

* **Perfil dos clusters:** para cada categoria, compara-se a proporção dentro do cluster com a proporção na base inteira (diferença em pontos percentuais).

* **Análise de gravidade:** após a formação dos clusters, compara-se média de mortos, média de feridos e proporção de acidentes fatais (`mortos > 0`) em cada grupo.

## 4. Resultados Principais

### K-Means

* **k escolhido:** 2. A inércia cai de forma quase linear (apenas 1,3% entre k=2 e k=10), e o silhouette é negativo para todo k ≥ 3, então k=2 é a divisão *menos ruim*, e não evidência de que existam exatamente dois grupos.

* **Métricas:** Silhouette de **0,035** e Davies-Bouldin de **9,01**, o que indica separação fraca.

* **Perfis encontrados:**
  * **Cluster 0:** associado a áreas urbanas, pistas duplas ou múltiplas e colisão traseira.
  * **Cluster 1:** associado a áreas rurais, pista simples e saída de leito carroçável.

* **Gravidade:** a média de mortos por acidente foi maior no Cluster 1 (**0,109**) do que no Cluster 0 (**0,050**). É uma associação, não uma relação causal.

### DBSCAN (amostra de 5.000 acidentes)

* **Parâmetros finais:** `eps` ≈ 8,53 e `min_samples = 5`.

* **Estrutura:** 53 clusters, com **14,5%** dos pontos classificados como ruído. Um único cluster concentra **73,5%** dos pontos classificados; os demais entre os cinco maiores têm de 54 a 74 registros.

* **Métricas (sem ruído):** Silhouette de **0,22** e Davies-Bouldin de **0,998**. Parecem melhores que as do K-Means, mas não são diretamente comparáveis: excluem o ruído, usam só a amostra e envolvem um número de clusters muito diferente.

* **Gravidade:** a proporção de acidentes fatais nos maiores clusters ficou entre 3,3% e 7,0%, mas os grupos pequenos têm poucos registros e não permitem conclusões firmes.

### Leitura conjunta

Os dois algoritmos apontam na mesma direção: existem contextos de acidente mais comuns que outros. O K-Means os descreve em dois grandes perfis (urbano e rural), e o DBSCAN sugere um núcleo denso e dominante de circunstâncias muito comuns, acompanhado de pequenos grupos de combinações menos frequentes. Ainda assim, **não há fronteiras claras entre os grupos**. Os agrupamentos servem como descrição de tendências, e não como categorias bem delimitadas.

## 5. Como Executar o Notebook

### Estrutura do repositório

* `README.md` — documentação do projeto (este arquivo).

* `road_accident_analysis.ipynb` — notebook com análise exploratória, experimentos, avaliação e interpretação.

* `data/` — pasta onde deve ficar o arquivo `datatran2026.csv` (não versionado).

### Opção 1: Google Colab

1. Clique no botão **Open In Colab** no topo deste README.

2. Baixe o CSV de acidentes agrupados por ocorrência de 2026 no [Portal de Dados Abertos da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos).

3. Coloque o arquivo em `MyDrive/datatran2026.csv` no Google Drive e descomente as duas linhas de montagem do Drive no início do notebook (`drive.mount`).

4. Execute todas as células em ordem (*Runtime → Run all*).

### Opção 2: execução local

1. **Clone o repositório:**

   ```
   git clone https://github.com/levyingx/road-accident-clustering.git
   cd road-accident-clustering
   ```

2. **Crie e ative um ambiente virtual (Python 3.10+ recomendado):**

   ```
   python -m venv .venv
   source .venv/bin/activate  # Linux/macOS
   # .venv\Scripts\activate  # Windows
   ```

3. **Instale as dependências:**

   ```
   pip install -U pip jupyterlab numpy pandas scikit-learn matplotlib seaborn
   ```

4. **Baixe os dados da PRF (2026):** obtenha o CSV de acidentes agrupados por ocorrência no [Portal de Dados Abertos da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos) e salve-o como `data/datatran2026.csv`. O CSV usa separador `;` e codificação `latin-1`, que o notebook já trata.

5. **Execute o notebook:**

   ```
   jupyter lab
   ```

   Abra `road_accident_analysis.ipynb` e execute todas as células em ordem (`Run All`).
