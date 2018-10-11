# Import SQL Server Database Excluding Database Objects

To import an existing database from SQL Server instance, install CatFactory.SqlServer package from nuget.

```csharp
// Create instance for database factory with specific import settings
var databaseFactory = new SqlServerDatabaseFactory
{
	DatabaseImportSettings = new DatabaseImportSettings
	{
		ConnectionString = "server=(local);database=Store;integrated security=yes;",
		Exclusions =
		{
			"dbo.EventLog"
		}
	}
};

// Import database
var database = databaseFactory.Import();
```

Import method for SqlServerDatabaseFactory class imports tables and views from SQL Server database ignoring the specified in Exclusions property.