---
title: Amazon Transcribe
type: service
tags: [machine_learning_101, transcribe, machine-learning]
certs: [aws-saa]
updated: 2026-12-03
---

# Amazon Transcribe

Amazon Transcribe is an **automatic speech recognition (ASR)** service. The input is **audio** of speech and the output is the **text** of that speech. It is one of the AI services described in [AWS Machine Learning Services](../concepts/machine-learning-services.md), and the reverse of [Polly](polly.md).

## Features

The lesson lists the features that improve the transcript:

- **Language customisation**, including choosing the language or letting Transcribe identify it automatically
- **Filters for privacy**: redacting personally identifiable information (PII)
- **Audience-appropriate language**: vocabulary filtering to mask or remove words you specify
- **Speaker identification**: labelling who said what
- **Custom vocabularies** and **custom language models** for your domain's terms

Billing is pay as you go, per second of transcribed audio. AWS now states there is no minimum charge for standard transcription ([Transcribe pricing](https://aws.amazon.com/transcribe/pricing/), checked 2026-12-03).

The console demo uses **real-time (streaming) transcription**: the narrator speaks into a microphone and the words appear as text while they speak. The screenshots are from the lesson's 2022 recording; the current console may look different.

![Amazon Transcribe console, Real-time transcription page. The Transcription panel has Download full transcript and Start streaming buttons, shows Current language: English, US, and the transcription output reads "I like cats, dogs, chickens and rabbits, spiders not so much."](../assets/transcribe-realtime-console.png)

Below the output are the settings for the stream: language (a specific language or automatic identification), speaker identification, content removal (vocabulary filtering and PII identification and redaction), and customisations (custom vocabulary, partial results stabilisation, and custom language model). An application integration section shows how to call the same feature from your own code.

![Amazon Transcribe console, real-time transcription settings. Language settings: Specific language selected, English US (en-US), with Automatic language identification as the alternative. Audio settings: Speaker identification toggle. Content removal settings: Vocabulary filtering and PII Identification and redaction toggles. Customizations: Custom vocabulary, Partial results stabilization, and Custom language model toggles. A collapsed Application integration section is below](../assets/transcribe-settings-console.png)

## Variants

Transcribe comes in three flavours:

- **Amazon Transcribe** for general speech.
- **Transcribe Medical** for clinical speech.
- **Transcribe Call Analytics** for phone calls: it assesses call characteristics, summarises the call, and applies categories and sentiment to the people speaking.

## Use cases

- **Full-text indexing of audio**, so recordings can be searched as text.
- **Meeting notes**, a full text record of each meeting.
- **Subtitles, captions, and transcripts** for video.
- **Call analytics** for contact centres.
- **Integration** with your own applications through the API, and with other AWS ML services. Transcribe turns speech into text that services such as [Comprehend](comprehend.md) or [Translate](translate.md) can then analyse; see [language pipelines](../concepts/machine-learning-services.md#language-pipelines).

> [!tip] Exam Tip
> **Speech to text**: call recordings, subtitles, captions, meeting notes, searchable audio. That is Transcribe. Text to speech is [Polly](polly.md).

## Further reading

- [What is Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html) — batch and streaming transcription and feature list
- [Transcribe Call Analytics](https://docs.aws.amazon.com/transcribe/latest/dg/call-analytics.html) — call summaries, categories, and sentiment
- [Redacting PII](https://docs.aws.amazon.com/transcribe/latest/dg/pii-redaction.html) — how PII identification and redaction work

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon Transcribe" ([course site](https://learn.cantrill.io/)). Screenshots are cropped from the lesson's console demo.
- AWS: [Transcribe pricing](https://aws.amazon.com/transcribe/pricing/), [What is Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html) (checked 2026-12-03)
