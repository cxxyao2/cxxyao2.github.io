这个更新可以称为 **Username Validation Enhancement** 或者 **LDAP Query Security Enhancement**。

主要涉及两个安全风险：

- **LDAP injection**：LDAP 注入攻击。
- **Directory enumeration**：通过查询目录服务枚举用户账号，获取本不应该暴露的用户信息。 /ɪˌnuː.məˈreɪ.ʃən/

建议在刚才的 production release review meeting 中，介绍完 SQL Injection 的修复之后，自然过渡到这个更新。

## **1. Background — 介绍现有问题**

**You:**

Moving on to the second security enhancement, this change is related to username validation and LDAP directory lookups.

In the existing implementation, we extract the username from the token and use it to query the LDAP directory without sufficient input validation.

If the username contains wildcard characters, such as an asterisk, or other unexpected special characters, it could potentially lead to unintended directory search results.

This introduces potential security risks, including directory enumeration and LDAP injection.

**中文：**

接下来介绍第二项安全增强，这项修改涉及用户名验证和 LDAP 目录查询。

在现有实现中，我们从 token 中提取用户名，并在没有充分验证输入的情况下使用它查询 LDAP 目录。

如果用户名包含通配符（例如星号）或其他不符合预期的特殊字符，可能导致非预期的目录查询结果，从而带来目录枚举和 LDAP 注入的安全风险。

## **2. Solution — 介绍解决方案**

**You:**

To address this issue, we've introduced an additional validation layer before performing any LDAP directory lookup.

We use a regular expression to ensure that the username conforms to the expected format and contains only permitted characters.

If the username contains wildcard characters or any disallowed special characters, the application will reject the request immediately and throw an exception without querying the LDAP directory.

If the username passes the validation, we'll proceed with the LDAP lookup.

If no matching user is found in the directory, the application will throw an unknown user exception.

This enhancement helps mitigate the risks of directory enumeration and LDAP injection by preventing invalid usernames from reaching the LDAP directory.

No changes to the existing behavior are expected for valid users.

## **3. Processing flow — 处理流程**

你也可以在会议中分享这个流程图，帮助两位 Tech Lead 快速理解修改内容。

## **4. Potential questions from Tech Leads — 模拟问答**

**Tech Lead A:**

What happens if the username contains a wildcard character?

**You:**

The request will be rejected immediately. No LDAP query will be executed in this case.

**Tech Lead B:**

What if the username is valid but doesn't exist in the directory?

**You:**

In that case, we'll perform the LDAP lookup, but if no matching user is found, we'll throw an unknown user exception.

**Tech Lead A:**

Could this change potentially affect legitimate users?

**You:**

As long as the username conforms to our existing username format, no functional impact is expected. We should make sure that the regular expression covers all legitimate username formats used within the organization.

**Tech Lead B:**

What is the rollback plan for this change?

**You:**

If we encounter any critical issues during or after the deployment, we'll roll back to the previous stable version.

However, since rolling back would reintroduce the original security risks, we'll assess the impact and determine whether any temporary mitigation measures are required.

## **5. Closing — 结合两个项目结束会议**

**You:**

So, to summarize, this release includes two security enhancements.

The first one addresses SQL injection by replacing string concatenation with parameterized SQL queries.

The second one strengthens username validation before performing LDAP directory lookups.

Both changes are intended to improve application security while preserving existing business functionality.

That covers all the changes planned for this release.

Do either of you have any questions or concerns before we proceed with the production deployment?

**Tech Lead A:**

No questions from my side.

**Tech Lead B:**

Everything looks good to me.

**You:**

Great. In that case, we'll proceed with the deployment as scheduled.

Thanks again for your time. I'll keep you both informed of the deployment status.

Have a great rest of your day!

## **6. 值得掌握的英语表达**

| 英语表达                                 | 中文含义               |
| ---------------------------------------- | ---------------------- |
| Moving on to the second enhancement      | 接下来介绍第二项改进   |
| extract the username from the token      | 从 token 中提取用户名  |
| introduce an additional validation layer | 引入额外的验证层       |
| conform to the expected format           | 符合预期格式           |
| wildcard characters                      | 通配符                 |
| permitted characters                     | 允许的字符             |
| disallowed special characters            | 不允许的特殊字符       |
| reject the request immediately           | 立即拒绝请求           |
| perform an LDAP lookup                   | 执行 LDAP 查询         |
| pass the validation                      | 通过验证               |
| no matching user is found                | 没有找到匹配用户       |
| throw an exception                       | 抛出异常               |
| legitimate users                         | 合法用户               |
| unintended search results                | 非预期的查询结果       |
| reintroduce the original security risks  | 重新引入原有的安全风险 |
| preserve existing business functionality | 保留现有业务功能       |

## **7. 技术方面的小建议**

在实际会议中，建议使用 **mitigate the risk of LDAP injection**，而不是 **completely prevent LDAP injection**。

因为正则表达式验证只是其中一层安全防护，完整的安全方案通常还包括：

- 对用户名使用 Allowlist（白名单）验证，而不是仅仅禁止几个特殊字符。
- 对 LDAP Search Filter 进行正确的 escaping。
- 验证 token 的签名、有效期及签发者。
- 对外部调用者返回统一的认证失败信息，避免通过不同的错误信息判断用户名是否存在；内部仍然可以抛出 UnknownUserException 并记录日志。

我在会议模拟中没有假定你们使用了这些额外的安全措施，因此没有把它们描述为已经实现的功能。
