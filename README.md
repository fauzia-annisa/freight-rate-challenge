# Freight Rate Prediction Challenge

Predicts `posted_rate` for freight loads and produces the files required by the assessment.

## Approach
- **Model:** HistGradientBoostingRegressor predicting log(rate) with absolute-error loss (robust to outlier prices).
- **Cleaning:** negative weights -> absolute value; missing `weight` / `market_index` left empty and flagged; routes described by coordinates + distance so unseen routes work.
- **Validation:** time-based split (train Jan-Sep, test Oct), because the real test set (Nov-Dec) is in the future.
- **December chart:** `market_index` / `quote_signal` per day taken from the daily average in `validation.csv`; Lexington / Fort Wayne coordinates taken from the training data.

## How to run
1. Create a `data/` folder with: `train_test.csv`, `validation.csv`, `validation_predictions_template.csv`, `december_chart_inputs.csv` (provided by the assessment, not included here).
2. Open `Freight_Rate_Solution.ipynb` in Google Colab and Run all (upload the 5 files when asked: the 4 CSVs and `score.py`).
3. Outputs: `validation_predictions.csv`, completed `december_chart_inputs.csv`, `scorer_results/candidate_december.png`.

To run the scorer locally:

```bash
python -m pip install -r requirements.txt
python score.py --predictions validation_predictions.csv --december-predictions data/december_chart_inputs.csv
```

## Results (hold-out = October 2025)
| | MAE | MAPE |
|---|---|---|
| Baseline (median $/mile x distance) | $231.3 | 10.93% |
| Model | $123.5 | 5.42% |

## Files
- `Freight_Rate_Solution.ipynb` - full solution with outputs
- `validation_predictions.csv` - final predictions (12,000 rows)
- `candidate_december.png` - December chart from `score.py`
- `score.py`, `requirements.txt` - provided scorer and dependencies
