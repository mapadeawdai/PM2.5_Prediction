# 2147334 ML&DL Project: PM2.5 Prediction

## Goal and Progress
| Goal  | Progress |
| ------------- |:-------------:|
| Get raw data from the internet with some data processing | Obtained the data from openAQ and open-meteo and merged |
| Random Forest| Implemented and tuned |
| MLP| Implemented and tuned |
| LSTM| Implemented and tuned |

## Current experiment leaderboard

Scores come from the saved evaluations in [main.ipynb](main.ipynb). MAE and RMSE are in µg/m³.

### 2026 held-out test

All four models were scored on the same 270 eligible dates from January 1 to October 31, 2026.

| Model | Test MAE | Test RMSE | Test R² | Scored days |
| --- | ---: | ---: | ---: | ---: |
| LSTM V3 (three seeds) | 2.6391 | 3.5524 | 0.8595 | 270 |
| Weighted residual Random Forest | 2.6750 | 3.7768 | 0.8412 | 270 |
| Weighted residual MLP | 2.9756 | 4.1018 | 0.8127 | 270 |
| Persistence | 3.2063 | 4.5726 | 0.7673 | 270 |

### 2025 validation

Validation used 224 eligible dates. LSTM V2 and V3 scores use predictions averaged across three seeds.

| Model | Validation MAE | Validation RMSE | Validation R² |
| --- | ---: | ---: | ---: |
| Persistence | 4.3737 | 6.2417 | 0.8117 |
| Default Random Forest | 4.4088 | 6.6785 | 0.7844 |
| Depth-tuned Random Forest | 4.3900 | 6.5993 | 0.7895 |
| Fully tuned Random Forest | 4.2801 | 6.2238 | 0.8128 |
| Residual Random Forest | 3.8860 | 5.5010 | 0.8537 |
| Weighted residual Random Forest (before tuning) | 3.8885 | 5.4713 | 0.8553 |
| Tuned residual Random Forest | 3.7519 | 5.2872 | 0.8649 |
| Weighted residual Random Forest | 3.7586 | 5.2825 | 0.8651 |
| Default MLP | 4.4974 | 6.2590 | 0.8106 |
| Tuned MLP | 4.1406 | 5.3390 | 0.8622 |
| Residual MLP | 3.5507 | 4.8514 | 0.8862 |
| Weighted residual MLP | 3.4110 | 4.7020 | 0.8931 |
| LSTM V1 (default) | 5.2806 | 7.5727 | 0.7228 |
| LSTM V2 (three seeds) | 3.5350 | 4.7365 | 0.8916 |
| LSTM V3 (three seeds) | 3.4012 | 4.6929 | 0.8935 |
