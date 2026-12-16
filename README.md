[Português](#análise-preditiva-de-experiências-subjetivas-sob-efeito-de-ayahuasca-através-de-eletroencefalografia-eeg) | [English](#predictive-analysis-of-subjective-experiences-under-the-effect-of-ayahuasca-via-electroencephalography-eeg)

---

# Análise Preditiva de Experiências Subjetivas sob Efeito de Ayahuasca através de Eletroencefalografia (EEG)

Este repositório contém o código-fonte das análises e os relatórios gerados (em HTML e PDF) para a investigação sobre a predição de aspectos subjetivos da experiência com ayahuasca a partir de medidas espectrais do EEG basal (+0h).

> **Nota sobre os dados:** Os arquivos de dados originais e processados não estão incluídos neste repositório por conterem informações identificáveis dos participantes do ensaio clínico (Silva-Costa et al., 2025).

## Resumo

O trabalho avalia se a potência relativa em quatro bandas de frequência (**delta**, **theta**, **alpha** e **beta**) distribuídas em nove regiões cerebrais, extraída exclusivamente antes da administração de ayahuasca, é capaz de predizer desfechos subjetivos mensurados pelos questionários **HRS**, **MEQ** e **ARSQ** ($n = 8$ a $10$ sujeitos).

1. **Verificação de Sanidade (Correlações):** Recálculo das correlações de Spearman reportadas no estudo original com correção de múltiplos testes via FDR (Benjamini-Hochberg). As correlações mantiveram a mesma direção do artigo original, porém com magnitudes menores e sem sobrevivência após a correção.
2. **Modelagem Preditiva:** Avaliação de **Regressão Linear** e **Random Forest** via validação cruzada *leave-one-out* (LOO-CV) em 28 alvos, comparando quatro abordagens de redução de dimensionalidade (**sem redução**, **VIF**, **PCA** e **UMAP**). Os resultados são de caráter exploratório, com destaque para o desempenho da Random Forest nos alvos *Happy* ($R^2 = 0{,}42$ com VIF; $0{,}16$ sem redução) e *Somatic Awareness* ($R^2 = 0{,}38$ sem redução; $0{,}24$ com PCA).

## Estrutura do Repositório

```text
├── data_cleaner.ipynb                                        # Limpeza, organização e pré-processamento das features de EEG e alvos psicométricos
├── data_analysis.ipynb                                       # Verificação de sanidade e correlações de Spearman com correção FDR
├── fig4A_hrs.png                                             # Figura referente às análises do HRS
├── fig4B_arsq.png                                            # Figura referente às análises do ARSQ
├── linear_analysis.ipynb                                     # Modelagem preditiva com Regressão Linear (LOO-CV e redução de dimensionalidade)
├── random_forest_analysis.ipynb                              # Modelagem preditiva com Random Forest (LOO-CV e redução de dimensionalidade)
├── Relatório — Análise de Modelos Lineares com LOO-CV.pdf    # Relatório em PDF da análise com modelos lineares
├── Relatório — Análise de Modelos Random Forest com LOO-CV.pdf # Relatório em PDF da análise com Random Forest
├── relatorio_analise_linear.html                             # Relatório HTML gerado para a análise linear
├── relatorio_analise_random_forest.html                      # Relatório HTML gerado para a análise com Random Forest
└── README.md                                                 # Documentação do repositório
```

## Tecnologias Utilizadas

* **Linguagem:** Python
* **Manipulação de Dados e Estatística:** Pandas, NumPy, SciPy, Statsmodels
* **Aprendizado de Máquina e Redução de Dimensionalidade:** Scikit-learn, UMAP-learn
* **Visualização e Relatórios:** Matplotlib, Jupyter Notebooks, HTML / PDF

---

# Predictive Analysis of Subjective Experiences Under the Effect of Ayahuasca via Electroencephalography (EEG)

This repository contains the analysis source code and generated reports (in HTML and PDF) investigating the prediction of subjective ayahuasca experience dimensions from baseline (+0h) electroencephalography (EEG) spectral measures.

> **Data Note:** Raw and processed dataset files are excluded from this repository because they contain identifiable participant data from the clinical trial reported by Silva-Costa et al. (2025).

## Overview

This study evaluates whether relative power across four frequency bands (**delta**, **theta**, **alpha**, and **beta**) over nine brain regions, extracted exclusively prior to ayahuasca administration (+0h), predicts subjective outcomes measured by standardized questionnaires (**HRS**, **MEQ**, and **ARSQ**, with $n = 8$ to $10$ participants).

1. **Sanity Check (Correlations):** Recalculation of Spearman correlations reported in the reference study with false discovery rate (FDR, Benjamini-Hochberg) multiple-testing correction. Correlations preserved the same sign as the original article, with smaller magnitudes across all compared pairs and none surviving FDR correction.
2. **Predictive Modeling:** Evaluation of **Linear Regression** and **Random Forest** using leave-one-out cross-validation (LOO-CV) across 28 targets, comparing four dimensionality reduction strategies (**no reduction**, **VIF**, **PCA**, and **UMAP**). Findings are exploratory; the highest scores came from Random Forest on *Happy* ($R^2 = 0.42$ with VIF; $0.16$ with no reduction) and *Somatic Awareness* ($R^2 = 0.38$ with no reduction; $0.24$ with PCA).

## Repository Structure

```text
├── data_cleaner.ipynb                                        # Cleaning, organization, and preprocessing of EEG features and psychometric targets
├── data_analysis.ipynb                                       # Sanity check and Spearman correlations with FDR correction
├── fig4A_hrs.png                                             # Figure for HRS analyses
├── fig4B_arsq.png                                            # Figure for ARSQ analyses
├── linear_analysis.ipynb                                     # Predictive modeling with Linear Regression (LOO-CV and dimensionality reduction)
├── random_forest_analysis.ipynb                              # Predictive modeling with Random Forest (LOO-CV and dimensionality reduction)
├── Relatório — Análise de Modelos Lineares com LOO-CV.pdf    # PDF report for linear model analysis
├── Relatório — Análise de Modelos Random Forest com LOO-CV.pdf # PDF report for Random Forest analysis
├── relatorio_analise_linear.html                             # Generated HTML report for linear analysis
├── relatorio_analise_random_forest.html                      # Generated HTML report for Random Forest analysis
└── README.md                                                 # Repository documentation
```

## Tech Stack

* **Language:** Python
* **Data Manipulation & Statistics:** Pandas, NumPy, SciPy, Statsmodels
* **Machine Learning & Dimensionality Reduction:** Scikit-learn, UMAP-learn
* **Visualization & Reporting:** Matplotlib, Jupyter Notebooks, HTML / PDF
