# 2147334 ML&DL Project: PM2.5 Prediction

## Goal and Progress
| Goal  | Progress |
| ------------- |:-------------:|
| Get raw data from the internet with some data processing | Obtained the data from openAQ and open-meteo and merged |
| Random Forest| Implemented and tuned |
| MLP| Implemented and tuned |
| LSTM| Implemented and tuned |

## Current experiment leaderboard
| Model  | VAL MAE | VAL RMSE | VAL R² |
| ------------- | ------------- | ------------- |:-------------:|
| Persistence | 4.3737 | 6.2416 | 0.8117 |
| Default RF | 4.4088 | 6.6785 | 0.7844 |
| Tuned RF |  |  |  |
| Residual RF | 3.8860 | 5.5010 | 0.8537 |
| Weighted Residual RF |  |  |  |
| Tuned Residual RF |  |  |  |
| Tuned Weighted Residual RF | 3.7519 | 5.2872 | 0.8649 |
| Default MLP | 4.4974 | 6.2590 | 0.8106 |
| Tuned MLP | 4.1406 | 5.3390 | 0.8622 |
| Residual MLP | 3.5507 | 4.8514 | 0.8862 |
| LSTM: Default | 5.2806 | 7.5727 | 0.7228 |
| LSTM: Tuned | 3.7214 | 5.2431 | 0.8671 |
| LSTM: Residual | 3.4550 | 4.7345 | 0.8917 |

