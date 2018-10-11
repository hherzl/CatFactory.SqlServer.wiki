# Import Tables from SQL Server Database

To import only tables from an existing database in SQL Server instance, install CatFactory.SqlServer package from nuget.

Sample code:

```csharp
var database = SqlServerDatabaseFactory
                .ImportTables("server=(local);database=Store;integrated security=yes;", "Sales.Order", "Sales.OrderDetail");
```

ImportTables method for SqlServerDatabaseFactory class imports only specified tables.