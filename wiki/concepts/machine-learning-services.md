---
title: AWS Machine Learning Services
type: concept
tags: [machine-learning, architecture]
certs: [aws-saa]
updated: 2026-12-03
---

# AWS Machine Learning Services

The Machine Learning 101 section of the Cantrill SAA-C03 course gives each AWS machine learning (ML) service one short lesson. Every lesson says the same thing about depth: for most AWS exams, and to start using the service as a solutions architect, you need the **high-level architecture** only. What goes in, what comes out, and how the service plugs into an application. This page collects that view across the eleven services. Each service page holds the detail from its lesson.

## Two layers: AI services and SageMaker

The lectures cover two kinds of product:

- **AI services** are ready-made capabilities. AWS has already built and trained the models; you send data to an API and get a result back. Ten of the eleven lessons are AI services: [Comprehend](../services/comprehend.md), [Forecast](../services/forecast.md), [Fraud Detector](../services/fraud-detector.md), [Kendra](../services/kendra.md), [Lex](../services/lex.md), [Polly](../services/polly.md), [Rekognition](../services/rekognition.md), [Textract](../services/textract.md), [Transcribe](../services/transcribe.md), and [Translate](../services/translate.md).
- **[SageMaker](../services/sagemaker.md)** is for building your own models. It covers the whole ML lifecycle: fetch, clean, and prepare data, then train, evaluate, deploy, and monitor a model. You choose the algorithm, the training data, and the compute.

The line is not absolute. Several AI services can be adapted to your data without building a model from scratch: Comprehend offers **pre-trained or custom** models, Transcribe takes custom vocabularies and language models, and Forecast and Fraud Detector train on the historical data you upload.

## Choosing by input and output

Most lessons open with what the service takes in and what it produces. That is also the quickest way to tell the services apart:

| Service                                         | Input                                           | Output                                                                    |
| ----------------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------- |
| [Transcribe](../services/transcribe.md)         | Audio (speech)                                  | Text                                                                      |
| [Polly](../services/polly.md)                   | Text                                            | Audio (speech) in the same language                                       |
| [Translate](../services/translate.md)           | Text in one language                            | Text in another language                                                  |
| [Comprehend](../services/comprehend.md)         | Text (a "document")                             | Entities, key phrases, language, PII, sentiment                           |
| [Textract](../services/textract.md)             | Document images and PDFs (JPEG, PNG, PDF, TIFF) | Extracted text, its structure (forms, tables), and analysis               |
| [Rekognition](../services/rekognition.md)       | Images and video                                | Objects, people, faces, text, activities, moderation labels               |
| [Lex](../services/lex.md)                       | Text or voice from a user                       | A conversation: the user's intent and slot values, fulfilled by your code |
| [Kendra](../services/kendra.md)                 | A natural-language question                     | Answers found in your indexed documents                                   |
| [Forecast](../services/forecast.md)             | Historical and related time-series data         | A forecast and its explainability                                         |
| [Fraud Detector](../services/fraud-detector.md) | Historical event data and new events            | A fraud score per event, acted on by your rules                           |
| [SageMaker](../services/sagemaker.md)           | Your data and your choice of algorithm          | A trained model, optionally hosted as an endpoint                         |

## What the AI services have in common

The lessons repeat a few points about how these services are used:

- **Back-end services.** Lex, Kendra, Forecast, Fraud Detector, and Textract are each described as something you build into an application, not something end users open in the console. The console is for setup and trying things out; applications call the APIs.
- **Pay per use.** Pricing follows the unit of work: per image or per minute of video for Rekognition, per second of audio for Transcribe, per request for Lex. There is no server to size.
- **Real-time versus asynchronous.** Small inputs get an answer in the same request. Large inputs go to an asynchronous job that you start and collect later. Comprehend (real-time for small workloads, async jobs for larger) and Textract (single pages synchronous, multipage documents asynchronous) both work this way.
- **Components of a larger process.** Several lessons stress that the service is rarely used on its own. Translate in particular is "often used as a component of a business process."

## Architectures from the lectures

The lessons give four integration patterns. None of them needs a server.

