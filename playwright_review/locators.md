在 **Playwright Test + TypeScript** 中，编写稳定、可维护的 E2E Test，最重要的是掌握三个方面：

- **Reliable Locators**：可靠的元素定位。
- **Auto-waiting & Web-first Assertions**：自动等待和自动重试断言。
- **State Verification**：验证用户操作前后的业务状态变化。

下面以企业级 Angular Application 中的 Transaction Search、DataGrid 和 Navigation 为例。

# **1. Locator 的 10 个 Best Practices**

## **1.1 优先使用 getByRole()**

这是 Playwright 最推荐的定位方式之一，尤其适合 Button、Header、Link、Checkbox 等具有语义的 HTML 元素。

```typescript
const searchButton = page.getByRole("button", {
  name: "Search",
  exact: true,
});

const heading = page.getByRole("heading", {
  name: "Transaction Search",
  level: 1,
});

const link = page.getByRole("link", {
  name: "Dashboard",
});

const checkbox = page.getByRole("checkbox", {
  name: "Include inactive records",
});

await searchButton.click();
await expect(heading).toBeVisible();
```

常用的 Role：

| HTML Element              | Playwright Role               |
| ------------------------- | ----------------------------- |
| `<button>`                | `button`                      |
| `<h1>` – `<h6>`           | `heading`                     |
| `<input type="text">`     | `textbox`                     |
| `<input type="checkbox">` | `checkbox`                    |
| `<input type="radio">`    | `radio`                       |
| `<input type="number">`   | `spinbutton`                  |
| `<select>`                | `combobox`                    |
| `<a href="...">`          | `link`                        |
| `<table>`                 | `table`                       |
| `<tr>`                    | `row`                         |
| `<td>`                    | `cell`                        |
| `<th>`                    | `columnheader` 或 `rowheader` |
| `<dialog>`                | `dialog`                      |

`getByRole()` 中的 `name` 指的是 Accessible Name，而不一定是元素的 HTML `name` 属性。

## **1.2 使用 getByLabel() 定位 Form Input**

假设 Angular HTML：

```html
<label for="transactionId"> Transaction ID </label>

<input id="transactionId" type="text" />
```

Playwright：

```typescript
const transactionId = page.getByLabel("Transaction ID", { exact: true });

await transactionId.fill("TX-10001");

await expect(transactionId).toHaveValue("TX-10001");
```

Angular Material 同样可以使用：

```html
<mat-form-field>
  <mat-label>Transaction ID</mat-label>
  <input matInput />
</mat-form-field>
```

```typescript
await page.getByLabel("Transaction ID").fill("TX-10001");
```

这样还可以间接验证 Application 的 Accessibility。

## **1.3 使用 getByPlaceholder()**

当 Input 没有 Label，但有 Placeholder 时：

```html
<input placeholder="Enter transaction ID" />
```

```typescript
await page.getByPlaceholder("Enter transaction ID").fill("TX-10001");
```

不过，如果存在可靠的 Label，我更推荐 `getByLabel()`，因为 Placeholder 文案更容易随着 UI Design 改变。

## **1.4 使用 getByTestId() 建立稳定的测试接口**

对于复杂的企业级 Angular Application，这是非常实用的方案。

```html
<input data-testid="transaction-id-input" type="text" />

<button data-testid="transaction-search-button">Search</button>

<ag-grid-angular data-testid="transaction-grid"> </ag-grid-angular>
```

Playwright：

```typescript
await page.getByTestId("transaction-id-input").fill("TX-10001");

await page.getByTestId("transaction-search-button").click();

await expect(page.getByTestId("transaction-grid")).toBeVisible();
```

推荐制定统一的命名规范：

```plaintext
transaction-id-input
transaction-type-select
transaction-search-button
transaction-reset-button
transaction-grid
transaction-export-button
transaction-result-count
transaction-loading-indicator
```

这样，即使 Angular Component 内部的 CSS、HTML Structure 或 UI Library 发生变化，测试也不一定需要修改。

## **1.5 使用 getByText() 定位可见文本**

适合 Success Message、Error Message、静态内容等。

```typescript
await expect(
  page.getByText("Search completed successfully", {
    exact: true,
  }),
).toBeVisible();
```

也可以使用 Regular Expression：

