# Design YouTube on AWS in 60 seconds

**Question.** Design a YouTube-style video platform on AWS. You have 60 seconds.

![YouTube-style design on AWS](../images/design-youtube-on-aws.jpg)

This is a design exercise, not YouTube's real architecture.

1. Uploads go straight to **S3 with multipart upload**, so a big file doesn't fail halfway.
2. An S3 event starts **AWS Elemental MediaConvert**, which turns the video into several sizes, from 1080p down to 480p.
3. The versions go back to S3, and **CloudFront** streams them from the edge, so the player can switch quality as the connection changes.
4. Titles and channel data live in **DynamoDB**. Search runs on **OpenSearch**.
5. View counts stream through **Kinesis**, so a viral video doesn't hammer the database.

**The one-line summary:** upload, transcode, cache at the edge, count later.

Video version: https://www.youtube.com/shorts/hzjwLVhr4_I
