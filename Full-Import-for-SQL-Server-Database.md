# Full Import for SQL Server Database

To perform a full import from existing database in SQL Server instance, install CatFactory.SqlServer package from nuget.

Sample code:

```csharp
// Create instance for database import settings
var databaseFactory = new SqlServerDatabaseFactory
{
	DatabaseImportSettings = new DatabaseImportSettings
	{
		ConnectionString = "server=(local);database=Store;integrated security=yes;",
		ImportScalarFunctions = true,
		ImportTableFunctions = true,
		ImportStoredProcedures = true
	}
};

// Import database
var database = databaseFactory.Import();
```

Import method for SqlServerDatabaseFactory class imports all tables, views, scalar functions, table functions and stored procedures from SQL Server database.