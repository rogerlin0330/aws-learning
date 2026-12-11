---
title: Amazon Textract
type: service
tags: [machine_learning_101, textract, machine-learning]
certs: [aws-saa]
updated: 2026-12-03
---

# Amazon Textract

Amazon Textract detects and analyzes text in documents. It is one of the pre-trained AI services described in [AWS Machine Learning Services](../concepts/machine-learning-services.md).

- **Input:** a document as a JPEG, PNG, PDF, or TIFF file.
- **Output:** the extracted text, the **structure** of that text, and analysis of it.

The documents can be generic documents, receipts and invoices, or identity documents. Textract handles typed, handwritten, slanted, or stamped text, and text that spills outside the boxes it belongs in.

## What it extracts

The lesson groups Textract's output in three layers:

1. **Text detection.** The words and lines on the page.
2. **Relationships between the text.** For a receipt, which price belongs to which product, and which tax applies to that line. For a form, which value belongs to which field. For a table, the rows and columns themselves.
3. **Metadata.** Where on the page each piece of text appears.

The console demo runs Textract on sample documents. These screenshots are from the lesson's 2022 recording; the current console may look different. On a vaccination card, Analyze Document picks out each piece of text, whether typed, handwritten, stamped, or slanted:

![Textract console, Analyze Document demo on a sample vaccination record card. The card on the left has a typed header with name, date of birth, and patient number, and a table of vaccine doses with handwritten and stamped entries, some slanted and overlapping the cell borders. Each detected piece of text is boxed. The Raw text tab on the right lists every detected segment, such as Sample Vaccination Record Card, Mary, Major, 1/6/58, 012345abcd67, 1st Dose, AA1234, Pfizer, 2/8/2021, and CVS](../assets/textract-analyze-document-console.png)

On a pay stub, the Tables tab shows that Textract rebuilds the table itself, not just the words in it:

![Textract console, Analyze Document demo on a sample pay stub (earnings statement). The Tables tab on the right shows table 5 of 9 reconstructed as rows and columns: headers Information, this period, and total to date, then Group Term Life 0.51 and 27.00, and Loan Amt Paid 840.00. The matching table is highlighted on the pay stub image on the left](../assets/textract-tables-console.png)

On top of that, Textract has analysis for specific document types:

| Analysis                   | What it identifies                                                               |
| -------------------------- | -------------------------------------------------------------------------------- |
| Document analysis          | Forms and tables in general documents, such as names, addresses, and birth dates |
| Expense (receipt) analysis | Vendor, prices, line items, and dates on receipts and invoices                   |
| Identity document analysis | Fields on driver's licenses and passports, normalized to common names            |

Analyze Expense on a sample receipt returns summary fields, each with the normalized field name Textract mapped it to:

![Textract console, Analyze Expense demo on a sample Whole Foods Market receipt. The receipt image on the left lists items and prices. The Summary fields tab on the right shows VENDOR_NAME WHOLE FOODS MARKET, SUBTOTAL $53.98, Net Sales $53.98, TAX $1.66, TOTAL $55.64, and Sold Items 13; a Line item fields tab sits beside it](../assets/textract-analyze-expense-console.png)

Identity analysis **abstracts fields**. A driver's license has a license number and a passport has a passport number, but Textract returns both in the same normalized field, `DOCUMENT_NUMBER` (the lesson's slide calls it "DocumentID"; [AWS: Identity document fields](https://docs.aws.amazon.com/textract/latest/dg/identitydocumentfields.html), checked 2026-12-03). Different ID types can then be stored in one database schema. The lesson's use case is identity verification for know-your-customer (KYC) and anti-money-laundering checks.

![Textract console, Analyze ID demo on two sample documents. Top: a Massachusetts driver's license for Maria Garcia; the results list first name, last name, city, zip code, state, Document number 736HDV7874JSB, and expiration date. Bottom: a United States passport for Li Juan; the results list first name, last name, Document number 0002028373, expiration date, date of birth, date of issue, ID type PASSPORT, and place of birth. The license number and the passport number both appear under the same Document number field](../assets/textract-analyze-id-console.png)

The demo also analyzes a loan application with long blocks of text.

## Synchronous and asynchronous processing

The lesson says most documents are processed **synchronously** (the answer comes back in real time) and large documents, such as a PDF of hundreds of pages, **asynchronously** (you start a job and collect the result later).

The current rule is based on page count, not size: synchronous operations handle **single-page** documents only. Any **multipage** document must be a PDF or TIFF and must use the asynchronous operations ([AWS: Processing documents asynchronously](https://docs.aws.amazon.com/textract/latest/dg/async.html), [synchronously](https://docs.aws.amazon.com/textract/latest/dg/sync.html), checked 2026-12-03).

Textract is pay per use, with custom pricing for large volumes. It can be used from the console or through the APIs, and integrated with applications and other AWS services, including other ML services.

> [!tip] Exam Tip
> **Extract text, forms, tables, or fields from scanned documents, receipts, invoices, or ID documents** is Textract. Finding things in photos and video is [Rekognition](rekognition.md); understanding the meaning of text you already have (sentiment, entities) is [Comprehend](comprehend.md).

## Further reading

- [How Amazon Textract works](https://docs.aws.amazon.com/textract/latest/dg/how-it-works.html) — the detection and analysis APIs and the document types they cover
- [Analyzing lending documents](https://docs.aws.amazon.com/textract/latest/dg/lending-document-classification-extraction.html) — classification and extraction for mortgage document packages
- [Queries](https://docs.aws.amazon.com/textract/latest/dg/queryresponse.html) — ask a question in plain language to pull one field from a document

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon Textract" ([course site](https://learn.cantrill.io/)). Screenshots are cropped from the lesson's console demo.
- AWS Textract Developer Guide (checked 2026-12-03): [How it works](https://docs.aws.amazon.com/textract/latest/dg/how-it-works.html), [Processing documents synchronously](https://docs.aws.amazon.com/textract/latest/dg/sync.html), [Processing documents asynchronously](https://docs.aws.amazon.com/textract/latest/dg/async.html), [Identity document fields](https://docs.aws.amazon.com/textract/latest/dg/identitydocumentfields.html)
