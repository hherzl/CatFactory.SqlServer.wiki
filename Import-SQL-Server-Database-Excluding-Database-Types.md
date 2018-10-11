# Import SQL Server Database Excluding Database Types

To import an existing database from SQL Server instance, install CatFactory.SqlServer package from nuget.

```csharp
// Create instance for database factory with specific import settings
var databaseFactory = new SqlServerDatabaseFactory
{
	DatabaseImportSettings = new DatabaseImportSettings
	{
		ConnectionString = "server=(local);database=Store;integrated security=yes;",
		ExclusionTypes =
		{
			"geography"
		}
	}
};

// Import database
var database = databaseFactory.Import();
```

Import method for SqlServerDatabaseFactory class imports tables and views from SQL Server database ignoring the data types specified in ExclusionTypes property.