```typescript
await expect(page.getByText(/search completed/i)).toBeVisible();
```

对于 Button 和 Link，仍然优先使用 `getByRole()`。

## **1.6 使用 Scoped Locators 缩小查找范围**

假设页面上有多个 Search Button：

**Transaction Search**

Transaction ID

TX-10001

Search

**Customer Search**

Customer ID

C-10001

Search

页面中存在两个名称完全相同的 Search Button。

下面的代码可能产生 Strict Mode Violation：

```typescript
await page
  .getByRole("button", {
    name: "Search",
    exact: true,
  })
  .click();
```

正确的方式是缩小范围：

```typescript
const transactionForm = page.getByTestId("transaction-search-form");

await transactionForm.getByRole("button", { name: "Search" }).click();
```

这种方式也叫 **Locator Chaining（链式定位）**。

## **1.7 使用 filter() 定位特定的 DataGrid Row**

假设 DataGrid 中有以下数据：

| Transaction ID | Type     | Status    | Action |
| -------------- | -------- | --------- | ------ |
| TX-10001       | Buy      | Pending   | Edit   |
| TX-10002       | Sell     | Completed | Edit   |
| TX-10003       | Transfer | Pending   | Edit   |

你希望点击 TX-10002 对应的 Edit Button。

```typescript
const row = page.getByRole("row").filter({
  has: page.getByRole("cell", {
    name: "TX-10002",
    exact: true,
  }),
});

await expect(row).toHaveCount(1);

await row
  .getByRole("button", {
    name: "Edit",
  })
  .click();
```

也可以验证该 Row 的 Status：

```typescript
await expect(
  row.getByRole("cell", {
    name: "Completed",
    exact: true,
  }),
).toBeVisible();
```

这种写法非常适合 Transaction Table、Audit Table、User Management Table。

## **1.8 尽量避免依赖 DOM Structure 的 CSS Selector 和 XPath**

不推荐：

```typescript
page.locator("div.container > div:nth-child(2) > button");
```

```typescript
page.locator('//*[@id="app"]/div[2]/div[3]/button');
```

```typescript
page.locator(".mat-mdc-form-field-infix > input");
```

推荐：

```typescript
page.getByRole("button", { name: "Search" });

page.getByLabel("Transaction ID");

page.getByTestId("transaction-grid");
```

稳定的 ID、业务属性和 CSS Selector 仍然可以使用：

```typescript
page.locator("#transactionId");

page.locator('[data-column="transactionId"]');
```

问题不是 CSS Selector 本身，而是测试是否过度依赖容易变化的 Implementation Details。

## **1.9 避免使用 first()、last()、nth() 来掩盖定位问题**

不推荐：

```typescript
await page
  .getByRole("button", {
    name: "Search",
  })
  .first()
  .click();
```

如果未来页面新增了一个 Search Button，你可能点击错误的按钮，但测试不一定立即失败。

推荐：

```typescript
await page
  .getByTestId("transaction-search-form")
  .getByRole("button", {
    name: "Search",
    exact: true,
  })
  .click();
```

当然，如果测试目标本身就是第一条记录、最后一条记录或排序结果，使用 `first()`、`last()`、`nth()` 是合理的。

## **1.10 使用 Locator + Web-first Assertions**

不推荐：

```typescript
const button = page.getByRole("button", {
  name: "Search",
});

expect(await button.isVisible()).toBe(true);
```

推荐：

```typescript
await expect(button).toBeVisible();

await expect(button).toBeEnabled();

await expect(button).toHaveText("Search");

await button.click();
```

最大的区别是自动重试：

| 写法                                              | 是否自动重试断言 |
| ------------------------------------------------- | ---------------- |
| `expect(await locator.isVisible()).toBe(true)`    | 否               |
| `expect(await locator.textContent()).toBe('...')` | 否               |
| `await expect(locator).toBeVisible()`             | 是               |
| `await expect(locator).toHaveText('...')`         | 是               |
| `await expect(locator).toHaveCount(10)`           | 是               |
| `await expect(page).toHaveURL(...)`               | 是               |
| `await expect(page).toHaveTitle(...)`             | 是               |

这也是 Playwright 测试稳定性的核心。

# **2. 点击 Button 后，DataGrid 几秒钟才刷新，如何验证前后数据变化？**

