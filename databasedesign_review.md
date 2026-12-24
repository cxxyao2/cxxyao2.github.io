The query reference number must be unique, but it doesn't have to be con'secutive. Gaps in the sequence are acceptable.

根据你现在明确的业务要求，我推荐采用 **Single Audit Table + One INSERT After Query Execution**。

这是你的 Spring Boot + DB2 项目中最简单、实用的设计。不需要两张表，不需要先 INSERT 再 UPDATE，也不需要为查询建立 `RUNNING` 状态。

## **1. 最终设计方案**

客户要求：

- 每次完成的查询都记录，包括成功和失败。
- 保存查询条件（Query Criteria）。
- 保存返回的记录数量（Result Count）。
- 生成唯一的查询参考号，例如 `XXAAA-20261219-00001`。
- 不要求查询号连续，也不要求每天重新编号。

推荐流程：

**Angular 提交查询条件**

**Spring Boot 执行查询**

捕获成功结果或异常

**生成唯一 Query Reference**

DB2 Sequence

**INSERT QUERY_AUDIT**

查询条件、状态、结果数量、执行时间

**返回结果 / 错误信息 + Reference**

这里的关键是：**成功和失败使用同一张表、同一套审计逻辑。**

## **2. DB2 数据库表结构**

假设使用 DB2 LUW。

### **创建 Sequence**

```
CREATE SEQUENCE SEQ_QUERY_REFERENCE
    AS BIGINT
    START WITH 1
    INCREMENT BY 1
    NO CYCLE
    CACHE 20;
```

### **创建 Audit Table**

```
CREATE TABLE QUERY_AUDIT (
    ID BIGINT NOT NULL
        GENERATED ALWAYS AS IDENTITY,

    QUERY_REFERENCE VARCHAR(40) NOT NULL,

    REQUESTED_BY VARCHAR(100) NOT NULL,
    PRODUCT_TYPE VARCHAR(30) NOT NULL,

    QUERY_CONDITIONS CLOB NOT NULL,

    STATUS VARCHAR(20) NOT NULL,
    RESULT_COUNT INTEGER,

    STARTED_AT TIMESTAMP NOT NULL,
    COMPLETED_AT TIMESTAMP NOT NULL,

    ERROR_CODE VARCHAR(100),
    ERROR_MESSAGE VARCHAR(1000),

    CONSTRAINT PK_QUERY_AUDIT
        PRIMARY KEY (ID),

    CONSTRAINT UQ_QUERY_REFERENCE
        UNIQUE (QUERY_REFERENCE),

    CONSTRAINT CK_QUERY_STATUS
        CHECK (STATUS IN ('SUCCESS', 'FAILED')),

    CONSTRAINT CK_RESULT_COUNT
        CHECK (
            (STATUS = 'SUCCESS' AND RESULT_COUNT >= 0)
            OR
            (STATUS = 'FAILED' AND RESULT_COUNT IS NULL)
        )
);
```

这里有几个重要的设计决定：

| 字段               | 设计原因                        |
| ------------------ | ------------------------------- |
| `ID`               | 内部 PK，BIGINT Identity        |
| `QUERY_REFERENCE`  | 客户使用的唯一查询号            |
| `QUERY_CONDITIONS` | JSON 格式保存查询条件           |
| `STATUS`           | SUCCESS / FAILED                |
| `RESULT_COUNT`     | 成功时记录返回数量；失败时 NULL |
| `STARTED_AT`       | 查询开始时间                    |
| `COMPLETED_AT`     | 查询完成时间                    |
| `ERROR_CODE`       | 失败时的错误代码                |
| `ERROR_MESSAGE`    | 脱敏后的错误摘要                |

特别注意：**失败查询的 RESULT_COUNT 应该为 NULL，而不是 0。**

因为：

- `0` 表示查询成功，但没有匹配的数据。
- `NULL` 表示查询失败，没有有效的结果数量。

这是一个很有用的语义区分。

## **3. Spring Boot 实现**

我建议用 `JdbcTemplate`，因为你的审计操作非常简单，没必要为它引入复杂的 JPA Entity 生命周期。

### **AuditService**

```
@Service
public class QueryAuditService {

    private final JdbcTemplate jdbcTemplate;

    public QueryAuditService(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public String saveAudit(
            String requestedBy,
            String productType,
            String conditionsJson,
            String status,
            Integer resultCount,
            LocalDateTime startedAt,
            LocalDateTime completedAt,
            String errorCode,
            String errorMessage) {

        Long sequence = jdbcTemplate.queryForObject(
            """
            SELECT NEXT VALUE FOR SEQ_QUERY_REFERENCE
            FROM SYSIBM.SYSDUMMY1
            """,
            Long.class
        );

        String reference = String.format(
            "XXAAA-%s-%05d",
            LocalDate.now(ZoneId.of("America/Toronto"))
                .format(DateTimeFormatter.BASIC_ISO_DATE),
            sequence
        );

        jdbcTemplate.update(
            """
            INSERT INTO QUERY_AUDIT (
                QUERY_REFERENCE,
                REQUESTED_BY,
                PRODUCT_TYPE,
                QUERY_CONDITIONS,
                STATUS,
                RESULT_COUNT,
                STARTED_AT,
                COMPLETED_AT,
                ERROR_CODE,
                ERROR_MESSAGE
            )
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            """,
            reference,
            requestedBy,
            productType,
            conditionsJson,
            status,
            resultCount,
            Timestamp.valueOf(startedAt),
            Timestamp.valueOf(completedAt),
            errorCode,
            errorMessage
        );

        return reference;
    }
}
```

