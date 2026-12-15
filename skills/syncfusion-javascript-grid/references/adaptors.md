---
name: adaptors
description: 'Data adaptors in Syncfusion Grid: URL/REST, ODataV4, WebAPI, WebMethod, RemoteSave, custom, and GraphQL integration for various backend services.'
---

# Data Adaptors

## Table of Contents
- [Overview](#overview)
- [URL Adaptor](#url-adaptor)
  - [URL Query Parameters](#url-query-parameters)
- [OData Adaptor](#odata-adaptor)
- [WebAPI Adaptor](#webapi-adaptor)
- [WebMethod Adaptor](#webmethod-adaptor)
- [RemoteSave Adaptor](#remotesave-adaptor)
  - [Separate Read/Write Endpoints](#separate-readwrite-endpoints)
- [Custom Adaptor](#custom-adaptor)
- [GraphQL Adaptor](#graphql-adaptor)
  - [GraphQL with Mutations](#graphql-with-mutations)
- [Supported Adaptors](#supported-adaptors)

## When to Use This Reference

- Connect to REST APIs using URL adaptor
- Integrate with OData services (SharePoint, Azure)
- Configure grid for ASP.NET WebAPI services
- Support legacy ASMX Web Services with WebMethod adaptor
- Keep sorting, filtering and paging in the browser with RemoteSave adaptor
- Build custom adaptors for proprietary APIs
- Query GraphQL endpoints

---

## Overview

`DataManager` handles all CRUD calls and sends edits to the server. Pick the adaptor that matches the server:

- `UrlAdaptor`: base adaptor for custom API services. Results come back as `{ result, count }`.
- `ODataV4Adaptor`: OData V4 services.
- `WebApiAdaptor`: Web APIs with OData endpoints. It extends `ODataAdaptor`.
- `RemoteSaveAdaptor`: sorting, filtering, searching and paging run on the client. Only insert, update and remove go to the server.
- `WebMethodAdaptor`: data from web methods. Query parameters are sent inside an object named `value`.
- `GraphQLAdaptor`: GraphQL servers, with CRUD support.

The Syncfusion Grid supports multiple data adaptors to connect with various backend services. Each adaptor handles a specific API pattern or communication protocol.

### Supported Adaptors
| Adaptor | Backend Type | Use Case |
|---------|-------------|----------|
| URL | RESTful HTTP APIs | Generic REST endpoints |
| OData | ODataV4 Services | SharePoint, Azure, standard OData |
| WebAPI | ASP.NET WebAPI | Modern ASP.NET REST services |
| WebMethod | ASMX Services | Legacy ASP.NET Framework |
| RemoteSave | Client-side query, server-side CRUD | Read once, save edits to server |
| Custom | Any Backend | Proprietary APIs, special handling |
| GraphQL | GraphQL Endpoints | Modern graph query APIs |

---

## URL Adaptor

### Basic URL Adaptor Setup

```ts
import { Grid, Page, Sort, Filter } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Page, Sort, Filter);

const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor()
  }),
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer', width: 150 },
    { field: 'OrderDate', headerText: 'Order Date', width: 130 },
    { field: 'Freight', headerText: 'Freight', width: 120 }
  ],
  allowPaging: true,
  pageSettings: { pageSize: 12 },
  allowSorting: true,
  allowFiltering: true
});

grid.appendTo('#grid');
```

### URL Adaptor Request and Response

`UrlAdaptor` is the base adaptor for custom API services. The server handles data and CRUD logic. Searching, filtering, sorting and paging details are sent to the server in the request body (a `DataManagerRequest`). The server applies them. It must return the data in this shape:

```json
{ "result": [ ... ], "count": 830 }
```

Install `@syncfusion/ej2-data`. Import `DataManager` and the adaptors from it. Mark the key column with `isPrimaryKey: true` for CRUD.

### URL Query Parameters

The URL adaptor sends the grid state to the server. Paging, sorting, filtering and searching are part of the request. The live docs read these values on the server from a `DataManagerRequest` object. The fields used in the live samples are `Search`, `Where`, `Sorted`, `Skip` and `Take`.

Live docs differ: the older text showed OData-style `$skip`, `$top` and `$filter` values in the URL. The live docs do not show that URL format. Use the `DataManagerRequest` fields on the server.

```ts
const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor()
  }),
  allowPaging: true,
  allowSorting: true,
  allowFiltering: true,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100 },
    { field: 'CustomerName', headerText: 'Customer', width: 150 }
  ]
});

grid.appendTo('#grid');
```

### URL CRUD Operations

```ts
const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor(),
    insertUrl: 'url',
    updateUrl: 'url',
    removeUrl: 'url'
  }),
  editSettings: {
    mode: 'Dialog',
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
  columns: [...]
});

grid.appendTo('#grid');
```

### URL with Custom Headers

```ts
class AuthenticatedUrlAdaptor extends UrlAdaptor {
  send(request: any) {
    request.headers = request.headers || {};
    request.headers['Authorization'] = `send_token`;
    request.headers['X-API-Key'] = getApiKey();
    return super.send(request);
  }
}

const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new AuthenticatedUrlAdaptor()
  }),
  columns: [...]
});
```

### URL Error Handling

```ts
const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor(),
    timeOut: 30000
  }),
  actionFailure: (args: FailureEventArgs) => {
    if (args.error?.statusCode === 401) {
      window.location.href = '/login';
    } else {
      alert('Failed to load data: ' + args.error?.message);
    }
  },
  columns: [...]
});
```

---

## OData Adaptor

### Basic OData Setup

```ts
import { Grid, Page, Sort, Filter } from '@syncfusion/ej2-grids';
import { DataManager, ODataV4Adaptor } from '@syncfusion/ej2-data';

const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new ODataV4Adaptor()
  }),
  columns: [
    { field: 'CustomerID', headerText: 'Customer ID', width: 100 },
    { field: 'ContactName', headerText: 'Contact Name', width: 150 },
    { field: 'CompanyName', headerText: 'Company', width: 150 },
    { field: 'Country', headerText: 'Country', width: 100 }
  ],
  allowPaging: true,
  pageSettings: { pageSize: 10 },
  allowSorting: true,
  allowFiltering: true
});

grid.appendTo('#grid');
```

### OData Query Syntax

The OData adaptor builds V4 compliant queries:

```
/odata/Orders?$filter=Status eq 'Active' and Freight gt 50&$orderby=OrderDate desc&$select=OrderID,CustomerName,OrderDate&$skip=0&$top=10
```

**Common Operators:**
- String: `eq`, `ne`, `startswith`, `endswith`, `contains`
- Numeric: `gt`, `ge`, `lt`, `le`, `eq`, `ne`
- Logical: `and`, `or`, `not`
- Date: `year()`, `month()`, `day()`, `hour()`

### OData Complex Filtering

```ts
// Date range (OData V4 uses bare ISO 8601 date-time values, not datetime'...')
const query = "OrderDate ge 2024-01-01T00:00:00Z and OrderDate le 2024-12-31T23:59:59Z";

// Multiple conditions
const query = "(CustomerName eq 'VINET' or CustomerName eq 'TOMSP') and Freight gt 20";

// String functions
const query = "tolower(ContactName) eq 'john doe'";

// Null checking
const query = "ShippedDate eq null";
```

### OData Server Setup

The docs set up the OData endpoint in ASP.NET Core. Register the entity set and call `AddRouteComponents`. Add `Filter()`, `OrderBy()` or `SetMaxTop()` to the options when you need them:

```csharp
var modelBuilder = new ODataConventionModelBuilder();
modelBuilder.EntitySet<OrdersDetails>("Orders");

builder.Services.AddControllers().AddOData(
    options => options
        .Count()
        .Filter()
        .AddRouteComponents("odata", modelBuilder.GetEdmModel()));
```

### OData Navigation Properties

Use `expand` to load related data with the order rows. Use the navigation property name in the column field. Not verified against the live docs.

```ts
const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new ODataV4Adaptor(),
    expand: 'Customer'  // Include related Customer data
  }),
  columns: [
    { field: 'OrderID', headerText: 'Order ID' },
    { field: 'Customer/CompanyName', headerText: 'Company' }
  ]
});

grid.appendTo('#grid');
```

---

## WebAPI Adaptor

### WebAPI Integration

`WebApiAdaptor` extends `ODataAdaptor`. It is for Web APIs built with OData endpoints.

```ts
import { Grid, Edit, Toolbar } from '@syncfusion/ej2-grids';
import { DataManager, WebApiAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Edit, Toolbar);

const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    insertUrl: 'url/insert',
    updateUrl: 'url/update',
    removeUrl: 'url/delete',
    adaptor: new WebApiAdaptor()
  }),
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 100, isPrimaryKey: true },
    { field: 'CustomerName', headerText: 'Customer', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 100, type: 'number' }
  ],
  editSettings: {
    mode: 'Dialog',
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel']
});

grid.appendTo('#grid');
```

### WebAPI HTTP Method Mapping

| Operation | HTTP Method | URL |
|-----------|-------------|-----|
| Read | GET | /api/orders |
| Create | POST | /api/orders |
| Update | PUT | /api/orders/{id} |
| Delete | DELETE | /api/orders/{id} |

### WebAPI Response Format

The controller returns `Items` (the rows) and `Count` (the total). The docs show this C# shape:

```csharp
return new { Items = data, Count = data.Count() };
```

The JSON the grid receives looks like this:

```json
{
  "Items": [
    { "OrderID": 10248, "CustomerName": "VINET", "Freight": 32.38 },
    { "OrderID": 10249, "CustomerName": "TOMSP", "Freight": 11.61 }
  ],
  "Count": 830
}
```

### WebAPI with Batch

```ts
const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new WebApiAdaptor(),
    batchUrl: 'url/batch'
  }),
  editSettings: {
    mode: 'Batch',
    allowAdding: true,
    allowEditing: true,
    allowDeleting: true
  },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel']
});

grid.appendTo('#grid');
```

---

## WebMethod Adaptor

### ASMX Web Service Integration

```ts
import { Grid } from '@syncfusion/ej2-grids';
import { DataManager, WebMethodAdaptor } from '@syncfusion/ej2-data';

const data: DataManager = new DataManager({
  url: 'https://localhost:xxxx/api/Grid', // Here xxxx represents the port number.
  adaptor: new WebMethodAdaptor()
});

const grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120, isPrimaryKey: true, type: 'number' },
    { field: 'CustomerID', headerText: 'Customer ID', width: 140, type: 'string' },
    { field: 'ShipCity', headerText: 'ShipCity', width: 140 },
    { field: 'ShipCountry', headerText: 'ShipCountry', width: 140 }
  ]
});

grid.appendTo('#grid');
```

### C# WebMethod Implementation

The docs read the query from a `value` object. Each DataManager property, such as `requiresCounts`, `skip`, `take`, `sorted` and `where`, sits inside it. The docs map it to a class property like this (shortened; the class wrapper is omitted):

```csharp
public required DataManagerRequest Value { get; set; }
```

The method returns `result` and `count`, as the docs show:

```csharp
// Get the total records count
int totalRecordsCount = DataSource.Count();
return new { result = DataSource, count = totalRecordsCount };
```

### WebMethod Response Format

The response is an object with `result` (the rows) and `count` (the total):

```json
{
  "result": [
    { "OrderID": 10248, "CustomerID": "VINET", "ShipCity": "Reims", "ShipCountry": "France" }
  ],
  "count": 830
}
```

### WebMethod with CRUD

```ts
const grid = new Grid({
  dataSource: new DataManager({
    url: 'https://localhost:xxxx/api/Grid', // Here xxxx represents the port number.
    insertUrl: 'https://localhost:xxxx/api/Grid/Insert',
    updateUrl: 'https://localhost:xxxx/api/Grid/Update',
    removeUrl: 'https://localhost:xxxx/api/Grid/Remove',
    adaptor: new WebMethodAdaptor()
  }),
  editSettings: {
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel']
});

grid.appendTo('#grid');
```

---

## RemoteSave Adaptor

### RemoteSave Read and CRUD Endpoints

The docs load the rows from a read endpoint. They pass them to `DataManager` as `json`. Insert, update and remove go to the URLs you set. Sorting, filtering, searching and paging run in the browser:

```ts
import { Grid, Edit, Toolbar, Sort, Filter, Page } from '@syncfusion/ej2-grids';
import { DataManager, RemoteSaveAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Edit, Toolbar, Sort, Filter, Page);

fetch('https://localhost:xxxx/api/Orders') // Here xxxx represents the port number.
  .then(response => response.json())
  .then(jsonValue => {
    const data = new DataManager({
      json: jsonValue,
      insertUrl: 'https://localhost:xxxx/api/Orders/Insert',
      updateUrl: 'https://localhost:xxxx/api/Orders/Update',
      removeUrl: 'https://localhost:xxxx/api/Orders/Remove',
      adaptor: new RemoteSaveAdaptor()
    });

    const grid = new Grid({
      dataSource: data,
      allowPaging: true,
      allowFiltering: true,
      allowSorting: true,
      toolbar: ['Add', 'Edit', 'Update', 'Delete', 'Cancel', 'Search'],
      editSettings: { allowAdding: true, allowDeleting: true, allowEditing: true },
      columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120, isPrimaryKey: true, type: 'number' },
        { field: 'CustomerID', headerText: 'Customer ID', width: 140, type: 'string' },
        { field: 'ShipCity', headerText: 'ShipCity', width: 140 },
        { field: 'ShipCountry', headerText: 'ShipCountry', width: 140 }
      ]
    });

    grid.appendTo('#Grid');
  });
```

### Separate Read/Write Endpoints

This is the same pattern as RemoteSave Read and CRUD Endpoints above. The read URL is set in `url`. Insert, update and remove each use their own URL. The grid runs sorting, filtering and paging on the client. Only the CRUD calls go to the server.

This sample uses the Dialog edit form. Import `DataManager` and `RemoteSaveAdaptor` from `@syncfusion/ej2-data`, not from `@syncfusion/ej2-grids`.

```ts
import { Grid, Edit, Toolbar } from '@syncfusion/ej2-grids';
import { DataManager, RemoteSaveAdaptor } from '@syncfusion/ej2-data';

Grid.Inject(Edit, Toolbar);

const grid = new Grid({
  dataSource: new DataManager({
    url: 'query-url',      // Read endpoint
    adaptor: new RemoteSaveAdaptor(),
    insertUrl: 'command-url/create',
    updateUrl: 'command-url/update',
    removeUrl: 'command-url/delete'
  }),
  columns: [
    { field: 'OrderID', headerText: 'Order ID', isPrimaryKey: true },
    { field: 'CustomerName', headerText: 'Customer', width: 150 },
    { field: 'Freight', headerText: 'Freight', width: 100 }
  ],
  editSettings: {
    mode: 'Dialog',
    allowEditing: true,
    allowAdding: true,
    allowDeleting: true
  },
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel']
});

grid.appendTo('#grid');
```

### RemoteSave with Different Authentication

Use a different token for the query and command endpoints. Override `beforeSend` to set the headers. The live docs use `request.headers.set` in `beforeSend`.

```ts
class CQRSAdaptor extends RemoteSaveAdaptor {
  beforeSend(dm: DataManager, request: Request, settings?: any) {
    if (request.url.includes('query')) {
      request.headers.set('Authorization', `send_token`);
    } else {
      request.headers.set('Authorization', `send_token`);
      request.headers.set('X-Command-Version', 'v2');
    }

    super.beforeSend(dm, request, settings);
  }
}

const grid = new Grid({
  dataSource: new DataManager({
    url: queryService,
    adaptor: new CQRSAdaptor(),
    insertUrl: `${commandService}/create`,
    updateUrl: `${commandService}/update`,
    removeUrl: `${commandService}/delete`
  }),
  columns: [...]
});
```

---

## Custom Adaptor

### Basic Custom Adaptor

A custom adaptor extends `ODataV4Adaptor`. It overrides three methods:

- `processQuery`: sets the URL and adds extra parameters to the query.
- `beforeSend`: adds headers, such as `Authorization`, before the request is sent.
- `processResponse`: changes the response before the grid uses it.

The docs example is shortened below. It adds a serial number (`SNo`) to each row:

> ⚠️ Security Note
> The following example is for illustration only.
> Applications must not directly fetch or trust third‑party API responses.
> All external data must be validated, sanitized, and constrained
> before being supplied to DataManager.

```ts
import { DataManager, ODataV4Adaptor, Query } from '@syncfusion/ej2-data';
import { setValue } from '@syncfusion/ej2-base';

export class CustomAdaptor extends ODataV4Adaptor {
    public override processQuery(dm: any, query: any): Object {
        dm.dataSource.url = 'https://localhost:xxxx/odata/orders'; // Here xxxx represents the port number.
        query.addParams('Syncfusion Grid', 'true'); // Add the additional parameter.
        return super.processQuery.apply(this, arguments as any);
    }

    public override beforeSend(dm: any, request: any, settings: any): void {
        request.headers.set('Authorization', `true`);
        super.beforeSend(dm, request, settings);
    }

    public override processResponse() {
        let i = 0;
        const original: any = super.processResponse.apply(this, arguments as any);
        // Adding serial number.
        if (original.result) {
            original.result.forEach((item: any) => setValue('SNo', ++i, item));
        }
        return original;
    }
}
```

Use the adaptor in the grid. The docs set `isPrimaryKey` on the key column and turn on the edit toolbar:

```ts
let data: DataManager = new DataManager({
    url: 'https://localhost:xxxx/odata/Orders', // Here xxxx represents the port number.
    adaptor: new CustomAdaptor()
});

let grid: Grid = new Grid({
    dataSource: data,
    allowPaging: true,
    allowSorting: true,
    allowFiltering: true,
    toolbar: ['Add', 'Edit', 'Update', 'Delete', 'Cancel', 'Search'],
    editSettings: { allowAdding: true, allowDeleting: true, allowEditing: true },
    columns: [
        { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120, isPrimaryKey: true, type: 'number' },
        { field: 'CustomerID', width: 140, headerText: 'Customer ID', type: 'string' },
        { field: 'EmployeeID', headerText: 'Employee ID', width: 140 },
        { field: 'ShipCountry', headerText: 'ShipCountry', width: 140 }
    ]
});

grid.appendTo('#Grid');
```

The server must support the OData query options the grid sends. For filtering and search, the docs add `.Filter()` to the OData options on the server.

> 🔒 **Security Warning:** `localStorage` and `sessionStorage` store data **unencrypted** in the browser. **Never store sensitive data** (passwords, tokens, PII, payment info, user secrets, authentication credentials) in persisted Grid state. State persistence is safe for **UI state only** (expand/collapse state, page number, sort order, column visibility, filter selections). For sensitive configuration or user data, use secure server-side session storage instead.

### Custom Adaptor with Authentication

Set the auth headers in `beforeSend`, before each request is sent. The live docs use this hook for tokens.

```ts
class AuthenticatedCustomAdaptor extends CustomDataAdaptor {
  beforeSend(dm: DataManager, request: Request, settings?: any) {
    request.headers.set('Authorization', `send_token`);
    request.headers.set('X-User-ID', getCurrentUserId());
    super.beforeSend(dm, request, settings);
  }
}

const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new AuthenticatedCustomAdaptor()
  }),
  columns: [...]
});
```

### Custom Adaptor with Caching

The live docs cache pages with the `enableCache` option of `DataManager`. The cache is cleared when sorting, filtering, grouping, searching or CRUD runs. Do not hand-write a cache in the adaptor.

> ⚠️ Security Note
> The following example is for illustration only.
> Applications must not directly fetch or trust third‑party API responses.
> All external data must be validated, sanitized, and constrained
> before being supplied to DataManager.

```ts
const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: new ODataV4Adaptor(),
    enableCache: true // Enables caching to prevent repeated HTTP requests.
  }),
  columns: [...]
});
```

---

## GraphQL Adaptor

### GraphQL Setup

`GraphQLAdaptor` extends `UrlAdaptor`. The `response` option tells the grid where to find `result` and `count` in the GraphQL response. The query takes the `DataManager` state as an argument. The docs example is shortened:

```ts
import { Grid } from '@syncfusion/ej2-grids';
import { DataManager, GraphQLAdaptor } from '@syncfusion/ej2-data';

let data: DataManager = new DataManager({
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

let grid: Grid = new Grid({
  dataSource: data,
  columns: [
    { field: 'OrderID', headerText: 'Order ID', width: 120, isPrimaryKey: true, type: 'number' },
    { field: 'CustomerID', headerText: 'Customer ID', width: 140, type: 'string' },
    { field: 'ShipCity', headerText: 'Ship City', width: 140 },
    { field: 'ShipCountry', headerText: 'Ship Country', width: 140 }
  ]
});

grid.appendTo('#Grid');
```

### GraphQL CRUD with getMutation

For insert, update and delete, set the `getMutation` option. It receives the action name (`insert`, `update` or `delete`) and returns the mutation text. The docs show this for delete:

```ts
getMutation: function (action: string) {
  if (action === 'delete') {
    return `mutation RemoveOrderMutation($key: Int!, $keyColumn: String, $value: OrderInput){
      deleteOrder(key: $key, keyColumn: $keyColumn, value: $value) {
        OrderID, CustomerID, Freight, ShipCity, ShipCountry
      }}`;
  }
}
```

The docs also show the insert and update mutations. Each one takes `$value` (and `$key` and `$keyColumn` for update). Set `isPrimaryKey: true` on the key column so the grid can run CRUD.
### GraphQL with Mutations

The full insert and delete samples are in GraphQL CRUD with getMutation above. This section adds the update case.

Live docs differ: the older text used a `mutations` object on `GraphQLAdaptor`. The live docs do not show that option. They use the `getMutation` function instead. It returns the mutation text for each action (`insert`, `update` or `delete`).

The live docs describe the update mutation as taking three arguments: `key` (the key value), `keyColumn` (the name of the key column) and `value` (the changed row). Set `isPrimaryKey: true` on the key column.

```ts
getMutation: function (action: string) {
  if (action === 'update') {
    return `mutation UpdateOrderMutation($key: Int!, $keyColumn: String, $value: OrderInput){
    updateOrder(key: $key, keyColumn: $keyColumn, value: $value){
    OrderID, CustomerID, Freight, ShipCity, ShipCountry
    }}`;
  }
}
```

### GraphQL with Variables

Pass the paging and filter values to the query as variables. The `getVariables` option builds them from the `DataManager` state. Not verified against the live docs.

```ts
const gridAdaptor = new GraphQLAdaptor({
  query: `
    query GetOrders($skip: Int!, $take: Int!, $filter: String) {
      orders(skip: $skip, take: $take, filter: $filter) {
        items { id, customerName, freight }
        totalCount
      }
    }
  `,
  getVariables: (dataManager: DataManager) => {
    const pageSettings = dataManager.pageSettings || {};
    return {
      skip: (pageSettings.currentPage - 1) * pageSettings.pageSize || 0,
      take: pageSettings.pageSize || 10,
      filter: dataManager.query?.filter || null
    };
  }
});

const grid = new Grid({
  dataSource: new DataManager({
    url: 'url',
    adaptor: gridAdaptor
  }),
  columns: [...]
});
```
