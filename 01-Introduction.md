# Introduction

**DotMim.Sync** is a new API, based on .Net Standard 2.0, allowing you to synchronize any kind of relational datasources.

Multi Databases | Cross Plaform |  .Net Standard 2.0 
-------------|---------------------|--------------------
x | x | x 


Today supported databases are  :
* SQL Server
* SQLite
* MySql

Next availables providers (**NEED HELP**) :
* PostgreSQL
* Oracle

**I'm currently looking for a .net developer with skills on Oracle or PostgreSQL to create the corresponding providers**

The sync process is a **Master** - **Slave** model (and not a peer to peer model).

# The simplest way to synchronize two databases

Synchronizing multiples databases can be resumed like this :


1. Choose a server provider : Can be `SqlSyncProvider` or `MySqlSyncProvider` (and more to come ..)
2. Choose a client provider : Can be `SqlSyncProvider`, `SqliteSyncProvider` or `MySqlSyncProvider` (and more to come ..)
3. Choose all tables to be synchronized. A lot of options are available, but keep it simple for now :)  
4. Create a `SyncAgent` orchestrator to handle all the synchronization process
5. Launch the sync process with `SynchronizeAsync()` method.

Here is the simplest code to synchronize two databases :  

```
// Sql Server provider, the master.
SqlSyncProvider serverProvider = new SqlSyncProvider(@"Data Source=(localdb)\MSSQLLocalDB; Initial Catalog=AdventureWorks;Integrated Security=true;");

// Sqlite Client provider for a Sql Server <=> Sqlite sync
SQLiteSyncProvider clientProvider = new SQLiteSyncProvider("advworks.db");

// Tables to be synced
var tables = new string[] {"ErrorLog", "ProductCategory",
    "ProductDescription", "ProductModel",
    "Product", "ProductModelProductDescription",
    "Address", "Customer", "CustomerAddress",
    "SalesOrderHeader", "SalesOrderDetail" };

// Agent
SyncAgent agent = new SyncAgent(clientProvider, serverProvider, tables);

do
{
    var s = await agent.SynchronizeAsync();
    Console.WriteLine($"Total Changes downloaded : {s.TotalChangesDownloaded}");

} while (Console.ReadKey().Key != ConsoleKey.Escape);
```

