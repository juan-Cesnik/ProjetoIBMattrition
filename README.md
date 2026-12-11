# IBM HR Analytics — Análise e Previsão de Rotatividade de Funcionários

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

## Sobre o projeto

Este projeto tem como objetivo analisar os fatores associados à rotatividade de funcionários (*Employee Attrition*), utilizando técnicas de Análise de Dados e Machine Learning.

A partir do conjunto de dados IBM HR Analytics Employee Attrition & Performance, foi desenvolvido um fluxo de trabalho que envolve análise exploratória, preparação dos dados, treinamento e avaliação de modelos de classificação, além de uma aplicação interativa para estimar a probabilidade de desligamento de funcionários.

A proposta é explorar como informações relacionadas ao perfil profissional, remuneração, satisfação e ambiente de trabalho podem contribuir para a identificação de padrões associados à saída de colaboradores.

## Objetivos

- Investigar características dos funcionários associadas à rotatividade.
- Identificar padrões e possíveis relações entre variáveis profissionais e comportamentais.
- Analisar e tratar o desbalanceamento entre as classes.
- Comparar diferentes algoritmos de classificação.
- Otimizar hiperparâmetros e selecionar um modelo preditivo.
- Desenvolver uma aplicação interativa para realizar previsões.

## Base de dados

O projeto utiliza o dataset **IBM HR Analytics Employee Attrition & Performance**, disponibilizado no Kaggle.

