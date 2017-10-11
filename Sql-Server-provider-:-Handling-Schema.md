# SQL Server Schema

One great feature in SQL Server is the **schema** option.  
You can configure your sync tables with schema if you target the `SqlSyncProvider`

You have two way to configure schemas :  

* Directly during the tables declaration
* On each table, from the `SyncConfiguration` object  

```
var tables = new string[] { "SalesLT.ProductCategory", "SalesLT.ProductModel", "SalesLT.Product",
                                "Address", "Customer", "CustomerAddress"};

SyncAgent agent = new SyncAgent(clientProvider, serverProvider, tables);

agent.Configuration["Address"].Schema = "SalesLT";
agent.Configuration["Customer"].Schema = "SalesLT";
agent.Configuration["CustomerAddress"].Schema = "SalesLT";

```
