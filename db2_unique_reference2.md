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

可以。**DB2 Sequence 支持手动重置，也支持达到最大值后自动循环。** 不需要删除并重新创建 Sequence。

## **1. 手动重置 Sequence**

```
ALTER SEQUENCE QUERY_REF_SEQ
    RESTART WITH 1;
```

下一次执行：

```
VALUES NEXT VALUE FOR QUERY_REF_SEQ;
```

就会返回 `1`。

也可以重置为任意合法的指定数字：

```
ALTER SEQUENCE QUERY_REF_SEQ
    RESTART WITH 500;
```

下一次返回 `500`，再下一次返回 `501`。

重置 Sequence 不会修改 Audit Table 中已经保存的记录。

## **2. 自动循环重置**

创建 Sequence 时设置 `CYCLE`：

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

执行效果：

| 当前值 | 下一个值 |
| ------ | -------- |
| 999997 | 999998   |
| 999998 | 999999   |
| 999999 | 1        |
| 1      | 2        |

DB2 会自动完成循环，不需要 Java 干预。

## **3. 每天凌晨自动重置**

如果你希望每天从 `000001` 开始，可以通过企业现有的 Job Scheduler，在每天凌晨执行：

```
ALTER SEQUENCE QUERY_REF_SEQ RESTART WITH 1;
```

例如每天凌晨 `00:00` 执行一次。

| 日期       | QUERY_REFERENCE |
| ---------- | --------------- |
| 2026-12-16 | 20261216-000001 |
| 2026-12-16 | 20261216-000002 |
| 2026-12-16 | 20261216-000003 |
| 2026-12-17 | 20261217-000001 |
| 2026-12-17 | 20261217-000002 |

不过需要处理凌晨查询与重置操作之间的并发问题，并确保重置任务只执行一次。DB2 Sequence 本身没有按照日期自动重置的属性。

## **4. 针对你的项目，我建议不主动重置**

因为你的需求是 Audit Table，并且不要求每天严格从 `000001` 开始，所以建议：

- 使用独立的 DB2 Sequence。
- 设置 `MAXVALUE 999999` 和 `CYCLE`。
- 使用 `UNIQUE` constraint 保护 `QUERY_REFERENCE`。
- 不需要额外的 Table。
- 不需要 Scheduled Job。
- 不需要 UPDATE。
- 不需要 Java 管理序列状态。

需要注意的是，事务回滚也会消耗 Sequence 数值，因此循环后理论上仍可能在同一天发生冲突，需要处理唯一约束异常。

只要业务允许跳号，这种设计就比较简单，维护成本也低。

DB2 Sequence **只有在执行&#x20;**`NEXT VALUE FOR`**&#x20;时才会自动增加**，并不是每次 INSERT 或 SELECT 都会增加。

假设创建了以下 Sequence：

```
CREATE SEQUENCE QUERY_REF_SEQ
    START WITH 1
    INCREMENT BY 1;
```

## **1. 哪些操作会使 Sequence 增加？**

### **情况 A：直接获取下一个值**

```
VALUES NEXT VALUE FOR QUERY_REF_SEQ;
```

每执行一次，就消耗一个序号。

```
第一次执行：1
第二次执行：2
第三次执行：3
```

### **情况 B：在 INSERT 中使用**

```
INSERT INTO QUERY_AUDIT (
    QUERY_REFERENCE,
    CREATED_BY
)
VALUES (
    VARCHAR_FORMAT(CURRENT DATE, 'YYYYMMDD')
    || '-'
    || DIGITS(DECIMAL(NEXT VALUE FOR QUERY_REF_SEQ, 6, 0)),
    'John'
);
```

每插入一条记录，就会获取一个新的 Sequence 值。

### **情况 C：获取序号后，Transaction Rollback**

```
VALUES NEXT VALUE FOR QUERY_REF_SEQ;
-- 返回 4

ROLLBACK;

VALUES NEXT VALUE FOR QUERY_REF_SEQ;
-- 返回 5，而不是 4
```

**Sequence 不受事务回滚影响。** 已经分配出去的数字不会被收回。

## **2. 哪些操作不会使 Sequence 增加？**

| 操作                           | Sequence 是否增加    |
| ------------------------------ | -------------------- |
| 普通 SELECT 查询               | 否                   |
| 普通 INSERT（未引用 Sequence） | 否                   |
| 普通 UPDATE                    | 否                   |
| 普通 DELETE                    | 否                   |
| `NEXT VALUE FOR`               | 是                   |
| `PREVIOUS VALUE FOR`           | 否                   |
| COMMIT                         | 否                   |
| ROLLBACK                       | 否                   |
| Java Backend 重启              | 不会因重启而主动增加 |

其中：

```
VALUES PREVIOUS VALUE FOR QUERY_REF_SEQ;
```

获取当前数据库连接中最近一次分配的 Sequence 值，不会产生新的序号。该连接必须已经获取过该 Sequence 的值。

## **3. 多个 Java Backend 实例同时调用呢？**

