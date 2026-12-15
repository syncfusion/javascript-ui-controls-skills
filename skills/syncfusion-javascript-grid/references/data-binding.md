# Data Binding in JavaScript Grid

## Table of Contents
- [Overview](#overview)
- [Data Source Selection Rule](#-data-source-selection-rule--choose-the-right-approach)
- [Local Data Binding](#local-data-binding)
- [Remote Data Binding](#remote-data-binding)
  - [Custom Adaptor](#custom-adaptor)
- [DataManager Configuration](#datamanager-configuration)
- [Loading Indicators](#loading-indicators)
- [Handling Data Source Changes](#handling-data-source-changes)
- [Immutable Mode](#immutable-mode)
- [Custom Binding with Caching](#custom-binding-with-caching)

## When to Use This Reference

- Connect grid to local JavaScript arrays and objects
- Bind grid to remote REST APIs and data services
- Configure DataManager for server-side operations
- Handle real-time data updates and synchronization
- Implement data source changes and refresh strategies

## Overview

Data binding is the process of connecting the Grid component to a data source. The JavaScript Grid supports both local data (JavaScript arrays) and remote data (REST API services) through the DataManager component.

## ⚠️ Data Source Selection Rule — Choose the Right Approach

**Always default to local array data unless the prompt explicitly mentions a remote API, REST endpoint, or server-side data source.**

| Scenario | Use | How |
|----------|-----|-----|
| Prompt provides sample data, static list, or does NOT mention an API | **Local array** | `dataSource: data` where `data` is a plain JS array |
| Prompt explicitly mentions REST API, remote endpoint, server-side, or URL | **DataManager** | `dataSource: new DataManager({ url: '...', adaptor: new UrlAdaptor() })` |

- ✅ **Local array**: Used when data is hardcoded, provided inline, or when no remote source is mentioned. No imports from `@syncfusion/ej2-data` needed.
- ✅ **DataManager**: Used **only** when the prompt explicitly mentions connecting to a REST API, remote URL, or server-side data source.
- ❌ **Never** use `DataManager` with a remote URL when the prompt asks for local/static data — it will cause data not to load because the URL does not exist.

## Local Data Binding

### Binding Array Data

The simplest way to bind data is to pass a JavaScript array to the `dataSource` property:

```ts
import { Grid } from '@syncfusion/ej2-grids';

const data = [
  { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
  { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 },
  { OrderID: 10250, CustomerID: 'HANAR', Freight: 65.83 }
];

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ]
});

grid.appendTo('#grid');
```

### Dynamic Data Updates

Update grid data dynamically:

```ts
import { Grid } from '@syncfusion/ej2-grids';

const initialData = [
  { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 }
];

const grid = new Grid({
  dataSource: initialData,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ]
});

grid.appendTo('#grid');

// Add a row
const addRow = () => {
  const newRecord = { OrderID: 10251, CustomerID: 'VICTE', Freight: 41.34 };
  grid.addRecord(newRecord);
};

// Update data source
const updateData = (newData: any[]) => {
  grid.dataSource = newData;
  grid.refresh();
};

// Get current data
const getCurrentData = () => {
  return grid.getCurrentViewRecords();
};
```

### Binding Data from an Excel File

Load the XLSX library with a script tag. Then use an Uploader to read the file and bind the rows to the grid. The docs example is shortened. It skips the dialog that shows for empty sheets and for files that are not `.xlsx`. The docs pin an XLSX version in the script URL; use the version from the docs page:

```html
<script type="text/javascript" src="https://unpkg.com/xlsx/dist/xlsx.full.min.js"></script>
```

```ts
import { Grid } from '@syncfusion/ej2-grids';
import { Uploader, RemovingEventArgs } from '@syncfusion/ej2-inputs';

let path: Object = {
    saveUrl: 'https://services.syncfusion.com/js/production/api/FileUploader/Save',
    removeUrl: 'https://services.syncfusion.com/js/production/api/FileUploader/Remove'
};

let grid: Grid = new Grid({});
grid.appendTo('#Grid');

let uploadObject: Uploader = new Uploader({
    asyncSettings: path,
    removing: onRemove,
    change: onSuccess
});
uploadObject.appendTo('#fileupload');

function onRemove(args: RemovingEventArgs): void {
    grid.dataSource = [""];
    grid.columns = [];
}

function onSuccess(args: { file: CustomFile[] }): void {
    if (args.file) {
        parseExcel(args.file[0]);
    }
}

function parseExcel(file: CustomFile): void {
    if (file && file.type === "xlsx") {
        let reader = new FileReader();
        reader.onload = (e) => {
            let workbook = XLSX.read((<any>e.target).result, { type: 'array' });
            workbook.SheetNames.forEach((sheetName: string) => {
                let rows = XLSX.utils.sheet_to_json(workbook.Sheets[sheetName]);
                grid.dataSource = rows;
            });
        };
        reader.readAsArrayBuffer(file.rawFile);
    }
}

interface CustomFile {
    type: string;
    rawFile: Blob;
}
```

### Show and Hide the Spinner

Call `showSpinner` before a slow update and `hideSpinner` after it. The docs example loads data after a short delay:

```ts
grid.showSpinner();
setTimeout(() => {
  grid.dataSource = data;
  grid.hideSpinner();
}, 1000);
```

## Remote Data Binding

### Remote DataManager Quick Checklist

> **Only use DataManager when the prompt explicitly mentions a REST API, remote endpoint, or server-side data. For local/static data use a plain array.**

1. Import `DataManager` and the appropriate adaptor from `@syncfusion/ej2-data`
2. **Always replace the `url` with the actual API endpoint** — never leave a placeholder or demo URL
3. **Match `field` names on columns exactly to the JSON property names returned by the API** — any mismatch causes empty columns
4. Choose the correct adaptor based on your API response shape:
   - `UrlAdaptor` → API returns `{ result: [...], count: N }`
   - `WebApiAdaptor` → API returns `{ Items: [...], Count: N }`
5. For paging with `UrlAdaptor`, the API **must** return a `count` field with the total record count — without it the pager shows incorrect page numbers
6. Add `loadingIndicator` **only when** the prompt asks for a loading indicator or the scenario explicitly involves async API fetching — never add it for local data
7. With `UrlAdaptor`, all operations (filter, search, sort, page) are **automatically sent server-side** — inject `Filter`, `Search`, `Sort`, `Page` modules as normal; no custom query logic needed
8. For server-side error handling use the `actionFailure` event

### Using DataManager

Connect to remote REST API endpoints using DataManager:

```ts
import { Grid, Page, Inject } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Page);

const data = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});

const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ]
});

grid.appendTo('#grid');
```

### Adaptor Types

The Grid supports multiple adaptor types for different backend architectures:

**1. UrlAdaptor** - Standard REST API

```ts
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

const data = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});
```

**2. ODataV4Adaptor** - OData v4 services with advanced filtering

```ts
import { DataManager, ODataV4Adaptor } from '@syncfusion/ej2-data';

const data = new DataManager({
  url: 'url',
  adaptor: new ODataV4Adaptor()
});
```

**3. WebApiAdaptor** - ASP.NET Web API

```ts
import { DataManager, WebApiAdaptor } from '@syncfusion/ej2-data';

const data = new DataManager({
  url: 'url',
  adaptor: new WebApiAdaptor(),
  crossDomain: true
});
```

**4. GraphQLAdaptor** - GraphQL endpoints. It extends `UrlAdaptor`. Pass the `query` and the `response` paths to the adaptor. The server must return `result` and `count` at those paths.

```ts
import { DataManager, GraphQLAdaptor } from '@syncfusion/ej2-data';

const data = new DataManager({
  url: 'http://localhost:xxxx', // Here xxxx represents the port number.
  adaptor: new GraphQLAdaptor({
    response: {
      result: 'getOrders.result',
      count: 'getOrders.count'
    },
    query: `query getOrders($datamanager: DataManager) {
      getOrders(datamanager: $datamanager) {
        count,
        result {
          OrderID, CustomerID, ShipCity, ShipCountry
        }
      }
    }`
  })
});
```

### Error Handling

Handle data loading errors gracefully:

```ts
import { Grid, Page, Inject } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Page);

const data = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});

const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ],
  actionFailure: (args: any) => {
    console.error('Data loading failed:', args.error);
    alert('Failed to load data. Please try again.');
  }
});

grid.appendTo('#grid');
```

### Loading States

Display loading indicators while data is being fetched:

```ts
import { Grid, Page, Inject } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Page);

const data = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});

const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ],
  actionBegin: (args: any) => {
    if (args.requestType === 'beforesend') {
      console.log('Loading data...');
    }
  },
  dataBound: () => {
    console.log('Data loaded successfully');
  }
});

grid.appendTo('#grid');
```

### Custom Adaptor

Create a custom adaptor for specialized data handling. Extend a built-in adaptor from `@syncfusion/ej2-data` and override the method you need, such as `processResponse`.

Live docs differ: the old sample extended a class named `CustomAdaptor`. That is the name the docs use for the user's own class, not a base class. Extend a built-in adaptor such as `ODataV4Adaptor` or `WebApiAdaptor`. The corrected sample is below. Its `processed` flag is an example. The `SNo` example is in Transform Responses with a Custom Adaptor below.

```ts
import { DataManager, ODataV4Adaptor } from '@syncfusion/ej2-data';

class FullCustomAdaptor extends ODataV4Adaptor {
  public override processResponse() {
    const result: any = super.processResponse.apply(this, arguments as any);

    if (result && result.result) {
      result.result = result.result.map((item: any) => ({
        ...item,
        processed: true
      }));
    }

    return result;
  }
}

const dataManager: DataManager = new DataManager({
  url: 'https://localhost:xxxx/odata/orders', // Replace xxxx with your port number.
  adaptor: new FullCustomAdaptor()
});
```

### Set Custom Headers with a Custom Adaptor

Extend `WebApiAdaptor` and override `beforeSend` to add headers to every request. Use this for tokens or API keys. The docs example is shortened:

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';
import { DataManager, WebApiAdaptor } from '@syncfusion/ej2-data';

class CustomAdaptor extends WebApiAdaptor {
  beforeSend(args: any, xhr: any, settings: any) {
    xhr.withCredentials = true;
    super.beforeSend(args, xhr, settings);
    xhr.headers.set('Syncfusion', true); // Assign custom headers here.
  }
}

let data: DataManager = new DataManager({
  url: 'https://services.syncfusion.com/js/production/api/Orders',
  adaptor: new CustomAdaptor(),
});

let grid: Grid = new Grid({
  dataSource: data,
  allowPaging: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
    { field: 'CustomerID', width: 140, headerText: 'Customer ID', type: 'string' },
    { field: 'EmployeeID', headerText: 'Employee ID', textAlign: 'Right', width: 120 },
    { field: 'Freight', headerText: 'Freight', textAlign: 'Right', width: 120, format: 'C2' },
    { field: 'ShipCountry', headerText: 'ShipCountry', width: 140, format: 'yMd' }
  ],
});

grid.appendTo('#Grid');
```

### Transform Responses with a Custom Adaptor

Extend an adaptor and override `processResponse` to change the data the server returns. The live sample extends `ODataV4Adaptor` and adds a serial number (`SNo`) to each row.

```ts
import { DataManager, ODataV4Adaptor } from '@syncfusion/ej2-data';
import { setValue } from '@syncfusion/ej2-base';

class CustomAdaptor extends ODataV4Adaptor {
  public override processResponse() {
    let i = 0;
    const original: any = super.processResponse.apply(this, arguments as any);
    if (original.result) {
      original.result.forEach((item: any) => setValue('SNo', ++i, item));
    }
    return original;
  }
}

const dataManager = new DataManager({
  url: 'https://localhost:xxxx/odata/orders', // Replace xxxx with your port number.
  adaptor: new CustomAdaptor()
});
```

### Binding Data with Fetch or AJAX Requests

The docs also show data loaded with the `Fetch` class from `@syncfusion/ej2-base`, or with the `Ajax` class. The load call sets `grid.dataSource` in its success callback. CRUD calls go in `actionBegin`. Set `e.cancel = true` to stop the default CRUD, then send the change to your server. Call `grid.endEdit()` in the success callback. The shortened Fetch example below shows the load and the insert:

```ts
import { Grid, Edit, Toolbar, EditEventArgs, Page } from '@syncfusion/ej2-grids';
import { Fetch } from '@syncfusion/ej2-base';

Grid.Inject(Edit, Toolbar, Page);

let flag: Boolean = false;

let grid: Grid = new Grid({
    toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
    allowPaging: true,
    actionBegin: actionBegin,
    actionComplete: actionComplete,
    editSettings: { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120, isPrimaryKey: true, type: 'number' },
        { field: 'CustomerID', width: 140, headerText: 'Customer ID', type: 'string' },
        { field: 'ShipCity', headerText: 'ShipCity', width: 140 },
        { field: 'ShipCountry', headerText: 'ShipCountry', width: 140 }
    ]
});
grid.appendTo('#Grid');

// Load the data from the server.
const fetchRequest = new Fetch("https://localhost:****/Grid/Getdata", 'POST'); // Use remote server host number instead ****
fetchRequest.send();
fetchRequest.onSuccess = (data) => {
    grid.dataSource = data;
};

function actionComplete(e: EditEventArgs) {
    if (e.requestType === 'save' || e.requestType === 'delete') {
        flag = false;
    }
}

function actionBegin(e: EditEventArgs) {
    if (!flag) {
        // To add and save a new record using Fetch requests.
        if (e.requestType == 'save' && ((e as any).action == 'add')) {
            var editedData = (e as any).data;
            e.cancel = true;
            var fetchRequest = new Fetch({
                url: 'https://localhost:****/Grid/Insert', // Use remote server host instead number ****
                type: 'POST',
                contentType: 'application/json; charset=utf-8',
                data: JSON.stringify({ value: editedData })
            });
            fetchRequest.onSuccess = () => {
                flag = true;
                grid.endEdit();
            };
            fetchRequest.onFailure = () => {
                flag = false;
            };
            fetchRequest.send();
        }
    }
}
```

The docs use the same pattern for update and delete, and for the AJAX class. The delete call sends the primary key, for example `{ key: ... }`.

### Real-Time Updates with SignalR

The docs show a SignalR hub that tells the grid to refresh. The grid uses `UrlAdaptor` with the CRUD URLs. After each save or delete, the client asks the hub to send a message. Every client that gets the message calls `grid.refresh()`. The shortened client code is:

```ts
import { Grid, Edit, Toolbar, EditEventArgs, Page } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';
import * as signalR from '@microsoft/signalr';

Grid.Inject(Edit, Toolbar, Page);

let data: DataManager = new DataManager({
    url: 'https://localhost:****/api/Grid',
    insertUrl: 'https://localhost:****/api/Grid/Insert',
    updateUrl: 'https://localhost:****/api/Grid/Update',
    removeUrl: 'https://localhost:****/api/Grid/Remove',
    adaptor: new UrlAdaptor()
}); // Use remote server host instead number ****

let connection = new signalR.HubConnectionBuilder()
    .withUrl("https://localhost:****/ChatHub") // Use remote server host instead number ****
    .build();

let grid: Grid = new Grid({
    dataSource: data,
    toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'],
    allowPaging: true,
    created: onCreated,
    actionComplete: actionComplete,
    editSettings: { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120, isPrimaryKey: true, type: 'number' },
        { field: 'CustomerID', width: 140, headerText: 'Customer ID', type: 'string' },
        { field: 'ShipCity', headerText: 'ShipCity', width: 140 },
        { field: 'ShipCountry', headerText: 'ShipCountry', width: 140 }
    ]
});
grid.appendTo('#Grid');

function onCreated() {
    connection.on("ReceiveMessage", (message: string) => {
        if (grid) {
            grid.refresh();
        }
    });
    connection.start()
        .then(() => connection.invoke('SendMessage', "refreshPages"))
        .catch((err: Error) => console.error(err.toString()));
}

function actionComplete(args: EditEventArgs) {
    if (args.requestType === "save" || args.requestType === "delete") {
        connection.invoke('SendMessage', "refreshPages")
            .catch((err: Error) => console.error(err.toString()));
    }
}
```

The docs server uses a `ChatHub` class that extends `Hub`. Its `SendMessage` method calls `Clients.All.SendAsync("ReceiveMessage", message)`. The hub is mapped with `app.MapHub<ChatHub>("/chatHub")`.

## DataManager Configuration

### Choosing the Right Adaptor

| Adaptor | Use When | Expected API Response |
|---------|----------|-----------------------|
| `UrlAdaptor` | Your API is built to work with Syncfusion DataManager | `{ result: [...], count: N }` |
| `WebApiAdaptor` | ASP.NET Web API with OData-style endpoints | `{ Items: [...], Count: N }` |
| `ODataAdaptor` | OData v3 service | OData XML/JSON format |
| `ODataV4Adaptor` | OData v4 service | OData v4 JSON format |

> ⚠️ **If data is not loading**, the most common causes are:
> 1. **Wrong URL** — the `url` is a placeholder or demo URL, not your real API
> 2. **Wrong adaptor or response shape** — `UrlAdaptor` expects `result` and `count`. `WebApiAdaptor` expects `Items` and `Count`. Match the adaptor to what your API returns
> 3. **Wrong field names** — `field` values on columns don't match JSON property names returned by the API
> 4. **Missing `count`** — `UrlAdaptor` requires the response to include `"count"` for paging to work

### Basic Configuration

```ts
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

const dataManager = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor(),
  offline: false
});
```

### Offline Mode

Load data once and work offline:

```ts
const dataManager = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor(),
  offline: true
});
```

### CRUD Operations

DataManager supports automatic CRUD operations:

```ts
const dataManager = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor(),
  insertUrl: 'url',
  updateUrl: 'url',
  removeUrl: 'url'
});
```

### Prevent Local Time Zone Conversion for Date Columns

By default, the grid converts date values to the client's local time zone. To show the date as the server sent it, set `DataUtil.serverTimezoneOffset` to `0`. The docs set it in the grid's `load` event and in the change handlers. The docs example is shortened and uses a dropdown and a checkbox to pick the offset:

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';
import { DataManager, WebApiAdaptor, DataUtil } from '@syncfusion/ej2-data';

let hostUrl: string = 'https://services.syncfusion.com/js/production/api/orders';
let selectedTimezone: number = -12;
// checkbox: a CheckBox from @syncfusion/ej2-buttons (created in the docs sample, not shown here).

let grid = new Grid({
    dataSource: new DataManager({
        url: hostUrl,
        adaptor: new WebApiAdaptor(),
        crossDomain: true
    }),
    height: 315,
    load: function () {
        DataUtil.serverTimezoneOffset = checkbox.checked ? 0 : selectedTimezone;
    },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
        { field: 'CustomerID', headerText: 'Customer ID', width: 140 },
        { field: 'Freight', headerText: 'Freight', textAlign: 'Right', format: 'C', width: 120 },
        { field: 'OrderDate', headerText: 'Order Date', textAlign: 'Right', width: 140 }
    ]
});
grid.appendTo('#Grid');
```

The checkbox (`checked`) sets the offset to `0`. When the user picks a time zone, the docs set the offset to that value and reload the data source.

## Custom Binding with Caching

Custom binding lets your own code fetch, filter, sort and page the data (server-side row model). Set `enableCache` in `infiniteScrollSettings` to keep fetched data on the client and reuse it when possible. Reuse cuts repeated requests and works with infinite scrolling.

- `dataStateChange` runs only when the data is not already in the cache. Use it to call your service with `skip`, `take`, `sort` and `filter`, then assign the returned rows to `grid.dataSource`.
- `dataSourceChanged` runs on CRUD actions. Use `state.action` (`add`, `edit`) or `state.requestType` (`delete`) to send the change to your service, then call `state.endEdit()`.
- Set `isPrimaryKey` on the key column. Edit and delete need it.

```ts
import { Grid, InfiniteScroll, Filter, Sort, Toolbar, Edit, Search } from '@syncfusion/ej2-grids';

Grid.Inject(InfiniteScroll, Filter, Sort, Toolbar, Edit, Search);

const grid = new Grid({
  enableInfiniteScrolling: true,
  infiniteScrollSettings: { enableCache: true },
  allowFiltering: true,
  allowSorting: true,
  editSettings: { allowEditing: true, allowAdding: true, allowDeleting: true },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'],
  dataStateChange: (state) => {
    // state.skip, state.take, state.sort and state.filter describe the block to load.
    const query = grid.getDataModule().generateQuery();
    getOrders(state, query).then((result) => {
      grid.dataSource = result.result;
    });
  },
  dataSourceChanged: (state: any) => {
    if (state.action === 'add') {
      addRecord(state.data);
      state.endEdit();
    } else if (state.action === 'edit') {
      updateRecord(state.data);
      state.endEdit();
    } else if (state.requestType === 'delete') {
      deleteRecord(state.data[0].OrderID);
      state.endEdit();
    }
  },
  columns: [
    { field: 'OrderID', isPrimaryKey: true, headerText: 'Order ID', textAlign: 'Right', width: 120, type: 'number' },
    { field: 'CustomerName', headerText: 'Customer Name', width: 140 }
  ]
});
grid.appendTo('#Grid');
```

The cache is designed for infinite scrolling. The full server sample (`app.ts`, `server.ts`, `orderService.ts`) is on the Syncfusion remote-data page.

## Immutable Mode

Immutable mode optimizes grid rendering performance by preventing unnecessary re-renders of unchanged rows. When enabled, only modified or newly added rows are regenerated, improving performance especially with large datasets and frequent updates.


### Enable Immutable Mode

Set `enableImmutableMode: true` on the Grid:

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';
import { data } from './datasource';

Grid.Inject(Page);

const grid = new Grid({
  dataSource: data,
  enableImmutableMode: true,  // Enable immutable mode
  allowPaging: true,
  pageSettings: { pageSize: 50 },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100, format: 'C2' },
    { field: 'ShipName', headerText: 'Ship Name', width: 150 }
  ]
});

