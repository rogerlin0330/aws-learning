---
title: Amazon Translate
type: service
tags: [machine_learning_101, translate, machine-learning]
certs: [aws-saa]
updated: 2026-12-03
---

# Amazon Translate

Amazon Translate is a machine learning **text translation** service: text in one language becomes text in another. It is one of the AI services described in [AWS Machine Learning Services](../concepts/machine-learning-services.md).

## How it translates

The lesson describes translation in two parts:

1. The **encoder** reads the source text and produces a **semantic representation**, its meaning. Languages express the same idea differently, so translation is about meaning, not swapping word for word.
2. The **decoder** reads that meaning and writes it out in the **target language**, one word at a time.

An **attention mechanism** decides which words in the source text matter most for each word being generated. This is how ambiguous words and phrases get translated correctly in context.

Translate can **auto-detect** the source language, or you can state it.

## Use cases

- **A multilingual user experience.** Offer meeting notes, posts, communications, and articles in every language your staff speak. Translate emails, in-game chat, or customer live chat into each person's language.
- **Incoming data.** Translate social media, news, and communications into the language of the staff who read them.
- **Language independence for other AWS services.** [Comprehend](comprehend.md), [Transcribe](transcribe.md), and [Polly](polly.md) can work on content that started in any supported language, as can data stored in [S3](s3.md), [RDS](rds.md), or [DynamoDB](dynamodb.md).

The lesson stresses that Translate is more often a **component of a process** than a tool used on its own. Two example chains: translate text and then speak it with Polly, or transcribe audio with Transcribe and then translate the text. See [language pipelines](../concepts/machine-learning-services.md#language-pipelines).

> [!tip] Exam Tip
> Any **text-to-text translation**, on its own or as one step in a process, is Translate.

## Further reading

- [What is Amazon Translate](https://docs.aws.amazon.com/translate/latest/dg/what-is.html) — real-time and batch translation
- [Custom terminology](https://docs.aws.amazon.com/translate/latest/dg/how-custom-terminology.html) — keep brand names and domain terms translated consistently
- [Supported languages](https://docs.aws.amazon.com/translate/latest/dg/what-is-languages.html) — the current language list

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon Translate" ([course site](https://learn.cantrill.io/))
- AWS: [What is Amazon Translate](https://docs.aws.amazon.com/translate/latest/dg/what-is.html) (checked 2026-12-03)
