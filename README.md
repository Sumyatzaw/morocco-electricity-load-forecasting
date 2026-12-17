# Day-Ahead Electricity Load Forecasting for Moroccan Cities

**Author:** Su Myat Zaw

A deep learning pipeline on tabular data in Keras/TensorFlow, comparing a multilayer perceptron (MLP), a 1D convolutional network (CNN), and a GRU for day-ahead electricity load forecasting.

## Business problem

An electricity distributor must plan supply and grid capacity before demand occurs. Under-forecasting risks overload and expensive last-minute purchases; over-forecasting wastes money. A reliable forecast one day ahead supports purchasing, maintenance scheduling, and early warning of peaks.

## Approach

- **Data:** Electricity load for four Moroccan cities (Laayoune, Boujdour, Foum eloued, Marrakech), each with several zones, recorded from September 2022 to May 2024.
- **Task:** Supervised regression — predict a city's total load for one hour, 24 hours ahead, using only information available a day earlier.
- **Models:** MLP, 1D CNN, and GRU neural networks, compared honestly against naive rules ("same hour yesterday", "same hour last week"), ridge regression, and gradient boosting.
- **Evaluation:** Time-ordered splits with no future information in the inputs. Primary metric is nMAE (mean absolute error as % of the city's average load), with nRMSE, MAPE, and bias.

## Key results

- Neural network test nMAE: **8.94%** of average load (nRMSE 11.80%, bias +0.04%)
- Minimum bar, "same hour last week" (12.16%): **met**
- Strongest baseline, ridge regression (7.85%): the network did **not** beat it on this test period, so the notebook concludes ridge regression is the better deployment choice here — more accurate, faster to train, and easier to explain
- Easiest city: Laayoune (4.31% nMAE). Hardest: Foum eloued (14.00%)
- Most informative inputs: lag-24 load, weekly mean, same-hour-last-week, and daily mean

## Limitations

No weather data, under two years of history, undocumented units and meter definitions, and point forecasts only with no uncertainty range. The notebook discusses these and recommends adding temperature/wind forecasts and a holiday calendar, plus a shadow pilot before deployment.

## Files

| File | Description |
|---|---|
| [morocco-electricity-load-forecasting.html](morocco-electricity-load-forecasting.html) | Full executed notebook export |

GitHub shows HTML files as code, so use the rendered view to read the notebook as a web page:

**[View the rendered notebook](https://htmlpreview.github.io/?https://github.com/Sumyatzaw/morocco-electricity-load-forecasting/blob/main/morocco-electricity-load-forecasting.html)**