grid.appendTo('#grid');
```

### How Immutable Mode Works

#### Without Immutable Mode (Default)
When data changes, **all rows** are re-rendered:
- Add: All rows regenerated
- Update: All rows regenerated
- Delete: All rows regenerated
- Result: Events fire for all rows (inefficient with large datasets)

#### With Immutable Mode Enabled
When data changes, **only new/modified rows** are re-rendered:
- Add: Only new rows generated
- Update: Only updated rows regenerated
- Delete: Only remaining rows handled
- Result: Events fire only for changed rows (much more efficient)

```ts
import { Grid, Page, RowDataBoundEventArgs } from '@syncfusion/ej2-grids';

Grid.Inject(Page);

const grid = new Grid({
  dataSource: initialData,
  enableImmutableMode: true,
  
  // This event fires ONLY for newly generated rows (not existing rows)
  rowDataBound: (args: RowDataBoundEventArgs) => {
    console.log('Row rendered:', args.data);
    // Style newly added rows
    if ((args.data as any).isNewlyAdded) {
      (args.row as HTMLElement).style.backgroundColor = 'lightgreen';
    }
  },
  
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 120 },
    { field: 'ShipName', headerText: 'Ship Name', width: 150 }
  ]
});

grid.appendTo('#grid');
```

### Practical Example: Adding, Updating, Deleting with Immutable Mode

```ts
import { Grid, Page } from '@syncfusion/ej2-grids';
import { data } from './datasource';

