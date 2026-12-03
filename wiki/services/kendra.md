---
title: Amazon Kendra
type: service
tags: [machine_learning_101, kendra, machine-learning, search]
updated: 2026-12-03
---

# Amazon Kendra

Amazon Kendra is an **intelligent search** service. It is designed to feel like asking a **human expert**: you ask a question about a body of data and get an answer, not a list of keyword matches. It is a back-end service that provides search inside your applications. It is one of the AI services described in [AWS Machine Learning Services](../concepts/machine-learning-services.md).

> [!warning] Gotcha
> Kendra is **closed to new customers**. It entered maintenance on 2026-06-30 and stopped accepting new customers on 2026-07-30. Existing customers keep full support, with bug fixes and security updates but no new features. AWS recommends Amazon Bedrock knowledge bases for new search applications ([AWS: Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html), checked 2026-12-03). Kendra is also not on the current SAA-C03 in-scope list.

## Question types

Kendra handles three kinds of question:

| Type        | Example                                     | What Kendra must do                                                          |
| ----------- | ------------------------------------------- | ---------------------------------------------------------------------------- |
| Factoid     | Who, what, or where questions               | Find the specific fact                                                       |
| Descriptive | "How do I get my cat to stop being a jerk?" | Understand the whole question and what it is trying to find                  |
| Keyword     | "What time is the keynote address?"         | Work out the **intent**: here "address" means a speech, not a postal address |

## Key concepts

- **Index:** the searchable data, organised so it can be searched efficiently. Kendra searches the index, not the source.
- **Data source:** where the original data lives. Kendra connects to it and indexes from it. Examples include S3, Confluence, Google Workspace, RDS, OneDrive, Salesforce, the Kendra web crawler, WorkDocs, and FSx.
- **Synchronisation:** a schedule keeps the index current with its data source.
- **Documents:** what gets indexed, either structured (such as FAQs) or unstructured (such as HTML, PDFs, and text).
- **AWS integration:** [IAM](iam.md) for security and IAM Identity Center (formerly AWS SSO) for single sign-on.

Users never touch Kendra directly beyond the initial setup; applications use it through the APIs.

## Further reading

- [Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html) — maintenance status and migration recommendation
- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html) — AWS's recommended service for new search and retrieval applications
- [Kendra data source connectors](https://docs.aws.amazon.com/kendra/latest/dg/data-sources.html) — the full connector list the lesson points to
- [Amazon OpenSearch Service](opensearch.md) — the wiki's page on self-configured search, including vector search for RAG

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon Kendra" ([course site](https://learn.cantrill.io/))
- AWS: [Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html), [Services in Maintenance](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) (checked 2026-12-03)
