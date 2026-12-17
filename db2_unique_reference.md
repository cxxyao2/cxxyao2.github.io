那就简单多了。既然你不要求每天的流水号必须严格连续，只要求**自动递增、当天不重复**，完全可以利用现有的 DB2 Identity Primary Key，不需要额外的 Counter Table。

## **1. DB2 数据表**

```
CREATE TABLE QUERY_HISTORY (
    ID BIGINT NOT NULL
        GENERATED ALWAYS AS IDENTITY
        (START WITH 1 INCREMENT BY 1),

    QUERY_REFERENCE VARCHAR(15),

    CREATED_BY VARCHAR(100) NOT NULL,

    CREATED_AT TIMESTAMP NOT NULL
        DEFAULT CURRENT TIMESTAMP,

    PRIMARY KEY (ID),

    CONSTRAINT UK_QUERY_REFERENCE
        UNIQUE (QUERY_REFERENCE)
);
```

## **2. 流水号生成规则**

直接使用 Primary Key 对 `1000000` 取模，再补齐六位数字。

```
String queryReference = String.format(
    Locale.ROOT,
    "%s-%06d",
    date.format(DateTimeFormatter.BASIC_ISO_DATE),
    id % 1_000_000
);
```

生成效果：

| ID (PK) | QUERY_REFERENCE |
| ------- | --------------- |
| 1       | 20261216-000001 |
| 2       | 20261216-000002 |
| 3       | 20261216-000003 |
| 4       | 20261217-000004 |
| 5       | 20261217-000005 |
| 999999  | 20261218-999999 |
| 1000000 | 20261218-000000 |
| 1000001 | 20261218-000001 |

注意：第二天不会从 `000001` 重新开始，而是继续使用 PK 对应的数字。

## **3. Java + Spring Boot**

可以利用 DB2 的 `FINAL TABLE`，在执行 INSERT 的同时获取自动生成的 Primary Key 和创建时间。

```
@Service
@RequiredArgsConstructor
public class QueryService {

    private final JdbcTemplate jdbcTemplate;

    @Transactional
    public QueryResponse createQuery(String username) {

        String insertSql = """
            SELECT ID, CREATED_AT
            FROM FINAL TABLE (
                INSERT INTO QUERY_HISTORY (CREATED_BY)
                VALUES (?)
            )
            """;

        QueryIdentity identity = jdbcTemplate.queryForObject(
            insertSql,
            (rs, rowNum) -> new QueryIdentity(
                rs.getLong("ID"),
                rs.getTimestamp("CREATED_AT")
                  .toLocalDateTime()
            ),
            username
        );

        String queryReference = String.format(
            Locale.ROOT,
            "%s-%06d",
            identity.createdAt()
                    .format(DateTimeFormatter.BASIC_ISO_DATE),
            identity.id() % 1_000_000
        );

        jdbcTemplate.update("""
            UPDATE QUERY_HISTORY
            SET QUERY_REFERENCE = ?
            WHERE ID = ?
            """,
            queryReference,
            identity.id()
        );

        return new QueryResponse(queryReference);
    }
}
```

对应的 Java Records：

```
public record QueryIdentity(
    long id,
    LocalDateTime createdAt
) {}

public record QueryResponse(
    String queryReference
) {}
```

这里直接使用数据库生成的 `CREATED_AT`，避免 Java 和 DB2 的日期不一致。

## **4. Angular**

Backend 返回：

```
{
    "queryReference": "20261216-000001"
}
```

Angular 使用 Signal：

```
readonly queryReference = signal<string>('');
```

收到 Response 后：

```
this.queryReference.set(response.queryReference);
```

HTML：

```
<span>Query Reference: {{ queryReference() }}</span>
```

## **5. 还可以进一步简化：DB2 Generated Column**

如果你的 DB2 版本支持相应的 Generated Column 表达式，还可以考虑直接在数据库中定义：

```
QUERY_REFERENCE VARCHAR(15)
GENERATED ALWAYS AS (
    VARCHAR_FORMAT(CREATED_AT, 'YYYYMMDD')
    || '-'
    || DIGITS(DECIMAL(MOD(ID, 1000000), 6, 0))
)
```

这样 Java 连 `UPDATE` 都不需要执行，直接 INSERT 后获取流水号即可。不过需要验证你的 DB2 版本是否允许该表达式引用 Identity Column 和使用这些函数。

## **6. 两种方案对比**

| 特性          | Counter Table | Identity + MOD  |
| ------------- | ------------- | --------------- |
| 额外数据表    | 需要          | 不需要          |
| 每天从 1 开始 | 是            | 否              |
| 严格连续      | 可以          | 否              |
| 多实例部署    | 支持          | 支持            |
| 额外计数器锁  | 需要          | 不需要          |
| 实现复杂度    | 较高          | 低              |
| 每日唯一性    | 有事务保障    | UNIQUE 约束保障 |

**需要注意一个边界情况：** DB2 Identity 可能因为缓存、事务回滚等原因产生跳号。因此，即使每天实际查询次数不到 999999，也不能从数学上保证取模后绝不重复。`UNIQUE` constraint 可以阻止重复记录写入，但发生冲突时仍需要重试或报错。

如果你的系统每天实际上只有几百或者几千次查询，我认为 **Identity + MOD + UNIQUE Constraint** 是一个非常实用的轻量级方案。没有必要为了一个展示和审计用的 Reference Number 引入额外的计数器表。