Grid.Inject(Page);

const grid = new Grid({
  dataSource: data,
  enableImmutableMode: true,
  allowPaging: true,
  pageSettings: { pageSize: 50 },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100, format: 'C2' },
    { field: 'ShipName', headerText: 'Ship Name', width: 150 }
  ]
});

grid.appendTo('#grid');

// ADD: Only new row is re-rendered
const addButton = document.getElementById('addBtn') as HTMLElement;
addButton.addEventListener('click', () => {
  const newRecord = {
    OrderID: 11000,
    CustomerID: 'NEWCUST',
    Freight: 45.50,
    ShipName: 'New Shipper',
    isNewlyAdded: true
  };
  
  // Spread operator adds new record to beginning
  grid.dataSource = [newRecord, ...grid.dataSource as any[]];
  // Only the new record renders (efficient)
});

// UPDATE: Only modified row is re-rendered
const updateButton = document.getElementById('updateBtn') as HTMLElement;
updateButton.addEventListener('click', () => {
  const updatedData = (grid.dataSource as any[]).map(row => {
    if (row.OrderID === 10248) {
      return { ...row, Freight: 99.99 };  // Update single row
    }
    return row;
  });
  
  grid.dataSource = updatedData;
  // Only the modified row (OrderID 10248) is re-rendered
});

