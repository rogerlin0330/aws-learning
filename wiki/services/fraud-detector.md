---
title: Amazon Fraud Detector
type: service
tags: [machine_learning_101, fraud-detector, machine-learning]
updated: 2026-12-03
---

# Amazon Fraud Detector

Amazon Fraud Detector is a fully managed **fraud detection** service. It uses historical trends and related data to flag likely fraud in online activity such as **new account creations, payments, and guest checkouts**. It is a back-end service that you build into applications. It is one of the AI services described in [AWS Machine Learning Services](../concepts/machine-learning-services.md).

> [!warning] Gotcha
> Fraud Detector has been **closed to new customers since 2025-11-07**. Existing customers can keep using it. AWS suggests SageMaker AI or AutoGluon for similar capabilities, and AWS WAF Fraud Control for account-creation fraud ([AWS: Fraud Detector availability change](https://docs.aws.amazon.com/frauddetector/latest/ug/frauddetector-availability-change.html), checked 2026-12-03). Fraud Detector is not on the current SAA-C03 in-scope list.

## How it works

Like the other managed ML services, you **upload historical data** and **choose a model type**.

| Model type        | Use it when                                                   | What it looks at                                                                                    |
| ----------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Online fraud      | There is little history, such as a brand-new customer account | General signs of concern around the event itself                                                    |
| Transaction fraud | The customer has a transaction history, such as card payments | The customer's normal profile: stores, purchase types, values, countries, amounts, and times of day |
| Account takeover  | Detecting phishing or other social-engineering attacks        | Unusual sign-ins, such as a different location or an unusual referring site                         |

Every event is **scored**. You then write **rules**, decision logic that reacts to the score according to your business activity and risk.

## Further reading

- [Fraud Detector availability change](https://docs.aws.amazon.com/frauddetector/latest/ug/frauddetector-availability-change.html) — status and alternatives
- [AWS WAF Fraud Control account creation fraud prevention](https://docs.aws.amazon.com/waf/latest/developerguide/waf-acfp.html) — the suggested replacement for sign-up fraud; see also the wiki's [WAF](waf.md) page

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon Fraud Detector" ([course site](https://learn.cantrill.io/))
- AWS: [Fraud Detector availability change](https://docs.aws.amazon.com/frauddetector/latest/ug/frauddetector-availability-change.html), [Services in Maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) (checked 2026-12-03)