### Event-driven image analysis

The Rekognition lesson's example pipeline is the standard serverless shape: a storage event starts a function, the function calls an AI service, and the result is stored for later use.

![Rekognition event-driven pipeline from the lecture: images uploaded to S3, an S3 event invokes Lambda, Lambda calls Rekognition, which identifies the animals, and Lambda stores the metadata in DynamoDB. Arrows run left to right from S3 to Lambda, both ways between Lambda and Rekognition, and from Lambda along the top to DynamoDB](../assets/rekognition-event-driven-pipeline.png)

1. An image is uploaded to an [S3](../services/s3.md) bucket.
2. An [S3 event notification](../services/s3.md#event-notifications) invokes a [Lambda](../services/lambda.md) function.
3. The function sends the image to Rekognition, which returns what it found.
4. The function writes the results, with a link to the image, to [DynamoDB](../services/dynamodb.md) for later business processes.

The same shape works for the other AI services: a document upload can start Textract, or an audio upload can start Transcribe. See [serverless architecture](../patterns/serverless-architecture.md) and [event-driven architecture](../patterns/architecture-evolution.md#stage-6--event-driven) for the general pattern.

### Live video analysis

Rekognition can also read a live stream from [Kinesis Video Streams](../services/kinesis.md#kinesis-video-streams), for example to run face search on security camera footage. The [Rekognition page](../services/rekognition.md#live-video) notes the April 2026 availability change for streaming video analysis.

### Conversational bot

A [Lex](../services/lex.md) bot works out what the user wants (the **intent**) and collects the details it needs (the **slots**). It then hands the request to a [Lambda](../services/lambda.md) function to carry it out, such as placing a pizza order. The lesson calls Lambda a natural fit because both are event-driven. Lex also integrates with Amazon Connect for contact centres.

### Language pipelines

The Translate and Transcribe lessons describe services chained by their inputs and outputs:

1. Speech in one language becomes text in another: Transcribe, then Translate.
2. Text becomes speech in another language: Translate, then Polly. Polly does not translate, so Translate must come first.
3. Recorded calls or meetings become searchable insights: Transcribe, then Comprehend (or Kendra for search).

Translate gives other services **language independence**: Comprehend, Transcribe, and Polly can work on content that started in any supported language, as can text stored in S3, RDS, or DynamoDB.

## Changes since the lectures

The lessons were recorded around 2022. Several services have since been closed to new customers or renamed. AWS's [Services in Maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) list explains the rule: customers already using a service or feature can keep using it, but new customers cannot onboard (checked 2026-12-03).

| Service                                         | Change                                                                                                                                                     | Source                                                                                                                           |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| [SageMaker](../services/sagemaker.md)           | Renamed **Amazon SageMaker AI** on 2024-12-03. "Amazon SageMaker" now names a wider data, analytics, and AI platform built around SageMaker Unified Studio | [SageMaker AI document history](https://docs.aws.amazon.com/sagemaker/latest/dg/doc-history.html)                                |
| [Forecast](../services/forecast.md)             | Closed to new customers on 2024-07-29; AWS points to SageMaker Canvas                                                                                      | [What is Amazon Forecast](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html)                                  |
| [Fraud Detector](../services/fraud-detector.md) | Closed to new customers on 2025-11-07                                                                                                                      | [Fraud Detector availability change](https://docs.aws.amazon.com/frauddetector/latest/ug/frauddetector-availability-change.html) |
| [Kendra](../services/kendra.md)                 | In maintenance from 2026-06-30 and closed to new customers on 2026-07-30; AWS recommends Amazon Bedrock knowledge bases for new search applications        | [Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html)                       |
| [Lex](../services/lex.md)                       | Lex V1 reached end of support on 2025-09-15; the lesson's concepts (bots, intents, utterances, slots) carry over to Lex V2                                 | [Lex V1 end-of-support notice](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-lex.html)                            |
| [Comprehend](../services/comprehend.md)         | Topic modeling, event detection, and prompt safety classification closed to new customers on 2026-04-30; the features in the lesson's demo are unaffected  | [Comprehend availability change](https://docs.aws.amazon.com/comprehend/latest/dg/comprehend-availability-change.html)           |
| [Rekognition](../services/rekognition.md)       | People pathing ended on 2025-10-31; streaming video analysis and batch image content moderation closed to new customers on 2026-04-30                      | [Rekognition document history](https://docs.aws.amazon.com/rekognition/latest/dg/document-history.html)                          |

Polly, Textract, Transcribe, and Translate had no availability changes on that list.

## Exam relevance

The current SAA-C03 exam guide lists eight of these services as in scope under Machine Learning: Comprehend, Lex, Polly, Rekognition, SageMaker AI, Textract, Transcribe, and Translate ([SAA-C03 in-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html), checked 2026-12-03). Forecast, Fraud Detector, and Kendra are not on that list, so the course lessons on them are background rather than likely exam material.

> [!tip] Exam Tip
> Match the scenario's input and output to one service:
>
> | Scenario wording                                                    | Answer                                    |
> | ------------------------------------------------------------------- | ----------------------------------------- |
> | Convert speech or call recordings to text; subtitles; meeting notes | [Transcribe](../services/transcribe.md)   |
> | Read text aloud; text-to-speech                                     | [Polly](../services/polly.md)             |
> | Translate text between languages                                    | [Translate](../services/translate.md)     |
> | Sentiment, entities, key phrases, or PII in text                    | [Comprehend](../services/comprehend.md)   |
> | Extract text, forms, tables, receipts, or ID fields from scans      | [Textract](../services/textract.md)       |
> | Analyse images or video for objects, faces, text, or moderation     | [Rekognition](../services/rekognition.md) |
> | Chatbot or voice assistant; "like Alexa"                            | [Lex](../services/lex.md)                 |
> | Build, train, and host your own ML model                            | [SageMaker AI](../services/sagemaker.md)  |

> [!warning] Gotcha
> Pairs that sound alike: **Transcribe** is speech to text and **Polly** is text to speech. **Textract** reads documents and **Rekognition** reads images and video (it can find text in a photo, such as a licence plate, but form and table extraction is Textract). **Polly** never translates; put **Translate** in front of it.

## Further reading

These go beyond the lectures and are listed for later study:

- [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) — foundation models through an API; AWS's recommended replacement for several retired features in this section
- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html) — managed retrieval-augmented generation (RAG), recommended in place of Kendra for new search applications
- [Amazon SageMaker Canvas](https://docs.aws.amazon.com/sagemaker/latest/dg/canvas.html) — no-code model building, including time-series forecasting in place of Forecast
- [What is Amazon SageMaker (next generation)](https://docs.aws.amazon.com/next-generation-sagemaker/latest/userguide/what-is-sagemaker.html) — the unified data and AI platform that now carries the SageMaker name
- [AWS Services in Maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) — the current list of services and features closed to new customers
- [Machine learning on AWS documentation](https://docs.aws.amazon.com/machine-learning/) — entry point to every AWS AI and ML service guide

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lessons "Amazon Comprehend", "Amazon Forecast 101", "Amazon Fraud Detector", "Amazon Kendra", "Amazon Lex", "Amazon Polly", "Amazon Rekognition", "Amazon SageMaker", "Amazon Textract", "Amazon Transcribe", and "Amazon Translate" ([course site](https://learn.cantrill.io/)). The pipeline image is cropped from the Rekognition lesson's architecture slide.
- AWS: [Services in Maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) (checked 2026-12-03)
- AWS: [SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html) and [in-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html) (checked 2026-12-03)
- AWS availability notices (checked 2026-12-03): [SageMaker AI document history](https://docs.aws.amazon.com/sagemaker/latest/dg/doc-history.html), [What is Amazon Forecast](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html), [Fraud Detector availability change](https://docs.aws.amazon.com/frauddetector/latest/ug/frauddetector-availability-change.html), [Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html), [Lex V1 end-of-support notice](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-lex.html), [Comprehend availability change](https://docs.aws.amazon.com/comprehend/latest/dg/comprehend-availability-change.html), [Rekognition document history](https://docs.aws.amazon.com/rekognition/latest/dg/document-history.html)