// DELETE: Remaining rows keep their DOM state
const deleteButton = document.getElementById('deleteBtn') as HTMLElement;
deleteButton.addEventListener('click', () => {
  const filtered = (grid.dataSource as any[]).filter(
    row => row.OrderID !== 10248
  );
  
  grid.dataSource = filtered;
  // Other rows are not re-rendered, only the deleted row is removed
});
```

### queryCellInfo with Immutable Mode

The `queryCellInfo` event fires **only for newly generated cells**:

```ts
import { Grid, CustomRowDataBoundEventArgs } from '@syncfusion/ej2-grids';

const grid = new Grid({
  dataSource: data,
  enableImmutableMode: true,
  
  queryCellInfo: (args: any) => {
    // This fires ONLY when cell is newly generated
    // NOT called for existing cells even if their data unchanged
    
    if (args.column.field === 'Freight' && args.data.Freight > 100) {
      (args.cell as HTMLElement).style.color = 'red';
      (args.cell as HTMLElement).style.fontWeight = 'bold';
    }
  },
  
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true, width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 100, format: 'C2' }
  ]
});
```

### Performance Comparison

| Scenario | Without Mode | With Immutable Mode |
|----------|-------------|-------------------|
| Add 1 row (1000 rows total) | All 1000 rows re-render | Only 1 row renders ✅ |
| Update 1 row (1000 rows total) | All 1000 rows re-render | Only 1 row re-renders ✅ |
| Delete 1 row (1000 rows total) | All 999 rows re-render | 0 rows re-render ✅ |
| Event fires for | All rows | Changed rows only ✅ |

### Limitations

⚠️ **Immutable mode is NOT compatible with these features:**

- Frozen rows and columns
- Grouping
- Row template
- Detail template
- Hierarchy grid
- Scrolling
- Virtual scroll
- Infinite scroll
- Column reorder
- Row and column spanning
- PDF export, Excel export, print
- Column resize
- Drag and drop

```ts
// ✅ BEST PRACTICE: Mark new records for styling
const newRecord = {
  OrderID: 11000,
  CustomerID: 'NEWCUST',
  Freight: 45.50,
  ShipName: 'New Shipper',
  isNewlyAdded: true  // Flag for styling
};

