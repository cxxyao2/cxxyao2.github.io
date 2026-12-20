Useful phrases to practice before the meeting
Situation Natural English
介绍方案 I'd like to walk you through two design options.
比较优缺点 Let's go over the pros and cons of each approach.
提出自己的建议 My preference is the single-table approach.
表达取舍 There's a trade-off between simplicity and traceability.
允许跳号 Gaps in the sequence are acceptable.
应用崩溃 The application could crash before the audit record is inserted.
接受质疑 That's a valid concern.
同意对方建议 That's a good point. I'll take that into consideration.
暂不确定 I'll need to confirm that with the business team.
感谢反馈 I appreciate your feedback and suggestions.
更新设计 I'll incorporate your feedback into the design document.
提交审批 I'll send the updated design to the leads for review and approval.

# Mock Zoom Meeting — Query Audit Database Design Review

**Participants:**

- **You** — Developer / Presenter
- **David** — Development Lead
- **Sarah** — Backend Lead
- **Michael** — Database Lead

---

## 1. Opening — Greetings and Meeting Objective

**You:**

Good morning, everyone. Can you hear me okay?

**David:**

Yes, loud and clear.

**You:**

Great. Thanks, everyone, for joining.

Today, I'd like to walk you through two database design options for the Product Information Query audit feature.

I've reviewed several existing projects and looked at how they handle query auditing.

I noticed that most of them use a single audit table, but I wanted to explore another option as well.

I don't have a strong preference for either approach at this point.

The main purpose of this meeting is to compare the pros and cons, get your feedback, and understand what our standard practice is for this type of auditing.

I'll start with the requirements, then go through the proposed table structures, and finally discuss the trade-offs.

Please feel free to interrupt me if you have any questions.

**David:**

Sounds good. Let's get started.

---

## 2. Business Requirements

**You:**

Let me quickly summarize the business requirements.

The application allows users to query product information based on different search criteria.

For auditing purposes, we need to record completed queries, including both successful and failed executions.

Each audit record should contain:

- The query conditions
- The user who performed the query
- The execution status
- The number of records returned
- The start and completion timestamps
- A unique query reference number

The reference number should follow this format:

`XXAAA-YYYYMMDD-00001`

For example:

`XXAAA-20261219-00001`

The reference number must be unique, but it doesn't need to be consecutive.

In other words, gaps in the sequence are acceptable.

Also, the query conditions are expected to be approximately 2,000 bytes at most.

Based on these requirements, I've prepared two design options.

---

## 3. Option One — Single Audit Table

**You:**

The first option is to use a single audit table.

The application executes the query first, and once the execution finishes, we insert one audit record.

This applies to both successful and failed queries.

Let me share my screen.

Can everyone see the table structure?

**Sarah:**

Yes, we can see it.

**You:**

Great.

### Proposed Table: QUERY_AUDIT

| Column           | DB2 Data Type        | Description                  |
| ---------------- | -------------------- | ---------------------------- |
| ID               | BIGINT               | Auto-generated primary key   |
| QUERY_REFERENCE  | VARCHAR(40)          | Unique query reference       |
| REQUESTED_BY     | VARCHAR(100)         | User who performed the query |
| QUERY_CONDITIONS | VARCHAR(2000 OCTETS) | Query conditions in JSON     |
| STATUS           | VARCHAR(20)          | SUCCESS or FAILED            |
| RESULT_COUNT     | INTEGER              | Number of returned records   |
| STARTED_AT       | TIMESTAMP            | Query start time             |
| COMPLETED_AT     | TIMESTAMP            | Query completion time        |
| ERROR_MESSAGE    | VARCHAR(1000)        | Sanitized error details      |

**You:**

The main advantage of this approach is simplicity.

We only need one table and one INSERT operation.

There's no need for an additional table or a foreign key relationship.

It's also relatively easy to maintain.

However, there's one limitation I'd like to highlight.

If the application crashes while the query is still running, before the audit record is inserted, we may lose the audit information for that request.

That's the main concern with this approach.

**Sarah:**

So, let's say the query takes 30 seconds, and the application crashes after 20 seconds. We wouldn't have any audit record for that query, correct?

**You:**

Correct.

Since we only insert the audit record after execution, an application crash could result in a missing audit record.

Based on the current requirements, we're only required to record completed queries.

However, I'd like to confirm whether this limitation is acceptable from an auditing perspective.

---

## 4. Option Two — Two Audit Tables

**You:**

The second option is to separate the query request and the execution result into two tables.

The first table stores the query conditions and request information.

The second table stores the execution result, including the status and record count.

### Table 1: QUERY_REQUEST_AUDIT

| Column           | DB2 Data Type        | Description                  |
| ---------------- | -------------------- | ---------------------------- |
| ID               | BIGINT               | Auto-generated primary key   |
| QUERY_REFERENCE  | VARCHAR(40)          | Unique reference             |
| REQUESTED_BY     | VARCHAR(100)         | User who performed the query |
| QUERY_CONDITIONS | VARCHAR(2000 OCTETS) | Query conditions             |
| REQUESTED_AT     | TIMESTAMP            | Request timestamp            |