这是企业级 Application 中非常常见的异步测试场景。

例如点击 Search Button 后，Angular 调用 REST API，后台查询数据库，几秒钟后才返回结果。

Capture original DataGrid data

获取原始数据

Click Search Button

Angular → REST API → Database

异步查询，可能需要几秒钟

DataGrid refreshes

Verify expected new data

验证新数据是否符合业务预期

## **2.1 不推荐：Hardcoded Wait**

```typescript
await page
  .getByRole("button", {
    name: "Search",
  })
  .click();

await page.waitForTimeout(5000);
```

这种写法容易产生 **Flaky Tests（不稳定测试）**。

如果 API 需要6秒钟，测试就可能失败；如果 API 只需要200毫秒，你又白白浪费了将近5秒。

## **2.2 方案一：使用 toHaveCount() 等待记录数量变化**

假设初始有5条记录，查询后应该有3条记录。

```typescript
const grid = page.getByTestId("transaction-grid");

const rows = grid.getByTestId("transaction-row");

await expect(rows).toHaveCount(5);

await page
  .getByRole("button", {
    name: "Search",
  })
  .click();

await expect(rows).toHaveCount(3, {
  timeout: 15000,
});
```

Playwright 会在指定时间内不断重试，直到记录数变成3。

但是，记录数变化并不代表数据内容一定正确。

## **2.3 方案二：使用 toHaveText() 验证预期数据**

假设查询前后数据如下：

**Before Search**

| TX-10001 | Buy      |
| -------- | -------- |
| TX-10002 | Sell     |
| TX-10003 | Buy      |
| TX-10004 | Transfer |

4 records

**After Search: Buy**

| TX-10001 | Buy |
| -------- | --- |
| TX-10003 | Buy |

2 records

测试代码：

```typescript
const grid = page.getByTestId("transaction-grid");

const rows = grid.getByTestId("transaction-row");

await expect(rows).toHaveCount(4);

// Select filter
await page.getByLabel("Transaction Type").selectOption("BUY");

// Click search
await page
  .getByRole("button", {
    name: "Search",
  })
  .click();

// Wait for the expected result
await expect(rows).toHaveCount(2, {
  timeout: 15000,
});

// Verify transaction IDs
const transactionIds = grid.getByTestId("transaction-id-cell");

await expect(transactionIds).toHaveText(["TX-10001", "TX-10003"]);

// Verify transaction types
const transactionTypes = grid.getByTestId("transaction-type-cell");

await expect(transactionTypes).toHaveText(["Buy", "Buy"]);
```

这里的 `selectOption()` 假设使用的是原生 HTML Select。如果是 Angular Material `mat-select`，可以这样写：

```typescript
await page
  .getByRole("combobox", {
    name: "Transaction Type",
  })
  .click();

await page
  .getByRole("option", {
    name: "Buy",
    exact: true,
  })
  .click();
```

**验证 Expected Data 比仅仅验证数据发生变化更加重要。**

## **2.4 方案三：使用 expect.poll() 对比刷新前后的数据**

有时候你不知道查询后具体会返回多少条记录，但是知道数据应该发生变化。

这种情况可以使用 `expect.poll()`。

```typescript
import { test, expect } from "@playwright/test";

test("should refresh grid after search", async ({ page }) => {
  const rows = page
    .getByTestId("transaction-grid")
    .getByTestId("transaction-row");

  // Ensure the initial data is loaded
  await expect(rows.first()).toBeVisible();

  // Capture original data
  const beforeData = await rows.allTextContents();

  // Trigger refresh
  await page
    .getByRole("button", {
      name: "Search",
    })
    .click();

  // Wait until data changes
  await expect
    .poll(async () => await rows.allTextContents(), {
      message: "DataGrid should contain updated data",
      timeout: 15000,
      intervals: [250, 500, 1000],
    })
    .not.toEqual(beforeData);

  const afterData = await rows.allTextContents();

  console.log("Before:", beforeData);
  console.log("After:", afterData);
});
```

不过，这段代码只能证明数据发生了变化，不能证明数据正确。而且 DataGrid 在加载过程中可能暂时清空，导致断言提前通过。

因此，最好先等待本次查询完成，再验证数据。

