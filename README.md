# FinMark Machine Learning and Predictive Analytics

MO-IT134 | Mapúa Malayan Digital College

## Objectives
- Milestone 1: Predict customer purchase likelihood.
- Milestone 2: Forecast six months of sales and prepare visualizations.
- Terminal assessment: Consolidate the project presentation and supporting outputs.

## Repository layout
- `data/raw/` holds the original FinMark CSV files. Keep them unchanged.
- `Milestone_1/preprocessing/` holds the Colab notebook and purpose-specific cleaned data, engineered features and audit outputs.
- `Milestone_1/predictive_model/` holds the customer purchase model notebook.
- `Milestone_2/preprocessing/` holds separate forecasting data preparation and audit outputs.
- `Milestone_2/forecasting_model/` and `Milestone_2/visualizations/` hold forecasting work and figures.
- `notebooks/` retains shared exploratory analysis and evaluation notebooks.
- `reports/` and `presentation/` hold project documentation and presentation materials.

## Workflow
1. Place the original authorized CSVs in `data/raw/`.
2. Run preprocessing in Google Colab, preserving source data and recording corrections.
3. Select and engineer features for each milestone independently.
4. Train and evaluate the purchase model using a leakage-safe split.
5. Prepare and evaluate the sales forecast using chronological validation.

## Data handling
The three authorized FinMark source CSVs are tracked in `data/raw/` for Colab access. The repository is public, so review permission before adding other data. Cleaned data, engineered data and model artifacts are ignored by Git by default. The Milestone 1 preprocessing notebook contains the initial inspection and ID recovery workflow. Other placeholder notebooks require implementation.
