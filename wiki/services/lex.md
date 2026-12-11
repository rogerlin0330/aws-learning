---
title: Amazon Lex
type: service
tags: [machine_learning_101, lex, machine-learning]
certs: [aws-saa]
updated: 2026-12-03
---

# Amazon Lex

Amazon Lex builds **text or voice conversational interfaces**: chatbots and voice assistants. It is a back-end service. You don't use it as an end user; you build it into an application to give that application conversational abilities. It is one of the AI services described in [AWS Machine Learning Services](../concepts/machine-learning-services.md).

The lesson's memory aid is **"Lex for voice"** or **"Lex for Alexa"**. AWS's own wording is that Lex is "powered by the same technology as Alexa" ([Amazon Lex](https://aws.amazon.com/lex/), checked 2026-12-03).

## What it provides

Lex combines two capabilities:

- **Automatic speech recognition (ASR):** speech to text. Simple to describe but hard to do well.
- **Natural language understanding (NLU):** working out the user's **intent**, and following it across sentences. "Can I order a pizza?" and "I want to order a pizza" are the same intent. If the next sentence is "Make that an extra large", Lex has to understand that it changes the earlier order.

You integrate Lex instead of writing this yourself. It scales, is quick to deploy, and is pay as you go, so it costs nothing when idle and suits event-driven and serverless designs. It integrates with other AWS products such as Amazon Connect.

**Use cases:** chatbots on web pages, automated support chats, voice assistants, Q&A bots, and information or enterprise productivity bots. In short, any interactive bot that takes text or voice and performs a service.

## Key concepts

| Concept           | Meaning                                                             | Pizza example                                          |
| ----------------- | ------------------------------------------------------------------- | ------------------------------------------------------ |
| Bot               | Converses with users in one or more languages                       | The ordering bot                                       |
| Intent            | An action the user wants to perform                                 | Order a pizza, a milkshake, or fries                   |
| Sample utterances | Ways a user might say the intent                                    | "Can I order...", "I want to order...", "Give me a..." |
| Slot              | A parameter of the intent; can be required                          | Size (small, medium, large); crust (normal or cheesy)  |
| Fulfillment       | How the intent is carried out, often a [Lambda](lambda.md) function | Lambda starts the pizza order                          |

Once Lex has matched the intent and filled the slots, it hands the request to your code. The lesson notes that Lambda, being event-driven, complements Lex well. See [conversational bot](../concepts/machine-learning-services.md#conversational-bot).

## Changes since the lecture

Lex V1 reached end of support on 2025-09-15; bots now run on **Lex V2**. The concepts in the lesson (bots, intents, utterances, slots, Lambda fulfillment) are the same in V2, but V1 bots had to be migrated ([AWS: end-of-support notice in the Amazon Connect guide](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-lex.html), checked 2026-12-03).

> [!tip] Exam Tip
> **Chatbot, voice assistant, conversational interface, "like Alexa"** is Lex. Lex understands the request; a Lambda function fulfils it.

## Further reading

- [What is Amazon Lex V2](https://docs.aws.amazon.com/lexv2/latest/dg/what-is.html) — current developer guide
- [Lex V2 concepts](https://docs.aws.amazon.com/lexv2/latest/dg/how-it-works.html) — bots, locales, intents, slots, and versions
- [Add an Amazon Lex bot to Connect](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-lex.html) — Lex in a contact-center call flow, with the V1 end-of-support notice

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon Lex" ([course site](https://learn.cantrill.io/))
- AWS: [Amazon Lex product page](https://aws.amazon.com/lex/), [Lex V1 end-of-support notice](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-lex.html) (checked 2026-12-03)