## **2.5 方案四：使用 waitForResponse() 等待 Backend API**

对于 Angular + REST API + Database 的企业级项目，我非常推荐掌握这种方式。

```typescript
const responsePromise = page.waitForResponse(
  (response) =>
    new URL(response.url()).pathname === "/api/transactions/search" &&
    response.request().method() === "POST",
  {
    timeout: 30000,
  },
);

await page
  .getByRole("button", {
    name: "Search",
  })
  .click();

const response = await responsePromise;

expect(response.ok()).toBe(true);

const responseBody = await response.json();

console.log(responseBody);
```

注意顺序：

```typescript
// 1. Register the response listener
const responsePromise = page.waitForResponse(...);

// 2. Trigger the request
await button.click();

// 3. Wait for the response
const response = await responsePromise;
```

必须先注册监听，再点击 Button，否则可能错过响应。

也可以使用 `Promise.all()`：

```typescript
const [response] = await Promise.all([
  page.waitForResponse(
    (response) =>
      new URL(response.url()).pathname === "/api/transactions/search" &&
      response.request().method() === "POST",
  ),

  page
    .getByRole("button", {
      name: "Search",
    })
    .click(),
]);

expect(response.status()).toBe(200);
```

但是，API Response 返回并不代表 Angular 已经完成 UI Rendering，所以还需要验证 DataGrid。

## **2.6 方案五：直接对比 API Response 和 DataGrid**

这是一个非常实用的 Frontend Integration Test。

假设 API Response：

```json
{
  "totalCount": 2,
  "items": [
    {
      "transactionId": "TX-10001",
      "type": "Buy"
    },
    {
      "transactionId": "TX-10003",
      "type": "Buy"
    }
  ]
}
```

Playwright Test：

```typescript
interface Transaction {
  transactionId: string;
  type: string;
}

interface SearchResponse {
  totalCount: number;
  items: Transaction[];
}

test("grid should display data returned by API", async ({ page }) => {
  const [response] = await Promise.all([
    page.waitForResponse(
      (response) =>
        new URL(response.url()).pathname === "/api/transactions/search" &&
        response.request().method() === "POST",
    ),

    page
      .getByRole("button", {
        name: "Search",
      })
      .click(),
  ]);

  expect(response.ok()).toBe(true);

  const data: SearchResponse = await response.json();

  const grid = page.getByTestId("transaction-grid");

  const rows = grid.getByTestId("transaction-row");

  await expect(rows).toHaveCount(data.items.length);

  const expectedIds = data.items.map((item) => item.transactionId);

  const expectedTypes = data.items.map((item) => item.type);

  await expect(grid.getByTestId("transaction-id-cell")).toHaveText(expectedIds);

  await expect(grid.getByTestId("transaction-type-cell")).toHaveText(
    expectedTypes,
  );

  await expect(page.getByTestId("transaction-result-count")).toHaveText(
    String(data.totalCount),
  );
});
```

这种测试可以验证：

| Validation       | 验证内容               |
| ---------------- | ---------------------- |
| HTTP Status      | Backend API 是否成功   |
| Row Count        | UI 显示的记录数量      |
| Transaction ID   | 数据映射是否正确       |
| Transaction Type | 字段绑定是否正确       |
| Total Count      | 总记录数是否正确       |
| Row Order        | UI 顺序是否与 API 一致 |

需要注意，这只能证明 UI 正确显示了 API 返回的数据，不能单独证明 API 返回的数据符合业务需求。业务正确性仍然需要使用已知测试数据和 Expected Results 验证。

## **2.7 方案六：等待 Loading Spinner 消失**

如果 Angular Application 有 Loading Indicator：

```html
@if (isLoading()) {
<mat-spinner data-testid="transaction-loading"> </mat-spinner>
}
```

可以这样测试：

```typescript
const spinner = page.getByTestId("transaction-loading");

const [response] = await Promise.all([
  page.waitForResponse(
    (response) =>
      new URL(response.url()).pathname === "/api/transactions/search" &&
      response.request().method() === "POST",
  ),

  page
    .getByRole("button", {
      name: "Search",
    })
    .click(),
]);

expect(response.ok()).toBe(true);

await expect(spinner).toBeHidden({
  timeout: 30000,
});

await expect(page.getByTestId("transaction-row")).toHaveCount(10);
```