### Table 2: QUERY_RESULT_AUDIT

| Column           | DB2 Data Type | Description                  |
| ---------------- | ------------- | ---------------------------- |
| ID               | BIGINT        | Auto-generated primary key   |
| QUERY_REQUEST_ID | BIGINT        | Foreign key to request table |
| STATUS           | VARCHAR(20)   | SUCCESS or FAILED            |
| RESULT_COUNT     | INTEGER       | Number of returned records   |
| COMPLETED_AT     | TIMESTAMP     | Completion timestamp         |
| ERROR_MESSAGE    | VARCHAR(1000) | Sanitized error details      |

**You:**

With this approach, we insert the request record first and commit it before executing the query.

Once the query finishes, we insert the execution result into the second table.

The main advantage is better traceability.

Even if the application crashes during execution, we still have the original request record.

Also, the two tables separate the query request information from the execution outcome.

The downside is additional complexity.

We need two tables, two INSERT operations, and a foreign key relationship.

When retrieving the complete audit information, we may also need to join the two tables.

---

## 5. Lead Challenge — Why Not One Table with INSERT and UPDATE?

**Michael:**

I have a question.

Why do we need two tables?

Couldn't we just use one table, insert a record with a RUNNING status, and update it when the query finishes?

**You:**

Yes, absolutely. That's another valid approach.

We could insert the initial record with a RUNNING status and then update it to SUCCESS or FAILED after execution.

That would give us better traceability without introducing a second table.

One difference is that the two-table approach allows us to keep the records append-only.

However, the customer hasn't explicitly required an immutable audit log.

So I agree that a single table with INSERT and UPDATE is worth considering.

**Michael:**

Right. I think that would be simpler than maintaining two separate tables.

**You:**

That's a good point.

I'll include that as an alternative in the design document.

I'm also interested in understanding whether we have a standard pattern for this in our existing applications.

---

## 6. Lead Challenge — Why Use a DB2 Sequence?

**David:**

Can you explain why you're proposing a DB2 sequence instead of just using the identity column?

**You:**

Sure.

The identity column is used as the internal primary key.

The sequence is used to generate the business reference number.

For example:

`XXAAA-20261219-00001`

The date portion comes from the application, and the numeric portion comes from the DB2 sequence.

The advantage is that we can generate the reference number before inserting the audit record.

If we use the identity column to generate the reference number, we would need additional logic because the identity value is normally generated during the INSERT.

Using a separate sequence keeps the implementation straightforward.

**Michael:**

What happens if the transaction fails? Will DB2 reuse that sequence number?

**You:**

No. DB2 sequence values are not rolled back when a transaction fails.

For example, if sequence number 100 is generated and the transaction fails, that number may be skipped.

The next generated number could be 101.

But that's acceptable because the customer only requires unique reference numbers.

They don't require gap-free numbering.

**Michael:**

What about sequence caching?

**You:**

I'm proposing `CACHE 20` to improve sequence generation performance.

DB2 can cache sequence values, which reduces the overhead of generating new numbers.

If the database restarts, some unused cached values may be lost.

That could introduce additional gaps.

Again, gaps are acceptable for our requirements.

I would also use `NO CYCLE` to prevent the sequence from restarting automatically after reaching its maximum value.

**Sarah:**

What happens when the sequence exceeds five digits?

**You:**

That's something we should clarify with the business team.

If we use a minimum five-digit format, the sequence can continue growing beyond 99999.

For example, it would become 100000.

If exactly five digits are required, we'll need to define how to handle that limit.

I'll add that as an open question in the design document.

---

## 7. Lead Challenge — Why VARCHAR(2000) Instead of CLOB?

**Michael:**

Why did you choose VARCHAR instead of CLOB for the query conditions?

**You:**

Based on the current requirements, the query conditions are expected to be no more than approximately 2,000 bytes.

Since we're storing a relatively small JSON payload, VARCHAR should be sufficient.

I'm proposing `VARCHAR(2000 OCTETS)` to make the byte limit explicit.

However, if we expect the query conditions to grow significantly, CLOB would provide more flexibility.

**Michael:**

What if the JSON contains non-English characters?

**You:**

Good question.

Since we're using UTF-8, some characters can take multiple bytes.

So 2,000 characters don't necessarily equal 2,000 bytes.

We should validate the UTF-8 byte length before inserting the JSON.

If the requirement actually means 2,000 characters rather than bytes, we should adjust the column definition.

**Sarah:**

Are we storing the actual query results in the audit table?

**You:**

No, we're only storing the result count.

For example, if a query returns 150 records, we'll store 150 in the RESULT_COUNT column.

We're not planning to duplicate the actual product data in the audit table.

