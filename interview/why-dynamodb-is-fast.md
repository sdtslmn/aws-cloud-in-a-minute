# Why is DynamoDB as fast at 100 TB as at 1 GB?

**Question.** Why does a DynamoDB lookup take about the same time on a huge table as on a tiny one?

![DynamoDB partitions](../images/why-dynamodb-is-fast.jpg)

**Answer.** Every item has a partition key. DynamoDB hashes that key, and the hash says exactly which partition holds the item. A lookup never searches the table; it goes straight to one small partition. As the table grows, DynamoDB adds partitions, and each lookup still touches only one.

**The catch.** A Scan has no key, so it reads every partition. Fast table, slow Scan.

**The follow-up they want to hear.** Design your keys around your queries. Spread writes across many key values so one partition doesn't get all the traffic, and add a global secondary index when you need to look items up by something else.

Video version: https://www.youtube.com/shorts/bhhKWOB3Zis