**Fonte:** [IBM HR Analytics Employee Attrition & Performance — Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

A base original contém:

- 1.470 registros de funcionários.
- 35 variáveis.
- Informações demográficas e profissionais.
- Indicadores de satisfação e relacionamento.
- Informações sobre remuneração, experiência e desempenho.
- Variável-alvo `Attrition`, que indica se o funcionário deixou a empresa.

A variável-alvo apresenta desbalanceamento entre as classes, sendo aproximadamente 83,88% de registros classificados como `No` e 16,12% como `Yes`.

## Metodologia

O desenvolvimento foi organizado em etapas:

### 1. Análise exploratória dos dados (EDA)

Investigação das características da base, utilizando:

- Estatísticas descritivas.
- Distribuição das variáveis.
- Histogramas e boxplots.
- Matrizes de correlação.
- Análise comparativa entre funcionários que permaneceram e funcionários que saíram.

### 2. Preparação e tratamento dos dados

- Identificação de valores ausentes e duplicidades.
- Remoção de variáveis sem variabilidade.
- Exclusão de identificadores sem relevância preditiva.
- Separação das variáveis numéricas e categóricas.
- Conversão e otimização dos tipos de dados.
- Preparação dos dados para os algoritmos de Machine Learning.

### 3. Pré-processamento

Foram utilizadas técnicas de transformação de variáveis:

- `OneHotEncoder`: codificação de variáveis categóricas nominais.
- `OrdinalEncoder`: codificação de variáveis categóricas ordinais.
- Técnicas de escalonamento para adequação das variáveis numéricas.

### 4. Modelagem e comparação de algoritmos

Foram explorados diferentes algoritmos de classificação:

| Algoritmo | Finalidade |
|---|---|
| Dummy Classifier | Modelo de referência |
| Logistic Regression | Classificação linear |
| Decision Tree | Classificação baseada em árvores |
| LightGBM | Gradient Boosting |
| XGBoost | Gradient Boosting |
| SVM | Máquinas de vetores de suporte |
| KNN | Classificação por vizinhança |

### 5. Tratamento do desbalanceamento

Foi utilizado o **Random Under Sampling**, por meio da biblioteca `imbalanced-learn`, para reduzir a predominância da classe majoritária durante o treinamento.

O método foi integrado aos pipelines de modelagem, permitindo que o balanceamento fosse realizado dentro das etapas de treinamento e validação.

### 6. Validação e otimização

A avaliação dos modelos utilizou validação cruzada estratificada (`StratifiedKFold`) com cinco divisões.

Foram consideradas as seguintes métricas:

- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1-Score
- ROC AUC
- Average Precision

Também foi utilizado `GridSearchCV` para otimização dos hiperparâmetros, considerando Average Precision como métrica de seleção na otimização final da Regressão Logística.

### 7. Aplicação interativa

Após o processo de modelagem, o modelo selecionado foi exportado utilizando Joblib e integrado a uma aplicação desenvolvida com Streamlit.

A aplicação permite informar características de um funcionário, como:

- Perfil demográfico.
- Departamento e cargo.
- Remuneração.
- Experiência profissional.
- Horas extras.
- Satisfação no trabalho.
- Relacionamento com colegas.
- Indicadores de qualidade de vida profissional.

Com essas informações, a aplicação apresenta uma classificação estimada de attrition e sua respectiva probabilidade.

## Resultados da modelagem

Durante a otimização da Regressão Logística com Random Under Sampling, foram registrados os seguintes resultados na validação cruzada:

| Métrica | Resultado |
|---|---:|
| Average Precision | 0,6174 |
| Accuracy | 0,7456 |

Esses valores correspondem à etapa de seleção e otimização do modelo, não devendo ser interpretados como uma avaliação independente em dados nunca utilizados no treinamento.

## Tecnologias utilizadas

- **Python:** linguagem principal.
- **Pandas e NumPy:** manipulação e análise de dados.
- **Matplotlib e Seaborn:** visualização de dados.
- **Scikit-learn:** pré-processamento, modelagem e avaliação.
- **Imbalanced-learn:** tratamento de classes desbalanceadas.
- **LightGBM e XGBoost:** algoritmos de classificação.
- **Joblib:** serialização e carregamento do modelo.
- **Streamlit:** desenvolvimento da aplicação interativa.
- **Jupyter Notebook:** experimentação e documentação das análises.

## Estrutura do repositório

```text
ProjetoIBMattrition/
│
├── dados/
│   ├── employee_attrition.csv
│   └── employee_attrition.parquet
│
├── modelos/
│   └── logistic_regression_rus.joblib
│
├── notebooks/
│   ├── 01_jc_eda_parte_01.ipynb
│   ├── 02_jc_modelos_antesDoReajusteDoEmbalace.ipynb
│   ├── 02_jc_modelos_parte_01AposEmbalace.ipynb
│   └── 31_projeto_ibm_18_boxplots_comparacao_parte_2.ipynb
│
│   └── src/
│       ├── config.py
│       ├── auxiliares.py
│       ├── graficos.py
│       ├── models.py
│       └── models_rus.py
│
├── referencias/
│   ├── 01_sobre_a_base.md
│   └── 02_dicionario_de_dados.md
│
├── relatorios/
│   └── imagens/
│
├── home.py
├── ambiente.yml
├── requirements.txt
├── .env.exemplo
├── .gitignore
├── LICENSE
└── README.md
```

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/juan-Cesnik/ProjetoIBMattrition.git

cd ProjetoIBMattrition
```

### 2. Criar um ambiente virtual

Utilizando Python e venv:

```bash
python -m venv .venv
```

Ativar no Windows:

```bash
.venv\Scripts\activate
```

### 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 4. Executar a aplicação

```bash
streamlit run home.py
```

A aplicação será disponibilizada localmente pelo Streamlit, geralmente em:

```text
http://localhost:8501
```

**Observação:** a aplicação utiliza os arquivos Parquet e Joblib existentes no repositório. Para reproduzir a execução, mantenha a estrutura de diretórios e considere a compatibilidade das versões das bibliotecas utilizadas na serialização do modelo.

## Considerações finais

Este projeto representa uma aplicação prática de conceitos de Ciência de Dados e Machine Learning em um problema relacionado à gestão de pessoas.

Além da construção de modelos preditivos, o desenvolvimento envolveu análise exploratória, engenharia de atributos, tratamento de dados desbalanceados, comparação de algoritmos e disponibilização de uma interface para interação com o modelo.

Os resultados podem auxiliar na investigação de padrões relacionados à rotatividade, mas não devem ser utilizados isoladamente para decisões sobre funcionários. As previsões são estimativas estatísticas e não demonstram relações causais.

## Autor

**Juan Cesnik Ramin**

Estudante de Informática para Negócios | Fatec São José do Rio Preto

Interesses em Ciência de Dados, Machine Learning, Inteligência Artificial e análise de dados.

- GitHub: [juan-Cesnik](https://github.com/juan-Cesnik)
- Repositório: [ProjetoIBMattrition](https://github.com/juan-Cesnik/ProjetoIBMattrition)

---

*Projeto desenvolvido com foco no aprendizado e aplicação prática de técnicas de Análise de Dados e Machine Learning.*
