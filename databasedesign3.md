在 DB2 中，CLOB（Character Large Object） 是一种用于存储大量文本数据的数据类型。

它和 VARCHAR 都可以存储字符串，但 CLOB 更适合较大的文本内容，例如 JSON、XML、日志、文档正文等。
The query conditions could contain up to 100 rows, with approximately 160 characters per row. That's around 16,000 bytes of raw data, excluding JSON overhead. I'm considering VARCHAR instead of CLOB, provided the maximum payload size stays within DB2's VARCHAR limit.

need to check if audit table in other projects is using CLOB or VARCHAR. and if it share the same transaction with the main table.
