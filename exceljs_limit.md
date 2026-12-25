你使用的 **ExcelJS（npm package）** 可以处理百万行数据，但是需要区分两个限制：

- **Excel 文件格式本身的最大行数限制。**
- **ExcelJS 生成文件时的内存和性能限制。**

## **1. Excel 最大支持多少行？**

对于 `.xlsx` 格式：

| 项目                         | 最大限制                     |
| ---------------------------- | ---------------------------- |
| 每个 Worksheet 最大行数      | 1,048,576                    |
| 每个 Worksheet 最大列数      | 16,384                       |
| 每个单元格最大字符数         | 32,767                       |
| Workbook 中的 Worksheet 数量 | 主要取决于可用内存和系统资源 |

如果第一行是 Header，那么每个 Worksheet 最多可以保存 **1,048,575 行数据库记录**。

如果数据库有 300 万行数据，可以分成三个 Worksheet，或者三个独立的 Excel 文件。

但是，ExcelJS 能否顺利生成这么大的文件，则是另外一个问题。

官方依据：[Microsoft Excel specifications and limits](https://support.microsoft.com/en-us/excel/excel-specifications-and-limits?utm_source=chatgpt.com)。

[image](https://www.google.com/s2/favicons?domain=https://support.microsoft.com&sz=32)

Microsoft Support

## **2. ExcelJS 的两种生成方式**

### **方式 A：普通模式（Document Workbook）**

你目前可能使用的是这种方式：

```typescript
import ExcelJS from "exceljs";

const workbook = new ExcelJS.Workbook();
const worksheet = workbook.addWorksheet("Results");

worksheet.addRows(data);

const buffer = await workbook.xlsx.writeBuffer();
```

这种方式会将整个 Workbook 构建在内存中，然后生成 Excel 文件。

假设你有 100 万行数据，每行 20 列：

数据库记录

# **1,000,000**

每行字段

# **20**

需要处理的单元格数量

# **20,000,000**

这意味着 ExcelJS 需要处理大量 JavaScript 对象，以及 XML 生成、ZIP 压缩和 Buffer 分配。

可能出现以下问题：

- 浏览器页面卡死（Browser Freeze）。
- 内存不足（Out of Memory）。
- 浏览器崩溃（Browser Crash）。
- 文件生成时间过长。
- API 请求超时（Request Timeout）。

ExcelJS 的 GitHub 上已经有用户报告过在浏览器中导出 25 万行数据时发生崩溃的问题。

[image](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)

GitHub+1

### **方式 B：流式模式（Streaming Workbook Writer）**

ExcelJS 提供了专门处理大型 Excel 文件的方式：

```typescript
const workbook = new ExcelJS.stream.xlsx.WorkbookWriter({
  filename: "large-export.xlsx",
  useStyles: false,
  useSharedStrings: false,
});

const worksheet = workbook.addWorksheet("Results");

worksheet.addRow(["ID", "Name", "Price"]).commit();

for (let i = 1; i <= 1000000; i++) {
  worksheet.addRow([i, `Product ${i}`, 100]).commit();
}

worksheet.commit();

await workbook.commit();
```

这里最重要的是：

```typescript
worksheet.addRow(data).commit();
```

每次写入一行后进行 commit，ExcelJS 就可以释放已经提交的行对象，而不需要一直保留整个 Workbook 的行数据。

这种方式显著降低内存压力，但并不保证内存占用恒定。

**注意：ExcelJS 的 Streaming Workbook Writer 主要用于 Node.js 后端，标准浏览器版本不支持这种流式 Workbook API。**&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com&sz=32)

GitHub+1

官方文档：[ExcelJS GitHub](https://github.com/exceljs/exceljs?utm_source=chatgpt.com)

## **3. 实际项目中，建议限制多少行？**

如果你是在 Angular 前端使用 ExcelJS，我建议采用以下初始设计标准。假设每行有 10～30 列普通业务数据：

| 数据行数       | Angular + ExcelJS | 建议              |
| -------------- | ----------------- | ----------------- |
| 1,000          | 低风险            | 前端生成          |
| 10,000         | 通常可行          | 前端生成          |
| 50,000         | 需要测试          | 前端生成          |
| 100,000        | 存在风险          | 考虑后端生成      |
| 250,000        | 高风险            | 后端生成          |
| 500,000        | 不推荐            | 后端流式生成      |
| 1,000,000      | 不推荐            | 后端流式生成      |
| 超过 1,048,575 | 超过单表容量      | 多 Sheet 或多文件 |

这些数字是我建议的工程设计参考值，**不是 ExcelJS 官方规定的限制，也不是实际压测结果**。最终取决于列数、字符串长度、单元格样式、浏览器及计算机内存。

## **4. 针对你的 Angular + Spring Boot + DB2 项目**

你之前的项目是使用 Angular 展示数据库查询结果，并且提供 Excel 下载功能。对于百万行级别的数据，我建议将 Excel 导出放到 Java 后端实现。

不推荐的架构

数据库结果、JSON 对象、Workbook 和文件 Buffer 都可能占用大量内存。

推荐的架构

后端分批读取数据库，流式生成 Excel，浏览器直接下载文件。

Java 中可以使用 Apache POI 的 `SXSSFWorkbook`：

```java
SXSSFWorkbook workbook = new SXSSFWorkbook(500);
```

这里的 `500` 表示每个工作表的行访问窗口大小。超出窗口的旧行会被写入临时文件，而不是将百万行全部保留在 JVM 内存中。

当然，后端也需要考虑临时文件的磁盘空间、数据库查询时间、并发下载和资源清理。

## **5. 建议的 Production 限制**

对于公司内部 Application，我建议将 UI 查询和 Excel 导出设置成不同的限制。

| 功能                  | 建议初始配置        |
| --------------------- | ------------------- |
| UI 每页显示记录数     | 100                 |
| UI 最大可查询记录数   | 10,000              |
| 前端 ExcelJS 导出上限 | 50,000              |
| 后端单 Sheet 导出上限 | 1,000,000           |
| JDBC Fetch Size       | 1,000               |
| 超大型文件导出        | Asynchronous Export |
| 超过单 Sheet 容量     | Multiple Worksheets |

这些配置可以在 QA 环境中通过 Performance Testing 和 Load Testing 进一步调整。

## **6. 估算你的数据量**

### **Excel 数据量计算器**

数据库记录数

每行字段数量

每个字段平均数据大小（Bytes）

总单元格数量

# **20,000,000**

原始字段数据量

# **600 MB**

最少 Worksheet 数量

# **1**

单 Sheet 容量检查

未超过行数限制

原始字段数据量不包含 JSON、JavaScript 对象、XML、样式等额外开销，也不等于最终 Excel 文件大小或实际内存占用。

**总结：** ExcelJS 并没有一个统一的、适用于所有运行环境的最大数据行数。Excel 本身每个 Sheet 支持约 104 万行，但是如果你是在 Angular 前端使用 ExcelJS 的 `writeBuffer()`，我不建议直接处理百万行数据。对于你的技术架构，使用 Spring Boot + Apache POI SXSSF 在后端生成文件会更加合理。
