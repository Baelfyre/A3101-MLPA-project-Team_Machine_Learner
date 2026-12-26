# FinMark Machine Learning and Predictive Analytics

MO-IT134 | Mapúa Malayan Digital College

## Current task

Work through FinMark data preprocessing, candidate feature engineering and exploratory data analysis (EDA) in sequence. The notebook profiles the raw files, documents recovery rules and date assumptions, checks numerical estimates, and exports candidate tables for EDA. The complete Milestone 1 guidelines are pending. Target selection and model development remain open.

## Files

- `preprocessing.ipynb` contains the Colab workflow.
- `data/raw/` contains the original customer, product and transaction CSVs. Keep them unchanged.

## Processed exports

Running the notebook writes the following cleaned tables and audit to `data/processed/`.

- `customers_preprocessed.csv` and `products_preprocessed.csv` contain the prepared reference tables.
- `transactions_preprocessed.csv` contains the prepared transactions. The `*_eda` columns include eligible PCA estimates, with a matching `*_eda_source` column identifying their origin. The main numeric columns retain observed and rule-recovered values.
- `preprocessing_audit.csv` records the recovery methods and labeled estimates by source row position.

## Feature exports

The notebook writes `data/features/milestone1_purchase_features.csv` separately. It contains candidate company snapshots and historical features for EDA, with no finalized purchase target. The notebook lists candidate inputs and review fields.

Section 20 contains the Milestone 1 EDA guide questions and suggested evidence. The questions are planning aids. EDA findings and model decisions remain open.

Historical windows and snapshot dates are exploratory choices. Missing company links and unverified coverage prevent a zero count from proving a non-purchase. No outcome window has been selected.

The notebook includes a decision tree and explains each recovery method. Missing IDs, unsupported profits and ambiguous dates remain flagged. Currency is unspecified. PCA estimates are exploratory and may differ from the true values. Review date assumptions and estimate sources before using the exports. Fit any future modeling imputation on training data alone.

For local execution, set `FINMARK_OUTPUT_DIR` to override the cleaned-data directory. Feature exports default to its sibling `features/` directory. Set `FINMARK_FEATURE_DIR` to override that location. In Colab, download or copy the exports to persistent storage after running the notebook.

Open the notebook in Google Colab from the repository. It reads the CSVs from `main`. For a local run, set `FINMARK_RAW_BASE` to the directory containing the CSVs. The notebook uses pandas, NumPy, Matplotlib and IPython.

## Source records

The files were retrieved as UTF-8 text from the FinMark course dataset folder in Google Drive. These SHA-256 hashes identify the committed versions.

| File | Drive file ID | SHA-256 |
| --- | --- | --- |
| `customers_data.csv` | `1ni-oKhUulky6MTqCYUm62xLJA1p9GLl3` | `a3d872d2068fa6d9df674f1df50a97cd548c7f67f0bb27a4970a954337888bee` |
| `products_data.csv` | `1MUYeBJ13lYBM4PatueKiMY2gKQc6yDoz` | `7a35034c5ec8f268e7c0cdc958d5f0706fd7cdb240ffbb3a305f553697271e97` |
| `transactions_data.csv` | `1wwIUo5fH8HMimqhhqw4MzhwY-hzmrwNT` | `e53e7484c9c458221c483d7e7e0300312ac7e9f2d5571aac19b2bb2344913a2d` |

## Later work

Next, examine candidate features through EDA and review the data limitations. Obtain the complete Milestone 1 guidelines before confirming the target, eligible records, model and evaluation approach. Milestone 2 forecasting and the final presentation are outside the current scope.

This repository is public. Review permission before publishing additional data.