Java Instance A

NEXT VALUE

Java Instance B

NEXT VALUE

Java Instance C

NEXT VALUE

**DB2 — QUERY_REF_SEQ**

数据库统一管理序号分配

Instance A

# **101**

Instance B

# **102**

Instance C

# **103**

示例分配顺序，实际哪个实例先获得号码取决于并发执行顺序。

DB2 自动处理并发访问。在序列未循环或重置的情况下，不会将同一个序号分配给两个请求。

不需要 Java 使用 `synchronized`、`AtomicInteger` 或其他锁机制。

## **4. 对于你的 Audit Table**

你只需要在 INSERT SQL 中使用：

```
NEXT VALUE FOR QUERY_REF_SEQ
```

这样，每次保存 Audit Record 时，DB2 就会分别完成：

- Identity 自动生成 Primary Key。
- Sequence 自动生成业务流水号。
- 拼接日期并补齐六位数字。
- 一次 INSERT 保存所有字段。

两个自动递增机制完全独立，互不影响。

**Sequence 可以理解为一个由 DB2 持久化管理、支持并发访问的全局计数器。** 只要没有其他程序调用这个 Sequence，它就只会在你的审计记录 INSERT 尝试获取序号时递增。即使 INSERT 最终失败，也可能消耗序号。
DB2 Sequence **只有在执行&#x20;**`NEXT VALUE FOR`**&#x20;时才会自动增加**，并不是每次 INSERT 或 SELECT 都会增加。

假设创建了以下 Sequence：

```
CREATE SEQUENCE QUERY_REF_SEQ
    START WITH 1
    INCREMENT BY 1;
```

## **1. 哪些操作会使 Sequence 增加？**

### **情况 A：直接获取下一个值**

```
VALUES NEXT VALUE FOR QUERY_REF_SEQ;
```

每执行一次，就消耗一个序号。

```
第一次执行：1
第二次执行：2
第三次执行：3
```

### **情况 B：在 INSERT 中使用**

```
INSERT INTO QUERY_AUDIT (
    QUERY_REFERENCE,
    CREATED_BY
)
VALUES (
    VARCHAR_FORMAT(CURRENT DATE, 'YYYYMMDD')
    || '-'
    || DIGITS(DECIMAL(NEXT VALUE FOR QUERY_REF_SEQ, 6, 0)),
    'John'
);
```

每插入一条记录，就会获取一个新的 Sequence 值。

### **情况 C：获取序号后，Transaction Rollback**

```
VALUES NEXT VALUE FOR QUERY_REF_SEQ;
-- 返回 4

ROLLBACK;

VALUES NEXT VALUE FOR QUERY_REF_SEQ;
-- 返回 5，而不是 4
```

**Sequence 不受事务回滚影响。** 已经分配出去的数字不会被收回。

## **2. 哪些操作不会使 Sequence 增加？**

| 操作                           | Sequence 是否增加    |
| ------------------------------ | -------------------- |
| 普通 SELECT 查询               | 否                   |
| 普通 INSERT（未引用 Sequence） | 否                   |
| 普通 UPDATE                    | 否                   |
| 普通 DELETE                    | 否                   |
| `NEXT VALUE FOR`               | 是                   |
| `PREVIOUS VALUE FOR`           | 否                   |
| COMMIT                         | 否                   |
| ROLLBACK                       | 否                   |
| Java Backend 重启              | 不会因重启而主动增加 |

其中：

```
VALUES PREVIOUS VALUE FOR QUERY_REF_SEQ;
```

获取当前数据库连接中最近一次分配的 Sequence 值，不会产生新的序号。该连接必须已经获取过该 Sequence 的值。

## **3. 多个 Java Backend 实例同时调用呢？**

Java Instance A

NEXT VALUE

Java Instance B

NEXT VALUE

Java Instance C

NEXT VALUE

**DB2 — QUERY_REF_SEQ**

数据库统一管理序号分配

Instance A

# **101**

Instance B

# **102**

Instance C

# **103**

示例分配顺序，实际哪个实例先获得号码取决于并发执行顺序。

DB2 自动处理并发访问。在序列未循环或重置的情况下，不会将同一个序号分配给两个请求。

不需要 Java 使用 `synchronized`、`AtomicInteger` 或其他锁机制。

## **4. 对于你的 Audit Table**

你只需要在 INSERT SQL 中使用：

```
NEXT VALUE FOR QUERY_REF_SEQ
```

这样，每次保存 Audit Record 时，DB2 就会分别完成：

- Identity 自动生成 Primary Key。
- Sequence 自动生成业务流水号。
- 拼接日期并补齐六位数字。
- 一次 INSERT 保存所有字段。

两个自动递增机制完全独立，互不影响。

**Sequence 可以理解为一个由 DB2 持久化管理、支持并发访问的全局计数器。** 只要没有其他程序调用这个 Sequence，它就只会在你的审计记录 INSERT 尝试获取序号时递增。即使 INSERT 最终失败，也可能消耗序号。