不要只等待 Spinner 消失，因为 Spinner 可能尚未出现，`toBeHidden()` 就已经通过了。

将 API Response、Loading State 和 Expected Data 结合起来会更加可靠。

## **2.8 如何选择不同的等待方式？**

| Business Scenario  | 推荐方法                                    |
| ------------------ | ------------------------------------------- |
| 知道预期记录数     | `toHaveCount()`                             |
| 知道预期字段内容   | `toHaveText()`                              |
| 等待复杂业务状态   | `expect.poll()`                             |
| 等待 REST API 返回 | `waitForResponse()`                         |
| 等待 Loading 完成  | `toBeHidden()`                              |
| 对比 API 与 UI     | `waitForResponse()` + `toHaveText()`        |
| 验证数据确实变化   | `expect.poll().not.toEqual()`，结合完成条件 |
| 固定等待几秒       | 尽量避免 `waitForTimeout()`                 |

另外，如果使用 **AG Grid、Angular Material Table 或其他支持 Virtual Scrolling 的 DataGrid**，需要特别注意：

`locator.count()` 获取的是当前 DOM 中匹配的元素数量，不一定是整个 DataGrid 的总记录数。

对于 Pagination 或 Virtual Scrolling，应分别验证可见行、Pagination Total、API Total Count，以及必要的滚动和翻页行为。

# **3. 点击 Navigate Button 后，如何获取新 Page 的 Title？**

首先需要区分三个不同的概念。

Transaction Details | Audit System

