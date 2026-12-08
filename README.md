# Inspeção de Superfícies Metálicas por Processamento de Imagens

## Sobre o projeto

Este projeto tem como objetivo desenvolver um pipeline de Processamento Digital de Imagens (PDI) para análise e classificação de defeitos em superfícies metálicas de aço.

A inspeção de superfícies metálicas é uma etapa importante no controle de qualidade industrial, pois permite identificar irregularidades que podem comprometer as propriedades e a utilização dos materiais. Nesse contexto, técnicas de processamento de imagens possibilitam analisar características visuais e estruturais dos defeitos, contribuindo para a automatização desse processo.

O projeto utiliza o **NEU Surface Defect Database**, um conjunto de 1.800 imagens em escala de cinza, distribuídas em seis classes de defeitos.

São investigadas técnicas clássicas de processamento de imagens nos domínios espacial e da frequência, análise estatística, segmentação, detecção de bordas e operações morfológicas.

A partir dessas operações, são extraídos descritores numéricos de intensidade, textura, bordas, morfologia e frequência, que são utilizados em experimentos de aprendizado de máquina para classificação dos defeitos.

Também são realizadas análises de redução de dimensionalidade, agrupamento não supervisionado e comparações entre diferentes configurações de pré-processamento, buscando avaliar a capacidade das características extraídas em representar e distinguir as classes de defeitos.

## Dataset

O projeto utiliza o **NEU Surface Defect Database**, desenvolvido para pesquisas relacionadas à detecção e classificação de defeitos em superfícies de aço.

O conjunto possui as seguintes características:

- **1.800 imagens**;
- **6 classes de defeitos**;
- **300 imagens por classe**;
- **Resolução de 200 × 200 pixels**;
- Imagens em escala de cinza.

### Classes de defeitos

| Classe | Sigla | Descrição |
|---|---|---|
| Crazing | Cr | Microfissuras na superfície. |
| Inclusion | In | Inclusões de materiais não metálicos. |
| Patches | Pa | Manchas e alterações irregulares na superfície. |
| Pitted Surface | PS | Pequenas cavidades na superfície. |
| Rolled-in Scale | RS | Irregularidades causadas por carepas laminadas. |
| Scratches | Sc | Riscos e arranhões superficiais. |

### Links do dataset

