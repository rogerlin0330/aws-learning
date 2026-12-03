---
title: Amazon Polly
type: service
tags: [machine_learning_101, polly, machine-learning]
certs: [aws-saa]
updated: 2026-12-03
---

# Amazon Polly

Amazon Polly converts **text into lifelike speech**. It is one of the AI services described in [AWS Machine Learning Services](../concepts/machine-learning-services.md), and the reverse of [Transcribe](transcribe.md).

The key point from the lesson: **Polly performs no translation.** Text in a given language becomes speech in that same language. To speak text in another language, run it through [Translate](translate.md) first.

## How it generates speech

The lesson describes two ways Polly builds speech:

- **Standard text-to-speech (TTS)** uses **concatenative** synthesis. It joins together recorded **phonemes**, the smallest units of sound in a language, to build speech.
- **Neural TTS** turns phonemes into **spectrograms**, then passes the spectrograms through a **vocoder** to produce the audio. It needs much more computation but sounds much more human and natural.

The lesson presents these as Polly's two modes. Polly now has four voice engines: Standard, Neural, Long-form, and Generative. Not every voice supports every engine ([AWS: Polly voice engines](https://docs.aws.amazon.com/polly/latest/dg/voice-engines-polly.html), checked 2026-12-03).

**Output formats** include MP3, Ogg Vorbis, and PCM. Choose by what will consume the audio; PCM, for example, suits integration with other AWS products.

## SSML

**Speech Synthesis Markup Language (SSML)** adds instructions inside the text to control how Polly speaks it. The lesson's examples:

- **Emphasis** on parts of a sentence
- **Pronunciation** of particular words
- **Whispering**
- The **"Newscaster"** speaking style

## Integration

Polly is usually built into something else rather than used directly. The lesson's examples are a WordPress plugin that reads blog articles aloud, other AWS services that need to speak generated text, and your own applications through the API.

> [!tip] Exam Tip
> **Text to speech**: reading articles aloud, voice prompts, accessibility audio. That is Polly. Speech to text is [Transcribe](transcribe.md). A scenario that needs speech **in another language** is [Translate](translate.md) followed by Polly.

## Further reading

- [What is Amazon Polly](https://docs.aws.amazon.com/polly/latest/dg/what-is.html) — overview and API
- [Voice engines](https://docs.aws.amazon.com/polly/latest/dg/voice-engines-polly.html) — Standard, Neural, Long-form, and Generative compared
- [Supported SSML tags](https://docs.aws.amazon.com/polly/latest/dg/supportedtags.html) — the full SSML reference

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon Polly" ([course site](https://learn.cantrill.io/))
- AWS: [Polly voice engines](https://docs.aws.amazon.com/polly/latest/dg/voice-engines-polly.html) (checked 2026-12-03)
