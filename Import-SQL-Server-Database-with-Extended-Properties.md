# Import SQL Server Database with Extended Properties

To import an existing database from SQL Server instance, install CatFactory.SqlServer package from nuget.

```csharp
// Create instance for database factory with specific import settings
var databaseFactory = new SqlServerDatabaseFactory
{
	DatabaseImportSettings = new DatabaseImportSettings
	{
		ConnectionString = "server=(local);database=Store;integrated security=yes;",
		ExtendedProperties =
		{
			"MS_Description"
		}
	}
};

// Import database
var database = databaseFactory.Import();
```

Import method for SqlServerDatabaseFactory class imports SQL Server database adding extended properties specified in ExtendedProperties property for database, tables and views.