That should help keep the audit table relatively small.

**Sarah:**

And what happens if the query fails?

**You:**

For a failed query, the status would be FAILED, and the result count would be NULL.

I think it's important to distinguish between zero results and a failed query.

Zero means the query succeeded but didn't find any matching records.

NULL means the query failed, so there's no valid result count.

---

## 8. Lead Challenge — Audit Failure Handling

**David:**

What happens if the query succeeds but the audit INSERT fails?

**You:**

Based on our current design assumption, we would still allow the query results to be returned to the user.

However, we should log the audit persistence failure separately.

We could also consider adding a retry or recovery mechanism if needed.

**David:**

But doesn't that mean some successful queries might not have audit records?

**You:**

Yes, that's correct.

There's a trade-off between system availability and audit completeness.

If the audit record is mandatory for compliance, we may need to treat audit persistence failures differently.

I think that's something we should confirm with the business team.

For now, I'm treating audit persistence failures as non-blocking, but I'll clearly document that assumption.

**Sarah:**

Would you put the audit INSERT in a separate transaction?

**You:**

Yes, that's my plan.

I'd like to keep the audit persistence logic separate from the query execution logic.

In Spring Boot, we can use a separate service with `REQUIRES_NEW` transaction propagation.

That way, the audit operation has its own transaction boundary.

However, we would still need proper exception handling and logging if the audit transaction fails.

---

## 9. Final Comparison — Asking for the Leads' Opinions

**You:**

Let me summarize the two main options.

| Criteria               | Single Table        | Two Tables            |
| ---------------------- | ------------------- | --------------------- |
| Complexity             | Low                 | Medium                |
| Database operations    | One INSERT          | Two INSERTs           |
| Query conditions       | Stored              | Stored                |
| Result count           | Stored              | Stored                |
| Crash during execution | Request may be lost | Request preserved     |
| Additional JOIN        | No                  | Usually yes           |
| Maintenance            | Simpler             | More complex          |
| Traceability           | Completed queries   | Requests and outcomes |

**You:**

As I mentioned earlier, I've reviewed several existing projects, and I noticed that most of them use the single-table approach.

However, I don't have a strong preference for either option at this point.

I wanted to bring both options to the table rather than make the decision on my own.

I'd really like to hear your thoughts, especially regarding our company's standard practices.

**How do we typically handle this in our other applications?**

Do we have an established design pattern for query auditing that we should follow?

**David:**

That's a good question.

From what I've seen, we generally prefer simpler designs unless there's a specific requirement for more detailed auditing.

**You:**

That makes sense.

One of my concerns with the single-table approach is the possibility of losing an audit record if the application crashes during query execution.

I'm wondering whether that's an acceptable risk in our environment.

Or do we normally capture the initial request before executing the query?

**Michael:**

In most of our applications, we use a single table.

Sometimes we insert the initial record and update it later.

It really depends on the auditing requirements.

**You:**

I see.

So it sounds like a single table is fairly common in our existing applications, but the exact implementation depends on the level of traceability we need.

Would you recommend following that existing pattern for consistency?

Or do you think separating the request and result into two tables would be more appropriate for this feature?

**Sarah:**

Personally, I'd lean toward following our existing design patterns.

Unless the business specifically requires us to capture every query attempt, I don't think we need to introduce additional complexity.

**You:**

That sounds reasonable.

I agree that consistency with our existing applications is important.

At the same time, I wanted to make sure we're not overlooking any auditing requirements.

That's why I thought it would be useful to review both approaches together.

**David:**

I think that's the right approach.

Let's document the trade-offs and confirm the auditing expectations with the business team.

Then we can make the final decision.

**You:**

Sounds good. Thanks for the feedback.

---

## 10. Closing — Next Steps and Approval

**You:**

Before we wrap up, let me quickly summarize the next steps.

Based on today's discussion, I'll update the design document to include:

1. The comparison between the single-table and two-table approaches.
2. The alternative single-table approach using INSERT and UPDATE.
3. The DB2 sequence configuration and reference number format.
4. The query condition size limit and data type considerations.
5. The audit failure handling strategy.
6. Any assumptions, limitations, and open questions we've identified.

I'll also check with the business team on the outstanding requirements, particularly the reference number format and audit completeness expectations.

Once I've incorporated your feedback, I'll share the updated design document with the development leads for review and approval.

I'll hold off on finalizing the implementation until we have approval.

Does anyone have any other questions or concerns before we wrap up?

**David:**

Nothing else from me. Thanks for putting this together.

**Sarah:**

Looks good. Thanks.

**Michael:**

Thanks. Please send us the updated design once it's ready.

**You:**

Will do.

Thanks again, everyone. I really appreciate your time, feedback, and suggestions.

Have a great rest of your day!

**David:**

Thanks. You too.

**Sarah:**

Bye, everyone.

**Michael:**

Bye.

**You:**

Bye, everyone!

_End of meeting._
