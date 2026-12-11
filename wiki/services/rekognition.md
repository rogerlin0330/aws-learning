---
title: Amazon Rekognition
type: service
tags: [machine_learning_101, rekognition, machine-learning]
certs: [aws-saa]
updated: 2026-12-03
---

# Amazon Rekognition

Amazon Rekognition (with a K) is a deep learning image and video analysis service. You give it an image or a video, and it identifies what is in it. Deep learning is a subset of machine learning. Rekognition is one of the pre-trained AI services described in [AWS Machine Learning Services](../concepts/machine-learning-services.md).

## What it identifies

The lesson lists what Rekognition can find in images and video:

- **Objects and animals**, such as cats, dogs, or a hot dog
- **People**, including recognizing celebrities
- **Text**, such as license plates or the words in a meme
- **Activities**, what people are doing
- **Content moderation**, whether an image or video is safe
- **Faces**: face **detection** (there is a face), face **analysis** (attributes such as emotion, eyes open, apparent gender), and face **comparison** (is this the same person as a known face)

The lesson also lists **pathing**, tracking how people move through a video, with post-game sports analysis as the example. That feature no longer exists: see [Changes since the lecture](#changes-since-the-lecture).

Pricing is per image analyzed, or per minute of video.

## Event-driven architecture

Rekognition is called through an API, so it fits naturally into event-driven designs. The lesson's example:

![Rekognition event-driven pipeline from the lecture: images uploaded to S3, an S3 event invokes Lambda, Lambda calls Rekognition, which identifies the animals, and Lambda stores the metadata in DynamoDB. Arrows run left to right from S3 to Lambda, both ways between Lambda and Rekognition, and from Lambda along the top to DynamoDB](../assets/rekognition-event-driven-pipeline.png)

1. An image of two pets is uploaded to an [S3](s3.md) bucket.
2. An [S3 event notification](s3.md#event-notifications) invokes a [Lambda](lambda.md) function.
3. The function calls Rekognition to analyze the image, and Rekognition returns the results.
4. The function stores the metadata, with a link to the image, in [DynamoDB](dynamodb.md) for further business processing.

The [AWS Machine Learning Services](../concepts/machine-learning-services.md#event-driven-image-analysis) page shows how the same pattern applies to other AI services.

## Live video

Rekognition can also analyze **live video** by reading from [Kinesis Video Streams](kinesis.md#kinesis-video-streams). The lesson's example is face recognition on security camera footage, telling a property's owner apart from an intruder. The Kinesis page has a worked diagram of this design, with a face collection of known people and alerts through Lambda and SNS.

As of 2026-04-30, **streaming video analysis** is closed to new customers; accounts that used it in the previous 12 months keep access ([Rekognition video features](https://aws.amazon.com/rekognition/video-features/), checked 2026-12-03).

## Changes since the lecture

- **People pathing has ended.** AWS closed it to new customers in October 2024 and ended it for everyone on 2025-10-31 ([AWS: Transitioning from people pathing](https://aws.amazon.com/blogs/machine-learning/transitioning-from-amazon-rekognition-people-pathing-exploring-other-alternatives/)).
- **Streaming video analysis and batch image content moderation** closed to new customers on 2026-04-30. AWS says other Rekognition features are not affected ([Rekognition document history](https://docs.aws.amazon.com/rekognition/latest/dg/document-history.html), checked 2026-12-03).

> [!tip] Exam Tip
> The lesson's rule: if a question needs **general analysis of images or video** (content, emotion, text, activities, faces), default to Rekognition. "Analyze an image when it is uploaded to S3" is the S3 event, Lambda, Rekognition pipeline above.

> [!warning] Gotcha
> Rekognition can read text in a photo, but extracting **forms, tables, receipts, or ID fields from documents** is [Textract](textract.md).

## Further reading

- [What is Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html) — feature list and the image and video APIs
- [Rekognition Custom Labels](https://docs.aws.amazon.com/rekognition/latest/customlabels-dg/what-is.html) — train Rekognition to find objects specific to your business
- [Searching faces in a collection](https://docs.aws.amazon.com/rekognition/latest/dg/collections.html) — how face comparison against known people works

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*, Machine Learning 101 section: lesson "Amazon Rekognition" ([course site](https://learn.cantrill.io/)). The pipeline image is cropped from the lesson's architecture slide.
- AWS: [Rekognition video features](https://aws.amazon.com/rekognition/video-features/), [Rekognition document history](https://docs.aws.amazon.com/rekognition/latest/dg/document-history.html) (checked 2026-12-03)
- AWS Machine Learning Blog: [Transitioning from Amazon Rekognition people pathing](https://aws.amazon.com/blogs/machine-learning/transitioning-from-amazon-rekognition-people-pathing-exploring-other-alternatives/)
