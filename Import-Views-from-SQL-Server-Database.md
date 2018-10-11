# Import Views from SQL Server Database

To import only views from an existing database in SQL Server instance, install CatFactory.SqlServer package from nuget.

Sample code:

```csharp
var database = SqlServerDatabaseFactory
	.ImportViews("server=(local);database=Store;integrated security=yes;", "HumanResources.EmployeeInfo", "Sales.OrderSummary");
```

ImportViews method for SqlServerDatabaseFactory class imports only specified views.