grid.dataSource = [newRecord, ...grid.dataSource as any[]];
```

## Loading Indicators

Display loading state while fetching remote data using `loadingIndicator`:

### Spinner Indicator

```ts
import { Grid, Page, Inject } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Page);

const data = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});

const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  loadingIndicator: { indicatorType: 'Spinner' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ]
});

grid.appendTo('#grid');
```

### Shimmer Indicator

```ts
const grid = new Grid({
  dataSource: data,
  allowPaging: true,
  loadingIndicator: { indicatorType: 'Shimmer' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ]
});

grid.appendTo('#grid');
```

### Change the Indicator at Runtime

Set `grid.loadingIndicator.indicatorType` and call `refreshColumns`. The docs use a DropDownList change event to switch between `Spinner` and `Shimmer`:

```ts
function valueChange(args: ChangeEventArgs) {
  grid.loadingIndicator.indicatorType = dropdownList.value === 'Shimmer' ? 'Shimmer' : 'Spinner';
  grid.refreshColumns();
}
```

## Handling Data Source Changes

### Refresh the Data Source with setProperties

After you add or delete rows in the data source array, call `setProperties` so the grid shows the change. The docs add a row with `unshift` and then refresh:

```ts
// Add a new record.
grid.dataSource.unshift(newRecord);

