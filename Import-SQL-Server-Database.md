# Import SQL Server Database

To import an existing database from SQL Server instance, install CatFactory.SqlServer package from nuget.

Sample code:

```csharp
var database = SqlServerDatabaseFactory
	.Import("server=(local);database=Store;integrated security=yes;");
```

SqlServerDatabaseFactory it's a class that contains helper methods.