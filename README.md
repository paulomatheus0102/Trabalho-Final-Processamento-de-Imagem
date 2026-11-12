# Inspeção de Superfícies Metálicas por Processamento de Imagens

## Descrição do problema

A inspeção de superfícies metálicas é uma atividade importante na indústria, pois permite identificar defeitos que podem comprometer a qualidade e a utilização de produtos fabricados. A inspeção manual pode ser demorada e estar sujeita a variações na análise realizada por diferentes operadores.

Este projeto tem como objetivo desenvolver um sistema de análise e classificação automática de defeitos presentes em superfícies de aço utilizando técnicas de Processamento Digital de Imagens.

Para isso, será utilizado o **NEU Surface Defect Database**, um conjunto de imagens de superfícies de aço contendo seis diferentes tipos de defeitos: **Crazing, Inclusion, Patches, Pitted Surface, Rolled-in Scale e Scratches**.

O projeto busca investigar a capacidade de técnicas de processamento de imagens e extração de características em representar as diferenças entre os tipos de defeitos. As imagens serão submetidas a etapas de pré-processamento, transformação, análise estatística, segmentação, detecção de bordas e operações morfológicas. Posteriormente, características extraídas das imagens poderão ser utilizadas em técnicas de aprendizado de máquina para classificação dos defeitos.

O pipeline desenvolvido também permitirá comparar os resultados obtidos com diferentes etapas de processamento, buscando identificar quais técnicas contribuem para uma melhor distinção entre as classes de defeitos.

## Dataset

O projeto utiliza o **NEU Surface Defect Database**, desenvolvido para pesquisas relacionadas à detecção e classificação de defeitos em superfícies de aço.

O conjunto possui **1.800 imagens**, distribuídas igualmente entre seis classes de defeitos, com **300 imagens por classe**.

As classes utilizadas são:

* **Crazing (Cr)**
* **Inclusion (In)**
* **Patches (Pa)**
* **Pitted Surface (PS)**
* **Rolled-in Scale (RS)**
* **Scratches (Sc)**

As imagens possuem resolução de **200 × 200 pixels** e são disponibilizadas em escala de cinza.

### Link para o dataset

**NEU Surface Defect Database — Kaggle:**

https://www.kaggle.com/datasets/kaustubhdikshit/neu-surface-defect-database

**Página de referência do dataset:**

https://faculty.neu.edu.cn/songkc/en/zdylm/263265/

## Organização do dataset

As imagens utilizadas no projeto devem ser organizadas de acordo com suas respectivas classes:

```text
dataset/
│
├── crazing/
├── inclusion/
├── patches/
├── pitted_surface/
├── rolled_in_scale/
└── scratches/
```

Cada pasta contém as imagens pertencentes à respectiva classe de defeito.

## Objetivo do projeto

O objetivo principal é avaliar a utilização de técnicas clássicas de Processamento Digital de Imagens para a análise e classificação de defeitos em superfícies metálicas.

Entre as técnicas investigadas estão:

* análise de histogramas;
* estatísticas de intensidade;
* entropia;
* filtros espaciais;
* transformação de contraste;
* segmentação por limiarização;
* detecção de bordas;
* operações morfológicas;
* extração de características;
* classificação utilizando técnicas de aprendizado de máquina.

Os resultados serão avaliados por meio de análises **visuais e quantitativas**, permitindo verificar o comportamento das diferentes técnicas aplicadas às imagens do dataset.


## Estrutura do Projeto

```text
Trabalho-Final-Processamento-de-Imagem/
│
├── dataset/                              # Diretório para as imagens do NEU Surface Defect Database
│   ├── crazing/                          # Classe Cr (300 imagens)
│   ├── inclusion/                        # Classe In (300 imagens)
│   ├── patches/                          # Classe Pa (300 imagens)
│   ├── pitted_surface/                   # Classe PS (300 imagens)
│   ├── rolled_in_scale/                  # Classe RS (300 imagens)
│   └── scratches/                        # Classe Sc (300 imagens)
│
├── pipeline_inspecao_metalica.ipynb      # Notebook principal com todas as implementações manuais e ML
├── requirements.txt                      # Dependências do projeto
└── README.md                             # Documentação do projeto
```

## Instruções de Execução

### 1. Criar e ativar o ambiente virtual (`venv`)

No terminal (PowerShell no Windows), dentro da pasta raiz do projeto:

```powershell
# Criar o ambiente virtual
python -m venv venv

# Ativar o ambiente virtual (Windows PowerShell)
.\venv\Scripts\Activate.ps1

# Caso esteja no Linux/macOS:
# source venv/bin/activate
```

### 2. Instalar as dependências

Com o ambiente virtual ativo, instale os pacotes listados no `requirements.txt`:

```powershell
pip install -r requirements.txt
```

### 3. Preparar o Dataset

1. Baixe o **NEU Surface Defect Database** pelo [link do Kaggle](https://www.kaggle.com/datasets/kaustubhdikshit/neu-surface-defect-database).
2. Coloque as imagens de cada classe dentro das respectivas subpastas em `dataset/` (`crazing`, `inclusion`, `patches`, `pitted_surface`, `rolled_in_scale`, `scratches`).
   * *Dica:* O notebook possui uma função utilitária (`organizar_dataset_neu`) que organiza automaticamente os arquivos caso você extraia o `.zip` do Kaggle em uma pasta temporária, além de contar com um gerador sintético de fallback para testar todas as células imediatamente mesmo antes do download.

### 4. Executar o Jupyter Notebook

Abra o arquivo `pipeline_inspecao_metalica.ipynb` no VS Code / Antigravity (selecionando o kernel Python da pasta `venv`) ou inicie o servidor Jupyter:

```powershell
jupyter notebook pipeline_inspecao_metalica.ipynb
```
