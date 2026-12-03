---
title: Amazon SageMaker AI
type: service
tags: [machine_learning_101, sagemaker, machine-learning]
certs: [aws-saa]
updated: 2026-12-03
---

# Amazon SageMaker AI

Amazon SageMaker AI is a fully managed **machine learning (ML) service** for building, training, and deploying your own models. It is a collection of products and features packaged together, covering the whole ML lifecycle:

1. Fetch, clean, and prepare data.
2. Train and evaluate models.
3. Deploy models.
4. Monitor them and collect data.

The other services in [AWS Machine Learning Services](../concepts/machine-learning-services.md) give you a model AWS has already trained. SageMaker AI is where you make your own.

## Naming

The lesson calls the product **Amazon SageMaker**. On 2024-12-03 AWS renamed it **Amazon SageMaker AI**. The name **Amazon SageMaker** now refers to a wider data, analytics, and AI platform built around **SageMaker Unified Studio**, which includes SageMaker AI along with other services. The rename did not change the features, APIs, or CLI commands ([AWS: SageMaker AI document history](https://docs.aws.amazon.com/sagemaker/latest/dg/doc-history.html), checked 2026-12-03). The SAA-C03 exam guide now lists "Amazon SageMaker AI".

## Key concepts

| Concept          | What it is                                                                                                                                                                         |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SageMaker Studio | An IDE for the ML lifecycle: build, train, debug, and monitor models                                                                                                               |
| Domain           | The isolation boundary for a project: an [EFS](efs.md) volume, users, apps, policies, and [VPC](vpc.md) configuration. You create one before using Studio                          |
| Containers       | Docker containers deployed to ML [EC2](ec2.md) instances (instance types that start with `ml.`). Each is an ML environment with a set OS, libraries, and tools; many are pre-built |
| Hosting          | Deploys a model as an **endpoint** that applications call. Hosting can be serverless or run on always-on compute                                                                   |

## Cost

SageMaker AI itself has no charge; you pay for the resources it creates. Pricing is complex because of how many kinds of resource it can create. ML needs a lot of compute, so those resources can be large and expensive.

> [!tip] Exam Tip
> **Build, train, and deploy your own custom ML model**, or **host a model as an endpoint**, is SageMaker AI. If a ready-made AI service already does the job (text, speech, images, documents), the AI service is usually the simpler answer.

## Further reading

- [What is Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html) — current developer guide
- [SageMaker AI domain overview](https://docs.aws.amazon.com/sagemaker/latest/dg/gs-studio-onboard.html) — how domains, user profiles, and spaces fit together
- [Deploy models for inference](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html) — real-time, serverless, asynchronous, and batch hosting options
- [SageMaker AI pricing](https://aws.amazon.com/sagemaker/ai/pricing/) — what each resource costs
- [What is Amazon SageMaker (next generation)](https://docs.aws.amazon.com/next-generation-sagemaker/latest/userguide/what-is-sagemaker.html) — the unified platform that now carries the SageMaker name

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon SageMaker" ([course site](https://learn.cantrill.io/))
- AWS: [SageMaker AI document history](https://docs.aws.amazon.com/sagemaker/latest/dg/doc-history.html), [What is Amazon SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html), [SAA-C03 in-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/saa-03-in-scope-services.html) (checked 2026-12-03)
