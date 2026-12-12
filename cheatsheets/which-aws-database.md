# Which AWS database should you use?

![Which AWS database](../images/which-aws-database.jpg)

| Your need | Pick |
|---|---|
| A normal app with tables and joins | RDS |
| The same, but bigger and faster | Aurora |
| Huge scale, simple lookups by key | DynamoDB |
| A cache for sub-millisecond reads | ElastiCache |
| Analytics on billions of rows | Redshift |
| Search and logs | OpenSearch Service |
| Graphs, like friends or fraud rings | Neptune |
| Time series, like sensors and metrics | Timestream |
| MongoDB-style documents | DocumentDB |

Two questions decide most cases:

1. Do you need joins and transactions across many tables? Start with RDS or Aurora.
2. Will you always look data up by a key, at a scale one server can't handle? Look at DynamoDB.

Video version: https://www.youtube.com/shorts/A2JQQaqrHmY
