既然这是一个 **Audit Table（审计表），只允许 INSERT，不允许 UPDATE**，而且 `ID` 是 DB2 在 INSERT 时自动生成的，那么之前先 INSERT 再 UPDATE 的方案就不适用了。

我建议使用 **DB2 Generated Column（生成列）**，或者独立的 **DB2 Sequence（数据库序列）**。两种方案都不需要额外的数据表。

## **方案一：DB2 Sequence（推荐）**

保留现有的 Identity PK，同时创建一个专门用于 `QUERY_REFERENCE` 的 Sequence。

### **1. 创建 Sequence**

```
CREATE SEQUENCE QUERY_REF_SEQ
    AS INTEGER
    START WITH 1
    INCREMENT BY 1
    MINVALUE 1
    MAXVALUE 999999
    CYCLE
    NO CACHE
    ORDER;
```

| 参数              | 作用                      |
| ----------------- | ------------------------- |
| `START WITH 1`    | 从 1 开始                 |
| `INCREMENT BY 1`  | 每次增加 1                |
| `MAXVALUE 999999` | 最大六位数                |
| `CYCLE`           | 达到最大值后重新从 1 开始 |
| `NO CACHE`        | 不预先缓存序号            |
| `ORDER`           | 按序列值的请求顺序分配    |

Sequence 是数据库对象，不是数据表，也不需要 Java 管理并发锁。

### **2. 创建 Audit Table**

```
CREATE TABLE QUERY_AUDIT (
    ID BIGINT NOT NULL
        GENERATED ALWAYS AS IDENTITY
        (START WITH 1 INCREMENT BY 1),

    QUERY_REFERENCE VARCHAR(15) NOT NULL,

    CREATED_BY VARCHAR(100) NOT NULL,

    CREATED_AT TIMESTAMP NOT NULL
        DEFAULT CURRENT TIMESTAMP,

    PRIMARY KEY (ID),

    CONSTRAINT UK_QUERY_REFERENCE
        UNIQUE (QUERY_REFERENCE)
);
```

### **3. INSERT 时直接生成 QUERY_REFERENCE**

```
INSERT INTO QUERY_AUDIT (
    QUERY_REFERENCE,
    CREATED_BY
)
VALUES (
    VARCHAR_FORMAT(CURRENT DATE, 'YYYYMMDD')
    || '-'
    || DIGITS(
        DECIMAL(NEXT VALUE FOR QUERY_REF_SEQ, 6, 0)
    ),
    ?
);
```

其中：

- `CURRENT DATE`：获取数据库当前日期。
- `NEXT VALUE FOR QUERY_REF_SEQ`：获取下一个序列值。
- `DIGITS(DECIMAL(..., 6, 0))`：转换为六位字符串，自动在左侧补零。

**整个过程只有一次 INSERT，没有任何 UPDATE。**

生成的数据如下：

| ID  | QUERY_REFERENCE | CREATED_BY |
| --- | --------------- | ---------- |
| 1   | 20261216-000001 | User A     |
| 2   | 20261216-000002 | User B     |
| 3   | 20261216-000003 | User C     |
| 4   | 20261217-000004 | User A     |
| 5   | 20261217-000005 | User B     |

## **2. Java Spring Boot 实现**

使用 DB2 的 `FINAL TABLE`，执行 INSERT 并直接返回刚刚生成的 `ID` 和 `QUERY_REFERENCE`。

```
@Repository
@RequiredArgsConstructor
public class QueryAuditRepository {

    private final JdbcTemplate jdbcTemplate;

    public QueryAuditResponse insert(String username) {

        String sql = """
            SELECT ID, QUERY_REFERENCE
            FROM FINAL TABLE (
                INSERT INTO QUERY_AUDIT (
                    QUERY_REFERENCE,
                    CREATED_BY
                )
                VALUES (
                    VARCHAR_FORMAT(CURRENT DATE, 'YYYYMMDD')
                    || '-'
                    || DIGITS(
                        DECIMAL(
                            NEXT VALUE FOR QUERY_REF_SEQ,
                            6, 0
                        )
                    ),
                    ?
                )
            )
            """;

        return jdbcTemplate.queryForObject(
            sql,
            (rs, rowNum) -> new QueryAuditResponse(
                rs.getLong("ID"),
                rs.getString("QUERY_REFERENCE")
            ),
            username
        );
    }
}
```

Java Record：

```
public record QueryAuditResponse(
    long id,
    String queryReference
) {}
```

Backend 返回：

```
{
    "id": 123,
    "queryReference": "20261216-000123"
}
```

Angular 直接显示 `queryReference` 即可。

## **3. 整个执行流程**

**Angular UI**

Submit Query

**Java Spring Boot**

执行一条 SQL

#### **DB2 — INSERT**

Identity

## **123**

自动生成 PK

Sequence

## **000123**

自动生成序号

**QUERY_AUDIT**

ID = 123

QUERY_REFERENCE = 20261216-000123

INSERT ONLY

FINAL TABLE → Java → Angular

# **20261216-000123**

## **4. 方案二：Generated Column**

如果你希望直接使用 PK 生成 `QUERY_REFERENCE`，可以考虑在建表时定义生成列：

```
QUERY_REFERENCE VARCHAR(15)
GENERATED ALWAYS AS (
    VARCHAR_FORMAT(CREATED_AT, 'YYYYMMDD')
    || '-'
    || DIGITS(
        DECIMAL(MOD(ID, 1000000), 6, 0)
    )
)
```

这样理论上连额外的 Sequence 都不需要。

不过，DB2 对 Generated Column 引用 Identity Column 以及表达式中的函数存在限制，需要根据具体的 DB2 产品和版本确认是否支持。我没有在你的数据库环境中验证这段 DDL，因此不建议直接用于生产。

## **5. 两种方案对比**

| 特性            | Sequence | Generated Column |
| --------------- | -------- | ---------------- |
| 额外数据表      | 不需要   | 不需要           |
| UPDATE 操作     | 不需要   | 不需要           |
| 支持并发        | 是       | 是               |
| Java 生成流水号 | 不需要   | 不需要           |
| 依赖 PK         | 否       | 是               |
| 每日从 1 开始   | 否       | 否               |
| 流水号允许跳号  | 是       | 是               |
| 推荐程度        | ★★★★★    | ★★★              |

需要注意，Sequence 的取值不会随事务回滚而回滚。如果一天内因为失败请求等原因消耗了整个序列范围，仍然可能产生重复号码。`UNIQUE` constraint 会阻止重复数据写入，因此生产环境应处理这种冲突。它保证已保存记录不重复，但不能保证每次 INSERT 都成功。

**针对你的 Audit Table，我推荐使用 Identity PK + DB2 Sequence + FINAL TABLE。**

不需要额外的表，不需要 UPDATE，不需要 Scheduled Job，也不需要 Java 层面的并发控制。整个功能只需要一次数据库 SQL 调用。
