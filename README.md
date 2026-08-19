# Deep Generative Modeling for AI-Guided Inverse Design of Perovskite Photovoltaic Devices

Code and generated candidates accompanying the article of the same title, accepted for publication in *Frontiers in Artificial Intelligence*.

## Contents

- `inverse-design-of-photovoltaic-double-perovskites.ipynb` — single reproducible notebook covering the full pipeline: feature engineering, leakage-controlled 5-fold cross-validation, statistical testing (Wilcoxon / paired-t with effect sizes), SHAP explainability, cVAE + classifier-free-guidance training, and all robustness and sensitivity experiments. Executed end-to-end on Kaggle; outputs are preserved. Random seeds are fixed in the notebook.
- `generated_candidates_for_resimulation.csv` — top-100 generated device candidates decoded to simulator-ready physical units (SI), suitable for drift-diffusion re-simulation (e.g. SIMsalabim).

## Data

Kaggle DRP perovskite solar-cell dataset:
https://www.kaggle.com/datasets/mirzayasirabdullah07/drp-for-perovskite-solar-cells-dataset

The dataset derives from the drift-diffusion study of Le Corre et al., *Identification of the
dominant recombination process for perovskite solar cells based on machine learning*,
Cell Reports Physical Science 2:100346 (2021), doi:10.1016/j.xcrp.2021.100346.

## Key results (leakage-free protocol)

XGBoost surrogate R² = 0.8661 ± 0.0020 (5-fold). Inverse-design hit-rates at w* = 1.5: 73.7% (90th percentile), 12.6% (99th), 3.4% (Ultra), corresponding to lifts of 8.9×, 25.2×, and ≥34× over random sampling.

## Reproducing

Attach the Kaggle dataset above and run the notebook top to bottom (Kaggle GPU environment or local Jupyter with standard scientific Python + PyTorch + XGBoost + SHAP).

## Citation

> Khan, P. A., Sultan, M. T., Islam, M. M., Hossain, M. E., and Rahman, S. Deep generative
> modeling for AI-guided inverse design of perovskite photovoltaic devices.
> *Front. Artif. Intell.* doi: 10.3389/frai.2026.1882410

Volume and page numbers will be added once the article is published.

## License

MIT — see `LICENSE`.