这里 `REQUIRES_NEW` 的作用是让审计写入使用独立事务。要确保该方法通过另一个 Spring Bean 调用，避免同类内部调用导致事务代理失效。

另外，`%05d` 只是最少五位，超过 99999 会继续增长。由于客户不要求每日归零，建议确认客户是否接受六位或更多位的序号。

## **4. QueryService：执行查询并记录审计**

下面使用简化的 `ProductQueryRequest` 和 `ProductDto`，假设你的实际产品查询已经由 `productRepository` 实现。

```
@Service
public class ProductQueryService {

    private final ProductRepository productRepository;
    private final QueryAuditService auditService;
    private final ObjectMapper objectMapper;

    public ProductQueryService(
            ProductRepository productRepository,
            QueryAuditService auditService,
            ObjectMapper objectMapper) {

        this.productRepository = productRepository;
        this.auditService = auditService;
        this.objectMapper = objectMapper;
    }

    public QueryResponse executeQuery(
            ProductQueryRequest request,
            String authenticatedUser) {

        LocalDateTime startedAt = LocalDateTime.now();

        List<ProductDto> results = null;
        RuntimeException queryError = null;

        try {
            results = productRepository.search(request);
        } catch (RuntimeException ex) {
            queryError = ex;
        }

        LocalDateTime completedAt = LocalDateTime.now();

        boolean success = queryError == null;

        String conditionsJson;
        try {
            conditionsJson = objectMapper.writeValueAsString(request);
        } catch (JsonProcessingException ex) {
            // Should normally be prevented by request validation.
            throw new IllegalStateException(
                "Unable to serialize audit criteria", ex);
        }

        String reference = auditService.saveAudit(
            authenticatedUser,
            request.productType(),
            conditionsJson,
            success ? "SUCCESS" : "FAILED",
            success ? results.size() : null,
            startedAt,
            completedAt,
            success ? null : "QUERY_EXECUTION_ERROR",
            success ? null : "Product query execution failed"
        );

        if (!success) {
            throw new ProductQueryException(
                "Product query failed",
                reference,
                queryError
            );
        }

        return new QueryResponse(reference, results);
    }
}
```

这里有几点值得注意：

- `authenticatedUser` 应该来自 Spring Security 的认证上下文，而不是直接相信前端传来的用户名。
- `REQUESTED_BY` 如果表示客户指定的需求人员，应该与实际执行查询的用户分开保存。
- `ERROR_MESSAGE` 不建议直接存储原始异常消息，因为可能包含 SQL、敏感参数或内部系统信息。
- `QueryResponse` 和 `ProductQueryException` 是示例 DTO/异常类，需要在项目中定义。
- 上述代码假定查询结果完整加载到 `List`；如果使用分页或流式查询，`RESULT_COUNT` 的含义需要相应调整。

## **5. Audit 写入失败怎么办？**

你之前提过，审计失败时允许返回查询结果。

这意味着需要把 **Query Execution Failure** 和 **Audit Persistence Failure** 分开处理。

我建议：

| 查询执行 | Audit INSERT | 处理方式                             |
| -------- | ------------ | ------------------------------------ |
| SUCCESS  | SUCCESS      | 返回结果和 Reference                 |
| FAILED   | SUCCESS      | 返回查询错误和 Reference             |
| SUCCESS  | FAILED       | 记录严重日志，按业务要求允许返回结果 |
| FAILED   | FAILED       | 返回查询错误，同时记录审计失败       |

如果审计失败仍允许返回结果，调用方必须单独捕获 `saveAudit()` 的异常。此时不能声称查询已经成功审计，也不能把未持久化的 Reference 当作可查询的审计号返回。

生产环境还应使用独立的日志或可靠消息机制处理审计失败补偿。如果合规要求所有查询必须可追溯，则应重新考虑允许审计失败后继续返回数据的政策。

## **6. 关于 Query Conditions 的一个实践建议**

对于你的 Angular 产品信息查询，查询条件可能包含多行：

```
{
  "productType": "RAW_MATERIAL",
  "requestedBy": "John Smith",
  "filters": [
    {
      "origin": "Canada",
      "warehouse": "MTL01"
    },
    {
      "origin": "USA",
      "warehouse": "NY02"
    }
  ]
}
```

我推荐保存整个查询条件 JSON，而不是为每个查询条件建立一条 Audit Detail 记录。

这样当产品种类变化、查询字段增加时，通常不需要修改 Audit Table 结构。

但如果以后需要按 Origin、Warehouse 等条件高频搜索历史审计记录，可以把这些重要字段单独建列或建立适当的索引。

## **7. 最终架构建议**

**一张 QUERY_AUDIT 表**

存储完成的查询及其结果元数据。

**一个 DB2 Sequence**

生成唯一查询参考号，允许跳号。

**一次 INSERT**

查询结束后记录 SUCCESS 或 FAILED。

**独立审计事务**

避免业务查询事务影响审计记录。

**我会在 Design Document 中这样描述：**

> The system uses a single audit table to record completed query executions, including both successful and failed attempts. Each audit record contains the query criteria, execution status, result count, timestamps, and a unique query reference number. Audit records are inserted once the query execution is completed.

这个方案满足你目前的业务需求，同时保持数据库结构简单。唯一需要明确写入设计限制的是：**服务在查询执行期间崩溃时，由于尚未 INSERT，该查询可能不会留下审计记录。**

Insert once when the query finishes (or times out / fails / is cancelled)—do not normally UPDATE the table.

Keep QUERY_AUDIT_LOG append-only so you don't pay DB2 UPDATE overhead, create log/index churn, or weaken audit integrity.
