---
title: Amazon Forecast
type: service
tags: [machine_learning_101, forecast, machine-learning]
updated: 2026-12-03
---

# Amazon Forecast

Amazon Forecast provides **forecasting for time-series data**. Not weather forecasting: predicting future values of anything you have measured over time. It is a back-end service used inside a business process or application. It is one of the AI services described in [AWS Machine Learning Services](../concepts/machine-learning-services.md).

> [!warning] Gotcha
> Forecast has been **closed to new customers since 2024-07-29**. Existing customers can keep using it; AWS continues security, availability, and performance work but plans no new features. AWS points new forecasting work to **SageMaker Canvas** ([AWS: What is Amazon Forecast](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html), checked 2026-12-03). Forecast is not on the current SAA-C03 in-scope list.

## Use cases

Any time-series data where you have a lot of history: retail demand, supply chain, staffing levels, energy requirements, server capacity, and web traffic.

## How it works

1. **Import historical data.** At its simplest, which item sold and when. This alone shows how an item's popularity trends over time.
2. **Import related data.** Extra context that influences the history, such as promotions running at the time, or the weather.
3. Forecast learns **what's normal** for the time period.
4. It produces two outputs:
   - The **forecast**: the expected future demand or requirement.
   - **Forecast explainability**: the reasons behind changes in the forecast. In the lesson's example, weather drives retail demand; heavy rain can raise demand for certain clothing.

You can use the web console, which shows past data, the forecast, and its explainability as visualisations, or the CLI, APIs, and Python SDK.

## Further reading

- [Transition your Forecast usage to SageMaker Canvas](https://aws.amazon.com/blogs/machine-learning/transition-your-amazon-forecast-usage-to-amazon-sagemaker-canvas/) — AWS's migration guide and the differences between the two
- [SageMaker Canvas time-series forecasting](https://docs.aws.amazon.com/sagemaker/latest/dg/canvas-time-series.html) — the recommended replacement
- [How Amazon Forecast works](https://docs.aws.amazon.com/forecast/latest/dg/how-it-works.html) — datasets, predictors, and forecasts in detail

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon Forecast 101" ([course site](https://learn.cantrill.io/))
- AWS: [What is Amazon Forecast](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html), [Services in Maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) (checked 2026-12-03)
