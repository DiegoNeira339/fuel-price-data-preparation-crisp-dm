# Global Fuel Prices — Data Preparation & Inferential Analysis

Academic data science project applying the data preparation phase of CRISP-DM to a global fuel price dataset from Kaggle. The goal is to prepare variables and investigate statistical relationships before predictive modeling.

## Methods documented in the project

- Region-grouped median imputation for missing inflation and GDP growth values.
- Interquartile range (IQR) analysis, retaining extreme fuel prices as potentially meaningful observations.
- Independent-samples t-test, ANOVA and chi-square tests to explore associations and group differences.
- StandardScaler for numerical feature scaling.
- Correlation and scatter plot analysis to explore relationships between crude oil and retail fuel prices.

## Reported findings

The original project documentation reports an ANOVA F statistic of 742.38 and a positive crude oil versus retail fuel price correlation of 0.72. Several p-values were displayed as 0.0000 after rounding.

These are reported results, not independently reproduced measurements. Small p-values indicate evidence against the relevant null hypotheses under their assumptions; they do not establish causality, guarantee predictive performance or imply that variables are free of noise.

## Repository structure

| Path | Contents |
| --- | --- |
| `Notebooks/Analisis_Petroleo_02.ipynb` | Analysis notebook |
| `docs/ML_02.pptx` | Academic presentation |

## Reproducing the analysis

Open the notebook in Jupyter or a compatible notebook environment. Obtain the original dataset from its source, review the notebook imports and data paths, install the required dependencies and run the cells in order.

A pinned environment and dataset retrieval instructions still need to be documented. The notebook has not been rerun as part of this documentation update.

## Next steps

- Document dataset provenance, version and license.
- Record dependency versions and data preparation assumptions.
- Fit preprocessing only on training data when moving to predictive modeling.
- Evaluate future models on held-out data and report appropriate uncertainty and metrics.

Academic project — Duoc UC, School of Informatics and Telecommunications.
