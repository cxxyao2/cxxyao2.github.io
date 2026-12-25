你使用的是 `write-excel-file`**（version 4.1.23）**，而不是 ExcelJS。这是两个不同的 npm packages。

对于 `write-excel-file`，同样需要区分 Excel 文件格式的硬性限制和 package 实际能够处理的数据量。

## **1. Excel 文件的最大行数**

| 项目                                       | 最大限制  |
| ------------------------------------------ | --------- |
| 每个 Sheet 最大行数                        | 1,048,576 |
| 每个 Sheet 最大数据行数（包含一行 Header） | 1,048,575 |
| 每个 Sheet 最大列数                        | 16,384    |

因此，从 Excel 文件格式上来说，100 万行数据库记录可以放在一个 Sheet 中。

但是，这并不意味着 `write-excel-file` 一定能够成功生成包含 100 万行数据的 Excel 文件。

来源：[Microsoft Excel specifications and limits](https://support.microsoft.com/en-us/excel/excel-specifications-and-limits?utm_source=chatgpt.com)。

## **2. write-excel-file 4.1.23 官方性能测试**

我查阅了该版本的 npm 官方文档。官方文档**没有明确规定 package 自身的最大行数限制**，但提供了以下性能测试结果：

| 生成的 Excel 文件大小 | Browser | Node.js |
| --------------------- | ------- | ------- |
| 1 MB                  | 0.2 秒  | 0.2 秒  |
| 10 MB                 | 1.5 秒  | 1.5 秒  |
| 50 MB                 | 8 秒    | 8 秒    |

0 秒3 秒6 秒9 秒1 MB10 MB50 MB

来源：[write-excel-file 4.1.23 — npm 官方文档](https://www.npmjs.com/package/write-excel-file?activeTab=dependencies&utm_source=chatgpt.com)。

注意，官方测试使用的是文件大小，而不是数据行数，也没有公布百万行数据的浏览器内存峰值。

## **3. 4.1.23 版本的特点**

这个版本支持 Web Workers，并且提供了以下 API：

**Angular / Browser：**

```typescript
import writeExcelFile from "write-excel-file/browser";

await writeExcelFile(data, {
  columns,
}).toFile("results.xlsx");
```

**Node.js：**

```typescript
import writeExcelFile from "write-excel-file/node";

await writeExcelFile(data, {
  columns,
}).toFile("results.xlsx");
```

Node.js 版本还支持：

```typescript
.toStream()
.toBuffer()
.toArrayBuffer()
```

Web Workers 可以减轻浏览器主线程的负担，但是不能消除内存限制。另外，支持输出 Stream 并不意味着可以逐行读取数据库、保持恒定内存占用。

[image](https://www.google.com/s2/favicons?domain=https://www.npmjs.com&sz=32)

npm+1

## **4. 百万行数据会占用多少内存？**

假设每个字段平均包含 20 Bytes 的原始数据：

| 数据行数  | 列数 | 单元格数量 | 原始数据量 |
| --------- | ---- | ---------- | ---------- |
| 10,000    | 20   | 20 万      | 4 MB       |
| 50,000    | 20   | 100 万     | 20 MB      |
| 100,000   | 20   | 200 万     | 40 MB      |
| 250,000   | 20   | 500 万     | 100 MB     |
| 500,000   | 20   | 1,000 万   | 200 MB     |
| 1,000,000 | 20   | 2,000 万   | 400 MB     |

实际内存占用可能远高于原始数据量，因为还需要考虑：

- HTTP Response JSON
- JavaScript Objects
- Excel Cell Objects
- XML Generation
- ZIP Compression
- Blob / ArrayBuffer
- Web Worker 的数据传递开销

## **5. 我建议你的 Application 设置多少行限制？**

假设使用 Angular + `write-excel-file 4.1.23`，每行包含 10～20 个字段。

| 数据行数  | 建议               |
| --------- | ------------------ |
| 10,000    | 低风险             |
| 50,000    | 建议作为初始上限   |
| 100,000   | 需要性能测试       |
| 250,000   | 较高风险           |
| 500,000   | 不建议前端直接生成 |
| 1,000,000 | 建议后端生成       |

这些是建议的工程设计阈值，不是官方限制，也不是我对该版本实际进行压力测试得出的结果。

## **6. 如何测试这个 package 的实际极限？**

你可以直接在 Angular 中创建一个 Benchmark，不需要连接数据库。

```typescript
import writeExcelFile from "write-excel-file/browser";

async function testExcelExport(
  rowCount: number,
  columnCount: number,
): Promise<void> {
  const startTime = performance.now();

  const data = Array.from({ length: rowCount }, (_, rowIndex) =>
    Array.from(
      { length: columnCount },
      (_, colIndex) => `Row ${rowIndex} - Col ${colIndex}`,
    ),
  );

  const blob = await writeExcelFile(data).toBlob();

  const endTime = performance.now();

  console.log({
    rows: rowCount,
    columns: columnCount,
    totalCells: rowCount * columnCount,
    fileSizeMB: blob.size / 1024 / 1024,
    executionTimeSeconds: (endTime - startTime) / 1000,
  });
}
```

然后分别执行以下测试，建议每次测试完成后刷新页面，再执行下一次：

```typescript
await testExcelExport(10000, 20);

await testExcelExport(50000, 20);

await testExcelExport(100000, 20);

await testExcelExport(250000, 20);

await testExcelExport(500000, 20);

await testExcelExport(1000000, 20);
```

同时打开 Chrome DevTools → Performance Monitor，观察 JavaScript Heap Size，并通过 Chrome Task Manager 观察页面及 Worker 的内存占用。

## **7. 公司内部 Release Review 的英文说明**

如果你需要在公司的技术评审会议中解释这个限制，可以这样说：

> Although Excel supports up to 1,048,576 rows per worksheet, the write-excel-file package does not specify a fixed maximum number of rows in its documentation.
>
> The practical limitation depends on the browser's available memory, the number of columns, the size of the data, and the complexity of the spreadsheet.
>
> I propose setting an initial export limit of 50,000 records. We can adjust this threshold based on performance testing results. For larger datasets, we should consider server-side Excel generation.

**最终结论：**`write-excel-file 4.1.23`**&#x20;没有公布固定的最大行数限制。单个 Sheet 的理论上限是 1,048,576 行，但实际生产环境的安全上限必须通过 Performance Testing 确定。**
