---
name: database-connectivity
description: 'Bind Syncfusion JS Grid to SQL databases through an ASP.NET Core API: Dapper, Entity Framework Core, Microsoft SQL Server, MySQL, PostgreSQL and SQLite, using UrlAdaptor or a CustomAdaptor, with server-side search, filter, sort, paging and CRUD.'
---

# Database Connectivity

## Table of Contents
- [Overview](#overview)
- [Shared Pattern](#shared-pattern)
- [Dapper](#dapper)
- [Entity Framework Core](#entity-framework-core)
- [Microsoft SQL Server (ADO.NET)](#microsoft-sql-server-adonet)
- [MySQL](#mysql)
- [PostgreSQL](#postgresql)
- [SQLite](#sqlite)
- [Comparison Table](#comparison-table)
- [Common Issues](#common-issues)

## When to Use This Reference

- Show data from a SQL database in the Grid through your own ASP.NET Core API
- Pick the right NuGet package and C# code for Dapper, EF Core, SQL Server, MySQL, PostgreSQL or SQLite
- Handle search, filter, sort and paging on the server
- Map Grid add, edit and delete to controller actions
- Write a `CustomAdaptor` that extends `UrlAdaptor`

---

## Overview

The Grid never talks to a database directly. The browser calls an ASP.NET Core Web API, and the API talks to the database. Every database section on the Syncfusion docs follows the same two options:

| Option | What it is |
|--------|-----------|
| `UrlAdaptor` | Built-in adaptor. The `DataManager` sends the Grid's request to your URL. Your API returns `{ result, count }`. |
| `CustomAdaptor` | A class you write that extends `UrlAdaptor` and overrides methods such as `processResponse`, `insert`, `update`, `remove` or `batchRequest`. |

Both options use the same server code. In the docs' basic samples, the `CustomAdaptor` only calls the base `processResponse`.

For adaptor details, see [adaptors.md](adaptors.md). For editing, see [editing.md](editing.md).

### Security notes (read first)

- **Never put a real connection string in source code or in this skill's samples.** The docs write `<Enter a valid connection string>`. Do the same in examples, and read the real value at run time.
- Keep real connection strings in configuration or secret storage: `appsettings.json` kept out of source control, environment variables, .NET user-secrets in development, or a vault such as Azure Key Vault in production.
- The Syncfusion docs build some SQL with string interpolation, for example `$"Delete from Orders where OrderID={value.key}"`. That is open to SQL injection. In your own code, use parameters (`Parameters.AddWithValue`, Dapper anonymous objects, or EF Core). The ADO.NET samples below use parameters for that reason.
- Replace `https://localhost:xxxx` with your real API host. Port `xxxx` is a placeholder.

---

## Shared Pattern

### Prerequisites (all databases)

- .NET Core SDK
- Node.js
- Visual Studio or another code editor
- An ASP.NET Core Web API project
- NuGet package `Syncfusion.EJ2.AspNet.Core`, which gives `DataManagerRequest` and `QueryableOperation` (namespace `Syncfusion.EJ2.Base`)
- NuGet package `Microsoft.TypeScript.MSBuild`, if the TypeScript client is built inside the same project
- Client npm packages: `@syncfusion/ej2-grids` and `@syncfusion/ej2-data`

The docs also call `app.UseDefaultFiles()` and `app.UseStaticFiles()` in `Program.cs`, so the API serves the built `index.html` from `wwwroot`.

### Orders model used in every sample

```csharp
public class Orders
{
  [Key]
  public int? OrderID { get; set; }
  public string? CustomerID { get; set; }
  public int? EmployeeID { get; set; }
  public decimal? Freight { get; set; }
  public string? ShipCity { get; set; }
}
```

### CRUD request model (used by Insert, Update, Remove, BatchUpdate)

```csharp
public class CRUDModel<T> where T : class
{
  public string? action { get; set; }
  public string? keyColumn { get; set; }
  public object? key { get; set; }
  public T? value { get; set; }
  public List<T>? added { get; set; }
  public List<T>? changed { get; set; }
  public List<T>? deleted { get; set; }
  public IDictionary<string, object>? @params { get; set; }
}
```

### Client: read-only Grid with UrlAdaptor

```ts
import { Grid } from '@syncfusion/ej2-grids';
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

let data: DataManager = new DataManager({
  url: 'https://localhost:xxxx/api/Grid',
  adaptor: new UrlAdaptor()
});

let grid: Grid = new Grid({
  dataSource: data,
  height: '348px',
  columns: [
    { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120 },
    { field: 'CustomerID', headerText: 'Customer ID', width: 140 },
    { field: 'EmployeeID', headerText: 'Employee ID', textAlign: 'Right', width: 120 },
    { field: 'Freight', headerText: 'Freight', format: 'C2', textAlign: 'Right', width: 90 },
    { field: 'ShipCity', headerText: 'Ship City', width: 140 }
  ]
});
grid.appendTo('#Grid');
```

### Client: CustomAdaptor

```ts
// CustomAdaptor.ts
import { UrlAdaptor } from '@syncfusion/ej2-data';

export class CustomAdaptor extends UrlAdaptor {
  public override processResponse(): any {
    // Call the base class processResponse.
    const original: any = super.processResponse.apply(this, arguments as any);
    return original;
  }
}
```

```ts
// index.ts: swap the adaptor, everything else stays the same
import { CustomAdaptor } from './CustomAdaptor';

let data: DataManager = new DataManager({
  url: 'https://localhost:xxxx/api/Grid',
  adaptor: new CustomAdaptor()
});
```

To change CRUD requests, override `insert`, `update`, `remove` or `batchRequest`. The docs show `insert` like this (it posts the record in the `value` field with `action: 'insert'`):

```ts
public override insert(dm: any, data: any): any {
  return {
    url: dm.dataSource.insertUrl || dm.dataSource.url,
    data: JSON.stringify({
      __RequestVerificationToken: 'Syncfusion',
      value: data,
      action: 'insert'
    }),
    type: 'POST'
  };
}
```

### Server: the Post action with every data operation

The Grid sends a `DataManagerRequest` to the `url`. Apply each operation only when the matching field is present, then return `result` and `count`. Search, filter and sort go before the count. Paging goes after the count, so the total stays correct.

```csharp
[HttpPost]
[Route("api/[controller]")]
public object Post([FromBody] DataManagerRequest DataManagerRequest)
{
  IQueryable<Orders> DataSource = GetOrderData().AsQueryable();
  QueryableOperation queryableOperation = new QueryableOperation();

  // Searching
  if (DataManagerRequest.Search != null && DataManagerRequest.Search.Count > 0)
  {
    DataSource = queryableOperation.PerformSearching(DataSource, DataManagerRequest.Search);
  }
  // Filtering
  if (DataManagerRequest.Where != null && DataManagerRequest.Where.Count > 0)
  {
    DataSource = queryableOperation.PerformFiltering(DataSource, DataManagerRequest.Where, DataManagerRequest.Where[0].Condition);
  }
  // Sorting
  if (DataManagerRequest.Sorted != null && DataManagerRequest.Sorted.Count > 0)
  {
    DataSource = queryableOperation.PerformSorting(DataSource, DataManagerRequest.Sorted);
  }

  // Total count (after search/filter, before paging)
  int totalRecordsCount = DataSource.Count();

  // Paging
  if (DataManagerRequest.Skip != 0)
  {
    DataSource = queryableOperation.PerformSkip(DataSource, DataManagerRequest.Skip);
  }
  if (DataManagerRequest.Take != 0)
  {
    DataSource = queryableOperation.PerformTake(DataSource, DataManagerRequest.Take);
  }

  return new { result = DataSource, count = totalRecordsCount };
}
```

In the docs, each operation is shown on its own. They combine them in one action the same way. If you want to filter in the database instead, replace the `Perform*` call with your own logic. The docs mark those spots with "Add custom logic here if needed and remove above method."

### Client: how each operation is switched on

| Operation | Grid setting | Module to inject | Server method used |
|-----------|--------------|------------------|--------------------|
| Search | `toolbar: ['Search']` | `Toolbar` | `PerformSearching` on `DataManagerRequest.Search` |
| Filter | `allowFiltering: true` | `Filter` | `PerformFiltering` on `DataManagerRequest.Where` |
| Sort | `allowSorting: true` | `Sort` | `PerformSorting` on `DataManagerRequest.Sorted` |
| Paging | `allowPaging: true` | `Page` | `PerformSkip` and `PerformTake` using `Skip` and `Take` |
| CRUD | `editSettings` plus `toolbar` | `Edit`, `Toolbar` | `Insert`, `Update`, `Remove`, `BatchUpdate` actions |

```ts
import { Grid, Page, Sort, Filter, Edit, Toolbar } from '@syncfusion/ej2-grids';
Grid.Inject(Page, Sort, Filter, Edit, Toolbar);
```

### Client: CRUD wiring

```ts
let data: DataManager = new DataManager({
  url: 'https://localhost:xxxx/api/Grid',
  insertUrl: 'https://localhost:xxxx/api/Grid/Insert',
  updateUrl: 'https://localhost:xxxx/api/Grid/Update',
  removeUrl: 'https://localhost:xxxx/api/Grid/Remove',
  // Use batchUrl only when editSettings.mode is 'Batch'.
  // batchUrl: 'https://localhost:xxxx/api/Grid/BatchUpdate',
  adaptor: new UrlAdaptor()
});

let grid: Grid = new Grid({
  dataSource: data,
  toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel'],
  editSettings: { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' },
  columns: [
    { field: 'OrderID', headerText: 'Order ID', textAlign: 'Right', width: 120, isPrimaryKey: true, isIdentity: true },
    { field: 'CustomerID', headerText: 'Customer ID', width: 140, validationRules: { required: true } },
    { field: 'EmployeeID', headerText: 'Employee ID', width: 120, textAlign: 'Right', validationRules: { required: true, number: true } },
    { field: 'Freight', headerText: 'Freight', width: 90, format: 'C2', textAlign: 'Right', validationRules: { required: true, min: 1, max: 1000 } },
    { field: 'ShipCity', headerText: 'Ship City', width: 140, validationRules: { required: true } }
  ]
});
grid.appendTo('#Grid');
```

| DataManager property | Called when | Controller action |
|----------------------|-------------|-------------------|
| `insertUrl` | A new row is saved | `Insert` |
| `updateUrl` | An edited row is saved | `Update` |
| `removeUrl` | A row is deleted | `Remove` (primary key in `value.key`) |
| `batchUrl` | Batch mode, **Update** clicked | `BatchUpdate` (`added`, `changed`, `deleted` lists) |

Rules from the docs:
- Set `isPrimaryKey: true` on one column with unique values, or CRUD will not work.
- Set `isIdentity: true` on database-generated columns so the Grid disables them while adding or editing.
- Inline (`'Normal'`) is the default edit mode.

The action names `Insert`, `Update`, `Remove` and `BatchUpdate` are the docs' choice. They only need to match the URLs you give the `DataManager`.

---

## Dapper

Dapper is a small ORM that runs SQL on an `IDbConnection` and maps rows to C# classes. The docs use it with SQL Server through `Microsoft.Data.SqlClient`.

### Prerequisites and packages
- Shared prerequisites above
- NuGet: `Dapper`, `Microsoft.Data.SqlClient`
- A SQL Server database with an `Orders` table

### Server endpoint

```csharp
using Microsoft.AspNetCore.Mvc;
using Syncfusion.EJ2.Base;
using System.ComponentModel.DataAnnotations;
using System.Data;
using Microsoft.Data.SqlClient;
using Dapper;

[ApiController]
public class GridController : ControllerBase
{
  // Load from configuration or secret storage. Do not commit a real value.
  string ConnectionString = @"<Enter a valid connection string>";

  [HttpGet]
  [Route("api/[controller]")]
  public List<Orders> GetOrderData()
  {
    string queryStr = "SELECT * FROM dbo.Orders ORDER BY OrderID;";
    using (IDbConnection Connection = new SqlConnection(ConnectionString))
    {
      Connection.Open();
      // Dapper maps rows to Orders for you.
      return Connection.Query<Orders>(queryStr).ToList();
    }
  }

  // Post action: see "Shared Pattern" above.
}
```

### CRUD actions

```csharp
[HttpPost]
[Route("api/[controller]/Insert")]
public void Insert([FromBody] CRUDModel<Orders> value)
{
  string queryStr = "INSERT INTO Orders(CustomerID, Freight, ShipCity, EmployeeID) VALUES(@CustomerID, @Freight, @ShipCity, @EmployeeID)";
  using (IDbConnection Connection = new SqlConnection(ConnectionString))
  {
    Connection.Open();
    Connection.Execute(queryStr, value.value);
  }
}

[HttpPost]
[Route("api/[controller]/Update")]
public void Update([FromBody] CRUDModel<Orders> value)
{
  string queryStr = "UPDATE Orders SET CustomerID = @CustomerID, Freight = @Freight, ShipCity = @ShipCity, EmployeeID = @EmployeeID WHERE OrderID = @OrderID";
  using (IDbConnection Connection = new SqlConnection(ConnectionString))
  {
    Connection.Open();
    Connection.Execute(queryStr, value.value);
  }
}

[HttpPost]
[Route("api/[controller]/Remove")]
public void Remove([FromBody] CRUDModel<Orders> value)
{
  string queryStr = "DELETE FROM Orders WHERE OrderID = @OrderID";
  using (IDbConnection Connection = new SqlConnection(ConnectionString))
  {
    Connection.Open();
    int orderID = Convert.ToInt32(value.key.ToString());
    Connection.Execute(queryStr, new { OrderID = orderID });
  }
}
```

`BatchUpdate` loops over `value.changed`, `value.added` and `value.deleted`, runs the same three queries for each record, and returns `new JsonResult(value)`.

### Client
Use `UrlAdaptor` or the `CustomAdaptor` from the Shared Pattern with `url: 'https://localhost:xxxx/api/Grid'`.

### Wiring summary
- Dapper only reads and writes. Search, filter, sort and paging are done by `QueryableOperation` on the list returned by `Query<Orders>`.
- Parameters like `@OrderID` keep the SQL safe.

---

## Entity Framework Core

EF Core maps tables to C# classes through a `DbContext`. The docs use it with SQL Server.

### Prerequisites and packages
- Shared prerequisites above
- NuGet: `Microsoft.EntityFrameworkCore`, `Microsoft.EntityFrameworkCore.SqlServer`
- A SQL Server database with an `Orders` table

### Server endpoint

```csharp
using Microsoft.AspNetCore.Mvc;
using System.ComponentModel.DataAnnotations;
using Syncfusion.EJ2.Base;
using Microsoft.EntityFrameworkCore;

[ApiController]
public class GridController : ControllerBase
{
  // Load from configuration or secret storage. Do not commit a real value.
  string ConnectionString = @"<Enter a valid connection string>";

  [HttpGet]
  [Route("api/[controller]")]
  public List<Orders> GetOrderData()
  {
    using (OrderDbContext Context = new OrderDbContext(ConnectionString))
    {
      return Context.Orders.ToList();
    }
  }

  public class OrderDbContext : DbContext
  {
    private readonly string _ConnectionString;

    public OrderDbContext(string ConnectionString)
    {
      _ConnectionString = ConnectionString;
    }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
      optionsBuilder.UseSqlServer(_ConnectionString);
    }

    public DbSet<Orders> Orders { get; set; }
  }

  // Post action: see "Shared Pattern" above.
}
```

In the EF sample, `Freight` is `decimal` (not nullable).

### CRUD actions

```csharp
[HttpPost]
[Route("api/[controller]/Insert")]
public void Insert([FromBody] CRUDModel<Orders> value)
{
  using (OrderDbContext Context = new OrderDbContext(ConnectionString))
  {
    Context.Orders.Add(value.value);
    Context.SaveChanges();
  }
}

[HttpPost]
[Route("api/[controller]/Update")]
public void Update([FromBody] CRUDModel<Orders> value)
{
  using (OrderDbContext Context = new OrderDbContext(ConnectionString))
  {
    Orders existingOrder = Context.Orders.Find(value.value.OrderID);
    if (existingOrder != null)
    {
      Context.Entry(existingOrder).CurrentValues.SetValues(value.value);
      Context.SaveChanges();
    }
  }
}

[HttpPost]
[Route("api/[controller]/Remove")]
public void Remove([FromBody] CRUDModel<Orders> value)
{
  int OrderId = Convert.ToInt32(value.key.ToString());
  using (OrderDbContext Context = new OrderDbContext(ConnectionString))
  {
    Orders Order = Context.Orders.Find(OrderId);
    if (Order != null)
    {
      Context.Orders.Remove(Order);
      Context.SaveChanges();
    }
  }
}
```

`BatchUpdate` handles the `changed`, `added` and `deleted` lists with the same `Find`, `Add`, `Remove` and `SaveChanges` calls.

### Client
Same as the Shared Pattern: `UrlAdaptor` or `CustomAdaptor`, with `isPrimaryKey` and `isIdentity` on `OrderID`.

### Wiring summary
- The sample loads all rows with `ToList()` and then applies the `Perform*` methods in memory.
- EF Core builds the SQL for insert, update and delete, so there is no hand-written SQL.

---

## Microsoft SQL Server (ADO.NET)

Plain ADO.NET with `SqlConnection`, `SqlCommand` and `SqlDataAdapter`.

### Prerequisites and packages
- Shared prerequisites above
- NuGet: `Microsoft.Data.SqlClient`

### Server endpoint

```csharp
using Microsoft.AspNetCore.Mvc;
using System.ComponentModel.DataAnnotations;
using System.Data;
using Syncfusion.EJ2.Base;
using Microsoft.Data.SqlClient;

[ApiController]
public class GridController : ControllerBase
{
  // Load from configuration or secret storage. Do not commit a real value.
  string ConnectionString = @"<Enter a valid connection string>";

  [HttpGet]
  [Route("api/[controller]")]
  public List<Orders> GetOrderData()
  {
    string queryStr = "SELECT * FROM dbo.Orders ORDER BY OrderID;";
    SqlConnection sqlConnection = new(ConnectionString);
    sqlConnection.Open();
    SqlCommand sqlCommand = new(queryStr, sqlConnection);
    SqlDataAdapter DataAdapter = new(sqlCommand);
    DataTable DataTable = new();
    DataAdapter.Fill(DataTable);
    sqlConnection.Close();

    // Map the rows to a list.
    List<Orders> dataSource = (from DataRow Data in DataTable.Rows
      select new Orders()
      {
        OrderID = Convert.ToInt32(Data["OrderID"]),
        CustomerID = Data["CustomerID"].ToString(),
        EmployeeID = Convert.IsDBNull(Data["EmployeeID"]) ? 0 : Convert.ToUInt16(Data["EmployeeID"]),
        ShipCity = Data["ShipCity"].ToString(),
        Freight = Convert.ToDecimal(Data["Freight"])
      }).ToList();
    return dataSource;
  }
}
```

### CRUD actions (parameterized)

```csharp
[HttpPost]
[Route("api/[controller]/Insert")]
public void Insert([FromBody] CRUDModel<Orders> value)
{
  string queryStr = "INSERT INTO Orders(CustomerID, Freight, ShipCity, EmployeeID) VALUES(@CustomerID, @Freight, @ShipCity, @EmployeeID)";
  using (SqlConnection connection = new SqlConnection(ConnectionString))
  using (SqlCommand command = new SqlCommand(queryStr, connection))
  {
    command.Parameters.AddWithValue("@CustomerID", (object?)value.value.CustomerID ?? DBNull.Value);
    command.Parameters.AddWithValue("@Freight", (object?)value.value.Freight ?? DBNull.Value);
    command.Parameters.AddWithValue("@ShipCity", (object?)value.value.ShipCity ?? DBNull.Value);
    command.Parameters.AddWithValue("@EmployeeID", (object?)value.value.EmployeeID ?? DBNull.Value);
    connection.Open();
    command.ExecuteNonQuery();
  }
}

[HttpPost]
[Route("api/[controller]/Remove")]
public void Remove([FromBody] CRUDModel<Orders> value)
{
  using (SqlConnection connection = new SqlConnection(ConnectionString))
  using (SqlCommand command = new SqlCommand("DELETE FROM Orders WHERE OrderID = @OrderID", connection))
  {
    command.Parameters.AddWithValue("@OrderID", Convert.ToInt32(value.key));
    connection.Open();
    command.ExecuteNonQuery();
  }
}
```

`Update` follows the same pattern with `UPDATE Orders SET CustomerID=@CustomerID, Freight=@Freight, EmployeeID=@EmployeeID, ShipCity=@ShipCity WHERE OrderID=@OrderID`. The docs' version builds the SQL text with `$"..."` interpolation. Use the parameter version above in real code.

### Client
`UrlAdaptor`, or `CustomAdaptor` (the docs' CustomAdaptor sample for SQL Server uses `SqlDataAdapter.Fill` on the server and returns `result` and `count` from `Post`).

### Wiring summary
- Reads use `SqlDataAdapter.Fill` into a `DataTable`.
- Writes use `SqlCommand.ExecuteNonQuery`.
- Data operations use the shared `Post` action.

---

## MySQL

### Prerequisites and packages
- Shared prerequisites above
- NuGet: `MySql.Data` (the docs write it as MySQL.Data)
- A MySQL database with an `orders` table

### Server endpoint

```csharp
using Microsoft.AspNetCore.Mvc;
using System.ComponentModel.DataAnnotations;
using System.Data;
using MySql.Data.MySqlClient;
using Syncfusion.EJ2.Base;

[ApiController]
public class GridController : ControllerBase
{
  // Load from configuration or secret storage. Do not commit a real value.
  string ConnectionString = @"<Enter a valid connection string>";

  [HttpGet]
  [Route("api/[controller]")]
  public List<Orders> GetOrderData()
  {
    string queryStr = "SELECT * FROM orders ORDER BY OrderID";
    MySqlConnection sqlConnection = new(ConnectionString);
    sqlConnection.Open();
    MySqlCommand SqlCommand = new(queryStr, sqlConnection);
    MySqlDataAdapter DataAdapter = new(SqlCommand);
    DataTable DataTable = new();
    DataAdapter.Fill(DataTable);
    sqlConnection.Close();

    List<Orders> dataSource = (from DataRow Data in DataTable.Rows
      select new Orders()
      {
        OrderID = Convert.ToInt32(Data["OrderID"]),
        CustomerID = Data["CustomerID"].ToString(),
        EmployeeID = Convert.ToInt32(Data["EmployeeID"]),
        ShipCity = Data["ShipCity"].ToString(),
        Freight = Convert.ToDecimal(Data["Freight"])
      }).ToList();
    return dataSource;
  }
}
```

### CRUD actions (parameterized)

```csharp
[HttpPost]
[Route("api/[controller]/Insert")]
public void Insert([FromBody] CRUDModel<Orders> value)
{
  string queryStr = "INSERT INTO Orders(CustomerID, Freight, ShipCity, EmployeeID) VALUES(@CustomerID, @Freight, @ShipCity, @EmployeeID)";
  using (MySqlConnection connection = new MySqlConnection(ConnectionString))
  using (MySqlCommand command = new MySqlCommand(queryStr, connection))
  {
    command.Parameters.AddWithValue("@CustomerID", value.value.CustomerID);
    command.Parameters.AddWithValue("@Freight", value.value.Freight);
    command.Parameters.AddWithValue("@ShipCity", value.value.ShipCity);
    command.Parameters.AddWithValue("@EmployeeID", value.value.EmployeeID);
    connection.Open();
    command.ExecuteNonQuery();
  }
}
```

`Update` and `Remove` follow the same shape (`UPDATE Orders SET ... WHERE OrderID=@OrderID`, `DELETE FROM Orders WHERE OrderID=@OrderID`). `BatchUpdate` loops over `changed`, `added` and `deleted`.

### Client
`UrlAdaptor` or `CustomAdaptor`. The MySQL sample's `index.ts` for CRUD uses `mode: 'Normal'` and the four toolbar items plus `isPrimaryKey` and `isIdentity` on `OrderID`.

### Wiring summary
- Reads: `MySqlDataAdapter.Fill`.
- Writes: `MySqlCommand.ExecuteNonQuery`.
- Table and column names are used as written in the docs (`orders` in the select, `Orders` in the write queries). MySQL table-name case rules depend on your server's OS and settings, so use one spelling that matches your schema.

---

## PostgreSQL

### Prerequisites and packages
- Shared prerequisites above
- NuGet: `Npgsql.EntityFrameworkCore.PostgreSQL` (the package the docs name; the code uses `Npgsql` types such as `NpgsqlConnection`)
- A PostgreSQL database with an `"Orders"` table in the `public` schema

### Server endpoint

```csharp
using Microsoft.AspNetCore.Mvc;
using System.ComponentModel.DataAnnotations;
using System.Data;
using Syncfusion.EJ2.Base;
using Npgsql;

[ApiController]
public class GridController : ControllerBase
{
  // Load from configuration or secret storage. Do not commit a real value.
  string ConnectionString = @"<Enter a valid connection string>";

  [HttpGet]
  [Route("api/[controller]")]
  public List<Orders> GetOrderData()
  {
    // PostgreSQL folds unquoted names to lower case, so the mixed-case names are quoted.
    string queryStr = "SELECT * FROM public.\"Orders\" ORDER BY \"OrderID\"";
    NpgsqlConnection Connection = new(ConnectionString);
    Connection.Open();
    NpgsqlCommand Command = new(queryStr, Connection);
    NpgsqlDataAdapter DataAdapter = new(Command);
    DataTable DataTable = new();
    DataAdapter.Fill(DataTable);
    Connection.Close();

    List<Orders> dataSource = (from DataRow Data in DataTable.Rows
      select new Orders()
      {
        OrderID = Convert.ToInt32(Data["OrderID"]),
        CustomerID = Data["CustomerID"].ToString(),
        EmployeeID = Convert.ToInt32(Data["EmployeeID"]),
        ShipCity = Data["ShipCity"].ToString(),
        Freight = Convert.ToDecimal(Data["Freight"])
      }).ToList();
    return dataSource;
  }
}
```

### CRUD actions (parameterized)

```csharp
[HttpPost]
[Route("api/[controller]/Insert")]
public void Insert([FromBody] CRUDModel<Orders> value)
{
  string queryStr = "INSERT INTO \"Orders\" (\"CustomerID\", \"Freight\", \"ShipCity\", \"EmployeeID\") VALUES(@CustomerID, @Freight, @ShipCity, @EmployeeID)";
  using (NpgsqlConnection connection = new NpgsqlConnection(ConnectionString))
  using (NpgsqlCommand command = new NpgsqlCommand(queryStr, connection))
  {
    command.Parameters.AddWithValue("@CustomerID", value.value.CustomerID);
    command.Parameters.AddWithValue("@Freight", value.value.Freight);
    command.Parameters.AddWithValue("@ShipCity", value.value.ShipCity);
    command.Parameters.AddWithValue("@EmployeeID", value.value.EmployeeID);
    connection.Open();
    command.ExecuteNonQuery();
  }
}
```

`Update` (`UPDATE "Orders" SET ... WHERE "OrderID" = @OrderID`) and `Remove` (`DELETE FROM "Orders" WHERE "OrderID" = @OrderID`) follow the same shape. `BatchUpdate` loops over `changed`, `added` and `deleted`.

### Client
`UrlAdaptor` or `CustomAdaptor`. The PostgreSQL docs add `'Search'` to the toolbar next to the edit buttons:

```ts
toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'],
```

### Wiring summary
- Quote mixed-case identifiers (`"Orders"`, `"OrderID"`) in every query.
- Reads: `NpgsqlDataAdapter.Fill`. Writes: `NpgsqlCommand.ExecuteNonQuery`.

---

## SQLite

### Prerequisites and packages
- Shared prerequisites above
- NuGet: `Microsoft.Data.Sqlite`
- A SQLite database file with an `Orders` table

### Server endpoint

```csharp
using Microsoft.AspNetCore.Mvc;
using System.ComponentModel.DataAnnotations;
using System.Data;
using Syncfusion.EJ2.Base;
using Microsoft.Data.Sqlite;

[ApiController]
public class GridController : ControllerBase
{
  // Point this at your database file, for example "Data Source=<path-to-db-file>".
  // Load from configuration. Do not commit a real value.
  string ConnectionString = @"<Enter a valid connection string>";

  [HttpGet]
  [Route("api/[controller]")]
  public List<Orders> GetOrderData()
  {
    string queryStr = "SELECT * FROM Orders ORDER BY OrderID;";
    List<Orders> DataSource = new List<Orders>();
    SqliteConnection Connection = new SqliteConnection(ConnectionString);
    Connection.Open();
    SqliteCommand Command = new SqliteCommand(queryStr, Connection);

    using (SqliteDataReader reader = Command.ExecuteReader())
    {
      while (reader.Read())
      {
        Orders order = new Orders
        {
          OrderID = reader.GetInt32(reader.GetOrdinal("OrderID")),
          CustomerID = reader.GetString(reader.GetOrdinal("CustomerID")),
          EmployeeID = reader.GetInt32(reader.GetOrdinal("EmployeeID")),
          ShipCity = reader.GetString(reader.GetOrdinal("ShipCity")),
          Freight = reader.GetDecimal(reader.GetOrdinal("Freight"))
        };
        DataSource.Add(order);
      }
    }
    return DataSource;
  }
}
```

### CRUD actions (parameterized)

```csharp
[HttpPost]
[Route("api/[controller]/Insert")]
public void Insert([FromBody] CRUDModel<Orders> value)
{
  string queryStr = "INSERT INTO Orders(CustomerID, Freight, ShipCity, EmployeeID) VALUES(@CustomerID, @Freight, @ShipCity, @EmployeeID)";
  using (SqliteConnection connection = new SqliteConnection(ConnectionString))
  using (SqliteCommand command = new SqliteCommand(queryStr, connection))
  {
    command.Parameters.AddWithValue("@CustomerID", value.value.CustomerID);
    command.Parameters.AddWithValue("@Freight", value.value.Freight);
    command.Parameters.AddWithValue("@ShipCity", value.value.ShipCity);
    command.Parameters.AddWithValue("@EmployeeID", value.value.EmployeeID);
    connection.Open();
    command.ExecuteNonQuery();
  }
}
```

`Update` and `Remove` follow the same shape. `BatchUpdate` loops over `changed`, `added` and `deleted`.

### Client
`UrlAdaptor` or `CustomAdaptor`, with the same toolbar as PostgreSQL (edit buttons plus `'Search'`).

### Wiring summary
- Reads use `SqliteDataReader` (no `DataTable`).
- Writes use `SqliteCommand.ExecuteNonQuery`.
- The docs' SQLite sample builds the Update, Delete and Insert SQL with string interpolation. The parameter form above is safer.

---

## Comparison Table

| Database | NuGet package | Read with | Write with | Client adaptor |
|----------|---------------|-----------|------------|----------------|
| Dapper (SQL Server) | `Dapper`, `Microsoft.Data.SqlClient` | `Connection.Query<Orders>()` | `Connection.Execute()` | `UrlAdaptor` / `CustomAdaptor` |
| Entity Framework Core | `Microsoft.EntityFrameworkCore`, `Microsoft.EntityFrameworkCore.SqlServer` | `Context.Orders.ToList()` | `Add`, `SetValues`, `Remove`, `SaveChanges` | `UrlAdaptor` / `CustomAdaptor` |
| SQL Server | `Microsoft.Data.SqlClient` | `SqlDataAdapter.Fill` | `SqlCommand.ExecuteNonQuery` | `UrlAdaptor` / `CustomAdaptor` |
| MySQL | `MySql.Data` | `MySqlDataAdapter.Fill` | `MySqlCommand.ExecuteNonQuery` | `UrlAdaptor` / `CustomAdaptor` |
| PostgreSQL | `Npgsql.EntityFrameworkCore.PostgreSQL` | `NpgsqlDataAdapter.Fill` | `NpgsqlCommand.ExecuteNonQuery` | `UrlAdaptor` / `CustomAdaptor` |
| SQLite | `Microsoft.Data.Sqlite` | `SqliteDataReader` | `SqliteCommand.ExecuteNonQuery` | `UrlAdaptor` / `CustomAdaptor` |

---

## Common Issues

| Problem | What to check |
|---------|---------------|
| Grid stays empty | The `DataManager` `url` is wrong, or the API does not return `{ result, count }`. |
| Paging shows the wrong page count | Compute `count` before applying `PerformSkip` and `PerformTake`. |
| Add, edit or delete does nothing | `insertUrl`, `updateUrl` or `removeUrl` is missing or does not match the action route. |
| Edit fails to find the row | No column has `isPrimaryKey: true`. |
| Auto-generated key can be edited | Add `isIdentity: true` to that column. |
| Batch changes are not saved | `editSettings.mode` is `'Batch'` but `batchUrl` is not set. |
| `DataManagerRequest` or `QueryableOperation` not found | Install `Syncfusion.EJ2.AspNet.Core` and add `using Syncfusion.EJ2.Base;`. |
| `index.html` is not served | Call `UseDefaultFiles()` and `UseStaticFiles()` in `Program.cs`, and comment out `launchUrl` in `launchSettings.json`. |
| PostgreSQL says a table or column does not exist | Quote mixed-case names, for example `"Orders"`. |
| A connection string leaked into Git | Remove it from history, rotate the credential, and move the value to config or secret storage. |
