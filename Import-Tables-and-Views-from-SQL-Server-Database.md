# Import Tables and Views from SQL Server Database

To import specific tables and views from an existing database in SQL Server instance, install CatFactory.SqlServer package from nuget.

Sample code:

```csharp
SqlServerDatabaseFactory
	.ImportTablesAndViews("server=(local);database=Store;integrated security=yes;", "Sales.Order", "Sales.OrderDetail", "Sales.OrderSummary");
```

ImportTablesAndViews method for SqlServerDatabaseFactory class imports only specified tables and views.