# FinMark Machine Learning and Predictive Analytics

MO-IT134 | Mapúa Malayan Digital College

## Current task

Prepare the FinMark data for Milestone 1, a model estimating purchase likelihood. The notebook loads the raw files, profiles issues and tests identifier recovery. Date cleaning, financial reconciliation and feature engineering remain in progress.

## Files

- `preprocessing.ipynb` contains the Colab workflow.
- `data/raw/` contains the original customer, product and transaction CSVs. Keep them unchanged.

Open the notebook in Google Colab from the repository. It reads the CSVs from `main`. For a local run, set `FINMARK_RAW_BASE` to the directory containing the CSVs. The notebook uses pandas, NumPy, Matplotlib and IPython.

## Source records

The files were retrieved as UTF-8 text from the FinMark course dataset folder in Google Drive. These SHA-256 hashes identify the committed versions.

| File | Drive file ID | SHA-256 |
| --- | --- | --- |
| `customers_data.csv` | `1ni-oKhUulky6MTqCYUm62xLJA1p9GLl3` | `a3d872d2068fa6d9df674f1df50a97cd548c7f67f0bb27a4970a954337888bee` |
| `products_data.csv` | `1MUYeBJ13lYBM4PatueKiMY2gKQc6yDoz` | `7a35034c5ec8f268e7c0cdc958d5f0706fd7cdb240ffbb3a305f553697271e97` |
| `transactions_data.csv` | `1wwIUo5fH8HMimqhhqw4MzhwY-hzmrwNT` | `e53e7484c9c458221c483d7e7e0300312ac7e9f2d5571aac19b2bb2344913a2d` |

## Later work

After preprocessing, develop and evaluate the Milestone 1 purchase model. Milestone 2 will forecast six months of sales using historical data. The final presentation will explain the methods, findings and limitations. Add files for these stages when work begins.

This repository is public. Review permission before publishing additional data.
