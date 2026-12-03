---
title: Amazon Comprehend
type: service
tags: [machine_learning_101, comprehend, machine-learning]
certs: [aws-saa]
updated: 2026-12-03
---

# Amazon Comprehend

Amazon Comprehend is a **natural language processing (NLP)** service. You give it a document, which you can think of simply as text, and it returns insights about that text. It is one of the AI services described in [AWS Machine Learning Services](../concepts/machine-learning-services.md).

- **Input:** a document (text).
- **Output:** entities, key phrases, the language, personally identifiable information (PII), and sentiment.

## How it works

- **Pre-trained or custom models.** The built-in models work on any text straight away. Custom models are trained to fit your own data.
- **Real-time or asynchronous.** Real-time analysis suits small workloads; asynchronous jobs handle larger ones.
- **Console, CLI, or API.** The console and CLI are for interactive use. Applications call the APIs.

## What the output looks like

The lesson's console demo runs real-time analysis with the built-in models on a sample email. Each result carries a **confidence score** from 0 (0%) to 1 (100%):

| Result      | What it found in the demo                                                                                                            |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Entities    | People (the sender and recipient), an organization, a location (an address), and other items such as a card number and email address |
| Key phrases | The important phrases in the text                                                                                                    |
| Language    | English, with 99% confidence                                                                                                         |
| PII         | Names, credit card numbers, dates and times, bank account and routing numbers, addresses, phone numbers, and emails                  |
| Sentiment   | Mostly neutral                                                                                                                       |

The screenshots are from the lesson's 2022 recording; the current console may look different. The Entities tab underlines each entity in the text and lists its type and confidence:

![Amazon Comprehend console, real-time analysis with built-in models on a sample email. The Entities tab is selected. The analysed text underlines Zhang Wei, John, AnyCompany Financial Services LLC, a credit card number, $24.53, July 31st, an address, phone numbers, and an email address, with a tooltip reading Entity: OTHER, Confidence: 0.99+. The results table below lists Zhang Wei and John as Person, AnyCompany Financial Services, LLC as Organization, 1111-0000-1111-0008 as Other, $24.53 as Quantity, and July 31st as Date, each with confidence 0.99+](../assets/comprehend-entities-console.png)

A second example shows how sentiment responds to content. "My favourite animals are cats... my least favourite are spiders" is **mixed**; removing the spiders sentence leaves neutral and positive.

![Amazon Comprehend console, Sentiment tab for the text "my name is Adrian and I'm 1337 years old. My favorite animals are cats i own 500 of them and my least favorite are spiders." Results: Neutral 0.13, Positive 0.11, Negative 0.09, and Mixed 0.65 confidence, so the overall sentiment is mixed](../assets/comprehend-sentiment-console.png)

## Changes since the lecture

Topic modeling, event detection, and prompt safety classification closed to new customers on 2026-04-30. AWS suggests Amazon Bedrock models for the first two and Bedrock Guardrails for the third. Entity, key phrase, language, PII, and sentiment detection, the features in the lesson, are not affected ([AWS: Comprehend feature availability change](https://docs.aws.amazon.com/comprehend/latest/dg/comprehend-availability-change.html), checked 2026-12-03).

> [!tip] Exam Tip
> **Sentiment, entities, key phrases, language detection, or PII in text** is Comprehend. If the text starts as speech, put [Transcribe](transcribe.md) in front; if it starts as a scanned document, put [Textract](textract.md) in front.

## Further reading

- [What is Amazon Comprehend](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html) — the full list of insights and APIs
- [Custom classification](https://docs.aws.amazon.com/comprehend/latest/dg/how-document-classification.html) and [custom entity recognition](https://docs.aws.amazon.com/comprehend/latest/dg/custom-entity-recognition.html) — the custom models the lesson mentions
- [Amazon Macie](macie.md) — discovers PII stored in S3 objects; Comprehend analyses the text you send it

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon Comprehend" ([course site](https://learn.cantrill.io/)). Screenshots are cropped from the lesson's console demo.
- AWS: [Comprehend feature availability change](https://docs.aws.amazon.com/comprehend/latest/dg/comprehend-availability-change.html), [What is Amazon Comprehend](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html) (checked 2026-12-03)