- [NEU Surface Defect Database — Kaggle](https://www.kaggle.com/datasets/kaustubhdikshit/neu-surface-defect-database)
- [Página de referência do dataset](https://faculty.neu.edu.cn/songkc/en/zdylm/263265/)

## Organização do dataset

O notebook realiza a leitura das imagens diretamente da estrutura de diretórios `NEU-DET`:

```text
NEU-DET/
├── train/
│   ├── images/
│   │   ├── crazing/
│   │   ├── inclusion/
│   │   ├── patches/
│   │   ├── pitted_surface/
│   │   ├── rolled-in_scale/
│   │   └── scratches/
│   └── annotations/
└── validation/
    ├── images/
    │   └── <subpastas das seis classes>
    └── annotations/
```

A divisão utilizada nos experimentos é:

- **Treinamento:** 1.440 imagens (240 por classe).
- **Teste:** 360 imagens (60 por classe).

É utilizada a divisão disponibilizada pelo dataset, mantendo o conjunto de teste separado durante o treinamento e a seleção dos modelos.

As anotações XML não são utilizadas nos experimentos.

## Pipeline de processamento

O desenvolvimento está organizado em etapas que permitem investigar diferentes propriedades das imagens e avaliar a contribuição das técnicas para a representação dos defeitos.

### 1. Análise estatística e de intensidade

São implementados histogramas de intensidade e descritores estatísticos para analisar a distribuição dos níveis de cinza:

- Média, variância e desvio padrão;
- Assimetria e curtose;
- Energia do histograma;
- Entropia de Shannon.

### 2. Transformações no domínio espacial

São aplicadas operações para modificar as intensidades e melhorar as características visuais das imagens:

- Alargamento de contraste;
- Correção Gamma;
- Equalização de histograma;
- Filtros da média, Gaussiano e mediana.

As operações de filtragem são implementadas utilizando convolução espacial 2D.

### 3. Transformações no domínio da frequência

É implementada a Transformada Discreta do Cosseno (DCT) 2D para analisar a distribuição das informações visuais nas diferentes frequências.

Também são investigadas:

- Filtragem passa-baixa e passa-alta;
- Quantização dos coeficientes DCT;
- Compressão e reconstrução das imagens;
- Avaliação por MSE, PSNR, esparsidade e entropia.

### 4. Segmentação e detecção de bordas

São implementadas técnicas para identificar regiões de interesse e transições de intensidade:

- Limiarização global;
- Limiarização automática pelo método de Otsu;
- Operadores de Sobel, Prewitt e Laplaciano.

### 5. Operações morfológicas

São aplicadas operações sobre imagens binárias para analisar e modificar regiões segmentadas:

- Erosão e dilatação;
- Abertura e fechamento;
- Gradiente morfológico.

Também são utilizados diferentes elementos estruturantes, como quadrado, cruz e disco.

### 6. Extração de características

Cada imagem é representada por um vetor de **24 descritores numéricos**, organizados em cinco grupos:

| Grupo | Quantidade | Características |
|---|---:|---|
| Estatísticas de intensidade | 7 | Média, desvio padrão, variância, assimetria, curtose, energia e entropia. |
| Bordas e orientação | 7 | Magnitude média, desvio padrão do gradiente, densidade de bordas e distribuição das orientações. |
| Segmentação e morfologia | 4 | Limiar de Otsu, área relativa, densidade de contorno e razão contorno/área. |
| Textura GLCM | 3 | Contraste, homogeneidade e energia. |
| Frequência DCT | 3 | Energia espectral nas bandas de baixa, média e alta frequência. |

A extração é realizada em duas configurações:

- **Sem pré-processamento:** utilização das imagens originais.
- **Com pré-processamento:** suavização Gaussiana e alargamento de contraste antes da extração.

### 7. Análise do espaço de características

Os descritores extraídos são analisados por meio de:

- PCA 2D, para visualização da distribuição das classes;
- Padronização das características;
- Assinaturas médias dos descritores por classe, utilizando mapas de calor.

### 8. Aprendizado de máquina e avaliação

São avaliados quatro classificadores supervisionados:

- **KNN:** classificação baseada nos vizinhos mais próximos.
- **SVM:** máquinas de vetores de suporte.
- **Random Forest:** conjunto de árvores de decisão.
- **Regressão Logística:** classificação baseada em modelos probabilísticos.

A seleção dos hiperparâmetros é realizada utilizando GridSearchCV, com validação cruzada estratificada repetida de cinco divisões e três repetições.

Também é aplicado o algoritmo **K-Means**, com seis agrupamentos, para investigar a organização das imagens sem utilizar seus rótulos durante o treinamento.

A avaliação considera:

- Acurácia;
- Precisão, Recall e F1-score;
- Matrizes de confusão;
- Intervalo de confiança de 95% para a acurácia;
- Silhouette Score e Adjusted Rand Index (ARI) para análise dos agrupamentos.

Por fim, é realizada uma comparação entre os resultados obtidos com e sem pré-processamento, permitindo investigar sua influência no desempenho dos classificadores.

## Tecnologias utilizadas

O projeto foi desenvolvido em Python, utilizando as seguintes bibliotecas:

- **NumPy:** operações numéricas e manipulação de arrays.
- **OpenCV:** leitura e manipulação de imagens.
- **Pandas:** organização e análise dos dados.
- **Matplotlib:** visualização de imagens e gráficos.
- **Seaborn:** visualização estatística.
- **Scikit-learn:** pré-processamento, redução de dimensionalidade e aprendizado de máquina.
- **tqdm:** acompanhamento do processamento das imagens.
- **Jupyter Notebook:** desenvolvimento e documentação dos experimentos.

## Estrutura do projeto

```text
Trabalho-Final-Processamento-de-Imagem/
│
├── NEU-DET/                         # Dataset
│   ├── train/
│   │   └── images/                  # Imagens de treinamento
│   └── validation/
│       └── images/                  # Imagens de teste
│
├── pipeline.ipynb                   # Notebook principal
├── features_neu_dataset.csv         # Características extraídas
├── requirements.txt                 # Dependências do projeto
└── README.md                        # Documentação
```

## Instruções de execução

### Pré-requisitos

- Python 3.10 ou superior.
- Dataset NEU Surface Defect Database.
- Git (opcional).

### 1. Clonar o repositório

```bash
git clone <URL_DO_REPOSITORIO>
cd Trabalho-Final-Processamento-de-Imagem
```

### 2. Criar e ativar o ambiente virtual

No Windows (PowerShell):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

No Linux/macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 4. Executar o notebook

```bash
jupyter notebook pipeline.ipynb
```

O notebook também pode ser aberto diretamente pelo Visual Studio Code, utilizando a extensão Jupyter.

## Resultados

Os resultados dos experimentos são apresentados no notebook, incluindo:

- Visualizações das imagens originais e processadas;
- Comparações entre histogramas e estatísticas de intensidade;
- Resultados de segmentação, detecção de bordas e operações morfológicas;
- Análises no domínio da frequência e compressão;
- Distribuição das classes no espaço de características utilizando PCA;
- Comparação do desempenho dos classificadores;
- Matrizes de confusão e análise da importância dos descritores;
- Comparação entre os pipelines com e sem pré-processamento.

## Autores

- Aristóteles Feitosa Leal
- Gabriel Brasil Melo de Oliveira
- Ismael Sousa de Castro Fonteles
- Paulo Matheus Barroso de Vasconcelos
- Victor Manoel Magalhães Timbó