[https://example.com/transactions/10001](https://example.com/transactions/10001?utm_source=chatgpt.com)

# **Transaction Details**

Transaction ID: TX-10001

Status: Completed

**Browser Tab Title**

`page.title()`

**Page URL**

`page.url()`

**Page Heading**

`getByRole('heading')`

## **3.1 获取 Browser Tab Title**

```typescript
const title = await page.title();

console.log(title);
```

但是 `page.title()` 本身不会等待 Title 变成你期望的值。

所以测试时推荐：

```typescript
await page
  .getByRole("button", {
    name: "View Details",
  })
  .click();

await expect(page).toHaveTitle("Transaction Details | Audit System");
```

也可以使用 Regular Expression：

```typescript
await expect(page).toHaveTitle(/Transaction Details/i);
```

## **3.2 Angular SPA Navigation：推荐 toHaveURL()**

对于 Angular Router，点击 Button 后通常不会重新加载整个 Document，而是进行 Client-side Navigation。

```typescript
await page
  .getByRole("button", {
    name: "View Details",
  })
  .click();

await expect(page).toHaveURL(/\/transactions\/10001$/);

await expect(page).toHaveTitle(/Transaction Details/);
```

`toHaveURL()` 和 `toHaveTitle()` 都会自动重试。

也可以直接获取：

```typescript
const url = page.url();

const title = await page.title();

console.log("New URL:", url);
console.log("New title:", title);
```

建议在 Navigation Assertion 成功后再获取。

## **3.3 获取页面内部的 Header / Heading**

如果你想获取的是页面内部的 H1，而不是 Browser Tab Title：

```typescript
const heading = page.getByRole("heading", {
  level: 1,
});

await expect(heading).toHaveText("Transaction Details");

const headingText = await heading.innerText();

console.log(headingText);
```

对于 Angular Application，我建议同时验证 URL、Browser Title 和 Page Heading。

```typescript
await page
  .getByRole("button", {
    name: "View Details",
  })
  .click();

await expect(page).toHaveURL(/\/transactions\/10001$/);

await expect(page).toHaveTitle(/Transaction Details/);

await expect(
  page.getByRole("heading", {
    level: 1,
  }),
).toHaveText("Transaction Details");
```

前提是 Angular Router 已经配置了对应的页面 Title：

```typescript
export const routes: Routes = [
  {
    path: "transactions/:id",
    component: TransactionDetailsComponent,
    title: "Transaction Details | Audit System",
  },
];
```

否则 Angular Navigation 后，Browser Tab Title 可能保持不变。

## **3.4 使用 waitForURL()**

如果后续操作需要明确等待 Navigation：

```typescript
await Promise.all([
  page.waitForURL("**/transactions/10001"),

  page
    .getByRole("button", {
      name: "View Details",
    })
    .click(),
]);

const title = await page.title();

console.log(title);
```

如果 Title 也是异步设置的，仍然应该使用：

```typescript
await expect(page).toHaveTitle(/Transaction Details/);
```

不建议在新测试中使用已被标记为 deprecated 的 `waitForNavigation()`，优先使用 `waitForURL()`。

## **3.5 如果点击 Button 后打开了新的 Browser Tab**

这与 Angular Router Navigation 不同。

需要监听 `popup` Event：

```typescript
const [newPage] = await Promise.all([
  page.waitForEvent("popup"),

  page
    .getByRole("button", {
      name: "Open Details",
    })
    .click(),
]);

await expect(newPage).toHaveTitle(/Transaction Details/);

await expect(newPage).toHaveURL(/\/transactions\/10001$/);

const title = await newPage.title();

console.log("New tab title:", title);
```

| Navigation Type             | 推荐 API                       |
| --------------------------- | ------------------------------ |
| Angular Router Navigation   | `expect(page).toHaveURL()`     |
| Same Tab Navigation         | `page.waitForURL()`            |
| Browser Tab Title           | `expect(page).toHaveTitle()`   |
| Page H1 Heading             | `getByRole('heading')`         |
| New Browser Tab             | `page.waitForEvent('popup')`   |
| Browser Context 中的新 Page | `context.waitForEvent('page')` |

# **4. 企业级项目推荐：Page Object Model**

为了避免 Hardcoded Locators 分散在所有 `.spec.ts` 文件中，可以统一使用 Page Object Model。

项目结构：

```plaintext
e2e/
├── pages/
│   ├── transaction-search.page.ts
│   └── transaction-details.page.ts
├── components/
│   └── transaction-grid.component.ts
├── fixtures/
│   └── transaction.fixture.ts
├── tests/
│   ├── transaction-search.spec.ts
│   └── transaction-navigation.spec.ts
└── playwright.config.ts
```

### **transaction-search.page.ts**

```typescript
import { Page, Locator, expect } from "@playwright/test";

export class TransactionSearchPage {
  readonly page: Page;

  readonly transactionIdInput: Locator;
  readonly searchButton: Locator;
  readonly grid: Locator;
  readonly rows: Locator;
  readonly transactionIdCells: Locator;

  constructor(page: Page) {
    this.page = page;

    this.transactionIdInput = page.getByLabel("Transaction ID");

    this.searchButton = page.getByRole("button", {
      name: "Search",
      exact: true,
    });

    this.grid = page.getByTestId("transaction-grid");

    this.rows = this.grid.getByTestId("transaction-row");

    this.transactionIdCells = this.grid.getByTestId("transaction-id-cell");
  }

  async goto(): Promise<void> {
    await this.page.goto("/transactions");
  }

  async search(transactionId: string): Promise<void> {
    await this.transactionIdInput.fill(transactionId);

    const [response] = await Promise.all([
      this.page.waitForResponse(
        (response) =>
          new URL(response.url()).pathname === "/api/transactions/search" &&
          response.request().method() === "POST",
      ),

      this.searchButton.click(),
    ]);

    expect(response.ok()).toBe(true);
  }

  async getTransactionIds(): Promise<string[]> {
    return this.transactionIdCells.allTextContents();
  }

  async expectTransactionIds(expectedIds: string[]): Promise<void> {
    await expect(this.transactionIdCells).toHaveText(expectedIds);
  }

  async expectRowCount(count: number): Promise<void> {
    await expect(this.rows).toHaveCount(count);
  }

  async openDetails(transactionId: string): Promise<void> {
    const row = this.rows.filter({
      has: this.page.getByRole("cell", {
        name: transactionId,
        exact: true,
      }),
    });

    await row
      .getByRole("button", {
        name: "View Details",
      })
      .click();
  }
}
```

### **transaction-details.page.ts**

```typescript
import { Page, expect } from "@playwright/test";

export class TransactionDetailsPage {
  constructor(private readonly page: Page) {}

  async expectLoaded(transactionId: string): Promise<void> {
    await expect(this.page).toHaveURL(
      (url) => url.pathname === `/transactions/${transactionId}`,
    );

    await expect(this.page).toHaveTitle(/Transaction Details/);

    await expect(
      this.page.getByRole("heading", {
        level: 1,
      }),
    ).toHaveText("Transaction Details");
  }

  async getTitle(): Promise<string> {
    return this.page.title();
  }
}
```

### **transaction-search.spec.ts**

```typescript
import { test, expect } from "@playwright/test";

import { TransactionSearchPage } from "../pages/transaction-search.page";

import { TransactionDetailsPage } from "../pages/transaction-details.page";

test("search transaction and navigate to details", async ({ page }) => {
  const searchPage = new TransactionSearchPage(page);

  const detailsPage = new TransactionDetailsPage(page);

  await test.step("Open transaction search page", async () => {
    await searchPage.goto();

    await expect(page).toHaveTitle(/Transaction Search/);
  });

  await test.step("Search transaction", async () => {
    await searchPage.search("TX-10001");
  });

  await test.step("Verify DataGrid results", async () => {
    await searchPage.expectRowCount(1);

    await searchPage.expectTransactionIds(["TX-10001"]);
  });

  await test.step("Navigate to transaction details", async () => {
    await searchPage.openDetails("TX-10001");

    await detailsPage.expectLoaded("TX-10001");
  });

  await test.step("Verify page title", async () => {
    const title = await detailsPage.getTitle();

    console.log("Page title:", title);
  });
});
```

使用 `test.step()` 后，Playwright HTML Report 也会更加清晰。

**search transaction and navigate to details**

示例报告

Open transaction search page

Search transaction

Verify DataGrid results

Navigate to transaction details

Verify page title

# **5. Playwright 常用 API Cheat Sheet**

| 目的             | API                             |
| ---------------- | ------------------------------- |
| 定位 Button      | `getByRole('button', ...)`      |
| 定位 Input       | `getByLabel(...)`               |
| 定位 Header      | `getByRole('heading', ...)`     |
| 定位自定义组件   | `getByTestId(...)`              |
| 定位文本         | `getByText(...)`                |
| 定位特定 Row     | `filter({ has: ... })`          |
| 输入文本         | `locator.fill()`                |
| 清空输入         | `locator.clear()`               |
| 点击             | `locator.click()`               |
| 选择原生下拉框   | `locator.selectOption()`        |
| 获取文本         | `locator.innerText()`           |
| 获取所有匹配文本 | `locator.allTextContents()`     |
| 获取 Input Value | `locator.inputValue()`          |
| 获取 Attribute   | `locator.getAttribute()`        |
| 获取元素数量     | `locator.count()`               |
| 等待元素出现     | `expect(locator).toBeVisible()` |
| 等待元素消失     | `expect(locator).toBeHidden()`  |
| 等待文本变化     | `expect(locator).toHaveText()`  |
| 等待记录数变化   | `expect(locator).toHaveCount()` |
| 等待复杂状态变化 | `expect.poll()`                 |
| 等待 API         | `page.waitForResponse()`        |
| 等待 URL         | `expect(page).toHaveURL()`      |
| 等待 Title       | `expect(page).toHaveTitle()`    |
| 获取 Title       | `page.title()`                  |
| 获取 URL         | `page.url()`                    |
| 等待新 Tab       | `page.waitForEvent('popup')`    |

官方参考文档：

[Playwright — Locators](https://playwright.dev/docs/locators?utm_source=chatgpt.com) · [Assertions](https://playwright.dev/docs/test-assertions?utm_source=chatgpt.com) · [Page Object Models](https://playwright.dev/docs/pom?utm_source=chatgpt.com) · [Auto-waiting](https://playwright.dev/docs/actionability?utm_source=chatgpt.com)

以上代码假设 Application 使用稳定的 `data-testid`、已知的测试数据和指定的 API Endpoint，尚未在你的实际项目中运行，需要根据你的 DataGrid 类型、API Response Structure 和 Angular Routing 进行调整。

对于企业级 Angular Application，我最推荐的三个原则是：

**Encapsulate locators, not assertions alone.**

封装元素定位和业务操作。

**Wait for conditions, not arbitrary timeouts.**

等待实际条件成立，而不是固定等待几秒钟。

**Verify expected business outcomes, not just UI changes.**

验证预期的业务结果，而不仅仅是界面发生了变化。