// Delete a record (selectedRow is the row index).
grid.dataSource.splice(selectedRow, 1);

// Refresh the data source after the change.
(grid as Grid).setProperties({ dataSource: (grid as Grid).dataSource as object[] });
```

### Change the Data Source and Columns with changeDataSource

`changeDataSource` changes the data, the columns, or both. Sorting, filtering, grouping, aggregation and searching reset when it runs. Grid state persistence does not support this method.

- Change both: pass the data as the first argument and the columns as the second. Example: `gridInstance.changeDataSource(data, newColumn);`
- Change only the columns: pass `null` as the first argument. A column whose `field` is missing in the data shows empty values. Example: `gridInstance.changeDataSource(null, column);`
- Change only the data: pass the data as the first argument. Leave the second argument out to generate columns from the data. Example: `gridInstance.changeDataSource(employeeData);`

### Update Data Source

Change data source dynamically:

```ts
import { Grid } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

const grid = new Grid({
  dataSource: initialData,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerID', headerText: 'Customer', width: 120 },
    { field: 'Freight', headerText: 'Freight', width: 120, format: 'C2' }
  ]
});

grid.appendTo('#grid');

// Switch to different data source
const switchDataSource = () => {
  const newData = new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor()
  });
  
  grid.dataSource = newData;
  grid.refresh();
};
```

### Refresh Data

Reload data from the source:

```ts
const refreshData = () => {
  grid.refresh();
};
```

### Query with Additional Parameters

```ts
import { Query } from '@syncfusion/ej2-data';

const dataManager = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});

// Add query parameters (where, select, etc.)
const query = new Query()
  .where('CustomerID', 'equal', 'VINET')
  .select(['OrderID', 'CustomerID', 'Freight']);

const gridData = dataManager.executeQuery(query);
```

### Modify Data Programmatically

```ts
// Add record
grid.addRecord({ OrderID: 10251, CustomerID: 'VICTE', Freight: 41.34 });

// Update record at specific index
grid.setRowData(0, { OrderID: 10248, CustomerID: 'UPDATED', Freight: 50.00 });

// Delete record at specific index
grid.deleteRow(0);

// Get all records
const allRecords = grid.getCurrentViewRecords();
```
